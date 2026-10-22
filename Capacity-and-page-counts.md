# Capacity and page counts

Ethernity is most practical for small files you could not easily replace: recovery phrases,
private keys, certificates, and configuration files. A phrase or short note is usually well
under 1 KB. A folder of files can need many pages even when it looks small on your computer.

## Page-count examples

These examples use the default Sentinel design and one file that does not shrink with
compression. KB means 1,000 bytes here.

| File size | QR pages on A4 or Letter | QR pages on A5 | Complete printed set on A4 |
| --- | --- | --- | --- |
| 1 KB | 1 | 2 | 8 |
| 10 KB | 3 | 6 | 19 |
| 100 KB | 23 | 50 | 121 |

The first QR page has room for fewer codes because it also carries instructions. Other
[print designs](Print-designs) arrange the codes differently, so their page counts can differ.
Adding many small files also uses space for their names and other file information.

These figures were checked with Ethernity 1.2 on 22 October 2026. The A4 counts come from generated
PDFs; the Letter and A5 QR counts come from the app's print estimator. The settings were automatic
compression, Raw backup QR codes, 512 bytes per code, error correction M, and the default three
recovery sheets with an embedded signing key. Changed settings or future layouts can change the
counts.

## What is in the complete set?

The QR pages are only part of the output. The complete-set column counts every page in the
generated PDFs:

- QR backup pages containing the encrypted files.
- A text recovery document with a full copy of the backup as printed text. This can take much
  more paper than the QR codes.
- Three recovery sheets, one page each in these examples. Any two recover the passphrase.
- A two-page inventory listing the documents and providing space to record where they are kept.

The [browser recovery kit](Offline-recovery-kit) is separate and is not included in these counts.
It contains the recovery software, not another copy of your files, and one compatible kit can
serve multiple backups.

Counts refer to printed sides. Double-sided printing can reduce the number of physical sheets,
but you still need to scan each QR side. Keep different recovery shares on separate sheets so
losing one physical sheet does not lose multiple shares.

## Why the same file size can need different amounts of paper

Ethernity compresses file contents before encryption when doing so saves space. Ordinary text,
configuration files, and repeated records often shrink well. JPEG photos, ZIP archives, and
already encrypted files usually shrink little. PDFs vary depending on their contents.

For example, the project's roughly 74 KB plain-text format specification produced a roughly
24 KB backup document before encryption and an estimate of 6 A4 QR pages. That is one measured
example, not a fixed compression ratio for text. Keys and recovery phrases may be text too,
but their random contents give compression less to work with.

The size of a generated PDF is not the stored file size. Fonts, graphics, and QR artwork also
occupy space in the PDF. Use its page count to plan printing.

## Check your own files

1. Open **Create backup** and select the files you want to keep.
2. Choose your paper size and design. The app's **Backup pages** estimate covers the main QR PDF.
3. Create the documents and check **Total printed pages** in the result. Open the PDFs before
   printing to see how that total is divided between the backup, text fallback, and other pages.
4. Test a restore from the printed copies before storing them.

You can create and inspect the PDFs without printing anything. Keep automatic compression
enabled. Removing files you do not need is often the easiest way to save paper. Increasing QR
density may reduce the count, but test the resulting codes with your printer and scanner first.
See [QR settings](Settings#qr-codes-and-compression).

## Size limits

A standalone backup can contain up to 2,048 files. Its encrypted data must fit within 1 MiB,
or 1,048,576 bytes, including file information and encryption overhead. Compressible input can
be larger, up to a separate 64 MiB limit on the total restored file contents, provided the
encrypted backup still fits.

These are software limits. A backup near the encrypted size limit can require hundreds of QR
pages at the default density, with many more pages for the text fallback. For regular use, choose
a small set of essential files and keep large archives in another backup system.

[Updates](Update-a-backup) can save paper by storing changes. New updates must still leave a file
set that fits in a standalone backup when rebuilt; they do not bypass that limit. See the
[format limits](https://github.com/MinorGlitch/ethernity/blob/master/docs/format.md#17-resource-limits)
for the full technical rules.
