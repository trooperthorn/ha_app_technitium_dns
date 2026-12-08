# Decisions

Dated entries for choices made in this repository and why. See
`technitium_dns/CHANGELOG.md` for the release history.

## Fresh build FROM the upstream Technitium image, not the Home Assistant base image (2026-09-15)

Technitium ships its own .NET runtime and application inside
`technitium/dns-server`; there is nothing this app adds to the container
besides first-run password seeding and the option-to-environment
translation in `run.sh`. Building `FROM ghcr.io/home-assistant/base` and
installing Technitium's own .NET runtime on top would duplicate what
upstream already builds and tests, with no security or maintenance benefit.

## Pinned tag and digest (2026-09-15)

`technitium_dns/Dockerfile` pins
`technitium/dns-server:15.4.0@sha256:df7d90ef0f7b6fff6916d291a7022cd902290cc31c3141d4158b6c375a641b41`,
read from the Docker Hub tag manifest on 2026-09-15. `15.4.0` was the newest
version-numbered tag on Docker Hub at that time; `latest` was deliberately
not used so a Supervisor rebuild of this app's image cannot silently pick up
a new upstream release without a reviewed bump to this Dockerfile. Re-verify
by checking `https://hub.docker.com/r/technitium/dns-server/tags` for a
newer version tag and its digest before bumping.

## Web console: Home Assistant Ingress only, not a host port (2026-09-15)

Sean's answer to the web UI exposure question. `config.yaml` sets
`ingress: true` and `ingress_port: 5380`; port 5380 is never listed under
`ports:`. Ingress terminates TLS and authenticates the viewer as a Home
Assistant user before the request reaches this app, which is a stronger
boundary than anything this app could add on its own. `run.sh` also seeds
`DNS_SERVER_WEB_SERVICE_REVERSE_PROXY_ADDRESSES=172.30.32.2` (Home
Assistant's documented Ingress gateway address, apps-cards-hacs.md section
1.12) so Technitium's own reverse-proxy trust check accepts
Ingress-forwarded requests, and sets
`DNS_SERVER_WEB_SERVICE_ENABLE_HTTPS=false` since Ingress, not Technitium,
terminates TLS for this path.

## Explicit `ports:` mapping instead of `host_network` (2026-09-15)

Sean's answer to the network role question: this app is meant to act as a
production DNS resolver for LAN clients, which requires port 53 (tcp and
udp) actually reachable from the network, not just from the Home Assistant
host. `host_network: true` was rejected in favor of an explicit `ports:`
mapping (`53/tcp: 53`, `53/udp: 53`, host side left as `null` so an
installer can choose a different host port) because `host_network` grants
the container the host's entire network namespace, not just the one port
this app needs. Per apps-cards-hacs.md section 1.10's security rating
criteria, `host_network: true` is one of the factors that lowers an app's
rating; an explicit `ports:` list with no `host_network` and no
`full_access` keeps the blast radius of a compromised container to the one
port it was actually granted. `full_access` is not set for the same reason.

## First-run admin password: generated into a file, not a fixed default (2026-09-15)

