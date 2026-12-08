# Technitium DNS Server for Home Assistant

A Home Assistant app repository packaging [Technitium DNS
Server](https://technitium.com/dns/) so it can be installed, started, and
supervised from Home Assistant OS or Supervised installations.

The app builds its own container image from the upstream
`technitium/dns-server` image (see `technitium_dns/Dockerfile` for the pinned
tag and digest), maps port 53 for DNS traffic, and exposes the Technitium web
console only through Home Assistant's authenticated Ingress panel.

## Adding this repository

In Home Assistant, go to Settings, then Add-ons (App store), then the
three-dot menu, then Repositories, and add:

```
https://github.com/trooperthorn/ha_app_technitium_dns
```

Then install "Technitium DNS Server" from the Local apps section.

## Documentation

- [technitium_dns/DOCS.md](technitium_dns/DOCS.md): app usage, first-run
  password retrieval, and the option-only-applies-once limitation.
- [docs/decisions.md](docs/decisions.md): why this app is built the way it
  is (Ingress-only web console, explicit port mapping instead of
  `host_network`, image base choice).
- [docs/security.md](docs/security.md): security rating, trust boundaries,
  and what is and is not verified about the upstream image.
- [docs/operations.md](docs/operations.md): first-run password retrieval,
  the option-change limitation, port 53 conflicts, backup/restore, and the
  optional read-only monitoring API port for Observe or other tools.
- [SECURITY.md](SECURITY.md): vulnerability reporting for this repository.
- [NOTICE.md](NOTICE.md): this project's copyright notice, the third-party
  code it adapts (the Ingress proxy block in `technitium_dns/nginx.conf`)
  with the license notice that code requires, and how Technitium DNS
  Server itself is licensed.

## Status

`stage: stable` (see `technitium_dns/config.yaml` and `docs/decisions.md`).
Promoted from `experimental` on 2026-09-15 after a real installation ran it
as the household DNS resolver and confirmed correct resolution.

## Credits

The Ingress reverse proxy in `technitium_dns/nginx.conf` is adapted from
Jeppe Stærk's
[addon-technitium-dns](https://github.com/staerk-ha-addons/addon-technitium-dns)
(MIT License). Technitium DNS Server itself is not included in this
repository: the app builds on the upstream `technitium/dns-server` image
published by Technitium, and Technitium DNS Server is licensed by its
authors under the GNU General Public License, version 3 or any later
version. See [NOTICE.md](NOTICE.md).

## License

This project is licensed under the Apache License 2.0. See
[LICENSE](LICENSE) and [NOTICE.md](NOTICE.md). Copies of both are kept in
`technitium_dns/`, the folder Supervisor builds the app from, and the
built image carries them under `/usr/share/doc/ha_app_technitium_dns/`.
