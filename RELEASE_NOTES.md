# Unofficial Rowpilot Gentoo packaging 0.2.3

Independent Gentoo overlay packaging of Rowpilot 0.2.3 on amd64/glibc. The
0.2.1 ebuild remains available alongside it.
Rowpilot is developed by Michal Novotny. Chrpa Jakub maintains this packaging
independently of the upstream application.

Upstream changes since the previously packaged 0.2.1:

- 0.2.2: Apache Cassandra and ScyllaDB support, hardened read-only mode for
	PostgreSQL, MySQL, SQLite and DuckDB, dedicated AI connection settings,
	Antigravity agent support, and bulk cell editing in the data grid.
- 0.2.3: Amazon DynamoDB and CloudWatch Logs connectors (preview), an internal
	knowledge tool for agents, a redesigned data source picker, and quick
	settings in the data source switcher.

Packaging:

- Versioned upstream download, verified by the Portage Manifest.
- Extraction during the build without FUSE or executing the AppImage runtime.
- Application command, desktop menu entry, URL handler, and icons.
- System desktop libraries and cleanup of foreign-platform native addons.
- Electron namespace sandboxing by default, with an optional `suid` helper.
- Portage-managed updates.

See the [installation guide](https://github.com/chrpa-jakub/rowpilot-gentoo/blob/v0.2.3/README.md) for repository registration, license acceptance, and
installation instructions. The package atom is `dev-db/rowpilot-bin`.

## Release assets

- `rowpilot-gentoo-0.2.3.tar.gz`: the complete overlay source at tag `v0.2.3`.
- `SHA256SUMS`: SHA256 checksum for the overlay archive.

The proprietary application binary is downloaded from upstream during emerge;
it is not included in these release assets.

## Validation and limitations

The 0.2.3 Manifest entry was regenerated, and its size and BLAKE2B/SHA512
hashes were checked independently against the downloaded AppImage. Both
ebuilds pass `bash -n`, and `metadata.xml` passes `xmllint`. Portage completed
the `clean`, `unpack`, `prepare`, and `install` phases into a temporary staging
image under `/var/tmp/portage`; the image was inspected and then removed.

In the staged image, the desktop entry contains `Exec=rowpilot %U` and no
`X-AppImage-Version` line, all nine hicolor icon sizes are installed,
`/usr/bin/rowpilot` links to `/opt/rowpilot/rowpilot`, and the AppImage's
`usr/` tree, `AppRun`, `.DirIcon`, `rowpilot.png`, and desktop file are absent
from `/opt/rowpilot`. With `suid` disabled, `chrome-sandbox` is not installed.
The better-sqlite3 prebuilds contain only `linux-x64.node`, and the musl
variants under `@cbor-extract` are removed.

The AppImage structure and the bundled Electron version (44.10.0) match 0.2.1.
The application was not launched, and the previous release's Xvfb startup
check, shared-library resolution, and native addon loading were not repeated.
Interactive database connections, including the new Cassandra, ScyllaDB,
DynamoDB, and CloudWatch Logs connectors, the optional setuid helper
installation, and dependency resolution through emerge were not tested.