Sean's design answer. `DNS_SERVER_ADMIN_PASSWORD` and
`DNS_SERVER_ADMIN_PASSWORD_FILE` are upstream environment variables read
only on Technitium's first start, before any configuration file exists.
Putting a password (fixed or operator-typed) into `config.yaml`'s
`options` would put it in Supervisor's plaintext `options.json` for the
life of the install with no in-app way to rotate it. Instead, `run.sh`
generates a random 24-character password on first start, writes it to
`/data/admin_password` (mode 600, inside this app's own data directory),
and logs it once. If the operator did set `admin_password` anyway, `run.sh`
honors it once and logs a warning about the plaintext-storage tradeoff,
rather than silently ignoring the option.

## `stage: experimental` for the first release (2026-09-15)

This app has not yet been run as a household DNS resolver in the field.
Promote to `stable` only after a real installation has run it as the
household resolver without a regression; see `technitium_dns/config.yaml`.

## No automatic "wipe and reseed" option (2026-09-15)

Upstream's `DNS_SERVER_*` environment variables only take effect on a truly
first start, before `/etc/dns` (mapped here to `/data/etc-dns`) contains a
configuration file. Once Technitium has written its own config, changing an
option in this app's UI has no effect; the only way to make a first-start
variable apply again is to delete the persisted configuration, which is
destructive (it also deletes zones and other admin-configured state, not
just the options this app manages). This app does not build an automatic
toggle for that: the consequence is disproportionate to the convenience,
and an operator who genuinely wants to reseed should do it deliberately.
See `docs/operations.md`.

## Security audit findings and fixes (2026-09-15)

A post-scaffold security audit found `run.sh` calling `bashio::config` and
`bashio::log.*`, which do not exist in this image: `bashio` is a shell
library only present in Home Assistant's own Alpine base images, and this
app is built `FROM technitium/dns-server`, Microsoft's `dotnet/aspnet`
Debian-based image, on purpose (see "Fresh build" above). As shipped, the
container would have failed at startup with `bashio: command not found`
before ever reaching Technitium. Fixed by rewriting `run.sh` to read
`/data/options.json` directly with `jq` (added to `technitium_dns/Dockerfile`
alongside `curl`) and to log with plain timestamped `echo`/`printf` instead
of `bashio::log.*`. The behavior `run.sh` implements did not change, only
how it reads options and logs.

Confirmed during the same audit: DNS resolution uses the standard port 53
(tcp and udp), mapped directly from container to host with no offset or
alternate port, so LAN clients and devices resolve against this server the
same way they would against any other DNS server, with no non-standard port
configuration required on the client side. See `technitium_dns/config.yaml`
`ports:` and docs/operations.md, "Port 53 conflicts", for the one case this
does not cover (something else on the host already holding port 53).

## Custom AppArmor profile, shipped in complain mode (2026-09-15)

Sean asked for AppArmor to be as secure as possible. Home Assistant's
generic default app profile applied by default already provides baseline
confinement, but a custom `technitium_dns/apparmor.txt` (profile name
matching the `slug`) narrows Linux capabilities to what this app actually
uses (`net_bind_service` for port 53, plus the ownership-related
capabilities `run.sh` and Technitium's first-run initialization need under
`/data`), explicitly denies capabilities and operations this app has no
legitimate use for (`sys_admin`, `sys_module`, `sys_ptrace`, `sys_rawio`,
`net_admin`, `net_raw`, `dac_read_search`, `mount`, `umount`, `pivot_root`,
tracing other processes), and restricts network address families to
`inet`/`inet6` stream and dgram only.

File mediation in the profile stays broad (`file,`) rather than an exact
path whitelist, because the .NET runtime's file access pattern was not
traced against a live running container and a wrong narrow whitelist fails
closed, silently breaking DNS resolution for the household. This is stated
explicitly in `apparmor.txt` and `docs/security.md`, not left implicit.

The profile ships with the `complain` flag rather than enforcing
immediately, because it has not been verified against a live installation
in this session (no running Home Assistant instance with this app installed
was available to test against). `complain` mode still earns the
apps-cards-hacs.md section 1.10 `+1` rating for shipping a custom profile,
logs any denial instead of blocking it, and gives Sean a concrete
verification step (`docs/operations.md`, "Verifying and enforcing the
AppArmor profile") to run before switching it to actual enforcement.
Shipping straight to enforce without that verification was rejected: an
untested enforce-mode profile that turns out to be wrong would fail closed
and take down DNS for the household with no warning.

## Standard ports exposed for encrypted DNS, off by default (2026-09-15)

Sean asked for the DNS ports clients see to be documented and for standard
encrypted-DNS protocols (DoT, DoH, DoQ) to be supportable without clients
needing a non-standard port. `technitium_dns/config.yaml` now maps `853/tcp`
(DoT), `443/tcp` (DoH), and `443/udp` (DoQ) alongside the always-on
`53/tcp`/`53/udp`, all at their standard, well-known port numbers so a
client's own default DoT/DoH/DoQ configuration needs no custom port entered.

Unlike the plain-DNS options, none of these three has a first-run
environment variable in Technitium (confirmed against
`DockerEnvironmentVariables.md`, read 2026-09-15): enabling a protocol and
supplying its TLS certificate is done afterward in Technitium's own web
console, not through this app's options. Because of that, and because an
open 853/443 port with nothing configured behind it is still attack surface
for no benefit, all three default their host-side mapping to `null` (not
mapped) rather than mapping them on by default the way `53/tcp`/`53/udp`
are. An operator turns one on deliberately: map the port in this app's
Network screen, then configure the certificate and protocol in Technitium's
console. See docs/operations.md, "Enabling encrypted DNS for clients", for
the exact steps, and `technitium_dns/DOCS.md` for the client-facing port
table.

## Runtime overlay to clear High CVEs (2026-09-15)

The repository's Security workflow (Grype, `--fail-on high --only-fixed`)
failed on the first two pushes with six High-severity GHSA advisories
against `Microsoft.NETCore.App.Runtime.linux-x64` 10.0.9, all fixed in
10.0.10 or 10.0.11. `technitium/dns-server:15.4.0` (Technitium's own newest
release, published 2026-07-11, confirmed no newer tag exists as of
2026-09-15) is built on `mcr.microsoft.com/dotnet/aspnet:10.0` and bundles
that vulnerable 10.0.9 runtime; Technitium has not published a release
against a newer runtime yet, so bumping the pinned Technitium tag cannot fix
this on its own.

Fixed by adding a build stage that pulls
`mcr.microsoft.com/dotnet/aspnet:10.0.12` (Microsoft's own newest patch as of
2026-09-15, digest `sha256:6a94333d37514e385650a3c81a55e5350b67253dbe136e9cf17e499c35606a8c`,
confirmed via the MCR registry API) and copies its
`/usr/share/dotnet/shared/Microsoft.NETCore.App` and
`/usr/share/dotnet/shared/Microsoft.AspNetCore.App` directories over the
Technitium image's own, then explicitly removes the old `10.0.9` version
folders from both (a plain `COPY` over an existing directory adds files, it
does not delete the ones already there). This patches the .NET runtime in
place without touching Technitium's own application under
`/opt/technitium`. It has not been verified by an actual build in this
session (no local Docker/Grype available); the next CI run on this
repository's Security workflow is the real verification, and this should be
re-examined if that run does not come back clean. This is documented as a
standing exception to remove, not a permanent pattern: once Technitium
publishes a release built against a runtime newer than 10.0.9, drop this
overlay stage and go back to pinning Technitium's image alone. See
`technitium_dns/Dockerfile` for the implementation.

## AppArmor: enforced without live verification (2026-09-15)

`technitium_dns/apparmor.txt` shipped with a `complain` flag (see "Custom
AppArmor profile, shipped in complain mode" above) specifically because
enforcing an untested custom profile can fail closed and take down DNS for
the household with no clear error. Sean asked to enforce it now that it's
"verified"; the actual verification available in this session was a CI
smoke test (`.github/workflows/test.yml`, added the same day) that runs the
built image with a plain `docker run` and confirms it starts, reports
healthy, and resolves DNS. That smoke test does not exercise this profile
at all: a plain `docker run` never attaches a custom AppArmor profile: only
Home Assistant Supervisor does that, by loading `apparmor.txt` and applying
it via the AppArmor LSM when it installs the app.

This was surfaced explicitly before making the change, not silently
assumed. Sean's answer, given that gap, was to enforce anyway rather than
wait for a live Supervisor install to check
`journalctl _TRANSPORT="audit" -g 'apparmor="DENIED"'` against, so the
`complain` flag was removed from `technitium_dns/apparmor.txt` on that
explicit instruction. This is an accepted risk, not a completed
verification: if Technitium or `run.sh` need something this profile denies,
the first real install is where that will surface, most likely as the app
failing to start or failing first-run initialization rather than as an
obvious AppArmor error. See docs/operations.md, "AppArmor: enforcing without
live verification, and how to recover", for what to do if that happens.

## Ingress panel blocked by Technitium's own frame-blocking headers (2026-09-15)

After Sean installed this app on a real Home Assistant host, the Ingress
sidebar panel showed "refused to connect" when clicked, even though the app
itself was healthy: `curl http://127.0.0.1:5380/` from inside the container
returned a clean `200`, and no AppArmor denials appeared anywhere. Two
earlier theories (first checked and ruled out) were an AppArmor denial and
a Kestrel/.NET keep-alive incompatibility with Supervisor's aiohttp-based
Ingress proxy suggested by Supervisor's own log
(`Stream error ... Cannot write to closing transport`, sourced from
home-assistant/supervisor issues #5248 and the matching community thread).
Both were wrong.

The actual cause, found by comparing against
`staerk-ha-addons/addon-technitium-dns` (an existing community add-on for
the same server, which Sean asked to compare against precisely because this
symptom needed a working reference to diagnose against): Technitium's own
web console sends `X-Frame-Options: DENY` and a Content-Security-Policy
with `frame-ancestors 'none'`. Home Assistant Ingress embeds every app's UI
in an iframe on the HA frontend's own origin; a page that refuses all
framing makes the browser refuse to render it there, and Chrome reports
that specific failure as the page "refused to connect" -- which reads as a
network failure but is actually a framing policy rejection. This explains
every piece of evidence: the app was never broken, only embeddable-in-an-
iframe was.

`staerk-ha-addons/addon-technitium-dns` solves this with an nginx reverse
proxy in front of Technitium that strips those two headers and replaces
them with `X-Frame-Options: SAMEORIGIN` and a CSP allowing
`frame-ancestors 'self'` -- same-origin framing only, not framing removed
outright, so cross-origin clickjacking protection is preserved. This app
adopts the same fix: `technitium_dns/nginx.conf` defines that proxy,
listening on 5380 (this app's declared `ingress_port`) and forwarding to
Technitium on `127.0.0.1:5381` (moved off 5380 and bound to loopback only,
see `run.sh`). `DNS_SERVER_WEB_SERVICE_REVERSE_PROXY_ADDRESSES` changed
from the Ingress gateway's own address (`172.30.32.2`) to `127.0.0.1`,
because nginx, not the Ingress gateway, is now what connects to Technitium
directly. The proxy block is adapted from that add-on's own code under its
MIT License, not only modeled on it; see "Attribution for the Ingress
proxy block adapted from staerk-ha-addons" below and `NOTICE.md`.

That reference add-on runs full s6-overlay process supervision (a
dedicated `ingress` service, restarted independently if it dies) and
`host_network: true` with a dynamic `ingress_port: 0`, read at runtime via
`bashio::app.ingress_port`. This app does not adopt either: it keeps its
fixed `ingress_port: 5380` and its explicit-`ports:`-instead-of-
`host_network` design (see "Explicit ports: mapping instead of
host_network" above), and starts nginx as a plain backgrounded process in
`run.sh` before `exec`-ing Technitium (which stays PID 1, so it still gets
a direct, timely SIGTERM on shutdown). The accepted tradeoff: if nginx
itself crashes, nothing in this container restarts it automatically, and
Technitium keeps running underneath with the Ingress panel now broken
again in the same way. The Dockerfile's `HEALTHCHECK` (curls
`127.0.0.1:5380`, i.e. nginx) would then start reporting unhealthy, which
is how an operator would notice. Adopting full s6-overlay for proper
supervision of both processes was considered and deferred as
disproportionate to a two-process container; revisit if nginx reliability
becomes an actual observed problem, not a theoretical one.

### Migration for the install already running when this landed

Sean's install had already completed Technitium's first start under the
old configuration (port 5380, direct, before this fix) by the time this was
found. Because Technitium's `DNS_SERVER_*` environment variables only take
effect before a configuration file exists (see "No automatic 'wipe and
reseed' option" above), the persisted config from that first run would
still tell Technitium to listen on 5380 -- directly conflicting with nginx,
which this fix also binds to 5380. Since nothing had actually been
configured through that first, broken run (the web console was never
reachable to configure anything), the fix for that specific install is the
already-documented destructive path: delete the persisted config under
`/data/etc-dns` and restart so Technitium goes through first start again,
this time seeded with the nginx-fronted values. See docs/operations.md.

## nginx kept, not switched to lighttpd/Caddy/HAProxy (2026-09-15)

Sean asked whether lighttpd or another server would be a better choice than
nginx for the Ingress reverse proxy. Kept nginx, switched to the leaner
`nginx-light` Debian package rather than switching software: `nginx-light`
was confirmed (Debian package listing, read 2026-09-15) to still include
the proxy, map, and headers modules this config actually uses (`proxy_pass`,
the `map` block for the WebSocket `Upgrade` header, `proxy_hide_header`/
`add_header`), with a smaller footprint (and so a smaller attack surface,
relevant since this container runs everything as root) than the full
`nginx` package this app shipped with initially.

The concrete alternatives and why they were not adopted instead:

- **lighttpd**: this app's specific requirement -- strip two response
  headers, add two replacements, and pass through a WebSocket upgrade for
  Technitium's live dashboard -- is proven working in CI with the current
  nginx config (see the "App image installs and starts" job). Re-doing that
  same header-strip-and-WebSocket combination in lighttpd's own module
  syntax was not verified this session, and switching a working, tested fix
  to an unverified one for an already-solved problem was judged not worth
  the risk for the stated goal (this app needs one thing done reliably, not
  a smaller binary specifically).
- **Caddy**: single static binary, memory-safe (Go), and its
  `reverse_proxy`/`header_up`/`header_down` directives can do the same job
  more concisely. Not adopted here because Debian does not carry it in the
  base repos this Dockerfile already uses via `apt-get` (verifying and
  pinning a separate binary download or third-party apt repo was
  disproportionate to swapping out a working two-header rewrite), and its
  automatic-HTTPS/ACM behavior needs explicit disabling for a plain internal
  `:5380` listener, another thing to get right and verify that nginx's
  config here already does not need to worry about.
- **HAProxy**: capable of the same header manipulation and WebSocket
  pass-through. Not adopted for the same reason as lighttpd: no verified
  benefit over the nginx config already proven in CI, for the one job this
  proxy does.

If nginx's own security posture (not this app's use of it) becomes a
specific concern later, revisit this with a real vulnerability or CVE in
hand, not as a blanket software swap.

## Web console access log for SOC audit tracking (2026-09-15)

Sean asked for web console access to be logged so it can be tracked in his
HA SOC audit work. `technitium_dns/nginx.conf` now logs every Ingress
request as one JSON line to
`/data/log/nginx/web_console_access.log`, including the Home Assistant user
identity Ingress attaches to the request after authenticating the viewer
(`X-Remote-User-Id`, `X-Remote-User-Name`, `X-Remote-User-Display-Name`;
apps-cards-hacs.md section 1.12) rather than only an IP address: every
request nginx receives comes from the Ingress gateway itself
(`172.30.32.2`), so `$remote_addr` alone would not distinguish which HA
user made a given request, while these headers do.

Retention is controlled by the new `web_console_access_log_retention_days`
option (default 90), applied on every start (unlike this app's other
options, which are first-run-only) because `run.sh` regenerates the
logrotate configuration from the current option value each time it starts,
rather than baking a fixed value into the image or writing it once during
first run. `run.sh` also starts a plain daily loop that invokes `logrotate`
itself, since this container has no cron daemon; the loop dies with the
container on stop/restart and is recreated on the next start, which is
fine because logrotate's own state file (`/data/log/nginx/logrotate.state`)
persists in `/data` across restarts.

What this does not do, stated explicitly rather than left implicit: it does
not wire this log into any specific HA SOC ingestion mechanism. How (or
whether) `ha_Int_soc` currently tails or ingests arbitrary app log files
under `/data` was not verified in this session; connecting this file as an
actual SOC data source is a task for that side, not something this app
assumes or builds for it. This app's contribution is producing a
structured, retained, per-user log at a known path; consuming it into an
audit pipeline is a separate, not-yet-done step.

## Quad9 forwarder and AD conditional zone documented as operator guidance, not app options (2026-09-15)

Sean asked for a concrete setup with Quad9 as the global forwarder and his
internal Windows AD DNS server (`10.1.23.25`) handled via a Conditional
Forwarder Zone, plus firewall rules forcing all client DNS through this app.
This is documented in `docs/operations.md`, "Example: Quad9 global forwarder
with an internal AD conditional zone" and "Forcing all client DNS through
this server (firewall/gateway rules)", rather than added as new
`config.yaml` options, for two reasons: Conditional Forwarder Zones are a
Technitium web-console feature with no first-run environment variable
equivalent (same category as the DoT/DoH/DoQ certificate setup already
documented under "Enabling encrypted DNS for clients"), and the firewall
rules live entirely outside this app's container, on Sean's gateway/UniFi
infrastructure, which this app has no ability to configure or verify.

The specific addresses (`10.1.23.25`, the `10.0.0.0/8` range) are Sean's own
environment, written into the example for concreteness; an operator with a
different internal DNS server or address range substitutes their own values
following the same zone-type/protocol pattern. The `forwarders`/
`forwarder_protocol` options in `technitium_dns/config.yaml` and their
descriptions in `translations/en.yaml` already carry the general version of
this guidance (don't set a global forwarder if you need one internal domain
resolved elsewhere; use a Conditional Forwarder Zone instead) for first-run
configuration; this decision documents the same pattern applied to an
already-running instance via the console, plus the network-enforcement half
that has no config.yaml equivalent at all.

The TCP/443 DoH gap in the firewall guidance (a Layer 4 rule cannot
distinguish DoH-over-HTTPS from ordinary HTTPS on the same port) is stated
as an open limitation, not solved: closing it needs application-layer/DPI
capability on the gateway itself, which was not verified against Sean's
specific hardware or firmware in this session.

## UCG Fiber / UniFi Network 10.6 firewall guidance verified via web research (2026-09-15)

Sean is on UniFi Network 10.6.106 running a UCG Fiber. The generic
"UniFi Network terminology" firewall/DNAT guidance in `docs/operations.md`
was replaced with steps specific to that version and hardware, based on web
research done in this session: Ubiquiti's own UCG Fiber tech-spec page and
the UniFi Network 10.6.97 community release notes confirm the UCG Fiber
supports Network 10.6 with the full zone-based firewall and Policy Engine
(some older forum threads describe a cut-down feature set on earlier
UCG-Fiber firmware tied to network application 8.x; that does not apply to
Sean's current 10.6.106).

Ubiquiti's own help-center pages (`help.ui.com`) returned HTTP 403 to this
session's automated fetch tool and could not be read directly; the exact
Policy Engine field labels (Type, NAT Type, Source, Destination, Translated
IP/Port) documented in `docs/operations.md` are cross-checked from a
third-party walkthrough (a GitHub Gist documenting the same DNAT-for-DNS
pattern against UniFi Network 9.4.17) plus Ubiquiti's tech-spec and release-
notes pages, not a first-party screenshot of the 10.6 UI. This is stated
explicitly rather than presented as directly verified: if a field name in
the live UI differs, the underlying rule shape (Destination NAT with
Source = VLAN, Destination = Any, Translated IP/Port = this app) is what
matters and should be preserved even if the exact label differs.

The recommendation to redirect (DNAT) plain DNS (port 53) rather than block
it, while blocking rather than redirecting DoT (853) and DoH/DoQ (443), is
based on a TLS property (certificate hostname/CA validation), not a UniFi
limitation: DNAT is invisible to a plain-DNS client since it never
validates who answered, but a DoT/DoH client's TLS handshake validates the
resolver's identity, so silently redirecting it to a different server's
certificate causes a hard validation failure rather than a working
connection. See `docs/operations.md`, "Why DoT/DoH cannot be silently
redirected like plain DNS", for the full explanation.

Whether the UCG Fiber's advertised "application-aware layer 7 firewall" and
"DPI & traffic identification" features can specifically fingerprint and
block DoH-over-TCP-443 (the one gap a Layer 4 firewall rule cannot close,
since DoH shares its port with all other HTTPS traffic) was not checked
against a live UCG Fiber Settings screen in this session; this is flagged
as something to check in the Policy Engine directly rather than assumed
either way.

## UniFi local-hostname resolution preserved via a Conditional Forwarder Zone (2026-09-15)

Sean pointed out that DHCP leases in his environment are issued by the
UniFi controller (a UCG Fiber), not this app, and asked whether an
equivalent zone-forwarding setup was needed on the UniFi side. Researched
rather than assumed: Ubiquiti's own documentation and community sources
confirm the UniFi gateway runs a genuine internal DNS forwarder (not
mDNS/Bonjour) that answers hostname lookups for its own DHCP clients,
qualified under a per-network Domain Name (Settings > Networks > Advanced,
default `.localdomain` if never set -- deliberately not `.local`, which
collides with Apple's Bonjour resolution). That resolution only works for a
client actually querying the gateway; redirecting client DNS to this app
(via DHCP Name Server or the DNAT/firewall rules documented above) would
silently break it, since this app has never heard of those hostnames.

Documented the fix as a Conditional Forwarder Zone in Technitium pointed at
the UniFi gateway's own LAN address for that network's Domain Name --
the same pattern already used for the internal Windows AD domain, applied
to a different upstream. See docs/operations.md, "Local UniFi hostname
resolution: a Conditional Forwarder Zone back to the gateway".

One piece of this is explicitly flagged as unverified rather than assumed
solved: whether the UniFi gateway's internal forwarder answers a query
arriving from another DNS server acting as a forwarding client (as
Technitium would, in this role) the same way it answers a query from an
ordinary LAN client device. The sources found describe the client-facing
case only. docs/operations.md gives a specific lookup to run to confirm
this before relying on it, and a fallback (keep a specific VLAN's DHCP Name
Server on Auto) if it turns out not to work as expected.

## Promoted from `stage: experimental` to `stage: stable` (2026-09-15)

"`stage: experimental` for the first release" above set the condition for
promotion: a real installation running this app as the household DNS
resolver, without a regression. Sean confirmed his live install is doing
exactly that -- resolving DNS correctly for the household -- so
`technitium_dns/config.yaml` now sets `stage: stable`, bumped as
`2026.09.15.9`.

This reflects field confirmation of core DNS resolution specifically. It
does not itself confirm every feature documented since the first release:
the Ingress web console fix (`2026.09.15.7`), the SOC access logging
(`2026.09.15.8`), and the AppArmor enforce-mode change (`2026.09.15.6`) each
carry their own, separately stated verification status in their own
decisions.md entries and in docs/security.md/docs/operations.md -- promoting
the app's overall stage does not upgrade those individual caveats, which
stand on their own until each is confirmed the same way core resolution now
has been.

## Container user not changed (2026-09-15)

Technitium's own Dockerfile
(`https://raw.githubusercontent.com/TechnitiumSoftware/DnsServer/master/Dockerfile`,
read 2026-09-15) has no `USER` directive, so the process runs as root
inside the upstream image by default; this is verified. Whether upstream's
own entrypoint drops privileges internally after starting as root is not
shown in the Dockerfile alone and was not independently verified this
session. This app does not add a `USER` directive of its own, because
`/etc/dns` is owned by root in the upstream image and switching users here,
without verifying how upstream's own first-run file creation behaves,
risked breaking that first-run path in an unverified way. See
`docs/security.md`, "Container user: unverified / not changed".

## Read-only monitoring API on a second listener, not a mapped console port (2026-10-10)

The Observe monitor (`C:\Users\sean.LAB\repos\observe`; `TechnitiumCheck`
in `observe/checks/apps.py`, `TechnitiumMonitor` in `observe/config.py`,
both read 2026-10-10) polls Technitium's HTTP API with a view-only user's
token sent as `Authorization: Bearer <token>` (or as `?token=` when its
`token_in_query` option is set). It reads exactly two paths:
`/api/dashboard/stats/get` with `type=LastHour|LastDay` and `utc=true`
(`mode: stats`), and `/api/user/checkForUpdate` (`mode: update`). Its
target is `host`, `port` (default 5380), and `https` (default false); it has
no path-prefix setting and no way to hold a Home Assistant session, so it
cannot reach this app through Ingress at all.

Three ways to give it a path were weighed:

- **Map 5380 under `ports:`.** Rejected. That is the whole console: every
  write API (zones, settings, users, token creation, config backup) would
  become reachable from the LAN behind nothing but Technitium's own
  password, reversing "Web console: Home Assistant Ingress only, not a host
  port" above with no compensating benefit for a monitor that needs two
  read-only calls.
- **Drop Ingress and serve the console on a host port.** Rejected for the
  same reason, plus it loses Home Assistant's authentication in front of
  the console and the `+2` rating that comes with `ingress: true`.
- **A second nginx listener that proxies an explicit allow-list.** Chosen.
  `technitium_dns/nginx.conf` gained a `server` block on container port
  5382 that proxies three exact paths to Technitium on `127.0.0.1:5381`
  and answers 403 to every other path. `config.yaml` declares `5382/tcp:
  null` under `ports:` so it is off until the operator maps it. Port 5380
  is still never listed under `ports:`, and the Ingress block is unchanged
  apart from a `listener` field in its log line.

What the allow-list contains and why: the two paths Observe calls, plus
`/api/user/session/get`. Technitium validates a token on every call, so no
separate "validate" path is required; `session/get` is included because it
is the one read-only call that distinguishes "token wrong" from "token valid
but the user lacks Dashboard: View" when setting a monitor up, and it
reveals only the calling session's own user and permission table (and
echoes the token the caller already holds). Permissions were read from
`APIDOCS.md` at upstream tag `v15.6.0` (the pinned version): `Get Stats`
requires Dashboard: View; `Check For Update` and `Get Session Info` list
`PERMISSIONS: None` (a valid session only). The obsolete aliases
`/api/getStats` and `/api/checkForUpdate` are not allow-listed.

Each proxied location writes the upstream path out literally
(`proxy_pass http://127.0.0.1:5381/api/dashboard/stats/get$is_args$args`)
rather than forwarding the request URI as the client sent it, so Technitium
can only ever receive one of the three normalized paths; the query string
(including `type=`, `utc=`, and a legacy `token=`) passes through unchanged,
and so does the `Authorization` header. nginx holds no secret and does no
authentication of its own.

Bearer support was verified, not assumed: upstream `APIDOCS.md` at
`v15.6.0` states "Starting from version 15.0, the HTTP API requires passing
bearer session token using the `Authorization` header", with the `token`
query/form parameter kept "for backward compatibility"; upstream
`CHANGELOG.md` records the header arriving with 15.0 (15.0.1 released
26 April 2026), and `DnsServerCore/DnsWebService.cs` at the same tag
(`GetAuthorizationToken`) reads the `Bearer` header first and falls back to
the `token` parameter. The pinned image is 15.6.0, so Observe's default
`token_in_query: false` is correct and documented as such. An invalid token
is answered with HTTP 200 and `"status":"invalid-token"`, which Observe
maps to "authentication rejected (invalid-token)".

Controls layered in front of Technitium on this listener, each labeled for
what it is:

- **Source address filter** (`allow` RFC 1918, RFC 4193 ULA, link-local,
  loopback; `deny all`): defense in depth so a port-forward from the
  internet to this host port exposes nothing even with a valid token. Not
  the primary boundary; the token is. It relies on `$remote_addr` being the
  real LAN client, which is what Docker's DNAT port mapping delivers; this
  was not observed on a live Home Assistant OS host in this session (see
  the verification note below).
- **Rate limit** (`limit_req`, 2 requests/second per address, burst 10,
  429 on rejection): Observe polls once a minute by default and re-checks
  every 10 s after a miss, so this is far above legitimate use while
  keeping a leaked token from hammering the API. `checkForUpdate` is cheap
  to serve regardless: `WebServiceApi.cs` caches the upstream answer for
  3600 s, so polling it does not fan out to Technitium's update server.
  The 403 fence is not throttled; `return` runs in an earlier nginx phase
  than `limit_req` and costs no backend work.
- **Logging**: same JSON file as the Ingress log, same field set, with
  `"listener":"monitoring_api"`. The `user_*` fields are empty literals on
  purpose: nothing authenticates `X-Remote-User-*` on this path, so copying
  them from the request would let a LAN client write any name into the
  audit trail. `remote_addr` is the identity here. The logged URI is the
  normalized path plus the query string with any `token=` or `pass=` value
  replaced by `REDACTED`, because the legacy query form would otherwise put
  a live token in a file kept for 90 days.

Module availability: the earlier "nginx kept" entry calls `nginx-light` a
Debian package. The CI image build log of 2026-10-08 shows the apt sources
are `archive.ubuntu.com ... noble` and the package is `nginx-light
1.24.0-2ubuntu7.18`, a metapackage over the single `nginx` binary; the
upstream `technitium/dns-server` image is built on
`mcr.microsoft.com/dotnet/aspnet:10.0`, whose Linux tags for 10.0.12 are
Ubuntu noble, Ubuntu resolute, Alpine, and Azure Linux (no Debian tag
exists for 10.0.12). Ubuntu's `debian/rules` for that package
(1.24.0-2ubuntu7.18, read from the archive 2026-10-10) passes no
`--without-*` flag, so the default-compiled `ngx_http_limit_req_module`,
`ngx_http_access_module`, and `ngx_http_map_module` are all present. The
CI smoke test now runs `nginx -t` inside the started container, which is
the executable form of that claim.

AppArmor: no change. `technitium_dns/apparmor.txt` mediates address family
and socket type (`network inet stream`, and so on), not port numbers, so the
rules that already cover 5380 cover 5382; a comment in the profile now says
so. Which ports leave the container is decided by `ports:` in `config.yaml`.

Rating: unchanged at the documented ceiling. The apps security rating prices
privileges (`host_network`, `full_access`, API roles, capabilities), not
`ports:` mappings, so declaring or mapping 5382 moves nothing. That is a
statement about the Supervisor's scoring; the real exposure once mapped is
stated in `docs/security.md` ("Read-only monitoring API listener"), with the
recommendation to restrict reachability of that host port to the monitoring
host with a management-VLAN firewall rule.

Default host port recommendation: 5380. Observe's discovery scans
`technitium_port: 5380` by default (`observe/config.py`), so mapping
container 5382 to host 5380 lets discovery find it without extra
configuration, and it is the port number Technitium's own documentation
uses for its API. Any free host port works; the Observe `port` value just
has to match.

What is verified and what is not. The CI smoke test (`.github/workflows/
test.yml`, plain `docker run`) proves: `nginx -t` passes with both server
blocks; the Ingress listener still answers 200 with `X-Frame-Options:
SAMEORIGIN` and `frame-ancestors 'self'`; a list of non-allow-listed paths
(including `/api/user/login`, `/api/user/createToken`, `/api/admin/
sessions/list`, `/api/dashboard/stats/getTop`, the obsolete aliases, a
trailing-slash variant, and an upper-case variant) answers 403; the three
allow-listed paths reach Technitium and come back `invalid-token` with a
bad token; a real token minted through the Ingress port works through the
allow-list in both header and query form and still gets 403 on
`/api/zones/list`; a burst answers 429; and the log carries both `listener`
values, a `token=REDACTED` line, and never the token value. Not verified
in this session, because no live Home Assistant host was available: that
`$remote_addr` on a Supervisor-managed install is the LAN client address
(the private-source filter and the log's usefulness both assume it), that
the AppArmor profile is quiet with the new listener under Supervisor, and
Observe polling the mapped port end to end. The first live install is where
those are checked; `docs/operations.md` gives the exact curl calls.

## No capability added for the Supervisor 2026.12 reduced default set (2026-12-03)

Supervisor 2026.12 removes `NET_RAW`, `MKNOD`, `AUDIT_WRITE` and `SETFCAP`
from the default capability set of app containers on new installations, and
on all installations no later than Supervisor 2027.05 (developer blog, "Apps
will lose four default Linux capabilities", 2026-11-06). An app that needs
one has to list it in `privileged`.

`config.yaml` adds nothing. The AppArmor profile already denies `net_raw`
and does not allow the other three, so the running app cannot use any of
them today and loses nothing when they leave the bounding set. Requesting
one would also cost a rating point for `NET_RAW` and widen what a
compromised DNS server could do on the network. The evidence and the
device test, which has not been run, are in security.md under "Supervisor
2026.12 reduced default capabilities". The multicast plugin deprecation
(developer blog, 2026-11-17) does not apply: the app does no mDNS or SSDP.

Revisit if the device test logs `Operation not permitted` from a call that
is confirmed to need one of the four, or if Technitium's DHCP server is
ever turned on in this app.

## Attribution for the Ingress proxy block adapted from staerk-ha-addons (2026-12-07)

A review found that the Ingress proxy in `technitium_dns/nginx.conf` (the
`map $http_upgrade $connection_upgrade` block and the port 5380 `server`
block, including the `location /` with its Content-Security-Policy string)
is adapted from `staerk-ha-addons/addon-technitium-dns`, Copyright (c) 2025
Jeppe Stærk, which is MIT licensed. The entry "Ingress panel blocked by
Technitium's own frame-blocking headers" above credited that add-on as the
reference used to diagnose the problem, but the directives themselves,
including the CSP string, were carried over unchanged, and the MIT License
only permits that when its copyright and permission notice are included
with the copy.

Fixed in two places. `technitium_dns/nginx.conf` carries an attribution
comment above the adapted block naming the upstream repository, the two
source files (`technitium-dns/rootfs/etc/s6-overlay/s6-rc.d/ingress/run`
for the server block and `technitium-dns/rootfs/etc/nginx/nginx.conf` for
the map), the upstream commit they were taken from, and what differs here.
`NOTICE.md` at the repository root carries the full MIT notice copied
verbatim from upstream's `LICENSE`, so the notice ships with every clone
and every tagged tree Supervisor builds from, not only with the one file.
The block's behavior is unchanged; this is attribution only. A license for
this repository's own code is a separate, later decision.

## Apache License 2.0 for this repository's own code (2026-12-07)

Sean's decision. Until now the repository had no license file, so nobody
outside it had permission to reuse its own code, and the previous entry
left that as a separate, later decision. The repository is now licensed
under the Apache License 2.0, Copyright 2026 trooperthorn, the same license
and notice layout as Sean's other Home Assistant repositories. Every
human-authored commit on main is Sean's; the remaining commits come from
Dependabot and this repository's own release automation, so no other
contributor's consent was needed.

`LICENSE` is the unmodified Apache 2.0 text. `NOTICE.md` carries the
project copyright line, the staerk-ha-addons MIT notice kept verbatim for
the adapted Ingress proxy (MIT code may sit inside an Apache-2.0 project
as long as its notice is kept), and a statement that Technitium DNS Server
is not in this repository and stays under its own GPL-3.0-or-later. The
README gained Credits and License sections that point at both files.

Both files are also copied into `technitium_dns/`, because that folder is
what Supervisor builds the app from and the Dockerfile's build context, and
the staerk notice sits beside the adapted file as
`technitium_dns/LICENSE.addon-technitium-dns`. The Dockerfile copies all
three into `/usr/share/doc/ha_app_technitium_dns/`, so an image built from
this tree carries the MIT notice next to the derived `nginx.conf`, which
the MIT License asks for. The Test workflow fails if the copies in
`technitium_dns/` drift from the root files or if the built image lacks
the notices.

The Dockerfile does not gain an `org.opencontainers.image.licenses`
label: the built image is mostly Technitium DNS Server (GPL-3.0-or-later),
the .NET runtime and Ubuntu packages, so an Apache-2.0 label would
misstate the image's licensing. Today Supervisor builds the image on each
user's own system and no workflow publishes one. Revisit the GPL
obligations (corresponding source for Technitium, third-party notices) if
a prebuilt image is ever published through an `image:` key or a registry
push.
