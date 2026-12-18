# Homebrew tap for Bloatrail

[Bloatrail](https://github.com/Juuzoe/bloatrail) is a developer-aware disk
analyser: it reads the project files around a folder before deciding what is
safe to delete.

```bash
brew install juuzoe/tap/bloatrail
```

On macOS that installs the CLI and the desktop app (`bloatrail-gui`); on Linux,
the CLI. Shell completions for bash, zsh and fish come with it.

`Formula/bloatrail.rb` is generated in the main repository by
`packaging/update-manifests.py` from each release's checksums and copied here,
so changes to it belong there.
