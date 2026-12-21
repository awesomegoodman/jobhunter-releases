# JobHunter releases

This repository holds **only** JobHunter's signed release downloads and its update feed. It
contains no source code.

## Get JobHunter

Download from the website: **https://jobhunter.retailbox.co/**. It shows the file and its SHA-256 for
your computer and links to the illustrated install guide.

Available now: **Windows 11 (Intel/AMD, x86-64)**, **Mac with Apple silicon (ARM64)** and **Linux
(Intel/AMD, x86-64)**. Intel Macs, Windows on ARM and Linux on ARM are not supported.

| Computer | Release | Files |
|---|---|---|
| Mac with Apple silicon | `v0.0.1-macos-arm64-r2` (corrected build of 0.0.1, 18 December 2026) | `JobHunter-0.0.1-aarch64-apple-darwin.dmg` (recommended) or `JobHunter-0.0.1-aarch64-apple-darwin.tar.gz` |
| Windows 11, Intel/AMD | `v0.0.1-windows-x64` (21 December 2026) | `JobHunter-0.0.1-win64.zip` |
| Linux, Intel/AMD | `v0.0.1-linux-x64` (18 December 2026) | `JobHunter-0.0.1-x86_64-unknown-linux-gnu.tar.gz` |

Each platform release also contains `SHA256SUMS` and `SHA256SUMS.sig` (signed by JobHunter's release
key) and a signed release record (`jobhunter-release.json` and `.sig`). Check your download, for example:

    shasum -a 256 JobHunter-0.0.1-aarch64-apple-darwin.dmg

and compare the result with the line for that file in `SHA256SUMS`.

Install guides:

- **Mac:** https://jobhunter.retailbox.co/install/macos/ (also `Read me.txt` in the DMG). The app is ad hoc
  signed, not Apple notarised: macOS asks you to approve it once in System Settings → Privacy & Security →
  Open Anyway. Do not disable Gatekeeper.
- **Windows:** https://jobhunter.retailbox.co/install/windows/. JobHunter has no Windows publisher
  certificate. `Install JobHunter` starts through a launcher signed by the Python Software Foundation, which
  does not publish or endorse JobHunter. If Windows blocks it, keep your security settings and contact support.
- **Linux:** https://jobhunter.retailbox.co/install/linux/. The shell installer from the website is not signed
  itself; it checks this release's signature and checksum before installing anything.

## Updates

Installed copies of JobHunter read the update catalogue `jobhunter-update.json` from the latest
`catalogue-<n>` release. The catalogue is signed (`jobhunter-update.json.sig`, Ed25519); JobHunter
installs nothing whose signature, checksum or version check fails, so the download location itself
does not need to be trusted.

## Licence, privacy and support

JobHunter is proprietary software; using its automation needs a licence
(https://jobhunter.retailbox.co/licence/). Privacy policy: https://jobhunter.retailbox.co/privacy/.
Third-party licences: `THIRD-PARTY-LICENSES.txt` inside the app
(on a Mac, `JobHunter.app/Contents/Resources/`). Support: awesome@retailbox.co. Never send passwords, licence
codes or personal documents in a public message.
