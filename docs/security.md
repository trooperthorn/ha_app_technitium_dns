# Security

## Security rating

The rules are the ones on the developer site's security rating page
(https://contributors.home-assistant.io/apps/reference/security-rating/,
read 2026-12-03): the rating starts at 5 and is clamped to 1 to 8.

| Setting | Effect | This app |
| --- | --- | --- |
| custom `apparmor.txt` loaded | +1 | Shipped (`technitium_dns/apparmor.txt`); see "AppArmor profile" below. |
| `apparmor: false` | -1 | Not set. |
| `ingress: true` | +2 | Set. |
| no ingress, no host network, no mapped host port | +2 (only if ingress did not apply) | Not counted; ingress already applies. |
| `auth_api: true` without ingress | +1 (only if neither bonus above applied) | Not set. |
| any of `BPF`, `CHECKPOINT_RESTORE`, `DAC_READ_SEARCH`, `NET_ADMIN`, `NET_RAW`, `PERFMON`, `SYS_ADMIN`, `SYS_MODULE`, `SYS_PTRACE`, `SYS_RAWIO` in `privileged`, or `kernel_modules: true` | -1, once | Not set. |
| `hassio_role: manager` | -1 | Not set (`default`). |
| `hassio_role: admin` | -2 | Not set. |
| `host_network: true` | -1 | Not set. See "Why not host_network" below. |
| `host_pid: true` | -2 | Not set. |
| `host_uts: true` with `SYS_ADMIN` in `privileged` | -1 | Not set. |
| `full_access: true` or `docker_api: true` | rating is 1 | Not set. |

Net: 5 (base) + 1 (custom AppArmor profile) + 2 (`ingress: true`) = 8 of 8,
the ceiling. The AppArmor bonus applies once the Supervisor has loaded the
profile at install time.

Earlier versions of this file gave 6 of 6, from an outdated 1 to 6 scale
that also hid the AppArmor bonus in the clamp. The app's settings did not
change, only the scale used to describe them.

`ports:` mappings enter the table only through the "no mapped host port"
bonus, which ingress already supersedes, so they move nothing here. That
includes the `5382/tcp` monitoring listener added on 2026-10-10.
The rating therefore stays 8 whether or not 5382 is mapped. That is a
statement about the Supervisor's scoring, not about exposure; the actual LAN
exposure once that port is mapped is stated in "Read-only monitoring API
listener (port 5382, off by default)" below.

## Additional encrypted-DNS ports

`technitium_dns/config.yaml` also declares `853/tcp` (DoT), `443/tcp` (DoH),
and `443/udp` (DoQ), each defaulted to `host: null` (not mapped). apps-cards-
hacs.md's rating table does not price declared-but-unmapped ports
differently from ports mapped by default; the rating impact here is nil
either way. The actual security posture is: until an operator maps one of
these host ports and separately enables the corresponding protocol with a
certificate in Technitium's own console, nothing listens there and no
additional surface exists. Once enabled, that port carries the same
DNS-resolver trust boundary as port 53 itself, plus whatever the operator's
chosen TLS certificate is trusted for. See docs/decisions.md and
docs/operations.md.

## Why not host_network

`host_network: true` costs -1 on this same scale and grants the container
the host's entire network namespace, not just the ports the app needs. This
app's stated purpose is being a DNS resolver for the LAN, which needs port 53
(tcp and udp) reachable, and nothing else. `ports: {53/tcp: 53, 53/udp: 53}`
grants exactly that, at no rating cost, using the mechanism the same
apps-cards-hacs.md section documents as the ordinary way apps expose a port.
`host_network` was used in `ha_app_kiosk` because that app needs its own
127.0.0.1 to resolve to the host's loopback so it can reach Home Assistant
Core directly; this app has no equivalent requirement, so it does not carry
that same cost.

## Ingress-only web console, fronted by an internal nginx proxy

