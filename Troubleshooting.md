# Troubleshooting

<a id="common-symptoms-and-quick-fixes"></a>
<a id="fast-triage"></a>
<a id="related"></a>
<a id="the-three-most-common-operator-mistakes"></a>
<a id="when-to-stop-and-escalate"></a>

Choose the symptom below. Keep your original backup documents while working with a copy of the
inputs. For the normal recovery steps, see [Restore files](Restore-files).

## A command or option is missing

Run `ethernity --help`. v1.2 uses `ethernity run`; v1.1 uses commands such as `ethernity recover`.
Match the example to your installed version. See [Command line](Command-line) or
[Older releases](Older-releases).

## QR codes will not scan

Use a sharp, evenly lit image containing the whole code and its white border. Try scanning the
original PDF to distinguish print or camera problems from missing data. If the printed QR code
remains unreadable, use the backup's text recovery document.

For new backups, print at actual size and test automatic QR sizing before increasing density.

## Printed text or exported QR data is rejected

Keep the printed labels, block boundaries, and payload characters. Avoid editors that insert
smart punctuation or wrap and change payload lines. Recopy the affected block from the original.

Backup text, recovery shares, and authentication text have different input controls. In scripts,
`--recovery-text` is backup text; `--recovery-payloads-file` carries recovery-sheet payloads.
See [Command line](Command-line#restore-files).

## There are not enough recovery sheets

Check that the sheets have different share numbers and belong to the same set. Two scans of one
sheet count as one share. Sheets from different replacement sets cannot be combined.

You can unlock with the passphrase if you kept it. Creating replacement sheets requires enough
information to unlock the backup first. Ethernity cannot reconstruct a missing secret from fewer
than the required shares.

## A signature or fingerprint check fails

Check that the backup, updates, and recovery sheets belong together. A full fingerprint must
match the version you selected, not merely the original backup or another update. A short printed
ID cannot substitute for the full fingerprint.

If signature data was stored separately, supply the matching authentication text or payloads.
Do not turn off verification to hide an unexplained mismatch. The unsigned-backup option applies
to older backups that were created without signatures.

## An update is missing or conflicts with another

Check the [required document table](Restore-files#choose-the-documents). Cumulative updates need
the original and the chosen update. Incremental updates also need every intervening update.
If the required documents are gone, restore an earlier complete version.

Two updates created independently from the same version are conflicting histories. Restore each
branch separately to inspect it, choose the files you want, and create a new backup. The app does
not merge them automatically.

## The backup is too large

The complete standalone backup must fit 1 MiB after compression and encryption, with at most
2,048 files. An update must leave the contents small enough to rebuild. Divide the files into
smaller backups. Changing the paper size or QR density does not change this data limit.

An older history may remain recoverable even if it cannot fit a new standalone backup. Restore
its files first, then split them.

## Recovery exceeds resource limits

The backup records the encryption work needed to unlock it. Recovery checks that value before
allocating expensive work. A browser may reject a backup that fits the desktop app's limits.
Try the desktop app with the same documents if browser recovery is blocked.

There is no setting to raise these limits. A limit error does not mean you should alter the
backup header or change QR density. Keep the documents and report the error if the desktop app
also rejects a known-good backup from a supported release.

## An operation was interrupted

Add Files and Rebuild prepare files in a private `.staging-*` directory before publishing the
completed output folder. Recovery ignores staging directories.

First check whether the operation reported a completed output folder. If it did, inspect and test
that result before retrying. If only a staging directory remains, wait until no writer is running.
You may leave it ignored or remove that abandoned directory. Rerun into a new destination;
interrupted writes cannot be resumed.

If an update completed but its optional recovery-sheet step failed, use
[Replace recovery sheets](Replace-recovery-sheets) for the saved update.

## Settings will not save

Read the error beside the save status. Check that the settings path is writable and the values
are valid, then choose **Retry save**. Settings are locked while a task runs. See
[Settings](Settings#find-or-reset-the-settings-file).

## Report a problem

Include the Ethernity version, operating system, exact error, and the input type, such as PDF,
photo, or printed text. Use a small reproduction with invented data if possible. Do not attach
private files, passphrases, or recovery sheets to a public issue.

Report ordinary bugs through [GitHub Issues](https://github.com/MinorGlitch/ethernity/issues).
For a vulnerability, follow the [security policy](https://github.com/MinorGlitch/ethernity/blob/master/SECURITY.md).
