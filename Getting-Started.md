# Getting Started

This page gives a fast, practical first drill for Ethernity stable v1.

## Prerequisites

- Install Ethernity (see [README](https://github.com/MinorGlitch/ethernity/blob/master/README.md)).
- Use non-critical test data for first run.
- Keep enough free disk space for generated PDF artifacts.

## What You Will Produce

Typical output set:

- `qr_document.pdf`
- `recovery_document.pdf`
- optional `shard-*-N-of-K.pdf`
- optional `signing-key-shard-*-N-of-K.pdf`
- optional `recovery_kit_index.pdf` (design-dependent)

## 10-Minute First Drill

Create test input:

```sh
printf "ethernity test payload\n" > payload.txt
```

Run backup (with passphrase sharding + signing-key sharding):

```sh
ethernity backup \
  --input ./payload.txt \
  --output-dir ./backup-demo \
  --design ledger \
  --shard-threshold 2 \
  --shard-count 3 \
  --signing-key-mode sharded \
  --signing-key-shard-threshold 2 \
  --signing-key-shard-count 3
```

Recover from generated artifacts:

```sh
ethernity recover --scan ./backup-demo --output ./restored.txt
```

Verify output:

```sh
cmp ./payload.txt ./restored.txt
```

If `cmp` exits successfully, your end-to-end drill passed.

## Operational Baseline

- Run at least one drill for every workflow pattern you plan to use.
- Store recovery materials separately (do not keep everything together).
- Keep an independent backup path.

## Verification References

- [Format spec](https://github.com/MinorGlitch/ethernity/blob/master/docs/format.md)
- [Format notes](https://github.com/MinorGlitch/ethernity/blob/master/docs/format_notes.md)

## Next Pages

- [[Backup Workflow]]
- [[Recovery Workflow]]
- [[Security and Trust Model]]
- [[Recovery Kit]]
