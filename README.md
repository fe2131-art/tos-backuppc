# backuppc for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for backuppc 4.4.0-14,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/backuppc/backuppc
Help / documentation: https://github.com/backuppc/backuppc
Publisher: fe2131-art

## Package contents

The submitted package (`backuppc-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `backuppc-fe2131art.lang`, `backuppc-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: BackupPC connects out to the backup hosts an administrator configures, over SSH/rsync (the image disables SSH strict host key checking and generates a passphrase-less SSH key in the app data folder), SMB/CIFS, tar or FTP, and can ping those hosts. Nothing is sent until hosts are configured. Mail notifications are pinned to 127.0.0.1. No analytics or telemetry. The admin login uses a random password generated on first start (stored mode 600 in the app data folder); the image default password is never used. Plain HTTP Basic auth; trusted LAN only. Root-start exemption: the container starts as root because the upstream entrypoint must create the backuppc user (1000:1000), install BackupPC into the app data folders and start supervisord; the BackupPC daemon and the lighttpd web server then run as the unprivileged backuppc user (1000:1000), only supervisord stays root

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: BackupPC connects out to the backup hosts an administrator configures, over SSH/rsync (the image disables SSH strict host key checking and generates a passphrase-less SSH key in the app data folder), SMB/CIFS, tar or FTP, and can ping those hosts. Nothing is sent until hosts are configured. Mail notifications are pinned to 127.0.0.1. No analytics or telemetry. The admin login uses a random password generated on first start (stored mode 600 in the app data folder); the image default password is never used. Plain HTTP Basic auth; trusted LAN only.
