# jwcPKMS Releases

This public repository contains jwcPKMS binary releases and signed update metadata only.
The application source code is maintained in a separate private repository.

## Downloads

- Windows installer and portable builds are attached to GitHub Releases.
- macOS arm64/x64 DMGs (ad-hoc signed) are attached when available. 1.0.14 currently ships Windows assets only while the macOS build queue is blocked.
- `jwcPKMS-<version>.asar.gz` is the application-layer update package.
- `desktop-releases.json` is the signed stable-channel update manifest.
- `SHA256SUMS.txt` contains independent SHA-256 checksums for release assets.

## Update security

- Manifest signatures use RSA-3072 with RSA-SHA256.
- Update-package signatures use the same RSA-3072 identity.
- The client embeds only the public key and rejects unsigned manifests or packages.
- Unsigned, malformed, channel-mismatched, or downgrade manifests are rejected.

Update-signing public-key SHA-256:

`9b9fe8d64272e72a13085c5d38ada3cbbe7f602fc1d1e39141b5caf8a20baf1d`

> The update-signing key was rotated on 2026-12-12 with the 1.0.13 release.
> Installations older than 1.0.13 embed the previous public key and must install
> the 1.0.13 installer manually before receiving future signed updates.

Windows Authenticode signing is not available in the current release phase. Windows
SmartScreen may show an unknown-publisher warning until a commercial code-signing
certificate is introduced in a later release phase.

macOS builds use ad-hoc signing and are not notarized. If macOS reports that the app
is damaged, open it once via Finder right-click → Open, or run:

```bash
xattr -dr com.apple.quarantine /Applications/jwcPKMS.app
```

## Do not publish

- Source code, internal documentation, credentials, or development configuration.
- Private signing keys.
- Packages that were not produced and verified by the private release workflow.
