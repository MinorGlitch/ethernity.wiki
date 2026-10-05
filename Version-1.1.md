# Ethernity 1.1

These instructions apply to **v1.1.0**. For v1.2, start at [Home](Home).

The [v1.1 README](https://github.com/MinorGlitch/ethernity/blob/v1.1.0/README.md) and source links
below are pinned to the released tag.

## Create a backup

For a test file, create three passphrase sheets with any two required:

```sh
ethernity backup \
  --input ./example.txt \
  --output-dir ./backup \
  --shard-threshold 2 \
  --shard-count 3
```

If you omit `--passphrase`, Ethernity generates a mnemonic passphrase. Print the backup documents
and sheets, then test recovery from the printed copies.

The release also supports `--sealed` and separate signing-key sheets through
`--signing-key-mode sharded`. Consult the
[released backup options](https://github.com/MinorGlitch/ethernity/blob/v1.1.0/src/ethernity/cli/features/backup/command.py)
before changing those choices. A sealed backup omits the stored signing seed; it is not an extra
layer of file encryption.

## Restore files

Use the actual filenames of any two generated passphrase sheets:

```sh
ethernity recover \
  --scan ./backup/qr_document.pdf \
  --shard-scan ./sheet-1.pdf \
  --shard-scan ./sheet-2.pdf \
  --output ./restored
```

Alternatively, use `--passphrase`. Transcribed backup text uses `--fallback-file`; saved QR
payloads use `--payloads-file`. Separate authentication inputs use the `--auth-*` options.

Use an output directory for a backup containing multiple files. See the
[released recovery options](https://github.com/MinorGlitch/ethernity/blob/v1.1.0/src/ethernity/cli/features/recover/command.py).

### Recovery overrides

v1.1 exposes `--rescue-mode`, with `--skip-auth-check` as an alias. These allow recovery when normal
authentication checks cannot be satisfied. They weaken those checks; they do not repair damaged
encrypted data or prove where a backup came from. Validate recovered files independently when
using an override.

The v1.2 interface uses `--allow-unsigned` for unsigned older payloads; do not assume
the old flags or every aspect of their behavior carries over.

## Configuration

```sh
ethernity --init-config
ethernity config --onboard
ethernity config --print-path
```

These initialize defaults, run the setup prompts, and show the settings path. For exact options,
see the [v1.1 configuration command](https://github.com/MinorGlitch/ethernity/blob/v1.1.0/src/ethernity/cli/features/config/command.py).
v1.2 uses **Tools > Settings** in the app.

## Automation API

v1.1 exposes `ethernity api` and emits one JSON event per line. Its contract is preserved in the
[v1.1 API documentation](https://github.com/MinorGlitch/ethernity/blob/v1.1.0/docs/cli_api.md),
[JSON schema](https://github.com/MinorGlitch/ethernity/blob/v1.1.0/docs/cli_api.schema.json), and
[client guide](https://github.com/MinorGlitch/ethernity/blob/v1.1.0/docs/frontend_api_usage.md).

Those references cover backup, recovery, replacement sheets, readiness inspection, and settings.
They do not contain the later development extension commands.

## Other released commands

- `ethernity mint` creates new or replacement recovery shares. Use `ethernity mint --help` for
  the required passphrase and signing-key inputs.
- `ethernity kit --output ./recovery-kit.pdf` prints the offline kit. Add `--variant scanner`
  for camera support.
- `ethernity render` creates helper envelopes. The targets are `envelope-c6`, `envelope-c5`, and
  `envelope-dl`; PDF and DOCX output are supported.

For example:

```sh
ethernity render envelope-c6 --format pdf --output ./envelope.pdf
```

These envelopes contain no backup data. The
[released rendering command](https://github.com/MinorGlitch/ethernity/blob/v1.1.0/src/ethernity/cli/features/render/command.py)
also documents orientation and custom logo options.

## Format and security

- [v1.1 format specification](https://github.com/MinorGlitch/ethernity/blob/v1.1.0/docs/format.md)
- [v1.1 format notes](https://github.com/MinorGlitch/ethernity/blob/v1.1.0/docs/format_notes.md)
- [v1.1 compatibility changes](https://github.com/MinorGlitch/ethernity/blob/v1.1.0/docs/format_changes.md)
- [v1.1 security policy](https://github.com/MinorGlitch/ethernity/blob/v1.1.0/SECURITY.md)
