# Command Cheatsheet

## Core Commands by Task

| Task | Command |
| --- | --- |
| Show global help | `ethernity --help` |
| Show backup help | `ethernity backup --help` |
| Show recover help | `ethernity recover --help` |
| Create backup | `ethernity backup --input ./file.txt --output-dir ./backup-out` |
| Recover from scans | `ethernity recover --scan ./scan-dir --output ./restored.bin` |
| Recover from fallback text | `ethernity recover --fallback-file ./fallback.txt --output ./restored.bin` |
| Generate recovery kit PDF | `ethernity kit --output ./recovery_kit_qr.pdf` |

Notes:

- `recover --output` defaults to stdout only for single-file recovery.
- Multi-file recovery requires `--output` to be a directory path.

## Global Overrides

| Category | Flags | Meaning | Example |
| --- | --- | --- | --- |
| Config | `--config` | use custom config file | `ethernity --config ./ops/config.toml backup ...` |
| Layout | `--paper`, `--design` | override paper/design for this run | `ethernity --paper Letter --design forge backup ...` |
| Debug | `--debug`, `--debug-max-bytes`, `--debug-reveal-secrets` | inspect internals with masked-by-default secrets | `ethernity --debug --debug-max-bytes 4096 backup ...` |
| Output | `--quiet` | suppress non-error output | `ethernity --quiet recover ...` |

Use `--debug-reveal-secrets` only in controlled environments and never in shared terminals/log collectors.
Debug output is richer in interactive terminals and automatically falls back to plain text in redirected logs.

```sh
# Safe debug (masked secrets)
ethernity --debug backup --input ./secret.txt --output-dir ./backup-out

# Recover debug (masked secrets)
ethernity --debug recover --scan ./backup-demo --output ./restored.bin
```

## Template Config (Design Names)

Template sections in `config.toml` are design-name based. Use `name = "<design>"` in each template section.

Canonical design names:

- `archive`
- `forge`
- `ledger`
- `maritime`
- `sentinel`

```toml
[templates]
default_name = "ledger"

[template]
name = "ledger"

[recovery_template]
name = "ledger"

[shard_template]
name = "ledger"

[signing_key_shard_template]
name = "ledger"

[kit_template]
name = "ledger"
```

## Operator Defaults in Config

Use `config.toml` defaults to reduce repeated flags. Resolution order is `CLI > Env > Config > built-in`.

One-way boolean caveat:
- `quiet`, `no_color`, and `no_animations` are OR-style.
- CLI can force them on, but there are no inverse flags to force them off.

Runtime/defaults notes:
- `debug.max_bytes = 0` means unset and falls back to the CLI default behavior.
- `ETHERNITY_RENDER_JOBS` overrides `[runtime].render_jobs` when set.

```toml
[defaults.backup]
base_dir = ""
output_dir = ""
shard_threshold = 0
shard_count = 0
signing_key_mode = "" # embedded | sharded
signing_key_shard_threshold = 0
signing_key_shard_count = 0

[defaults.recover]
output = ""

[ui]
quiet = false
no_color = false
no_animations = false

[debug]
max_bytes = 1024

[runtime]
render_jobs = "auto" # or positive integer
```

Safety policy:
- risky recovery bypass controls remain explicit CLI-only decisions
- config defaults intentionally do not support `--rescue-mode` or `--yes`

## Related

- [[Getting Started]]
- [[Backup Workflow]]
- [[Recovery Workflow]]
- [[Troubleshooting]]
