# Update a backup

Choose **Manage > Add files** to add files or replace files at existing paths without printing
the entire backup again. Updates write new documents into a separate folder.

## Choose what you will keep

Choose the update mode when creating the first update. Later updates keep that mode.

| Mode | Documents needed to restore Update 3 | Tradeoff |
| --- | --- | --- |
| Cumulative, the default | Original + Update 3 | Each update carries all changes since the original. |
| Incremental | Original + Updates 1, 2, and 3 | May print less by reusing data from earlier updates. Every update must survive. |

Suppose Update 1 adds recovery codes and Update 2 changes a password file. A cumulative Update 2
includes both changes. With incremental updates, restoring Update 2 also needs Update 1.

Both modes use content-defined chunking to reuse unchanged data. Leave the chunk settings at
their defaults unless you have measured a reason to change them. A series keeps the chunk settings
chosen for its first update.

## Create an update

1. Choose **Manage > Add files** and load the documents for the version you are updating. Use
   the [document table](Restore-files#choose-the-documents) if the backup already has updates.
2. Unlock it with the passphrase or recovery sheets.
3. Enter the separately saved full fingerprint of that version, or explicitly accept that newer
   documents may be missing.
4. Choose the files to add or replace. Check the relative paths in the preview.
5. For the first update, choose cumulative or incremental under **Update series**.
6. Choose a new output folder and print settings, review the changes, then choose **Create update**.
7. Save the new fingerprint, print the update, and test restoring the resulting version.

A selected path replaces the content at that path. New paths are added. Files you leave out remain
in the backup. Two independently created updates of the same version cannot be merged.

## What to keep

The output folder contains a QR document and a text recovery document for the update. Keep the
original backup and the documents required by your update mode, along with your recovery sheets.
Keep earlier cumulative updates only if you want to restore those earlier versions.

If you request new recovery sheets, they are created after the update and saved separately. If
that step fails, keep the completed update and use [Replace recovery sheets](Replace-recovery-sheets).
Do not create the update again just to obtain its sheets.

## When to create or rebuild instead

Updates cannot delete or rename stored paths. To make those changes, restore the files, arrange
them as needed, then [create a new backup](Create-a-backup).

Use [Rebuild](Rebuild-a-backup) to remove dependencies on earlier documents or start another
update series with a different mode. The complete updated contents must fit the standalone backup
limit of 1 MiB after compression and encryption. Split larger collections into separate backups.

Updates require an unsealed original. A sealed backup from an older release can still be restored;
create a new backup if you want to start an update series.
