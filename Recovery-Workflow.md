# Recovery Workflow

Guides and runbook templates for restoring backups.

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

## Trust Interpretation

Recovery verification proves integrity and internal consistency for the provided artifact set.
For high-assurance environments, pair this with explicit external trust-anchor policy and documented
artifact custody controls.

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
- [ ] Confirm scan directory contains only intended backup materials
- [ ] Validate recovered output hash/bytes against a trusted reference
- [ ] Preserve original scan exports until validation completes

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
- [ ] Preserve original fallback source before manual cleanup
- [ ] Keep fallback/shard inputs grouped by document id
- [ ] Verify output hash and rerun with a fresh copy on parser errors

## Related

- [[Security and Trust Model]]
- [[Recovery Kit]]
- [[Troubleshooting]]
