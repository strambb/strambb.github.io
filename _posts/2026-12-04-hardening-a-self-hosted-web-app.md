---
layout: post
title: "Hardening a Self-Hosted Web App: Layers, Logs and CrowdSec"
date: 2026-12-04 04:00 +0100
tags:
- Maltround
- security
- hardening
- CrowdSec
- Caddy
- privacy
categories:
- Security
author: strambb
---
# Hardening a self-hosted web app

This is the last post of my Maltround series. The [first post](/posts/maltround-why-i-built-a-beer-tasting-app/)
explains the app, and the [second post](/posts/building-maltround-with-a-team-of-claude-agents/) explains how a team
of AI agents built it. This one is about the defensive side.

Most posts on this blog are about the offensive side: boxes, write-ups and my
[pentest methodology](/posts/pentest-methodology-v1/). As a Security Champion at work I also care about the other
side. Maltround runs on a small VPS that I operate myself, and it is open to the internet with public registration.
So it had to be hardened, and I want to share the approach at a general level. I leave out the exact values on
purpose. They would help an attacker more than they help you.

## The setup in one picture

```text
internet
  -> host firewall (+ CrowdSec bans)
  -> reverse proxy that terminates TLS
  -> Caddy (security headers, edge rate limits, access log)
  -> FastAPI app (app rate limits, auth, ownership checks)
  -> PostgreSQL (not published)
```

Each layer does one job, and no layer trusts that the layer in front of it did its job.

## Layer 1: the host

Nothing special here, but it is the base for everything else:

- SSH with keys only, no password login, no root login.
- A firewall allowlist at the provider. Only the ports that must be open are open.
- Automatic security updates.
- **Docker publishes ports past `ufw`.** This one is easy to miss. A port that Docker publishes is reachable even when
  `ufw status` looks fine. So I check `docker port` against the compose file, not only the firewall. Maltround's own
  Caddy binds only to an internal address, so it is unreachable from the internet by two independent means.

## Layer 2: the app

The app has its own defences, and they work without the edge:

- HTTPS only, HSTS and secure headers, including a Content Security Policy and `frame-ancestors`.
- An audit of HTML escaping in the frontend.
- Length limits on free-text fields.
- Throttling of login and registration, an Origin check, and a global cap on sign-ups.
- Ownership checks on every route. Other people's ids answer 404, not 403, so you cannot even probe for them.
- Guests join a tasting through an unguessable link and get a token that proves only their own seat.
- Uploaded photos lose their EXIF data, and each user has a storage quota.
- The container runs as non-root, dependencies are pinned, and CI runs `pip-audit` on every dependency change. A
  weekly scheduled audit also finds new advisories against unchanged dependencies.

## Layer 3: edge rate limits in Caddy

The app has its own rate limits, but a flood should not use an app worker or a database connection at all. So Caddy
refuses it first, with a rate-limit plugin compiled into a custom Caddy image. Each client IP gets a sliding window per
zone, and a refused request gets `429` with a `Retry-After` header.

There are separate zones: a general zone, a much higher zone for static files, and strict zones for the endpoints that
send mail, create accounts or check a login.

The hard part was not the limits. It was the question **"who is the client?"**

- **Bug one: everybody in one bucket.** Caddy sits behind another reverse proxy. Caddy appends the address of the peer
  that connected to it to `X-Forwarded-For`, and behind the proxy that peer is always the same internal address. So all
  users shared one rate-limit bucket. Now Caddy forwards its resolved client IP explicitly, and it trusts the header
  only from the one known proxy address.
- **Bug two: the client writes the header.** The proxy in front *appends* the real client IP to whatever
  `X-Forwarded-For` the client sent. Without strict mode, Caddy took the leftmost entry, which the client controls. A
  rotating fake prefix gave a new bucket per request and escaped every limit. Strict mode reads the chain from right
  to left and stops at the first address that is not a trusted proxy.

If you rate-limit behind a proxy, test exactly this. Send a request with a forged `X-Forwarded-For` and see which
bucket it lands in.

**Do not ban your users.** Maltround is used at tasting evenings, so a whole table of guests can sit behind one venue
Wi-Fi address. A first page load asks for many static files. That is why static files have their own zone. The limits
of the general zone come from a measured worst-case minute of a real tasting table, not from a guess.

The edge configuration is tested in CI against the built Caddy image. A change that breaks the real client IP turns
the check red.

## Layer 4: CrowdSec

