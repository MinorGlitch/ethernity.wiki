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
    B -->|Yes| C["Decode scan payload lines"]
    B -->|No| D{"Fallback text available?"}
    D -->|Yes| E["Parse fallback sections"]
    D -->|No| F["Collect payload text inputs"]
    C --> G["Validate and dedupe frames"]
    E --> G
    F --> G
    G --> H{"Shard or auth inputs required?"}
    H -->|Yes| I["Collect shard/auth inputs from same set"]
    H -->|No| J["Reassemble ciphertext"]
    I --> J
    J --> K["Decrypt and write output"]
```

## Choosing Input Sources

| Situation | Recommended path |
| --- | --- |
| Clean scan exports | `--scan` |
| Poor scan quality but recovery text is available | `--fallback-file` |
| Exported frame text from tools/logs | `--payloads-file` |
| Partial scans plus shard text files | `--scan` with shard/auth inputs |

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

## Trust Interpretation

Recovery checks are strong for integrity and set consistency.

For high-assurance identity guarantees, pair recovery with external trust-anchor policy and custody
controls. See [[Security and Trust Model]].

## Related

- [[Backup Workflow]]
- [[Recovery Kit]]
- [[Troubleshooting]]
- [[Security and Trust Model]]