`ingress: true` with `ingress_port: 5380` puts the entire web console behind
Home Assistant's own authentication. Per apps-cards-hacs.md section 1.12,
only connections from `172.30.32.2` (the Ingress gateway) reach this
container on port 5380, and the app itself performs no authentication of
its own for that path -- Home Assistant already authenticated the user
before proxying the request. Port 5380 itself is not mapped to any host
port; see `technitium_dns/config.yaml`.

As of `2026.09.15.7`, port 5380 inside the container is nginx
(`technitium_dns/nginx.conf`), not Technitium directly. This exists because
Technitium's own web console sends `X-Frame-Options: DENY` and a CSP with
`frame-ancestors 'none'`, which stop a browser from ever rendering it
inside Ingress's iframe -- confirmed against a live install on 2026-09-15;
see docs/decisions.md, "Ingress panel blocked by Technitium's own
frame-blocking headers". nginx proxies to Technitium on `127.0.0.1:5381`
(loopback only, never mapped to any port) and replaces those two headers
with `X-Frame-Options: SAMEORIGIN` and a CSP allowing `frame-ancestors
'self'` -- same-origin framing only, not framing removed outright, so
cross-origin clickjacking protection is preserved. `run.sh` sets
`DNS_SERVER_WEB_SERVICE_REVERSE_PROXY_ADDRESSES=127.0.0.1` accordingly
(nginx, not the Ingress gateway, is what connects to Technitium directly
now), and `DNS_SERVER_WEB_SERVICE_ENABLE_HTTPS=false` because Ingress
already terminates TLS; running a second, self-signed TLS layer behind it
would add nothing an attacker on the loopback path couldn't already see.

nginx runs as a plain backgrounded process started by `run.sh` before it
`exec`s Technitium (which stays PID 1 for a direct, timely SIGTERM on
shutdown), not under a process supervisor. If nginx itself crashes, nothing
in this container restarts it, and the Dockerfile's `HEALTHCHECK` (which
curls `127.0.0.1:5380`, i.e. nginx) would start failing -- that is how an
operator would notice. See docs/decisions.md for why full s6-overlay
supervision was considered and deferred here, and for why nginx (switched
to the leaner `nginx-light` Debian package) was kept over lighttpd, Caddy,
or HAProxy.

nginx also writes a per-request access log naming the authenticated Home
Assistant user for every web console request, for Sean's SOC audit
tracking; see docs/operations.md, "Web console access log for SOC audit
tracking", for the log's location, shape, and retention.

## Read-only monitoring API listener (port 5382, off by default)

As of `2026.10.10.1`, nginx has a second `server` block on container port
5382 (`technitium_dns/nginx.conf`, "Monitoring API"). It exists so Observe,
or another LAN monitor that can hold a token but not a Home Assistant
session, can poll Technitium's dashboard counters and update check. It is
not the web console and does not serve it: the console stays reachable only
through Ingress on 5380, exactly as above. See docs/decisions.md, "Read-only
monitoring API on a second listener, not a mapped console port", for the
alternatives that were rejected.

The boundary, in the order a request meets it, with each control labeled:

