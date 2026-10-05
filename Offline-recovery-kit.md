# Use the offline recovery kit

The kit is an HTML file containing the recovery software. You can keep it on a drive or print it
as a QR PDF and reconstruct the HTML later. One compatible kit works with multiple backups.
You still need the backup pages and the passphrase or recovery sheets.

## Create a kit PDF

1. Choose **Tools > Offline recovery kit** in the app.
2. Choose a destination, paper size, and print design.
3. Choose **Lean** for the smaller kit with manual QR input, or **Scanner** for camera input.
4. Review the PDF and choose **Create PDF**.

For a script:

```sh
ethernity run print-kit --output ./recovery-kit.pdf --preview
```

Replace `--preview` with `--yes` to create it. Add `--variant scanner` for the scanner kit.
Print at actual size. Follow the PDF's loader instructions to reconstruct the HTML file, then
save a digital copy too. Test this process before storing the printed kit.

## Restore in a browser

1. Open the recovered HTML file in a browser on a disconnected computer. The kit checks the
   browser's reported connection state; disconnect the network yourself.
2. Under **Collect backup**, paste the backup's printed text or QR payloads. The Scanner variant
   can also collect QR codes with the camera. Include the
   [updates required for your version](Restore-files#choose-the-documents).
3. Under **Recover passphrase**, supply enough recovery shares from one set. Skip this step if
   you already have the passphrase.
4. Under **Unlock & download**, enter the passphrase and choose the recovery target.
5. Enter the separately saved full fingerprint in **Expected head**, or acknowledge that the
   kit can only assess the supplied pages. Select **Unlock & extract**.
6. Download the recovered files and check their contents.

A sealed backup also needs an independently trusted signing-key fingerprint to verify its
authentication key. A kit printed with a backup does not establish that trust by itself.

## If it cannot recover

If the camera is unavailable, use the printed text or an external QR scanner that preserves the
payload exactly. Missing pages must be supplied before recovery can finish.

Use a v1.2 kit for v1.2 backups and updates. Browser memory limits may prevent recovery of a backup
that the desktop app can handle. Try the desktop app with the same documents; changing print
density will not change encryption work.
See [Troubleshooting](Troubleshooting#recovery-exceeds-resource-limits).
