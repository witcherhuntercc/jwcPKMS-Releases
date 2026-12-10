# Release Security Policy

## Trust model

The jwcPKMS client trusts only the RSA-3072 public key embedded in the application.
An update is accepted only when all checks pass:

1. Manifest schema version is supported.
2. Manifest channel is `stable`.
3. Manifest RSA-SHA256 signature is valid.
4. Manifest does not request a downgrade.
5. Update package SHA-256 matches the signed manifest.
6. Update package RSA-SHA256 signature is valid.

Disabling verification is not a supported fallback. If verification cannot be performed,
the update fails closed and the current installed version remains active.

## Key handling

- The private key exists only in an owner-restricted local directory and the private
  repository's `UPDATE_SIGNING_KEY` GitHub Actions Secret.
- Private key material must never be committed, attached to a release, printed in logs,
  or included in application packages.
- The public key may be distributed with the client for verification.

## Reporting

Report release-integrity concerns privately to the repository owner. Do not attach private
keys, credentials, or non-public source code to a public issue.
