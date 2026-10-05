# Restore files

You need the backup pages and either the passphrase or enough recovery sheets from one set.
You can use the original PDFs, scans or photos of printed pages, or transcribed backup text.

## Choose the documents

| Version to restore | Backup documents needed |
| --- | --- |
| Original backup | Original backup only |
| Cumulative update | Original backup and the chosen update |
| Incremental update | Original backup and every update through the chosen version |

The same recovery sheets normally unlock the original and its updates. Rebuilt backups need
their own sheets. Older replacement sets tied to a specific update may also need that update.

## Restore in the app

1. Launch `ethernity` and choose **Restore files**.
2. Load the backup documents. Use **Paste printed text...** if scanning is unavailable, or
   **Load exported data...** for saved QR payloads.
3. Choose an unlock method and enter the passphrase or load the required recovery sheets.
4. If updates are present, choose the version to restore.
5. Choose an empty destination folder. Review the selected version, files, and destination,
   then choose **Restore files**.
6. Open the restored files. If you still have the originals, compare their contents.

Scanned sheets must be readable and belong to the same recovery set. Loading the same sheet twice
does not help reach the required count.

## Check the version

By default, Ethernity selects the newest valid version among the documents you loaded. It cannot
discover a newer update stored elsewhere.

If you saved a full fingerprint after creating the backup or update, enter it under
**Verification** to check the selected version. Use the full 64-character fingerprint.
The shorter ID printed on a page identifies documents but cannot replace this check.

Keep signature verification enabled for signed backups. The option to allow unsigned older
backups is for backups created without signatures. It cannot repair missing pages or establish
which backup you meant to load.

## If recovery stops

A missing cumulative update prevents restoring that version, but an intact original remains
recoverable. A missing incremental update also blocks later versions that depend on it. Choose an
earlier complete version if you have its required documents.

For scan errors, mismatched sheets, signature failures, and resource limits, see
[Troubleshooting](Troubleshooting). To restore without installing Ethernity, use the
[offline recovery kit](Offline-recovery-kit).

For scripts, see the [restore command example](Command-line#restore-files).
