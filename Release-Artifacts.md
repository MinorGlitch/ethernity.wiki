# Release Artifacts and Verification

This guide explains what files are published in releases and how to verify them before running anything.

Who this page is for:

- Users downloading release binaries.
- Maintainers checking release completeness.

## Quick Verification Checklist

- Download archive and matching `.sigstore.json` from the same tag.
- Verify bundle with `cosign verify-blob --bundle ...`.
- Confirm artifact name matches expected OS/arch.
- Optionally inspect SBOM.

If you skip verification, you are accepting extra supply-chain risk.

If you are new to this, run just step 1 first (`cosign verify-blob --bundle ...`).

## Naming Scheme

All binary archives use:

```text
ethernity-{tag}-{os}-{arch}.{zip|tar.gz}
```

Examples:
- `ethernity-vX.Y.Z-linux-x64.tar.gz`
- `ethernity-vX.Y.Z-windows-x64.zip`

Archives extract into a versioned root directory:

```text
ethernity-{tag}-{os}-{arch}
```

## Published Variant Matrix

Current release matrix:
- Linux x64 (`tar.gz`)
- Linux arm64 (`tar.gz`)
- macOS x64 (`tar.gz`)
- macOS arm64 (`tar.gz`)
- Windows x64 (`zip`)

## Companion Files

Each archive comes with extra verification files:
- `*.sbom.cdx.json` - CycloneDX SBOM
- `*.sigstore.json` - Sigstore bundle for signed artifacts (archive and SBOM)
- `*.sig` and `*.pem` - optional detached signature/certificate pair (may be absent)

Notes:
- Bundle-first verification is the canonical path.
- If detached files are present, both `.sig` and `.pem` are expected together.

## Verification Workflow

### 1) Verify Sigstore bundle (recommended)

```sh
cosign verify-blob \
  --bundle ethernity-vX.Y.Z-linux-x64.tar.gz.sigstore.json \
  ethernity-vX.Y.Z-linux-x64.tar.gz
```

Optional stricter identity constraints:

```sh
cosign verify-blob \
  --bundle ethernity-vX.Y.Z-linux-x64.tar.gz.sigstore.json \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp 'https://github.com/.+/.+/.github/workflows/pyinstaller.yml@refs/tags/.+' \
  ethernity-vX.Y.Z-linux-x64.tar.gz
```

### 2) Verify detached signature (optional path)

Use this only when both `.sig` and `.pem` exist:

```sh
cosign verify-blob \
  --certificate ethernity-vX.Y.Z-linux-x64.tar.gz.pem \
  --signature ethernity-vX.Y.Z-linux-x64.tar.gz.sig \
  ethernity-vX.Y.Z-linux-x64.tar.gz
```

### 3) Inspect SBOM

```sh
jq '.metadata.component.name, .metadata.component.version' ethernity-vX.Y.Z-linux-x64.sbom.cdx.json
```

If `jq` is unavailable, open the JSON file in your preferred viewer.

## Release Integrity Expectations

A complete archive set for each variant includes:
- archive
- SBOM
- bundle files for archive/SBOM

Release publishing is fail-closed: missing required variant artifacts should block publication.

## Related

- [[Maintainer Release Runbook]]
- [[Troubleshooting]]

## Troubleshooting

For common verification and launch failures, use [[Troubleshooting]].