| Layer | Control | Status |
| --- | --- | --- |
| Reachability | `config.yaml` declares `5382/tcp: null`. Nothing outside the container can reach the listener until the operator maps it in the app's Network settings. | enforced by Supervisor; off by default |
| Source address | nginx `allow` for RFC 1918, RFC 4193 ULA, link-local, and loopback sources; `deny all` otherwise (403). A port-forward from the internet to the mapped host port exposes nothing even with a valid token. | enforced by nginx; defense in depth, assumes `$remote_addr` is the real client (Docker DNAT), not yet observed on a live HAOS host |
| Path | Three exact-match locations are proxied: `/api/dashboard/stats/get`, `/api/user/checkForUpdate`, `/api/user/session/get`. `location /` answers 403 for everything else: `/api/user/login`, token creation, settings, zones, logs, backups, the console pages, the obsolete `/api/getStats` and `/api/checkForUpdate` aliases, case and trailing-slash variants. Each `proxy_pass` names its upstream path literally, so Technitium can only receive one of those three paths. | enforced by nginx; exercised in CI |
| Rate | `limit_req` at 2 requests/second per source address, burst 10, HTTP 429 beyond that. | enforced by nginx; exercised in CI |
| Authentication | Technitium's own. The `Authorization: Bearer` header and the query string pass through untouched; Technitium validates the token on every call and answers `"status":"invalid-token"` when it is wrong or expired. nginx holds no secret and performs no authentication. | enforced by Technitium |
| Authorization | Technitium's per-section permissions. `Get Stats` requires Dashboard: View; the other two need only a valid session. A token carries its user's permissions, so the documented setup is a dedicated user with Dashboard: View and nothing else. Even an admin's token cannot reach a write API through this listener, because the path fence refuses it first. | enforced by Technitium; the least-privilege user is the operator's responsibility |
| Audit | Every request is one JSON line in the SOC access log with `"listener":"monitoring_api"` and the client address; `token=` and `pass=` query values are redacted. | enforced by nginx; exercised in CI |

What the listener deliberately does not do: no TLS (plain HTTP, same as the
upstream default Observe assumes with `https: false`), no authentication of
its own, no WebSocket upgrade, no frame-header rewriting. A token sent to
this port crosses the LAN in cleartext on every poll, readable by anything
on that path; Observe's own threat model labels the same fact advisory for
Home Assistant and Technitium alike. The mitigations are the ones already
in that table: a token scoped to a read-only user, and keeping the path
short and trusted.

LAN exposure once mapped, stated plainly: any host that can reach the Home
Assistant host on the mapped port can attempt those three calls. Without a
valid token it learns only that the port answers `invalid-token` (and the
403 body for other paths); with a stolen token it can read the dashboard
counters, the update status, and that token's own session info, rate
limited, and nothing else. Recommended: a firewall rule on the gateway that
allows only the monitoring host (ideally on a management VLAN) to reach the
Home Assistant host on that TCP port and blocks it from every other
network. docs/operations.md, "Forcing all client DNS through this server",
already describes where such rules live on Sean's UCG Fiber (Settings >
Policy Engine); the monitoring-port rule is the same Firewall Rule type
with Destination = the Home Assistant host, Port = the mapped host port.

Verification status. The CI smoke test runs the built image with a plain
`docker run` and checks `nginx -t`, the unchanged Ingress response, the 403
fence, a bad token reaching Technitium, a real token through the allow-list
(header and query form), the rate limit, and the log fields. It does not
run under Supervisor, so three things are not verified on a live Home
Assistant OS host: that `$remote_addr` there is the LAN client address, that
the enforced AppArmor profile stays quiet (no rule change was needed; see
`technitium_dns/apparmor.txt`), and Observe polling the mapped port end to
end. docs/operations.md gives the curl calls for the first live check.

## First-run admin password

`DNS_SERVER_ADMIN_PASSWORD` and `DNS_SERVER_ADMIN_PASSWORD_FILE` are read by
Technitium only on the very first start, before any configuration file
exists (verified against `DockerEnvironmentVariables.md` in the upstream
repository, read 2026-09-15). This app never sets a fixed default password.
`run.sh` generates a random 24-character password into
`/data/admin_password` (mode 600, inside this app's own persistent data
directory) and passes it via `DNS_SERVER_ADMIN_PASSWORD_FILE`, then logs it
once so the operator can capture it. See `technitium_dns/DOCS.md` for
retrieval and docs/operations.md for what happens if it is missed.

### Labeled limitation: the `admin_password` option, if set, is plaintext

If an operator sets the `admin_password` option in this app's own
configuration screen instead of leaving it blank, that value is honored on
first start, but Supervisor stores every app option -- including this one --
in plaintext at `/data/options.json` for the life of the install. This is a
Home Assistant apps platform convention this app cannot override (apps read
their configuration from that file; there is no per-option encryption
mechanism documented in apps-cards-hacs.md). This app does not hide that
fact: `run.sh` logs a warning when this path is taken, `translations/en.yaml`
states it in the option's own description, and this file states it here.
The random-password default exists specifically so an operator does not have
to take this path at all.

