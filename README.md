# ValoraOS Source Manifest

This repository contains the complete package manifest and APT repository sources for **ValoraOS Stellar**, provided in compliance with the GNU General Public License (GPL) and other open-source licenses.

## Contents

- **`filesystem.manifest`** — Complete list of all packages and exact versions installed in the ValoraOS live/install image.
- **`status`** — Full `dpkg` package status database, including upstream source package names (`Source:`) and maintainers.
- **`ubuntu.sources` / `mozilla.list` / `cdrom.sources`** — Exact APT repository configurations used to fetch packages during the ISO build.

## How to Retrieve Corresponding Source Code

To download the exact upstream source code for any package included in ValoraOS:

1. Ensure `deb-src` entries are enabled in `/etc/apt/sources.list.d/ubuntu.sources` (change `Types: deb` to `Types: deb deb-src`).
2. Update your package lists:
   ```bash
   sudo apt update
   ```
3. Download the source package (using the package name from `filesystem.manifest`):
   ```bash
   apt source <package-name>
   ```

## License

This repository is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. Upstream packages remain under their respective open-source licenses.
