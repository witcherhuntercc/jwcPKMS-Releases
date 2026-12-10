# jwcPKMS Releases

This public repository contains jwcPKMS binary releases and signed update metadata only.
The application source code is maintained in a separate private repository.

## Downloads

- Windows installer and portable builds are attached to GitHub Releases.
- `jwcPKMS-<version>.asar.gz` is the application-layer update package.
- `desktop-releases.json` is the signed stable-channel update manifest.
- `SHA256SUMS.txt` contains independent SHA-256 checksums for release assets.

## Update security

- Manifest signatures use RSA-3072 with RSA-SHA256.
- Update-package signatures use the same RSA-3072 identity.
- The client embeds only the public key and rejects unsigned manifests or packages.
- Unsigned, malformed, channel-mismatched, or downgrade manifests are rejected.

Update-signing public-key SHA-256:

`81d273201efd7a8bc8118b92c3ec548e08dccb4e353c28b8095ab7fde4913b35`

Windows Authenticode signing is not available in the current release phase. Windows
SmartScreen may show an unknown-publisher warning until a commercial code-signing
certificate is introduced in a later release phase.

## Do not publish

- Source code, internal documentation, credentials, or development configuration.
- Private signing keys.
- Packages that were not produced and verified by the private release workflow.
