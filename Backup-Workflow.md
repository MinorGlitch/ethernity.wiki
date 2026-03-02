# Backup Workflow

Use this page to choose a backup strategy that matches your custody policy and operational reality.

## Quick Decision Guide

- Start non-sharded for your first successful drill.
- Use passphrase sharding when one person must not recover alone.
- Use signing-key sharding only when policy requires separate control of signing identity material.

## Baseline Recommendations

- Start with test data and complete a full restore drill.
- Use canonical design names: `archive`, `forge`, `ledger`, `maritime`, `sentinel`.
- Keep primary docs, fallback docs, and shard docs in separate custody paths.
- Keep one independent backup path outside Ethernity.

## Backup Data Flow

```mermaid
flowchart TD
    A["Input files or directories"] --> B["Build payload and manifest metadata"]
    B --> C["Encrypt payload"]
    C --> D["Chunk ciphertext into frames"]
    D --> E["Render main QR document"]
    C --> F["Render recovery document"]
    D --> G{"Passphrase sharding enabled?"}
    G -->|Yes| H["Split passphrase and render shard documents"]
    G -->|No| I["No passphrase shards"]
    H --> J{"Signing key mode sharded?"}
    I --> J
    J -->|Yes| K["Split signing key and render signing-key shards"]
    J -->|No| L["Keep signing key embedded"]
    E --> M["Write output directory"]
    F --> M
    K --> M
    L --> M
```

## Typical Output Files

| File | Purpose |
| --- | --- |
| `qr_document.pdf` | Primary QR scan source |
| `recovery_document.pdf` | Recovery fallback text and metadata |
| `shard-*-N-of-K.pdf` (optional) | Passphrase shard artifacts |
| `signing-key-shard-*-N-of-K.pdf` (optional) | Signing-key shard artifacts |
| `recovery_kit_index.pdf` (optional) | Kit index page when design supports it |

## Strategy Selection

### Passphrase mode

| Scenario | Recommended mode | Why |
| --- | --- | --- |
| Single operator, fast response | Not sharded | Simplest and fastest recovery |
| Small team, shared control | 2-of-3 sharded | One person alone cannot recover |
| Multi-site continuity | 3-of-5 sharded | Better resilience to unavailable custodians |

### Signing key mode

| Scenario | Recommended mode | Why |
| --- | --- | --- |
| Most operators | `embedded` | Lower coordination overhead |
| Compliance or strict separation duties | `sharded` | Separate custody for signing identity material |
| Sealed backups | effectively `embedded` | Signing-key sharding is disabled in sealed mode |

## Mode Capability Matrix

| Mode | Minimum recovery inputs | Operational complexity | Typical fit | Common failure if misapplied |
| --- | --- | --- | --- | --- |
| Non-sharded | main scan or fallback text (+ passphrase) | low | single-operator workflows | storing passphrase with all documents |
| Passphrase-sharded | main inputs + shard quorum | medium | shared custody / dual control | quorum policy exists but drills are never tested |
| Dual-sharded | main inputs + passphrase shard quorum + signing-key shard quorum | high | strict separation/compliance workflows | shard classes stored together or by same custodians |
| Sealed | sealed main inputs (+ passphrase/shards based on mode) | medium | confidentiality-first workflows | assumptions about signing-key shard behavior in sealed mode |

For concrete commands and checklists, use [[Backup Playbooks]].

## Quorum Tips

- 2-of-3 is a practical baseline for small teams.
- 3-of-5 improves resilience but increases coordination time.
- Validate with the minimum quorum, not only all shards.
- Avoid high thresholds your team cannot assemble quickly.

## Common Mistakes

- Starting with complex sharding before a simple first drill.
- Storing all artifacts together.
- Never testing minimum quorum recovery.
- Choosing quorum values that are hard to meet during incidents.

## Scenario Commands

Use [[Backup Playbooks]] for ready-to-run scenarios and operator checklists.

## Related

- [[Backup Playbooks]]
- [[Recovery Workflow]]
- [[Security and Trust Model]]
- [[Command Cheatsheet]]
