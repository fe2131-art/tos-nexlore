# nexlore for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for nexlore 1.24.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/DerKezorm/nexlore
Help / documentation: https://github.com/DerKezorm/nexlore
Source repository: https://github.com/fe2131-art/tos-nexlore
Publisher: fe2131-art

## Package contents

The submitted package (`nexlore-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `nexlore-fe2131art.lang`, `nexlore-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-nexlore#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-nexlore (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default Nexlore asks GitHub once a day whether a newer release exists (no note contents are sent); the setup screen offers this as a ticked checkbox you can untick, and it can be switched off later on the About page. Everything else stays off until you configure it yourself: OpenID Connect sign-in, SMTP mail, webhooks, AI services, MCP and API access, public pages, Immich and other nex apps; only then is the relevant data sent to the provider you chose. Notes, the database and secret.key stay in the app data folder only. Root-start exemption: the wrapper generates the setup code file, then the upstream entrypoint must start as root to give /data to uid 1000, then drops privileges with gosu; the app itself runs as uid 1000, not root

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default Nexlore asks GitHub once a day whether a newer release exists (no note contents are sent); the setup screen offers this as a ticked checkbox you can untick, and it can be switched off later on the About page. Everything else stays off until you configure it yourself: OpenID Connect sign-in, SMTP mail, webhooks, AI services, MCP and API access, public pages, Immich and other nex apps; only then is the relevant data sent to the provider you chose. Notes, the database and secret.key stay in the app data folder only.
