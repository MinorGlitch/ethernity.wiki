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

## When to Shard the Passphrase

Use passphrase sharding when recovery should require multiple custodians or locations.

| Scenario | Recommended passphrase mode | Why |
| --- | --- | --- |
| Single operator, home lab, low coordination overhead | Not sharded | Simpler recovery path, fewer moving pieces |
| Team-managed secrets with dual-control policy | Sharded (for example 2-of-3) | Prevents unilateral recovery by one person |
| Multi-site continuity planning | Sharded (for example 3-of-5) | Survives one site/person being unavailable |
| Fast incident recovery with one on-call operator | Not sharded or 1-of-1 | Reduces coordination delay in urgent restore |

Practical rule:

- If your policy says "one person alone must not recover," shard the passphrase.
- If simplicity and speed are the priority, keep it non-sharded.

## When to Shard the Signing Key

Signing-key sharding is usually needed only when you already shard the passphrase and want the same
custody model for signing identity material.

| Scenario | Signing key mode | Why |
| --- | --- | --- |
| Personal backup, no multi-party policy | `embedded` | Simplest and usually sufficient |
| Enterprise dual-control custody | `sharded` | Aligns identity/signing material with quorum policy |
| External audit/compliance workflow | `sharded` | Stronger separation of duties and custody evidence |
| Sealed backups | `embedded` (effective behavior) | Signing-key sharding is disabled for sealed mode |

Practical rule:

- Choose `sharded` signing keys when custody/compliance requires it.
- Otherwise keep `embedded` for operational simplicity.

## Distribution and Storage Patterns

These are example custody layouts. Adapt to your policy and risk model.

### Pattern 1: Non-sharded passphrase (single operator)

- Store `qr_document.pdf` and `recovery_document.pdf` in separate physical locations.
- Keep passphrase in a different medium/location than both documents.
- Keep one independent backup path outside Ethernity artifacts.

Example:

- Location A: `qr_document.pdf`
- Location B: `recovery_document.pdf`
- Password manager or sealed paper envelope: passphrase

### Pattern 2: Passphrase sharded 2-of-3 (small team)

- Three custodians each hold one `shard-*-N-of-3.pdf`.
- No custodian should also hold the full primary artifact set and enough other shards to meet quorum.
- Recovery drills should explicitly test minimum quorum (2 shards).

Example:

- Custodian 1: shard 1
- Custodian 2: shard 2
- Custodian 3: shard 3
- Secure archive location: `qr_document.pdf` + `recovery_document.pdf`

### Pattern 3: Passphrase sharded + signing key sharded (high assurance)

- Maintain separate custodians or envelopes for passphrase shards and signing-key shards.
- Avoid co-locating passphrase shard N and signing-key shard N by default.
- Document who can assemble each quorum and under what incident conditions.

Example:

- Team A members: passphrase shards
- Team B members: signing-key shards
- Archive custodian: QR/recovery docs only

## Quorum Selection Tips

- 2-of-3: good baseline for small teams.
- 3-of-5: better fault tolerance, higher coordination cost.
- Avoid very high thresholds unless drills prove response is still practical.
- Always validate with a real drill at minimum quorum.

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

## Playbook C: Team Custody with Passphrase Sharding Only

```sh
ethernity backup \
  --input-dir ./team-secrets \
  --output-dir ./ops/team-sharded \
  --shard-threshold 2 \
  --shard-count 3 \
  --signing-key-mode embedded
```

Use when:

- you want dual-control for decryption, but do not need separate signing-key custody.

## Playbook D: High-Assurance Dual Sharding

```sh
ethernity backup \
  --input-dir ./regulated-data \
  --output-dir ./ops/high-assurance \
  --shard-threshold 3 \
  --shard-count 5 \
  --signing-key-mode sharded \
  --signing-key-shard-threshold 3 \
  --signing-key-shard-count 5
```

Use when:

- compliance or internal policy requires multi-party control over both decryption and signing identity material.

## Related

- [[Recovery Workflow]]
- [[Command Cheatsheet]]
- [[Security and Trust Model]]
