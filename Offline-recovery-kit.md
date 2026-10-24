# Use the offline recovery kit

The kit is an HTML file containing the recovery software. You can keep it on a drive or print it
as a QR PDF and reconstruct the HTML later. One compatible kit works with multiple backups.
You still need the backup pages and the passphrase or recovery sheets.

## Create a kit PDF

1. Choose **Recovery Kit** in the app.
2. Choose a destination, paper size, and print design.
3. Choose **Paste text** for the smaller kit, or **Paste text + scan QR codes** for camera input.
4. Review the PDF and choose **Create PDF**.

For a script:

```sh
ethernity run print-kit --output ./recovery-kit.pdf --preview
```

Replace `--preview` with `--yes` to create it. Add `--variant scanner` to include camera scanning.
Print at actual size. Follow the PDF's loader instructions to reconstruct the HTML file, then
save a digital copy too. Test this process before storing the printed kit.

## Restore in a browser

1. Open the recovered HTML file in a browser on a disconnected computer. The kit checks the
   browser's reported connection state; disconnect the network yourself.
2. Under **Add backup**, paste the backup's printed text or QR payloads, then choose **Add backup**.
   The camera-enabled kit can also scan QR codes. Include the
   [updates required for your version](Restore-files#choose-the-documents).
3. Under **Recovery sheets**, paste enough sheets from one set and choose **Add sheets**. Skip
   this step if you already have the passphrase.
4. Under **Recover files**, enter the passphrase. Expand **Choose a version or check a fingerprint**
   to select a version or enter the separately saved full **Expected backup fingerprint**.
5. Without that fingerprint, acknowledge that the supplied pages may not include the newest
   update. Choose **Unlock backup**, or **Recover original backup** to ignore updates.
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