The edge refuses the requests above a limit, but it does not stop an IP that keeps trying. CrowdSec does. It reads
Caddy's JSON access log, detects abusive behaviour, and a **firewall bouncer on the host** puts the banned IPs into
an nftables table. The bouncer drops them on the `input` and the `forward` hook, so the drop also works for traffic
that Docker forwards. A banned IP does not reach the proxy, Caddy or the app.

I use the Caddy collection of CrowdSec (probing, sensitive files, known CVEs, path traversal, WordPress scans and
more), with two changes:

- **Two generic scenarios are off.** The generic "crawl" and "brute force" scenarios could ban a pub table behind one
  NAT address: a first page load asks for many different files, and guests who mistype a password create many failed
  logins.
- **Two custom scenarios replace them.** One counts failed logins on the app's own login route, because the base
  scenarios only know HTTP basic auth. The other counts `429` answers per IP: an IP that keeps going after the edge
  refuses it is a script that ignores `Retry-After`. A `429` on a static file does not count.

Both are simple leaky-bucket scenarios. The shape looks like this (the values here are placeholders, not mine):

```yaml
type: leaky
name: example/login-bf
filter: "evt.Meta.log_type == 'http_access-log'
  && evt.Parsed.verb == 'POST'
  && evt.Meta.http_status == '401'
  && evt.Parsed.request == '/api/auth/login'"
groupby: evt.Meta.source_ip
capacity: <N>
leakspeed: <duration>
blackhole: <duration>
labels:
  remediation: true
```

A test of a whole tasting evening against the dev environment, with all guests behind one address, got no ban.

Two more decisions:

- **No online API.** CrowdSec's central API is disabled. No IP address and no alert leaves the host, and no community
  block list comes in. That is a trade-off: I lose the shared intelligence, but the IP addresses of my users stay on
  my server.
- **An allowlist for the internal network.** CrowdSec must never ban the proxy or Caddy itself. A ban of the proxy
  would lock out every user.

## Layer 5: logs that do not leak

A log is a security tool and a privacy risk at the same time. The rules:

- The app logs one JSON object per line. People appear only as a user id: never emails, passwords, tokens or note
  text. A failed login logs only a short hash of the email.
- Join tokens in paths and every `token=` value are masked, in the app log and in Caddy's access log.
- Caddy deletes the request headers that carry a credential (the guest and TV tokens, `Cookie`, `Authorization`) from
  its log, and it drops the `Referer` too.
- An unhandled exception gives one log line with a request id. The client gets a generic error with the same id, so
  I can find the line without leaking the stack trace.

## Layer 6: retention with systemd

The privacy policy promises a maximum age for logs. Promises like that need a mechanism, not a calendar reminder. On
the server it is a weekly **systemd timer**:

- Docker's `json-file` log lives and dies with its container, so the service recreates the app, Caddy and CrowdSec
  containers. It does not touch the database or any volume with data.
- Caddy's access log is a file in a volume, not a container log, so a step before that deletes those files first.
- CrowdSec's own database deletes alerts and bans after a few days, so it keeps no IP longer than the access log.
- `Persistent=true` makes sure that a missed run (server down at the time) runs when the machine comes back.

A generic version of the timer:

```ini
[Timer]
OnCalendar=weekly
Persistent=true

[Install]
WantedBy=timers.target
```

## Layer 7: monitoring with a key that can do almost nothing

Monitoring runs from a machine at home and sends push alerts: uptime, backups, errors from the app log, a log digest
and TLS expiry. To read the logs, it uses an SSH key with a **forced command**. In `authorized_keys` the key is
restricted to one script:

```text
restrict,command="/usr/local/bin/<monitor-script>" ssh-ed25519 AAAA... monitor
```

The script reads the client's command and accepts exactly two forms: a strictly validated UTC timestamp, or the word
`edge` plus such a timestamp. Anything else, including a shell character or a date that does not exist, is refused
before Docker is called. The `edge` mode returns only counts (the `429` answers, the `5xx` answers and the number of
banned IPs). No IP address and no path leaves the server.

## What I take from this

- **Layers that do not trust each other.** The app has its own limits even though the edge has limits too.
- **"Who is the client?" is the hardest question behind a proxy.** Both of my rate-limit bugs were about it.
- **Hardening must fit the real use.** A ban that hits a whole table at a tasting evening is an outage, not
  security. Measure the real traffic and size the limits from it.
- **Privacy is a security requirement.** Masked tokens, short retention and no central reporting make a log breach
  much less bad.
- **Every promise needs a mechanism.** If the privacy policy says "30 days", a timer has to make it true.

Nothing here is exotic. The value is in the combination, and in testing it under the conditions of a real evening.
