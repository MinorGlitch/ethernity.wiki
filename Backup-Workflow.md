# Backup Workflow

Use this page to choose a backup style that fits your real-world needs.

## Quick Decision Guide

- Start with no sharding if you are a single operator and need the simplest path.
- Use passphrase sharding if you require shared control.
- Add signing-key sharding only when your policy requires separate control of signing identity material.

## Baseline Recommendations

- Start with test data and run a full restore drill.
- Use only supported design names (`archive`, `forge`, `ledger`, `maritime`, `sentinel`).
- Store primary docs, fallback docs, and shards in separate places.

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

Plain-English summary:

- No sharding: easiest to operate, fastest to recover.
- Passphrase sharding: stronger shared control.
- Passphrase + signing-key sharding: strongest operational separation, but more coordination.

## When to Shard the Passphrase

Use passphrase sharding when no single person should be able to recover alone.

| Scenario | Recommended passphrase mode | Why |
| --- | --- | --- |
| Personal backups, single owner | Not sharded | Easiest setup and recovery |
| Small team, shared responsibility | Sharded (for example 2-of-3) | One person alone cannot recover |
| Multi-site continuity plans | Sharded (for example 3-of-5) | Recovery still works if one site/person is unavailable |
| Urgent on-call restore with minimal coordination | Not sharded (or 1-of-1) | Faster incident response |

Simple rule:

- If your policy says "one person alone must not recover," shard the passphrase.
- If your top priority is simplicity and speed, keep it non-sharded.

## When to Shard the Signing Key (and when not to)

Most users can keep signing key mode as `embedded`.

Choose `sharded` only if your process requires separate control of signing identity material.

| Scenario | Signing key mode | Why |
| --- | --- | --- |
| Personal backup or small trusted team | `embedded` | Simpler and usually enough |
| Regulated workflow with strict separation of duties | `sharded` | Better custody separation |
| Formal audit/compliance expectations | `sharded` | Easier to prove multi-party control |
| Sealed backups | `embedded` (effective behavior) | Signing-key sharding is disabled in sealed mode |

Simple rule:

- Choose `sharded` signing keys when custody/compliance requires it.
- Otherwise keep `embedded` for operational simplicity.

## Distribution and Storage Patterns

Use these examples as templates. Adapt for your team size and risk tolerance.

### Pattern 1: Non-sharded passphrase (single operator)

- Keep `qr_document.pdf` and `recovery_document.pdf` in different places.
- Keep passphrase somewhere separate from both docs.
- Keep one non-Ethernity backup path as a safety net.

Example:

- Location A: `qr_document.pdf`
- Location B: `recovery_document.pdf`
- Password manager or sealed paper envelope: passphrase

### Pattern 2: Passphrase sharded 2-of-3 (small team)

- Three people each hold one shard document.
- Avoid giving any one person enough materials to recover alone.
- Test recovery with exactly 2 shards so you know minimum quorum works.

Example:

- Custodian 1: shard 1
- Custodian 2: shard 2
- Custodian 3: shard 3
- Secure archive location: `qr_document.pdf` + `recovery_document.pdf`

### Pattern 3: Passphrase sharded + signing key sharded (high assurance)

- Keep passphrase shards and signing-key shards under different custody paths.
- Do not store matching shard numbers together by default.
- Write down who can approve and assemble each quorum during incidents.

Example:

- Team A members: passphrase shards
- Team B members: signing-key shards
- Archive custodian: QR/recovery docs only

## Quorum Selection Tips

- 2-of-3 is a good starting point for small teams.
- 3-of-5 gives better resilience, but takes more coordination.
- Avoid very high thresholds unless your drills show recovery is still practical.
- Always test with the minimum quorum, not just with all shards.

## Common Mistakes to Avoid

- Enabling complex sharding before completing a simple first drill.
- Storing all artifacts in one place.
- Never testing minimum quorum in a real drill.
- Choosing high quorum values that your team cannot assemble quickly.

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

- compliance or internal policy requires multi-party control for both decryption and signing identity.

## Related

- [[Recovery Workflow]]
- [[Command Cheatsheet]]
- [[Security and Trust Model]]
