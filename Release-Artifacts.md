# Verify a download

Download the archive for your operating system and CPU from
[GitHub Releases](https://github.com/MinorGlitch/ethernity/releases), along with its matching
`.sigstore.json` file. Both must come from the same release.

## Choose the archive

Binary archives follow this pattern:

```text
ethernity-vX.Y.Z-OS-ARCH.tar.gz
ethernity-vX.Y.Z-windows-x64.zip
```

The release page lists the available variants. Linux and macOS archives use `tar.gz`; Windows
uses ZIP. Keep the whole extracted directory together.

Starting with 1.2, the native variants are macOS ARM64, Linux x64 and ARM64, and Windows x64.
Intel Mac archives and Homebrew bottles are no longer built. Intel Mac users can use the
[Python installation route](Install-Ethernity#package-managers), which is not tested on Intel
macOS in CI. Older release assets remain available.

The 1.2 release file set includes installer scripts and `SHA256SUMS`. The scripts
require a matching checksum and can additionally verify the Sigstore signature. Checksums detect
changed downloads; they do not independently establish who published a file. These installer
files are not present in older releases.

An archive's `.sbom.cdx.json` file lists its software components. That file has its own signature
bundle. The signature bundle is sufficient for verification; separate `.sig` and `.pem` files
are not required.

## Verify the signature

Install [Cosign](https://docs.sigstore.dev/cosign/system_config/installation/). For a tag-triggered
v1.2.0 Linux x64 release, run:

```sh
cosign verify-blob \
  --bundle ethernity-v1.2.0-linux-x64.tar.gz.sigstore.json \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity https://github.com/MinorGlitch/ethernity/.github/workflows/pyinstaller.yml@refs/tags/v1.2.0 \
  ethernity-v1.2.0-linux-x64.tar.gz
```

Replace the version, operating system, and architecture with the files you downloaded. The
expected certificate identity names this repository's release workflow and the release tag.
A manually dispatched release can instead use the workflow's `refs/heads/master` identity;
confirm the release run and its selected tag before using that identity. Do not accept an arbitrary
repository or workflow just because its certificate is valid.

Cosign checks the supplied file, signature, certificate identity, and issuer. See the
[Sigstore verification documentation](https://docs.sigstore.dev/cosign/verifying/verify/) for its
verification options.

To check the SBOM, repeat the command with its `.sbom.cdx.json` file and matching bundle.

## If verification fails

Check that the archive and bundle came from the same release and that the expected identity
matches the publication run. Download them again from the project's release page if necessary.
If verification still fails, do not run the archive; report the failing filenames and command.

Ethernity binaries do not have Apple Developer ID signatures, macOS notarization, or Windows
Authenticode signatures. Sigstore verification checks the release files but does not remove
operating-system warnings. Preserve the exact warning when reporting a launch problem.

For preparing a release or publishing Homebrew packages, see the [release guide](Release-guide).
