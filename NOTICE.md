# Third-party notices

This file lists third-party code that this repository adapts, with the
license notice each one requires. It sits at the repository root so the
notice travels with every clone and every tagged source tree that
Supervisor builds the app from.

## staerk-ha-addons/addon-technitium-dns

Source: <https://github.com/staerk-ha-addons/addon-technitium-dns>, a
community Home Assistant add-on for the same Technitium DNS Server,
licensed under the MIT License.

What this repository uses: the Ingress reverse proxy in
`technitium_dns/nginx.conf`, namely the `map $http_upgrade
$connection_upgrade` block and the Ingress `server` block on port 5380,
including its `location /` with the proxy directives, the rewrite of
Technitium's frame-blocking headers, and the Content-Security-Policy
string. The server block is adapted from
`technitium-dns/rootfs/etc/s6-overlay/s6-rc.d/ingress/run` and the map
from `technitium-dns/rootfs/etc/nginx/nginx.conf`, both as they stood at
upstream commit `1a0b0a8da6778996d1896fb0648ee1faa72b7941`, which was
current when this repository adopted the fix on 2026-09-15.

What changed here: the listen port is fixed at 5380 (this app's
`ingress_port`) instead of the port Supervisor assigns at runtime, the
proxy targets Technitium on `127.0.0.1:5381` instead of `127.0.0.1:5380`,
the block lives in a static file instead of a shell heredoc, and the
comments were rewritten. The directives themselves, including the
Content-Security-Policy string, are unchanged.

Why the notice is here: the MIT License permits this reuse on the
condition that its copyright notice and permission notice are included
with copies of the code. The text below is copied verbatim from that
repository's `LICENSE` file, read on 2026-12-07 at upstream commit
`596c0280867419b58cd1961557611aa94bec97bf`; the file has not changed
since upstream commit `1671a144c2b5086cca787403d1cdea5bd1214503`. See
`docs/decisions.md`, "Ingress panel blocked by Technitium's own
frame-blocking headers", for how the fix was found and why it was
adopted.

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
