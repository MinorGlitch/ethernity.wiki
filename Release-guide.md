# Release guide

Use this page to prepare and publish a release. For downloading and checking an existing release,
see [Verify a download](Release-Artifacts).

The [CI workflow](https://github.com/MinorGlitch/ethernity/blob/master/.github/workflows/ci.yml),
[release workflow](https://github.com/MinorGlitch/ethernity/blob/master/.github/workflows/pyinstaller.yml),
and [Homebrew workflow](https://github.com/MinorGlitch/ethernity/blob/master/.github/workflows/homebrew-tap.yml)
define the gates. Read them at the revision you intend to release.

## Prepare the revision

1. Review the complete diff and commit the intended changes. Remove temporary outputs from the
   release checkout. Confirm that package metadata, kit metadata, and release notes name the same
   version.
2. Run the checks in [Contributing](https://github.com/MinorGlitch/ethernity/blob/master/CONTRIBUTING.md)
   and the release requirements in the
   [repository documentation](https://github.com/MinorGlitch/ethernity/tree/master/docs).
   Include Python, browser-kit, compatibility, rendering, and packaging checks required by CI.
3. Check the frozen recovery fixtures for older releases. Do not regenerate them to hide a
   compatibility failure.
4. Verify the package contains the current recovery-kit bundles and runtime design assets.
   Generate bundles from kit source when the packaging checks require them.
5. Merge the intended revision to `master` and wait for the successful push CI run on that exact
   commit. A successful pull-request or manually dispatched CI run does not satisfy this gate.

## Publish the tag

The version tag must match the package version and identify a commit on `origin/master`.
For example, after checking the commit and confirming that the tag does not already exist:

```sh
git tag -a v1.2.0 <verified-commit-sha> -m "Release v1.2.0"
git push origin v1.2.0
```

The release workflow builds and checks the packages. A manual release run must dispatch from
`master` and use the intended tag. The workflow checks the tag again before publication and
stops if it moved.

The protected `release` environment controls signing and publication. Its approvals, tag rules,
immutable-release settings, and platform signing secrets must be configured as required by the
workflow. Never put credentials in the wiki.

## Check the published files

- Check the expected binary variants and the tagged source archive against the workflow's file list.
- Verify each archive and its SBOM with their matching Sigstore bundles.
- Smoke-test the packaged executable, including backup and restore, on the supported platforms.
- Check that the bundled browser kit loads offline and restores the compatibility fixtures.
- Check that the release notes and wiki match the published commands and behavior.

Release publication starts as a draft. Retrying may add missing files to that draft only when
existing files match byte for byte. A conflicting file or a partial already-published release is
an error; do not replace published files or move the tag to work around it.

## Homebrew publication

Homebrew consumes the published stable release's prepared source archive. It needs the generated
kit bundles included in that archive, so GitHub's automatic source archive is not a substitute.

The Homebrew workflow stages a formula, validates it on Intel macOS, Apple silicon, and Linux,
and builds bottles before updating the tap. The protected `homebrew-production` environment is
the only publication job with the tap credential. Builders must not receive it.

Confirm that the configured tap repository, stable tag, formula version, and archive checksums
agree. The workflow publishes the bottle release before updating the formula. If the tap changed
during validation, investigate the change and rerun against the new state.

After publication, install from the tap and run `brew test ethernity`.

## If a gate fails

| Failure | Check |
| --- | --- |
| Tag or version mismatch | The tag target, package version, and selected release version. |
| Missing qualifying CI | A successful push run on `master` for the exact tagged commit. |
| Missing kit bundles | The kit build and the bundle list expected by wheel and PyInstaller checks. |
| Signing or notarization failure | Protected-environment approval, required credentials, and the platform job logs. |
| Existing release file differs | Whether this is an attempt to replace already-published bytes. Stop and investigate. |
| Homebrew rejects the source archive | The prepared release source archive and its checksum, rather than the automatic GitHub archive. |

## Keep the wiki aligned

For the next release, review the task guides against the real command help and app labels. Keep
one page per task, preserve old URLs as short links to their replacements, and keep released
instructions under [Older releases](Older-releases). Specifications stay in the repository.
