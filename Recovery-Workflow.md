# Recovery Workflow

Use this page to restore data from one Ethernity backup set at a time.

## Quick Recovery Checklist

- [ ] Keep one document set per recovery run.
- [ ] Start with `--scan` when scan exports are clean.
- [ ] Use `--fallback-file` when scan quality is poor.
- [ ] Validate restored output against a trusted source.

## Recovery Data Flow

```mermaid
flowchart TD
    A["Input source"] --> B{"Scan exports available?"}
    B -->|Yes| C["Decode scanned payloads (raw first, then base64 fallback)"]
    B -->|No| D{"Fallback text available?"}
    D -->|Yes| E["Parse fallback sections"]
    D -->|No| F["Collect payload text inputs (strict unpadded base64)"]
    C --> G["Validate and dedupe frames"]
    E --> G
    F --> G
    G --> H{"Shard or auth inputs required?"}
    H -->|Yes| I["Collect shard/auth inputs from same set"]
    H -->|No| J["Reassemble ciphertext and auth context"]
    I --> J
    J --> K["Decrypt envelope"]
    K --> L{"manifest payload_codec"}
    L -->|raw| M["Use payload bytes as-is"]
    L -->|gzip| N["Decompress payload using payload_raw_len bounds"]
    M --> O["Verify file hashes and write output"]
    N --> O
```

Codec-aware recovery notes:

- Scan sources support both QR transport modes: raw frame bytes first, then strict unpadded base64 fallback.
- Payload text files (`--payloads-file`, `--shard-payloads-file`, `--auth-payloads-file`) must be canonical unpadded base64 lines.
- Fallback text parsing (`--fallback-file`, `--shard-fallback-file`, `--auth-fallback-file`) uses labeled fallback blocks, not QR payload transport decoding.
- `payload_codec` (`raw`/`gzip`) is manifest metadata applied after decryption, before file extraction.

## Choosing Input Sources

| Situation | Recommended path |
| --- | --- |
| Clean scan exports | `--scan` |
| Poor scan quality but recovery text is available | `--fallback-file` |
| Exported frame text from tools/logs | `--payloads-file` |
| Partial scans plus shard text files | `--scan` with shard/auth inputs |

## Required Inputs by Backup Mode

| Backup mode | Main input | Extra inputs |
| --- | --- | --- |
| Non-sharded | `--scan` or `--fallback-file` or `--payloads-file` | passphrase if not prompted/provided elsewhere |
| Passphrase-sharded | main input | shard quorum via `--shard-*` inputs |
| Dual-sharded | main input | passphrase shard quorum + signing-key/auth inputs when required |
| Sealed | main input | same mode-dependent inputs, with sealed-mode policy constraints |

Use one backup set only for each run.

## Scenario: Recovery from Scan Exports

```sh
ethernity recover \
  --scan ./incident/scans \
  --output ./incident/recovered.tar
```

If auth payloads are provided separately:

```sh
ethernity recover \
  --scan ./incident/scans \
  --auth-payloads-file ./incident/auth_payloads.txt \
  --output ./incident/recovered.tar
```

Checklist:

- [ ] Scan directory contains one document set only.
- [ ] Recovered output matches trusted reference.
- [ ] Original scan exports kept until validation is complete.

## Scenario: Recovery from Fallback Text

```sh
ethernity recover \
  --fallback-file ./incident/recovery_fallback.txt \
  --output ./incident/recovered.bin
```

Stdin variant:

```sh
cat ./incident/recovery_fallback.txt | ethernity recover --fallback-file - --output ./incident/recovered.bin
```

Checklist:

- [ ] Keep an untouched copy of fallback text before edits.
- [ ] Keep fallback and shard/auth inputs grouped by document id.
- [ ] Retry with clean source text if parsing fails.

## Sharded and Auth Input Paths

Use these options when recovery requires additional material:

- `--shard-fallback-file` (repeatable)
- `--shard-payloads-file` (repeatable)
- `--shard-dir` (auto-loads `*.txt` shard files)
- `--auth-fallback-file`
- `--auth-payloads-file`

Example: scan recovery with shard directory

```sh
ethernity recover \
  --scan ./incident/scans \
  --shard-dir ./incident/shards \
  --output ./incident/recovered.tar
```

Example: fallback recovery with explicit shard/auth files

```sh
ethernity recover \
  --fallback-file ./incident/recovery_fallback.txt \
  --shard-fallback-file ./incident/shard_a.txt \
  --shard-fallback-file ./incident/shard_b.txt \
  --auth-payloads-file ./incident/auth_payloads.txt \
  --output ./incident/recovered.tar
```

## Rescue Mode Decision

`--rescue-mode` (alias `--skip-auth-check`) is an explicit bypass for cases where normal
authentication verification cannot be satisfied.

Use it only when all of the following are true:

- normal recovery is blocked by auth verification failure
- incident context is documented
- operator approval path is explicit
- recovered output is independently validated

If you use rescue mode, preserve logs and inputs for post-incident review.

## Trust Interpretation

Recovery checks are strong for integrity and set consistency.

For high-assurance identity guarantees, pair recovery with external trust-anchor policy and custody
controls. See [[Security and Trust Model]].

## Related

- [[Backup Workflow]]
- [[Recovery Incident Runbook]]
- [[Recovery Kit]]
- [[Troubleshooting]]
- [[Security and Trust Model]]
