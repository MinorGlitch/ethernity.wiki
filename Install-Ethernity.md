# Install Ethernity

These instructions describe Ethernity 1.2. See the [release notes](https://github.com/MinorGlitch/ethernity/blob/61cf85ad69656a6d29a10e9596582b56a46936d5/docs/releases/1.2.0.md)
for changes and publication status. GitHub, Homebrew, and PyPI publish separately; check the
version offered by your chosen channel. For older releases, use the README at that release tag.

## Packaged downloads

Download from [GitHub Releases](https://github.com/MinorGlitch/ethernity/releases).
Packages include Python, fonts, browser mode, and both recovery kit variants.

| Computer | Native archive |
| --- | --- |
| macOS, Apple silicon | `macos-arm64` |
| Linux, x86_64 | `linux-x64` |
| Linux, ARM64 | `linux-arm64` |
| Windows, x64 | `windows-x64` |

Linux archives require glibc 2.35 or newer. Ubuntu 22.04 is the tested minimum; Alpine and other
musl-based systems cannot use them. Intel Mac archives and bottles are no longer built in 1.2.
Intel users can use the Python route below, which is not tested on Intel macOS.

### Linux and Windows installers

Download `install.sh` for Linux or `install.ps1` for Windows from the release you want. These
scripts require that release's `SHA256SUMS`, introduced in 1.2. Do not download an installer from
`master` to install a published version.

On Linux:

```sh
sh install.sh
ethernity --version
ethernity
```

On Windows, open PowerShell in the download directory:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
```

Open a new terminal, then run `ethernity --version` and `ethernity`.

Both scripts check the archive checksum and executable before replacing an installed copy.
To upgrade, download and run the new release's script. To uninstall, use `sh install.sh --uninstall`
or add `-Uninstall` to the PowerShell command. Settings and backups are kept. Reuse any custom
installation paths when upgrading or uninstalling.

The [full installation guide](https://github.com/MinorGlitch/ethernity/blob/master/docs/install.md)
covers install locations, PATH, local archives, and optional Sigstore verification.

### Portable archives

1. Choose the archive for the computer that will run Ethernity.
2. Download its matching `.sigstore.json` file and [verify the download](Release-Artifacts).
3. Extract the whole archive. Keep the executable with its accompanying files.
4. Open a terminal in that directory. Run `./ethernity` on macOS/Linux or `.\ethernity.exe`
   in PowerShell.

To update a portable copy, extract the new archive into a separate directory and try it before
deleting the old one. To uninstall, delete the extracted application directory. Keep backups
outside that directory.

## Package managers

| Method | Install | Update | Remove |
| --- | --- | --- | --- |
| [Homebrew](https://brew.sh/), Apple silicon macOS or Linux x64 | `brew install minorglitch/tap/ethernity` | `brew update`, then `brew upgrade ethernity` | `brew uninstall ethernity` |
| [uv](https://docs.astral.sh/uv/getting-started/installation/) | `uv tool install --python 3.13 ethernity-paper` | `uv tool upgrade ethernity-paper` | `uv tool uninstall ethernity-paper` |
| [pipx](https://pipx.pypa.io/stable/installation/), Python 3.11+ | `pipx install ethernity-paper` | `pipx upgrade ethernity-paper` | `pipx uninstall ethernity-paper` |

uv can install Python for you. If its installed command is not found, run `uv tool update-shell`
and open a new terminal. The Python package is named `ethernity-paper`; the command is `ethernity`.
PyPI publication of 1.2 still needs publisher setup; see the release notes for status.

Stable 1.2 releases include a WinGet manifest. Community submission and acceptance are separate;
use the installer or ZIP until the package is accepted.

## Browser mode

Run `ethernity --web` for the same app in your browser. It runs on your computer, uses local files
and settings, and needs no internet access. The server listens only on `127.0.0.1` and prints a
private link for that launch.

Keep the launching terminal open. Ctrl+C stops the server. Closing or refreshing a browser tab
ends that tab's app session; reopening starts a new one. Files already written remain on disk.

This is separate from the [standalone HTML recovery kit](Offline-recovery-kit), which needs no
running Ethernity process.

## After upgrading

Run `ethernity --version` to check which copy your terminal finds. Try restoring an existing
backup into a new destination. Keep its printed pages and recovery sheets. An application update
does not require reprinting a compatible backup. See [Compatibility](Compatibility) before using
new documents with older readers.
