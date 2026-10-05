# Settings

Open **Tools > Settings**. Changes save as you make them. Check the save status before leaving;
if saving fails, correct the reported problem and choose **Retry save**.

Settings provide defaults for future tasks. A choice made inside a task applies to that task.
Changing settings does not change documents you already created.

## Everyday settings

| Category | Setting | When to change it |
| --- | --- | --- |
| Print | Print design | Choose the layout you prefer in the [gallery](Print-designs). |
| Print | Paper size | Match the paper in your printer. |
| Backup | Input base folder | Use a fixed parent folder when you need predictable stored paths. Automatic uses the common parent of selected files. |
| Backup | Backup output folder | Choose a regular destination. Automatic names a new folder for the backup ID. |
| Backup | Add Files base folder | Keep paths in updates consistent with the original backup. |
| Recovery | Sheets required / Sheets created | Set the recovery threshold for new backups. The default is any two of three. |
| Recovery | Restore output folder | Set the default destination for recovered files. Check it before each restore. |
| Security | Backup signing key | Choose embedded storage or separate signing-key recovery sheets. Separate sheets recover the key; they do not add a second approval step for updates. |

## QR codes and compression

Under **Advanced**, **QR codes** controls printing and **Encoding** controls how data is stored.

| Setting | Starting value | Effect |
| --- | --- | --- |
| Error correction | M | Higher correction can tolerate more damage but may require more QR codes. |
| Payload size | 512 bytes | More bytes per QR code can reduce page count but make scanning harder. The renderer may reduce this to fit. |
| Compression | Automatic | Uses compression when it reduces the stored size. |
| Backup QR codes / Update QR codes | Raw | Use Base64 only when your scanner needs text payloads. |

Test a printed page after changing QR settings. A smaller PDF is useful only if the stored pages
can still be read.

## Update chunks

Under **Advanced > Update chunks / bytes**, the defaults are 4,096 minimum, 16,384 target, and
65,536 maximum bytes. These control how file data is divided for reuse by updates. They are
separate from QR payload size.

The first update records these values. Later updates use the existing series' values. Changing
the defaults affects new series; use [Rebuild](Rebuild-a-backup) or create a new backup to start one.

## Find or reset the settings file

Open the **Config file** category to view the path, copy it, or open its folder. Using the displayed
path avoids guessing which config file the app loaded.

**Reset section** resets the selected category. **Reset all settings** resets every category after
confirmation. Both save the result immediately.

Scriptable commands accept a config file before the task name:

```sh
ethernity run --config ./config.toml backup --input ./example.txt --preview
```

Use the settings file created by the app. Older versions used some different keys; see
[older configuration documentation](Version-1.1#configuration).
