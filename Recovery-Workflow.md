# Recovery Workflow

Use this page to restore data from one Ethernity backup set at a time.

## Default Approach

For most restores:

1. Use `--scan` against the generated backup directory or clean scan exports.
2. Add shard or auth inputs only from the same backup set.
3. Write recovered output to disk.
4. Compare it with a trusted reference if you have one.

If scan quality is poor, switch to `--fallback-file`. If you already have exported payload lines,
use `--payloads-file`.

## Choosing Input Sources

| Situation | Recommended path |
| --- | --- |
| Clean scan exports | `--scan` |
| Poor scan quality, but fallback text is available | `--fallback-file` |
| Exported frame text from tools or logs | `--payloads-file` |
| Partial scans plus shard text files | `--scan` with the right `--shard-*` and `--auth-*` inputs |

Use one backup set only for each run.

## Required Extra Inputs

| Backup mode | Main input | Extra inputs |
| --- | --- | --- |
| Non-sharded | scan, fallback, or payloads | passphrase when needed |
| Passphrase-sharded | main input | passphrase shard quorum |
| Dual-sharded | main input | passphrase shard quorum plus signing-key or auth material when required |
| Sealed | main input | same mode-dependent inputs, but sealed-mode policy still applies |

## Recovering Through Extensions

If the root has been extended:

- plain `recover --scan ./backup-root ...` restores the latest validated logical state
- `--extension-index 0` stops at the root only
- `--extension-index N` restores through a specific extension generation
- `--extension-doc-hash <hex>` restores through the generation with that authenticated hash

Only use those selectors when you have a reason to target an older state. For normal recovery, use
the latest state and validate the result.

If you are looking for the write-side lifecycle, use [[Extension Workflow]].

## Common Examples

Recover from a backup directory:

```sh
ethernity recover \
  --scan ./backup-demo \
  --passphrase "example passphrase" \
  --output ./restored.bin
```

Recover from fallback text:

```sh
ethernity recover \
  --fallback-file ./recovery_fallback.txt \
  --passphrase "example passphrase" \
  --output ./restored.bin
```

Recover with shard inputs:

```sh
ethernity recover \
  --scan ./backup-demo \
  --shard-scan ./shard-01.pdf \
  --shard-scan ./shard-02.pdf \
  --output ./restored.bin
```

## Rescue Mode

`--rescue-mode` is an explicit bypass for cases where normal authentication verification cannot be
satisfied.

Use it only when all of the following are true:

- normal recovery is blocked by trust verification
- the incident context is documented
- operator approval is explicit
- recovered output will be validated independently

If you do not have a documented reason to use rescue mode, stop and resolve the trust problem first.

## Related

- [[Extension Workflow]]
- [[Recovery Incident Runbook]]
- [[Recovery Kit]]
- [[Troubleshooting]]
- [[Security and Trust Model]]
