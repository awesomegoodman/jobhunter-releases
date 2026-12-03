# JobHunter releases

This repository holds **only** JobHunter's signed release downloads and its update feed. It
contains no source code. (Template kept in the private source repository at
`packaging/releases-repo/README.md`; DIST-011.)

## Downloads

Open **Releases** and download the archive for your computer:

| Computer | File |
|---|---|
| Mac with Apple silicon | `jobhunter-<version>-aarch64-apple-darwin.dmg` (or `.tar.gz`) |
| Mac with Intel | `jobhunter-<version>-x86_64-apple-darwin.dmg` (or `.tar.gz`) |
| Windows (64-bit) | `jobhunter-<version>-x86_64-pc-windows-msvc.zip` |
| Linux x86-64 | `jobhunter-<version>-x86_64-unknown-linux-gnu.tar.gz` |
| Linux arm64 | `jobhunter-<version>-aarch64-unknown-linux-gnu.tar.gz` |

Check the download against `SHA256SUMS` in the same release. Installation:
`README-install.txt` inside the archive.

## Updates

Installed copies of JobHunter read `jobhunter-update.json` from the latest release. The
manifest is signed (`jobhunter-update.json.sig`, Ed25519); JobHunter installs nothing whose
signature, checksum or version check fails, so the download location itself does not need to
be trusted.

## Licence and privacy

JobHunter is proprietary software, licensed under the terms shown on first start (`EULA`).
Privacy notice: `[link once published]`. Third-party licences: `THIRD-PARTY-LICENSES.txt` in each
archive.
