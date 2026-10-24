# Command line

`ethernity` opens the terminal app. `ethernity --web` opens the same app in a local browser.
`ethernity run` provides commands for scripts. See [browser mode](Install-Ethernity#browser-mode)
for session behavior.

| Task | Command |
| --- | --- |
| Create a backup | `ethernity run backup` |
| Restore files | `ethernity run restore` |
| Add or replace files | `ethernity run add-files` |
| Rebuild a standalone backup | `ethernity run rebuild` |
| Create replacement recovery sheets | `ethernity run replace-recovery-docs` |
| Print the offline recovery kit | `ethernity run print-kit` |

Run a command with `--help` for its full options. Every example below starts with `--preview`,
which writes no task output. Check the preview, then replace `--preview` with `--yes` to execute.
Use your own paths. Quoted fingerprint placeholders stand for full 64-character hexadecimal values.

## Create a backup

```sh
ethernity run backup --input ./example.txt --output-dir ./backup --preview
```

Execution generates a passphrase and three recovery sheets, any two required. `--input` also accepts
a folder and can be repeated. Add `--recovery-count 0` for passphrase-only recovery.

## Restore files

Use two of the recovery-sheet PDFs from the generated set:

```sh
ethernity run restore \
  --scan ./backup \
  --recovery-document ./sheet-1.pdf \
  --recovery-document ./sheet-2.pdf \
  --output ./restored \
  --preview
```

Here `sheet-1.pdf` and `sheet-2.pdf` stand for your actual sheet filenames. Alternatively, supply
`--passphrase` in place of the sheet options. Use `--recovery-text` for transcribed backup text or
`--payloads-file` for saved backup QR data. Recovery-sheet payloads use the separate
`--recovery-payloads-file` option.

Repeat `--scan` to load updates from other locations. Use `--extension-index 0` for the original,
or select an update with `--extension-index N` or `--extension-doc-hash`. These two selectors are
mutually exclusive.

## Create the first update

```sh
ethernity run add-files \
  --scan ./backup \
  --input ./new-note.txt \
  --recovery-document ./sheet-1.pdf \
  --recovery-document ./sheet-2.pdf \
  --expected-head "<full original backup fingerprint>" \
  --output-dir ./update-01 \
  --preview
```

For incremental updates, add `--update-mode incremental` to the first update only. Later updates
keep the series' mode. Load the [required earlier documents](Restore-files#choose-the-documents)
and use the latest saved fingerprint when creating the next update.

`--expected-head` compares the loaded version with a fingerprint you kept separately. If you do
not have one, `--allow-stale-head` explicitly accepts that newer documents may be missing. Neither
option searches for documents you did not supply.

## Rebuild or replace sheets

For cumulative Update 2:

```sh
ethernity run rebuild \
  --scan ./backup --scan ./update-02 \
  --recovery-document ./sheet-1.pdf --recovery-document ./sheet-2.pdf \
  --expected-head "<full update 2 fingerprint>" \
  --output-dir ./rebuilt \
  --preview
```

To create recovery sheets without rebuilding the backup, use `replace-recovery-docs` in place of
`rebuild` and choose a different output folder. See [Replace recovery sheets](Replace-recovery-sheets)
for complete sets and compatible replacements within an existing set.

## JSON output

Add `--json` to obtain a single JSON result:

```sh
ethernity run backup --input ./example.txt --output-dir ./backup --preview --json
```

A task response includes `status`, `ready`, `validation`, `preview`, `plan`, `result`, and `error`.
A preview may complete successfully while `ready` is false; inspect its validation issues before
executing. Read produced file paths from the execution result instead of guessing them.

This interface replaces the older `ethernity api` event stream. Existing clients need to adapt to
the new commands and response shape. The [v1.1 API contract](https://github.com/MinorGlitch/ethernity/blob/v1.1.0/docs/cli_api.md) remains
available for applications using that release.
