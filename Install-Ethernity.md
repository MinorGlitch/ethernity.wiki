# Install Ethernity

This wiki describes the forthcoming Ethernity 1.2 app. The published downloads are still earlier
versions, and Homebrew and PyPI currently lag behind the latest GitHub release. Check
`ethernity --version` after installing and use the README at that release tag for its commands.

## Install a published version

For the latest published version, use
[GitHub Releases](https://github.com/MinorGlitch/ethernity/releases/latest).
Packaged downloads include Python, fonts, and the browser recovery kit.

1. Choose the archive for the computer that will run Ethernity: macOS or Linux x64/ARM64,
   or Windows x64.
2. Download the archive and its matching `.sigstore.json` file. [Verify the download](Release-Artifacts).
3. Extract the whole archive. Keep the executable with its accompanying files.
4. Open a terminal in that directory. Run `./ethernity --version` on macOS/Linux or
   `.\ethernity.exe --version` in PowerShell, then launch without `--version`.

To update a portable installation, extract the new archive into a separate directory and try it
before deleting the old one. To uninstall, delete the extracted application directory. Keep
backups outside that directory.

## Package managers

These methods currently install older releases. Their update commands will pick up newer
versions once those versions are published to the corresponding channel.

| Method | Install | Update | Remove |
| --- | --- | --- | --- |
| [Homebrew](https://brew.sh/), macOS or Linux | `brew install minorglitch/tap/ethernity` | `brew update`, then `brew upgrade ethernity` | `brew uninstall ethernity` |
| [uv](https://docs.astral.sh/uv/getting-started/installation/) | `uv tool install --python 3.13 ethernity-paper` | `uv tool upgrade ethernity-paper` | `uv tool uninstall ethernity-paper` |
| [pipx](https://pipx.pypa.io/stable/installation/), Python 3.11+ | `pipx install ethernity-paper` | `pipx upgrade ethernity-paper` | `pipx uninstall ethernity-paper` |

uv can install Python for you. If its installed command is not found, run `uv tool update-shell`
and open a new terminal. The Python package is named `ethernity-paper`; the command is `ethernity`.

## The 1.2 installers

The next release will include Linux and Windows installers alongside the existing archives.
They check the download, validate the new executable before replacing an installed copy, and
support removal without deleting application settings. Download the script from the release,
not from `master`. The scripts and their checksum files are not available in older releases.

Starting with 1.2, native macOS downloads and Homebrew bottles will be available only for Apple
silicon. Intel Mac users can use uv or pipx as shown above; Intel macOS is not tested in CI.
Older Intel downloads remain available on their release pages.

WinGet support is also being prepared. Do not use a WinGet installation command until the
package is accepted into the community repository.

## After upgrading

Try restoring an existing backup into a new destination. Keep its printed pages and recovery
sheets. An application update does not require reprinting a compatible backup.
