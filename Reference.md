# Security and format documents

The wiki explains how to use Ethernity. The repository owns the security policy, format rules,
compatibility history, and development instructions.

| Question | Source |
| --- | --- |
| What does Ethernity protect, and how do I report a vulnerability? | [Security policy](https://github.com/MinorGlitch/ethernity/blob/master/SECURITY.md) |
| How are backup documents encoded and validated? | [Format specification](https://github.com/MinorGlitch/ethernity/blob/master/docs/format.md) |
| Why were the format and recovery choices made? | Design rationale in the [repository documentation](https://github.com/MinorGlitch/ethernity/tree/master/docs) |
| What are the rules for updates, recovery, replacement sheets, and Rebuild? | Update and recovery rules in the [repository documentation](https://github.com/MinorGlitch/ethernity/tree/master/docs) |
| Which older backups remain readable? | Format compatibility history in the [repository documentation](https://github.com/MinorGlitch/ethernity/tree/master/docs) |
| How do I develop and test changes? | [Contributing](https://github.com/MinorGlitch/ethernity/blob/master/CONTRIBUTING.md) |

Choose the repository tag matching your software when reading version-specific behavior.
[Older releases](Older-releases) links directly to the preserved v1.0 and v1.1 documents.

## Verification during recovery

Signature and consistency checks apply to the documents you supply. A separately kept full
fingerprint lets you check the expected backup version. Ethernity cannot detect an update that
you never supplied and have no record of.

See [Restore files](Restore-files#check-the-version) for the app controls. The security policy
describes the wider limits, including compromised computers and exposed credentials.

## Terms used in the app

- A **backup page** carries encrypted file data as QR codes or printed text.
- A **recovery sheet** carries a share of an unlock secret. Files may call it a *shard*.
- The **required count**, sometimes called the *threshold* or *quorum*, is how many distinct
  sheets from one set must be combined.
- An **update**, called an *extension* in format fields and some flags, adds or replaces file data.
- A **fingerprint** is the full hash used to check a backup version. The printed document ID is
  shorter and serves to identify related pages.
