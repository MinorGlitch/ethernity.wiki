# Replace recovery sheets

Create replacement sheets when you need another complete set or want to change how many sheets
are required. The backed-up files stay the same.

You must still be able to unlock the backup. Replacement sheets cannot recover a lost passphrase
when too few of its existing shares remain.

## Create a new set

1. Choose **Manage > Replace sheets**.
2. Load the backup documents and any required updates, then unlock the backup.
3. Enter the separately saved full fingerprint, or acknowledge that newer documents may be missing.
4. Choose the number of sheets to create and the number required. The default is three sheets,
   any two required.
5. Choose a new output folder and print settings. Review and create the sheets.
6. Print them and test recovery using only the minimum number from the new set.

New passphrase sheets cover the original backup and any recoverable update based on it. They do
not remove dependencies on backup or update pages. A rebuilt backup needs its own sheets.

## Keep sets separate

Do not mix sheets from a new set with sheets from an old one. Their set identifiers distinguish
them. Replacing sheets does not invalidate the old set or change the passphrase.

Once the new set passes recovery testing, secure or destroy the old sheets. If the old passphrase
was exposed, create a new backup with new credentials.

## Replace sheets within an existing set

Compatible replacements preserve an existing set so you can replace missing sheets without
redistributing all of them. This requires enough surviving sheets to reconstruct that set.

The command-line options are `--passphrase-replacement-count` and
`--signing-key-replacement-count`. Run `ethernity run replace-recovery-docs --help` for their
input options. Earlier sheet sets bound to a particular update retain that dependency.

Signing-key sheets recover the signing key. They are separate from passphrase sheets and do not
add a second approval step for updating an unsealed backup.
