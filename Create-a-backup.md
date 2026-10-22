# Create a backup

Start with a small test file. A standalone backup supports up to 2,048 files and 1 MiB of encrypted
data, measured after compression and encryption.

For practical examples of how many pages files need, see
[capacity and page counts](Capacity-and-page-counts). The QR pages and complete printed set have
different page counts.

## Create the documents

Launch `ethernity`, then choose **Create backup**.

1. In **Files**, choose the files or folders to include. Check the stored paths shown in the app.
2. In **Recovery**, keep the default of three recovery sheets, any two required. Ethernity
   generates the passphrase unless you supply one.
3. In **Print setup**, choose your paper size, [print design](Print-designs), and output folder.
   Leave QR sizing automatic for the first test.
4. Review the files, recovery method, and destination, then choose **Create backup**.
5. On the result screen, use **Copy fingerprint** to save the backup's full fingerprint somewhere
   separate. It lets you check that you loaded the expected backup later.

Without a custom output folder, Ethernity creates one named for the backup ID in the current folder.

## Print and keep

| Output | What it contains | What to do with it |
| --- | --- | --- |
| `qr_document.pdf` | Encrypted files encoded as QR codes | Print all pages. Use these for scanning. |
| `recovery_document.pdf` | Printed text for recovering the backup | Keep as an alternative if QR scanning fails. Check its contents before deciding where to store it. |
| `shard-*-N-of-K.pdf` | One piece of the recovery passphrase | Print each sheet and store the sheets separately. |
| Signing-key sheets, if selected | Pieces of the signing key | Keep and test these as a separate set. |

The word *shard* in a filename means a recovery share. Recovery sheets alone do not contain your
backed-up files.

Print at actual size on the selected paper size. Avoid cropping the page or covering QR codes and
their white margins. The [offline recovery kit](Offline-recovery-kit) is a separate tool you can
keep digitally or print.

## Test the printed copies

Use [Restore files](Restore-files) with scans of the printed backup and the minimum required
number of recovery sheets. Restore into a new folder and compare every restored file with its
original. Opening the original PDFs only tests digital recovery.

Keep another backup of important files.

## Choose another recovery method

**Single recovery phrase** uses the passphrase directly. Treat any page that prints the phrase as
an unlock secret and store it apart from the encrypted backup pages.

**Custom** lets you choose how many sheets to create and how many are required. For example, any
three of five sheets tolerate losing two sheets. Copies of the same sheet do not count as different
shares.

Separate signing-key sheets recover the signing key. They do not add another approval requirement
for updating an unsealed backup once someone can unlock it.

For scripts, see the [backup command example](Command-line#create-a-backup).
