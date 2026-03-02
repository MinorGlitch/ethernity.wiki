# Troubleshooting

If something fails, start here.

## Jump to Section

- Install and launch issues
- Release verification issues
- Recovery parser/input issues
- macOS local unblock

## Quick Fixes

| Stage | Symptom | Quick fix |
| --- | --- | --- |
| Install/Run | Binary fails with wrong architecture | Download the artifact matching your OS and CPU (`x64` or `arm64`). |
| Install/Run | `playwright` errors during backup/render | Re-run and let startup install Chromium; unset `ETHERNITY_SKIP_PLAYWRIGHT_INSTALL` if set. |
| macOS Launch | `library load disallowed by system policy` | Verify the archive first, then apply local unblock steps (see below). |
| Verification | `cosign verify-blob` fails | Verify the exact archive with the matching `.sigstore.json` bundle from the same tag. |
| Verification | expecting `.sig`/`.pem` but release has only `.sigstore.json` | This is valid for bundle-first signing; use `cosign verify-blob --bundle ...`. |
| Recovery Input | parser rejects mixed payload text | Recover one backup set at a time (do not mix sets in one run). |
| Recovery Input | manifest/schema-related errors | Backup artifacts likely came from an incompatible/older schema; recreate with current release. |
| Recovery Input | `No such option` | Use `ethernity <command> --help` and current flags (for example `--qr-chunk-size`). |
| Recovery Validation | recovered output seems wrong | Compare hashes/bytes against a trusted source and retry with fresh inputs. |

## macOS Local Unblock

Symptom:
- running `./ethernity` fails with `library load disallowed by system policy`.

Only after `cosign verify-blob --bundle ...` succeeds:

```sh
cd ~/Downloads
DIR="ethernity-vX.Y.Z-macos-arm64"

xattr -dr com.apple.quarantine "${DIR}"
codesign --force --deep --sign - "${DIR}/ethernity"
"${DIR}/ethernity" --help
```

Apply this only to a trusted archive you have already verified.

## Provenance Bundle Confusion

Symptom:
- expecting `.sig`/`.pem` files, but release includes only `.sigstore.json`.

Fix:
- bundle-first signing is expected
- `.sigstore.json` is the primary verification artifact
- `.sig`/`.pem` are optional detached files

Verify with:

```sh
cosign verify-blob --bundle "ethernity-vX.Y.Z-linux-x64.tar.gz.sigstore.json" "ethernity-vX.Y.Z-linux-x64.tar.gz"
```

## Payload and Fallback Input Mistakes

Symptom:
- recovery errors mentioning invalid line format, unexpected frame type, or mixed documents.

Fix:
- keep one document id per recovery attempt
- avoid copying wrapped text that inserts extra whitespace
- retry with exact exported lines or fallback source file
- add shard/auth inputs only from the same backup set

Quick tip:

- If you are unsure, clear state and start again with only one known-good artifact set.

## Related

- [[Recovery Workflow]]
- [[Recovery Kit]]
- [[Security and Trust Model]]
- [[FAQ]]
