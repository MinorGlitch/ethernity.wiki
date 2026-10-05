# Rebuild a backup

Rebuild creates a standalone backup from the files in an existing backup and its loaded updates.
Use it when you want recovery to need only the new backup, or when starting another update series.

## Rebuild in the app

1. Choose **Manage > Rebuild backup**.
2. Load the original and the [updates required](Restore-files#choose-the-documents) for its latest
   supplied version, then unlock the backup.
3. Enter its separately saved full fingerprint, or acknowledge that newer documents may be missing.
4. Choose a new output folder, paper size, and print design.
5. Review the files and choose **Rebuild backup**.
6. Save the new fingerprint. Print the new documents and restore from them with the new recovery
   sheets before retiring the old set.

## What changes

The result is a new standalone backup with new recovery sheets. It needs no earlier backup or
update pages. The source documents stay unchanged.

Rebuild keeps the passphrase. An unsealed backup keeps its signing key; a sealed backup gets a new
signing key and remains sealed. Recovery sheets belong to a particular backup, so use the new
sheets with the rebuilt documents.

Rebuild does not add, remove, or rename files. To change the file set or replace compromised
credentials, restore your files and use [Create a backup](Create-a-backup) with new credentials.
Old documents and credentials remain usable until you retire them.

## If the backup is too large

The complete contents must fit 1 MiB after compression and encryption. Some older histories can
be restored but are too large to rebuild as one backup. Restore their files and divide them into
smaller backups.

An interrupted rebuild cannot be resumed. Check whether a completed output folder was reported,
then follow [Interrupted writes](Troubleshooting#an-operation-was-interrupted) before retrying.
