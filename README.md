# ISRAA Releases

Signed **Update bundles** of [ISRAA](https://github.com/0uss4m4/ISRAA), the on-premise compliance platform for
Algerian organisations (ISRAA GRC + ISRAA IT). This repository holds only Releases and the Channel index — never
source code, never customer data.

| | |
|---|---|
| **Latest on *early*** | [1.0.0](https://github.com/0uss4m4/israa-releases/releases/tag/v1.0.0), 2026-11-27 — see *Known issues* |
| **Channel index** | [`early.json`](early.json) — newest first, with size and SHA-256 of every bundle |
| **ISRAA root key fingerprint** | `3daa:6cd5:2df2:3eac:5091:0d7e:6e7d:aa5f` |

## What a Release contains

Each Release has two files:

- **`israa-X.Y.Z.tar`** — the Update bundle: every container image the appliance runs (nothing is pulled or built on
  site, so it installs offline), the Compose file, the install, update and backup tooling, and the release notes.
  Signed: a manifest lists the SHA-256 of every file, signed by a release key that is itself certified by the ISRAA
  root key.
- **`install.sh`** — the installer for a new appliance. It carries its own copy of the verifier and of the root
  public key, so it never trusts the bundle it checks.

## Install a new appliance (~15 minutes)

On a fresh **Ubuntu Server 24.04** VM (4 vCPU, 8 GB RAM, 100 GB disk, fixed IP), ideally with a backup share already
mounted:

```sh
mkdir -p ~/release && cd ~/release
curl -fLO https://github.com/0uss4m4/israa-releases/releases/download/vX.Y.Z/israa-X.Y.Z.tar
curl -fLO https://github.com/0uss4m4/israa-releases/releases/download/vX.Y.Z/install.sh
chmod +x install.sh
sudo ./install.sh
```

1. It verifies the bundle offline and prints the **root key fingerprint** and the **bundle SHA-256**. Compare them
   with the fingerprint above and the SHA-256 in [`early.json`](early.json). **Stop (Ctrl-C) if either differs.**
2. It asks the DNS name, an IP for phones, the Channel and the backup share, then asks you to confirm.
3. It installs Docker Engine if missing, puts ISRAA in `/opt/israa`, loads the images from the bundle, writes new
   random secrets, starts ISRAA, schedules the 02:00 backup and adds the `israa` command.
4. It prints the address, the phone certificate links and a one-time setup token for the first Admin.

Nothing on the host changes until the bundle verified and your answers were checked. Offline site: copy both files
in by USB and run the same command.

## Update an appliance

```sh
sudo israa update --latest          # online: newest Release on the appliance's Channel
sudo israa update israa-X.Y.Z.tar   # offline: a bundle copied in
```

Every update verifies the bundle, takes a backup first, applies it, runs a health check and **rolls back
automatically** if ISRAA does not come back healthy. It refuses to run without a backup target.

## Verify a bundle by hand

```sh
tar -xOf israa-X.Y.Z.tar infrastructure/release/israa_release.py > israa_release.py
python3 israa_release.py verify israa-X.Y.Z.tar --root israa-root.pub
# OK: ISRAA X.Y.Z (early, released …), N files, release key … valid until …
```

Use an `israa-root.pub` you already trust (from an installed appliance, `/opt/israa/infrastructure/release/`), not
one taken from the same download.

## Channels

- ***early*** — every Release, first. Pilot sites.
- ***stable*** — a Release promoted once it has run cleanly on *early* (not opened yet).

A Release is never replaced: a fix always ships as a new version.

## Known issues

- **1.0.0 — the published `install.sh` cannot run as downloaded** (Windows line endings, `bash\r`), and the
  bundle's scripts lack their executable bit, so a fresh install stops. The signed bundle itself is fine. Wait for
  **1.0.1**, which fixes both; an existing 1.0.0 appliance updates to it with `sudo israa update --latest`.
