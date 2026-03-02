# Recovery Workflow

Use this page when you need to restore data from Ethernity artifacts.

## Quick Recovery Checklist

- [ ] Use only one backup set per recovery run.
- [ ] Start with `--scan` if scan files are clean.
- [ ] Fall back to `--fallback-file` if scan quality is poor.
- [ ] Validate restored output against a trusted source.

## Recovery Input Data Flow

```mermaid
flowchart TD
    A["Input Source"] --> B{"Scan files?"}
    B -->|Yes| C["Decode QR payload lines"]
    B -->|No| D{"Payload text lines?"}
    D -->|Yes| E["Parse frame payloads"]
    D -->|No| F["Parse fallback markers"]
    C --> G["Frame validation and dedupe"]
    E --> G
    F --> G
    G --> H{"Shard / auth required?"}
    H -->|Yes| I["Collect key and auth frames"]
    I --> J["Reassemble ciphertext"]
    H -->|No| J
    J --> K["Decrypt and write output"]
```

## Input Source Selection Tips

| Situation | Best Input Path |
| --- | --- |
| Clean QR scans available | `--scan` |
| QR lines copied from logs/exports | `--payloads-file` |
| Scan quality poor but fallback text present | `--fallback-file` |
| Partial scans plus shard text files | `--scan` + `--shard-fallback-file` |

Quick advice:

- Use `--scan` first if you have clean scan files.
- Use `--fallback-file` when QR scans are weak or incomplete.
- Keep each recovery run limited to one backup set.

## Trust Interpretation

Recovery checks are very good at catching corruption and mixed inputs.

For stricter identity assurance in high-risk environments, also use an external trust policy (for
example, separately managed signer key expectations and custody procedures).

See [[Security and Trust Model]] for threat-model framing.

## Playbook C: Offline Recovery from Scans

```sh
ethernity recover \
  --scan ./incident/scans \
  --output ./incident/recovered.tar
```

If auth material is provided separately:

```sh
ethernity recover \
  --scan ./incident/scans \
  --auth-payloads-file ./incident/auth_payloads.txt \
  --output ./incident/recovered.tar
```

Operator checklist:
- [ ] Make sure the scan folder contains only one backup set
- [ ] Compare recovered output against a trusted reference
- [ ] Keep original scan exports until validation is done

## Playbook D: Fallback-Text-First Recovery

```sh
ethernity recover \
  --fallback-file ./incident/recovery_fallback.txt \
  --output ./incident/recovered.bin
```

Interactive stdin path:

```sh
cat ./incident/recovery_fallback.txt | ethernity recover --fallback-file - --output ./incident/recovered.bin
```

Operator checklist:
- [ ] Keep an untouched copy of fallback text before editing/cleanup
- [ ] Keep fallback and shard inputs grouped by document id
- [ ] If parsing fails, retry with a fresh copy of source text

## Related

- [[Security and Trust Model]]
- [[Recovery Kit]]
- [[Troubleshooting]]
