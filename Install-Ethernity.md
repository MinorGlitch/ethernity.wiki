# Install Ethernity

These guides cover Ethernity 1.2. For earlier versions, see [Older releases](Older-releases).

## macOS and Linux

With Homebrew installed:

```sh
brew install minorglitch/tap/ethernity
```

Update an existing installation with `brew update`, then `brew upgrade ethernity`.

## Windows

Download the Windows x64 ZIP from [GitHub Releases](https://github.com/MinorGlitch/ethernity/releases)
and [verify the download](Release-Artifacts). Extract the whole archive. Keep the executable with
its accompanying files and run it from PowerShell or Windows Terminal.

## Python installation

With Python 3.11 or newer and pipx installed:

```sh
pipx install ethernity-paper
```

Update with `pipx upgrade ethernity-paper`. The package is called `ethernity-paper`; the command
is `ethernity`.

## Start the app

```sh
ethernity
```

Choose [Create backup](Create-a-backup) to make a backup or [Restore files](Restore-files) to
recover one. Use `ethernity --help` for launch instructions and `ethernity run --help` for
scriptable commands.

If your installation has `backup` and `recover` directly under `ethernity`, it uses the older CLI.
Follow the [v1.1 guide](Version-1.1) until you upgrade.

## After upgrading

Try restoring an existing backup into a new destination. Keep its printed pages and recovery
sheets. An application update does not require reprinting a compatible backup.
