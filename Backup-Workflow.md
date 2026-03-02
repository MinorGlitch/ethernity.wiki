# Backup Workflow

Use these runbook templates as starting points. Keep one playbook per backup scenario.

## Baseline Recommendations

- Start with test data and run a full recover drill.
- Use canonical design names (`archive`, `forge`, `ledger`, `maritime`, `sentinel`).
- Keep custody-separated storage for primary, fallback, and shard artifacts.

## Backup Data Flow

```mermaid
flowchart TD
    A["Input files / directories"] --> B["Build payload set and metadata"]
    B --> C["Encrypt payload (age + passphrase)"]
    C --> D["Chunk ciphertext into frames"]
    D --> E["Render main QR document"]
    C --> F["Render recovery fallback document"]
    D --> G{"Sharding enabled?"}
    G -->|Yes| H["Split passphrase into shard payloads"]
    H --> I["Render shard documents"]
    I --> J{"Signing key mode?"}
    J -->|Embedded| K["Keep signing key in main document"]
    J -->|Sharded| L["Split signing key into shard payloads"]
    L --> M["Render signing-key shard documents"]
    G -->|No| N["Skip shard documents"]
    E --> O["Write backup output directory"]
    F --> O
    K --> O
    M --> O
    N --> O
    O --> P{"Kit index template available?"}
    P -->|Yes| Q["Render recovery_kit_index.pdf"]
    P -->|No| R["Finish backup outputs"]
    Q --> R
```

## Typical Output Files

| File | Purpose |
| --- | --- |
| `qr_document.pdf` | Primary scan source for payload recovery |
| `recovery_document.pdf` | Fallback text and metadata recovery path |
| `shard_*.pdf` (optional) | Threshold shard artifacts when sharding enabled |
| `signing_key_shard_*.pdf` (optional) | Separate signing-key shard artifacts |

## Playbook A: Single-File Secret Backup

```sh
ethernity backup \
  --input ./seed-phrase.txt \
  --output-dir ./ops/single-secret \
  --paper A4 \
  --design forge
```

Operator checklist:
- [ ] Confirm input file is the exact intended payload
- [ ] Separate custody of QR doc, recovery doc, and passphrase
- [ ] Run one recovery drill from this exact artifact set

## Playbook B: Directory Backup with Sharding

```sh
ethernity backup \
  --input-dir ./critical-config \
  --output-dir ./ops/sharded-config \
  --shard-threshold 2 \
  --shard-count 3 \
  --signing-key-mode sharded \
  --signing-key-shard-threshold 2 \
  --signing-key-shard-count 3
```

Operator checklist:
- [ ] Confirm threshold/count values match policy
- [ ] Ensure each custodian receives only assigned shard document
- [ ] Test recovery with the minimum threshold set

## Related

- [[Recovery Workflow]]
- [[Command Cheatsheet]]
- [[Security and Trust Model]]