## AppArmor profile

Only the Ingress-facing web console (port 5380) goes through nginx; plain
DNS (53/tcp, 53/udp) and the optional encrypted-DNS ports (853/tcp,
443/tcp, 443/udp) go directly to Technitium with no nginx involved (nginx
is an HTTP reverse proxy, and DNS is not HTTP). When Sean's live install
showed the Ingress panel failing, AppArmor was checked and ruled out first
(no denial entries, and `curl` to Technitium's own loopback port succeeded)
before the actual cause -- Technitium's frame-blocking headers, see
"Ingress-only web console, fronted by an internal nginx proxy" above -- was
found.

`technitium_dns/apparmor.txt` replaces Home Assistant's generic default app
profile. It narrows the container's Linux capabilities to the ones this app
actually uses (`net_bind_service` for port 53, plus `chown`/`dac_override`/
`fowner`/`setuid`/`setgid` for the first-run ownership work under `/data`)
and explicitly denies capabilities and operations this app never needs
(`sys_admin`, `sys_module`, `sys_ptrace`, `sys_rawio`, `net_admin`, `net_raw`,
`dac_read_search`, `mount`, `umount`, `pivot_root`, tracing other processes).
It restricts network address families to `inet`/`inet6` stream and dgram
only -- no raw or packet sockets.

File mediation in that profile is left broad (`file,`) rather than an exact
path whitelist. This is a deliberate, labeled tradeoff: the .NET runtime's
own file access pattern (JIT/ReadyToRun caches, ICU data, temp files) was not
traced against a live running container, and a wrong narrow whitelist fails
closed -- it would silently break DNS resolution for the whole household
rather than degrade gracefully. Capability and network-family restrictions
do not carry that risk, because they can be stated directly from Technitium's
and .NET's own documented behavior (runs as root, binds UDP/TCP port 53, no
raw sockets) without needing to observe the running container first.

The profile enforces (no `complain` flag) as of 2026-09-15, at Sean's
explicit direction, without the live-install verification described below
having actually been performed. A CI smoke test added the same day (see
`.github/workflows/test.yml`) runs the built image with a plain `docker
run` and confirms it starts, reports healthy, and resolves DNS -- but a
plain `docker run` never attaches this custom profile at all; only Home
Assistant Supervisor does that, by loading `apparmor.txt` and applying it
through the AppArmor LSM when it installs the app. So enforcement has not
been observed against a real install, and this is a known, accepted gap,
not a completed verification. See docs/decisions.md, "AppArmor: enforced
without live verification".

If this app fails to start, fails first-run initialization under `/data`,
or fails to bind port 53 after installing it, check
`journalctl _TRANSPORT="audit" -g 'apparmor="DENIED"'` on the Home Assistant
host for entries naming profile `technitium_dns` before assuming an
unrelated cause. If this profile is the problem, reintroduce the `complain`
flag in `apparmor.txt`, redeploy, and use the same `journalctl` command with
a real install running to find and add whatever it's missing, rather than
broadening `file,` or capability grants speculatively. See docs/operations.md
for the full procedure this was meant to have gone through first.

## Supervisor 2026.12 reduced default capabilities

