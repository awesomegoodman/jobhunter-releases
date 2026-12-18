# JobHunter releases

This repository holds **only** JobHunter's signed release downloads and its update feed. It
contains no source code.

## Get JobHunter

Download from the website: **https://jobhunter.retailbox.co/**. It shows the file and its SHA-256 for
your computer and links to the illustrated install guide.

Available now: **Mac with Apple silicon (macOS, ARM64)** only. Windows and Linux are not available yet;
each will be released separately when ready.

| Computer | Release | Files |
|---|---|---|
| Mac with Apple silicon | `v0.0.1-macos-arm64-r2` (corrected build of 0.0.1, 18 December 2026) | `JobHunter-0.0.1-aarch64-apple-darwin.dmg` (recommended) or `JobHunter-0.0.1-aarch64-apple-darwin.tar.gz` |

Each platform release also contains `SHA256SUMS` and `SHA256SUMS.sig` (signed by JobHunter's release
key) and a signed release record (`jobhunter-release.json` and `.sig`). Check your download, for example:

    shasum -a 256 JobHunter-0.0.1-aarch64-apple-darwin.dmg

and compare the result with the line for that file in `SHA256SUMS`.

Install guide: https://jobhunter.retailbox.co/install/macos/ (also `Read me.txt` in the DMG). The app is
ad hoc signed, not Apple notarised: macOS asks you to approve it once in System Settings → Privacy &
Security → Open Anyway. Do not disable Gatekeeper.

## Updates

Installed copies of JobHunter read the update catalogue `jobhunter-update.json` from the latest
`catalogue-<n>` release. The catalogue is signed (`jobhunter-update.json.sig`, Ed25519); JobHunter
installs nothing whose signature, checksum or version check fails, so the download location itself
does not need to be trusted.

## Licence, privacy and support

JobHunter is proprietary software; using its automation needs a licence
(https://jobhunter.retailbox.co/licence/). Privacy policy: https://jobhunter.retailbox.co/privacy/.
Third-party licences: `THIRD-PARTY-LICENSES.txt` inside the app
(`JobHunter.app/Contents/Resources/`). Support: awesome@retailbox.co. Never send passwords, licence
codes or personal documents in a public message.

