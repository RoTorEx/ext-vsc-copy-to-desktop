# Copy to Desktop

Copy a file or folder from VS Code to your macOS Desktop without opening
Finder. Existing items keep their names. The extension adds a number to the
new copy if the name is taken.

## Install and try it

With Git, Node.js, Make and the VS Code `code` command on your PATH, run

```sh
git clone https://github.com/RoTorEx/ext-vsc-copy-to-desktop.git
cd ext-vsc-copy-to-desktop
make check
make install
```

Reload VS Code. In Explorer, right-click a sample file and select **Copy to
Desktop**. Repeat the command and check that both copies are on the Desktop.
You can also right-click an editor tab.

## Release a new version

Prepare a release from a clean `main` branch:

```bash
make release
```

Pass `VERSION=X.Y.Z` or enter it at the prompt. A local VSIX release can use `-alpha.N`, `-beta.N` or `-rc.N`. The command runs
checks, updates `package.json` and `CHANGELOG.md`, creates a dedicated release
commit, and creates the matching annotated tag. Push only after review:

```bash
make release-push
```

## Run locally for development

Open this folder in VS Code and press `F5` to launch a new Extension Development Host window.

## Credits

- Icon: [`monitor-down`](https://lucide.dev/icons/monitor-down) from [Lucide](https://lucide.dev), licensed under ISC.

## Local usage logs

See [usage logging](docs/usage-logging.md) for product events, privacy, paths,
rotation and interpretation limits.

## License

[MIT](LICENSE)

Made by [Aleksey Strelkov](https://alekseystrelkov.com) at [42nd Floor](https://42nd-floor.com).
