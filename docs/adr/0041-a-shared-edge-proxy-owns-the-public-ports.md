# 0041. A shared edge proxy owns the public ports

Date: 2026-12-31

## Status

Accepted. Moves the TLS and Cloudflare parts of
[ADR 0039](0039-cloudflare-authenticated-origin-pulls.md) out of this
repository.

## Context

The server is about to host other apps on other subdomains. Only one process
can listen on ports 80 and 443, and that was this project's Caddy, so adding
or changing any other app would have meant a hereader release, and a mistake
in another app's config would have been a hereader outage.

## Decision

A separate compose project, kept in its own `infra` repository, runs the only
Caddy that publishes ports. It terminates TLS, holds the certificates, requires
Cloudflare's client certificate, and replaces `X-Forwarded-For` with
`CF-Connecting-IP`. It forwards `hereader.arnasbertulis.com` to a container
named `hereader-web` over an external Docker network, `edge`.

This project's Caddy stays, as the `web` service. It serves plain HTTP on that
network and keeps what is about this app: the security headers, the request
size limit, the `/api` route and the client-side routing fallback. Only `web`
joins `edge`; the service and the database cannot be reached from other
projects.

Three details carry weight:

- `web` trusts private addresses as proxies. Without that it would overwrite
  `X-Forwarded-Proto` with `http`, and `{client_ip}`, which the rate limits
  (ADR 0026) now depend on, would be the shared proxy's address.
- It reaches the service as `hereader-server`, not `app`. A container on two
  networks resolves names from both, so `app` could be another project's.
- The compose project name is pinned to `server`, which the directory name
  already produced. The volumes are named after it, so any other name would
  start an empty database.

## Consequences

The `edge` network must exist before this stack deploys. If it does not,
Compose stops before replacing anything.

The automatic rollback (ADR 0023) cannot undo the release that introduces this:
the previous release's Caddy needs ports the shared proxy now holds. That one
switch has a manual way back, written down in the `infra` repository. Later
releases roll back as before.

Every container on `edge` is trusted to state a visitor's address, so a
compromised app on the same server could evade this one's rate limits.

A request now passes through two Caddy processes.

## Alternatives considered

**Adding other sites to this Caddyfile.** The smallest change, rejected because
it ties every other app's config to this project's release tags.

**Dropping this project's Caddy and serving the bundle from the shared one.**
Rejected: the bundle is baked into this image so that a web deploy is atomic
(ADR 0023), and the content security policy belongs with the app it describes.

**A platform such as Coolify or Dokploy.** Rejected: it would replace a
pipeline that works and use memory on a 4GB server.

## Verification

Run locally in Docker, with this Caddyfile and the `infra` one in front of stub
backends, a throwaway CA in place of Cloudflare's, and another container
answering to `app` on the shared network:

- `/api` requests reached the right backend with the visitor's address alone,
  a forged `X-Forwarded-For` discarded, and `X-Forwarded-Proto: https`.
- All seven security headers arrived, a client route returned the app, missing
  assets returned 404, and a 17MB upload returned 413.
- A connection without the client certificate was refused.
- The switch, rehearsed with stand-in containers, took 3.2 seconds, and the
  manual way back restored the old one.

Not yet observed: the switch on the real server, the real Cloudflare
certificate through the new proxy, and the rate limits against the real service
behind two proxies.
