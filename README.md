# rust-desk for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for rust-desk 1.1.16,
packaged unmodified from the official upstream Docker image.
Official site: https://rustdesk.com/
Help / documentation: https://github.com/rustdesk/rustdesk-server
Source repository: https://github.com/fe2131-art/tos-rust-desk
Publisher: fe2131-art

## Package contents

The submitted package (`rustdesk-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `rustdesk-fe2131art.lang`, `rustdesk-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-rust-desk#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-rust-desk (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: once a day hbbs posts the OS, OS version, architecture and a device fingerprint to https://api.rustdesk.com/version/latest to check for a new version; there is no way to disable this in 1.1.16 and no other telemetry. Remote desktop is its core function: RustDesk clients connect inbound to this server on port 19654 (ID 21116 TCP+UDP), 21115 (NAT test) and 21117 (relay); the server itself initiates no outbound connection except the version check. There is no web UI — connect with a RustDesk client and set the ID server, relay server and the public key from id_ed25519.pub in the app data folder. hbbs generates an Ed25519 key pair on first start. Relay key validation is off by upstream default, so anyone who can reach the ports can register an ID or use the relay — keep it on a trusted LAN. It runs as a non-root user (1000:1000) with an inline entrypoint wrapper instead of the stock s6 /init. The TOS Open link is plain HTTP because this app has no web UI — the port serves the RustDesk ID protocol, not a website; keep the port on a trusted LAN only. The web-client ports 21118/21119 are not published. This package is not affiliated with or endorsed by the RustDesk project.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: once a day hbbs posts the OS, OS version, architecture and a device fingerprint to https://api.rustdesk.com/version/latest to check for a new version; there is no way to disable this in 1.1.16 and no other telemetry. Remote desktop is its core function: RustDesk clients connect inbound to this server on port 19654 (ID 21116 TCP+UDP), 21115 (NAT test) and 21117 (relay); the server itself initiates no outbound connection except the version check. There is no web UI — connect with a RustDesk client and set the ID server, relay server and the public key from id_ed25519.pub in the app data folder. hbbs generates an Ed25519 key pair on first start. Relay key validation is off by upstream default, so anyone who can reach the ports can register an ID or use the relay — keep it on a trusted LAN. It runs as a non-root user (1000:1000) with an inline entrypoint wrapper instead of the stock s6 /init. The TOS Open link is plain HTTP because this app has no web UI — the port serves the RustDesk ID protocol, not a website; keep the port on a trusted LAN only. The web-client ports 21118/21119 are not published. This package is not affiliated with or endorsed by the RustDesk project.
