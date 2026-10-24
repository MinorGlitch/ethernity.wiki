# Compatibility

Ethernity 1.2 recovers supported backups and recovery sheets from stable 1.0 and 1.1 releases.
Keep those pages; upgrading the app does not require reprinting them.

New backups and Rebuild output use document v2. Updates also use document v2, with a separate
kind field that distinguishes them from standalone backups. Use Ethernity 1.2 or a 1.2 recovery
kit to recover these documents. A 1.0 or 1.1 reader cannot open them.

An update can extend an unsealed document-v1 backup without converting or reprinting the original.
Only the new update is document v2. Sealed backups cannot receive updates. See
[Update a backup](Update-a-backup) for the documents each update mode needs.

Recovery-sheet versions are separate from document versions. The signed set identifier in shard
v2 was introduced in Ethernity 1.1, which still wrote standalone document v1. Ethernity 1.2 reads
both shard versions. The [format history](https://github.com/MinorGlitch/ethernity/blob/master/docs/format_history.md)
has the full compatibility matrix.

Scripts using the old `ethernity api` interface need updating to `ethernity run` and its single
JSON response. See [Command line](Command-line#json-output).

Older commands and formats are documented at their release tags:

- [v1.1 documentation](https://github.com/MinorGlitch/ethernity/tree/v1.1.0)
- [v1.0 documentation](https://github.com/MinorGlitch/ethernity/tree/v1.0.0)
- [All releases](https://github.com/MinorGlitch/ethernity/releases)

For recovery with the current app, see [Restore files](Restore-files).
