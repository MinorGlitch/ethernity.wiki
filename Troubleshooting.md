# Troubleshooting

If something fails, start here and isolate one issue at a time.

## Fast Triage Checklist

- Confirm you are using one backup set only.
- Confirm command flags with `ethernity <command> --help`.
- Keep original inputs unchanged while troubleshooting.
- Validate release artifacts before local unblock steps.

If this is an active incident, start with [[Recovery Incident Runbook]].

## Common Symptoms and Quick Fixes

| Stage | Symptom | Quick fix |
| --- | --- | --- |
| Install/Run | Binary fails with wrong architecture | Download artifact matching OS and CPU (`x64` or `arm64`). |
| Install/Run | `playwright` errors during render/backup | Re-run with browser install enabled; unset `ETHERNITY_SKIP_PLAYWRIGHT_INSTALL` if needed. |
| Verification | `cosign verify-blob` fails | Verify exact archive with matching `.sigstore.json` from same tag. |
| Recovery Input | parser rejects mixed payload text | Recover one document set at a time. |
| Recovery Input | payload text decode fails after copy/paste | Use canonical unpadded base64 payload lines, or prefer `--scan` with raw exports. |
| Recovery Input | `No such option` | Check current flags with command help. |
| Recovery Decode | gzip-related decode errors | Confirm artifacts are from one set and decoder supports manifest `payload_codec` metadata. |
| Recovery Validation | restored output seems wrong | Compare hashes/bytes with trusted source and retry with clean inputs. |

## Error-to-Action Index

| Error fragment | Likely cause | Next action |
| --- | --- | --- |
| `No such option` | outdated command examples | run `ethernity <command> --help` and retry with current flags |
| `invalid recovery text in` | malformed fallback text | re-copy source text and retry via [[Recovery Workflow]] fallback path |
| `invalid QR payloads` | mixed/altered payload lines | use one backup set and clean exports only |
| `invalid base64 QR payload` | payload text is wrapped/non-canonical/padded | regenerate payload lines or use `--scan` from source PDFs |
| `unable to parse recovery text` | wrong input mode or wrapped text | switch input source (`--scan` vs `--fallback-file`) and retry |
| `unsupported payload codec` | decoder/tooling too old for manifest metadata | upgrade Ethernity and retry with same artifact set |
| `invalid gzip payload` | corrupted payload bytes or metadata mismatch | reacquire clean artifacts from the same backup set and retry |
| `multiple files require --output` | multi-file recovery without output dir | set `--output` to a directory |
| `auth signature verification failed` | missing/invalid auth material | add correct `--auth-*` inputs or use incident-approved rescue workflow |

## Recovery Input: Manifest or Schema Errors

Symptoms:

- errors mention manifest/schema/version incompatibility

What this usually means:

- mixed inputs from different backup sets
- corrupted or truncated source data
- artifacts produced by unsupported or pre-release tooling

What to do:

1. Retry with one known-good backup set only.
2. Re-import clean source files (avoid copied/wrapped text lines).
3. Check `ethernity --version` and artifact provenance.
4. Regenerate artifacts only after input mixing/corruption is ruled out.

Note: stable Ethernity releases are expected to preserve backward compatibility for valid stable
artifacts.

## Payload and Fallback Input Mistakes

Symptoms:

- invalid line format
- unexpected frame type
- mixed document IDs

What to do:

- keep one document id per recovery attempt
- avoid wrapped text that introduces extra whitespace
- retry with exact exported lines or original fallback source file
- provide shard/auth inputs only from the same backup set

Codec reminders:

- payload text files are strict unpadded base64, while fallback files are labeled fallback blocks.
- scan-based inputs can decode raw frame bytes directly and then try strict base64 fallback.
- envelope payload decoding follows manifest `payload_codec` (`raw` or `gzip`) after decryption.

## macOS Local Unblock

Symptom:

- running `./ethernity` fails with `library load disallowed by system policy`

Only after bundle verification succeeds:

```sh
cd ~/Downloads
DIR="ethernity-vX.Y.Z-macos-arm64"

xattr -dr com.apple.quarantine "${DIR}"
codesign --force --deep --sign - "${DIR}/ethernity"
"${DIR}/ethernity" --help
```

Apply this only to trusted artifacts already verified with Sigstore.

## Related

- [[Recovery Incident Runbook]]
- [[Recovery Workflow]]
- [[Recovery Kit]]
- [[Release Artifacts]]
- [[FAQ]]
