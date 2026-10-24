# Release guide

Use this page to prepare and publish a release. For downloading and checking an existing release,
see [Verify a download](Release-Artifacts).

The [CI workflow](https://github.com/MinorGlitch/ethernity/blob/master/.github/workflows/ci.yml),
[release workflow](https://github.com/MinorGlitch/ethernity/blob/master/.github/workflows/pyinstaller.yml),
and [Homebrew workflow](https://github.com/MinorGlitch/ethernity/blob/master/.github/workflows/homebrew-tap.yml)
define the gates. Read them at the revision you intend to release.

## Prepare the revision

The [1.2 release notes](https://github.com/MinorGlitch/ethernity/blob/61cf85ad69656a6d29a10e9596582b56a46936d5/docs/releases/1.2.0.md)
are prepared; tagging and publication remain pending. PyPI publisher setup is also pending.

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

The `release` environment permits `master` and `v*` tags. The repository protects release tags
and uses immutable releases. Keep these controls in place.

Sigstore signing uses GitHub Actions identity through OIDC. The workflow does not require Apple
Developer ID, notarization, or Windows Authenticode certificates. It does not produce binaries
with those platform signatures.

The workflow currently generates GitHub release notes automatically. Use the prepared 1.2 notes
as the reviewed release description when publishing; committing the notes file does not attach
it to a release.

## Check the published files

- Check the expected binary variants and the tagged source archive against the workflow's file list.
- Verify each archive and its SBOM with their matching Sigstore bundles.
- Smoke-test the packaged executable, including backup and restore, on the supported platforms.
- Check that the bundled browser kit loads offline and restores the compatibility fixtures.
- Check that the release notes and wiki match the published commands and behavior.
- Update publication status in the release notes only after checking the actual GitHub, Homebrew,
  and PyPI versions. WinGet community submission and acceptance remain separate steps.

Release publication starts as a draft. Retrying may add missing files to that draft only when
existing files match byte for byte. A conflicting file or a partial already-published release is
an error; do not replace published files or move the tag to work around it.

## PyPI publication

Stable, published releases start a PyPI job that verifies and uploads the Python distributions
from the GitHub release. Drafts and prereleases do not start that job.

Publisher setup is still pending. Before publishing 1.2 to PyPI, configure the trusted publisher
for `ethernity-paper` with owner `MinorGlitch`, repository `ethernity`, workflow `pyinstaller.yml`,
and environment `release`. The workflow uses short-lived OIDC credentials, not a stored PyPI token.
Without the matching publisher configuration, the PyPI job can fail after GitHub publication.

## Homebrew publication

Homebrew consumes the published stable release's prepared source archive. It needs the generated
kit bundles included in that archive, so GitHub's automatic source archive is not a substitute.

The Homebrew workflow stages a formula, validates it on Apple silicon macOS and Linux x64,
and builds those two bottles before updating the tap. The protected `homebrew-production` environment is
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
| Sigstore signing failure | The signing job logs, GitHub OIDC identity, and its `id-token: write` permission. |
| PyPI publication failure | The trusted publisher must match the repository, workflow, and `release` environment. |
| Existing release file differs | Whether this is an attempt to replace already-published bytes. Stop and investigate. |
| Homebrew rejects the source archive | The prepared release source archive and its checksum, rather than the automatic GitHub archive. |

## Keep the wiki aligned

For the next release, review the task guides against the real command help and app labels.
Keep one page per current task. Link to release tags for older documentation. Specifications stay
in the repository.
