# Notices

Technitium DNS Server for Home Assistant
Copyright 2026 trooperthorn

This project is licensed under the Apache License, Version 2.0. See
`LICENSE` for the full text. The same `LICENSE` and this `NOTICE.md` are
also kept inside `technitium_dns/`, the app folder that Home Assistant's
Supervisor builds the app from, so the notices travel with that folder and
are copied into every built image under
`/usr/share/doc/ha_app_technitium_dns/`.

This project contains material from the third-party source listed below,
which remains under its own license, and it builds on a third-party image
that is not part of this repository.

## staerk-ha-addons/addon-technitium-dns (MIT License)

Source: <https://github.com/staerk-ha-addons/addon-technitium-dns>, a
community Home Assistant add-on for the same Technitium DNS Server by
Jeppe Stærk, licensed under the MIT License.

What this repository uses: the Ingress reverse proxy in
`technitium_dns/nginx.conf`, namely the `map $http_upgrade
$connection_upgrade` block and the Ingress `server` block on port 5380,
including its `location /` with the proxy directives, the rewrite of
Technitium's frame-blocking headers, and the Content-Security-Policy
string. The server block is adapted from
`technitium-dns/rootfs/etc/s6-overlay/s6-rc.d/ingress/run` and the map
from `technitium-dns/rootfs/etc/nginx/nginx.conf`, both as they stood at
upstream commit `1a0b0a8da6778996d1896fb0648ee1faa72b7941` (tag
v2026.9.0), which was current when this repository adopted the fix on
2026-09-15. The process skeleton at the top of `technitium_dns/nginx.conf`
(`worker_processes`, `pid`, `error_log` and the `events` block) follows the
same upstream `nginx.conf`.

Two comments also follow upstream wording. The header comment of
`technitium_dns/nginx.conf` paraphrases the upstream `ingress/run` comment
on why same-origin framing lets Ingress embed the console while still
blocking cross-origin clickjacking. A comment in `technitium_dns/run.sh`
describing Technitium's frame-blocking headers, which is repeated in the
2026.09.15.7 entry of `technitium_dns/CHANGELOG.md`, follows another
comment in the same upstream `ingress/run` script.

What changed here: the listen port is fixed at 5380 (this app's
`ingress_port`) instead of the port Supervisor assigns at runtime, the
proxy targets Technitium on `127.0.0.1:5381` instead of `127.0.0.1:5380`,
the block lives in a static file instead of a shell heredoc, the pid path
and error log target differ, the proxy writes a JSON access log, and it
sits beside a read-only monitoring API listener on port 5382 that was
written for this repository. The comments were rewritten. The proxy
directives themselves, including the Content-Security-Policy string, are
unchanged. The changes are recorded in `technitium_dns/CHANGELOG.md` and
explained in `docs/decisions.md` under "Ingress panel blocked by
Technitium's own frame-blocking headers".

Why the notice is here: the MIT License permits this reuse on the
condition that its copyright notice and permission notice are included
with copies of the code. The text below is copied verbatim from that
repository's `LICENSE` file, read on 2026-12-07 at upstream commit
`596c0280867419b58cd1961557611aa94bec97bf`; the file has not changed
since upstream commit `1671a144c2b5086cca787403d1cdea5bd1214503`. The same
text is kept in `technitium_dns/LICENSE.addon-technitium-dns`, beside the
adapted `nginx.conf`.

```text
MIT License

Copyright (c) 2025 Jeppe Stærk

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Technitium DNS Server (GPL-3.0-or-later, not included)

This repository does not contain Technitium DNS Server source code or
binaries. `technitium_dns/Dockerfile`
builds on the upstream `technitium/dns-server` image published by
Technitium, which Home Assistant's Supervisor downloads from Docker Hub
when it builds the app on the user's own system. Technitium DNS Server is
licensed by its authors under the GNU General Public License, version 3 or
(at your option) any later version, and its source code is at
<https://github.com/TechnitiumSoftware/DnsServer>. The Apache License that
covers this repository does not apply to Technitium DNS Server, and the
GPL that covers Technitium DNS Server does not change the license of the
files in this repository. The name Technitium DNS Server is used only to
identify the software this app packages.
