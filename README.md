# tvn releases

Release builds of [tvn](https://www.npmjs.com/package/@telluvian/tvn), which runs your coding agent on
Telluvian Gallery. This repository holds only the published binaries; there is no source code here.

## Install

```sh
# macOS and Linux
curl -fsSL https://telluvian.ai/tvn/install.sh | bash

# Windows (PowerShell)
irm https://telluvian.ai/tvn/install.ps1 | iex
```

The installer downloads the binary for your machine from the latest release here, checks its SHA-256
against the release's `checksums.txt`, and installs it as `tvn` in `~/.local/bin`. tvn then keeps itself up
to date from these releases. `tvn uninstall` removes it.

## What each release holds

| File | What it is |
|---|---|
| `tvn-<os>-<arch>` (`.exe` on Windows) | the tvn binary for darwin, linux and win32 on arm64 and x64, and linux on riscv64 |
| `checksums.txt` | the SHA-256 of each binary |
| `version.txt` | the release's version |
| `install.sh`, `install.ps1` | the installers |

Releases are published by tvn's release workflow. Please don't open issues or pull requests here; contact
hello@telluvian.ai instead.