Supervisor 2026.12 stops granting `NET_RAW`, `MKNOD`, `AUDIT_WRITE` and
`SETFCAP` to app containers on new installations unless the app lists them
in `privileged`, and applies that to all installations no later than
Supervisor 2027.05 (developer blog, "Apps will lose four default Linux
capabilities", 2026-11-06). This app requests none of them and
`config.yaml` is unchanged. The decision is recorded in decisions.md.

The change has no effect on this app's processes, because the AppArmor
profile above already withholds all four. An AppArmor allow rule cannot
grant a capability outside the container's bounding set, and a capability
the profile does not allow is already refused today:

| Capability | Result | Evidence |
| --- | --- | --- |
| `NET_RAW` | Not needed | `technitium_dns/apparmor.txt` has `deny capability net_raw,` and allows only `inet`/`inet6` stream and dgram sockets. |
| `MKNOD` | Not needed | Not allowed by the profile; no `mknod` in the Dockerfile or `run.sh`. |
| `AUDIT_WRITE` | Not needed | Not allowed by the profile; `run.sh` starts no `sshd` and no PAM login. |
| `SETFCAP` | Not needed | Not allowed by the profile; the Dockerfile installs `curl jq nginx-light logrotate` and runs no `setcap`. |

Technitium's built-in DHCP server, the one feature that could want raw
sockets, is not used: leases come from the UniFi gateway (operations.md),
and `config.yaml` maps no DHCP port.

The multicast plugin deprecation (developer blog, "The multicast plugin is
being deprecated", 2026-11-17) does not apply either. This app neither
browses nor announces over mDNS or SSDP, and `.local` resolution inside the
container goes through the DNS plugin, which the post leaves unchanged.

Not verified: file capabilities on binaries inside the upstream
`technitium/dns-server` image. A binary carrying `cap_net_raw+ep` fails to
execute once `NET_RAW` is outside the bounding set. No Dockerfile step sets
one, but the image itself was not inspected. The device test settles it
and has not been run:

1. On the Home Assistant host (Supervisor 2026.09.3 or newer, `ha` CLI
   5.1.0 or newer), turn on both flags and confirm with `ha supervisor info`:
   `ha supervisor options --feature-flag app_drop_net_raw=true --feature-flag app_reduced_capabilities=true`
2. Restart the app so the container is recreated.
3. In the container, `grep CapBnd /proc/1/status`: bits 13 (`NET_RAW`),
   27 (`MKNOD`), 29 (`AUDIT_WRITE`) and 31 (`SETFCAP`) must be clear.
4. Resolve a name through the app over UDP and TCP, open the Ingress
   console, and check the app log for `Operation not permitted`.
5. To go back, set both flags to `false` and restart the app.

## Container user: unverified / not changed

Whether the upstream `technitium/dns-server` image drops root privileges was
checked directly: the upstream Dockerfile
(`TechnitiumSoftware/DnsServer/master/Dockerfile`, fetched 2026-09-15) has no
`USER` directive after its `FROM mcr.microsoft.com/dotnet/aspnet:10.0` line,
and its `ENTRYPOINT` runs `dotnet` directly with no privilege-drop step
visible in the file. The process therefore runs as root inside the
container by default, and this is confirmed, not unverified. What remains
unverified is whether a non-root user exists in the image that could be
selected with a `USER` directive in this app's own Dockerfile without
breaking Technitium's own file ownership expectations under `/etc/dns`
(mapped here to this app's `/data` subdirectory); this app does not attempt
that without confirming it first, and runs the container as the image's
default (root) rather than guessing at an unverified non-root UID.

## Base image trust boundary

This app builds `FROM technitium/dns-server:15.4.0`, pinned by tag and
digest (see `technitium_dns/Dockerfile`). It does not re-audit Technitium's
own source or its base .NET runtime image. A vulnerability in Technitium
itself, in the .NET runtime, or in the upstream image's own dependencies is
outside what this app's own CI (which scans the layers this Dockerfile
adds) can catch. Operators should track Technitium's own release notes and
CVE disclosures independently.

## Command surface

This app has no control API of its own (unlike `ha_app_kiosk`'s
`rest_server.py`): every administrative action goes through Technitium's own
web console and its own authentication, reached only via Ingress as
described above. The only other surface is the read-only monitoring API
listener on 5382 (off by default), which can read three things and change
nothing; see "Read-only monitoring API listener (port 5382, off by
default)" above. There is no write path into this app other than the
Ingress-authenticated console.
