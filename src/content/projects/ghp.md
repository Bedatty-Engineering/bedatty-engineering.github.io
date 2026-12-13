---
locale: en
translationKey: ghp
pathSlug: ghp
published_at: "2026-10-22"
updated_at: "2026-12-13"
title: "ghp: GitHub CLI Account Manager"
description: "A cross-platform Go CLI for switching GitHub CLI accounts, managing authentication sessions, and creating SSH commit-signing keys."
seo_title: "GHP: GitHub CLI Account Manager | Lucas Bedatty"
seo_description: "Manage GitHub CLI accounts, authentication, and SSH signing keys with ghp, a cross-platform Go tool with GitHub Enterprise and MCP support."
technologies:
  - Go 1.22+
  - GitHub CLI
  - fzf
  - SSH
  - Ed25519
  - GitHub Enterprise
  - Model Context Protocol
  - Bash
  - Zsh
  - PowerShell
github_link: "https://github.com/Bedatty-Engineering/ghp"
architecture_notes: "A Go 1.22+ CLI manages identities already authenticated in GitHub CLI and delegates login state and token storage to gh. Cross-platform release binaries use thin Bash/Zsh or PowerShell wrappers for shell integration; GH_HOST selects GitHub Enterprise. The stdio MCP server reports account and auth status without tokens and hides account switching unless explicitly enabled. The installer registers it at user scope for Codex and Claude Code when present, making it available across repositories and sessions. SSH signing-key setup verifies the selected identity and keeps Ed25519 private keys local."
---

## Overview

`ghp` is a Go account manager for [GitHub CLI](https://cli.github.com/). It switches between accounts already authenticated with `gh`, starts or ends login sessions, and creates or reuses an SSH signing key for an account. Release binaries support macOS, Linux, and Windows; Bash, Zsh, and PowerShell wrappers make the command convenient in the active shell.

## Requirements

Release binaries run on macOS, Linux, and Windows for amd64 and arm64. GitHub CLI is required and accounts must be authenticated with `gh auth login` before switching. `fzf` is needed only for the interactive picker, and `ssh-keygen` is needed for signing-key setup. Go 1.22+ is required to build from source. Bash/Zsh wrappers are available on macOS/Linux, with a PowerShell wrapper on Windows.

## Installation

Install the latest version with the project's one-shot installer:

```sh
curl -fsSL https://raw.githubusercontent.com/Bedatty-Engineering/ghp/main/scripts/install.sh | bash
```

The installer configures the shell startup file and registers the user-scope MCP
when Codex or Claude Code is already installed. On Windows, it also configures
`PATH`, the PowerShell profile, and the agent MCP when those clients are present.

By default, the installer copies `ghp` to `~/.local/bin`. Make sure this directory is on your `PATH`. To use a custom directory, set `GHP_INSTALL_DIR`:

```sh
curl -fsSL https://raw.githubusercontent.com/Bedatty-Engineering/ghp/main/scripts/install.sh | GHP_INSTALL_DIR="$HOME/bin" bash
```

You can also clone the repository and run `./scripts/install.sh` from the checkout, optionally passing the destination directory. The executable can also run directly from a checkout as `./ghp`.

On Windows, run `irm https://raw.githubusercontent.com/Bedatty-Engineering/ghp/main/scripts/install.ps1 | iex`. The installer verifies checksums, configures `PATH` and the PowerShell profile, and registers the agent MCP when Codex or Claude Code is installed. Release archives cover macOS, Linux, and Windows on amd64 and arm64. Build from source with Go 1.22+ using `make build` on macOS/Linux or `go build` for Windows.

## Usage

Run `ghp` to open the interactive account menu, or use a command directly:

```sh
ghp                          # Open the interactive menu
ghp use my-account           # Switch to an account
ghp list                     # List authenticated accounts
ghp status                   # Show active account and auth status
ghp login                    # Authenticate another account
ghp logout [account]         # Log out (defaults to the active account)
ghp signing-key [account]    # Create or reuse an SSH signing key
ghp mcp                      # Start the read-only MCP server
ghp agent setup              # Configure Codex/Claude globally for this user
ghp agent remove             # Remove managed agent configuration
ghp help                     # Show command help
```

For GitHub Enterprise, set `GH_HOST` for one command or export it for the shell session. The default host is `github.com`:

```sh
GH_HOST=github.example.com ghp status
export GH_HOST=github.example.com
```

## SSH commit signing

`ghp signing-key [account]` verifies the selected GitHub identity, creates an Ed25519 key under `~/.ssh` or updates the comment on a key previously generated for that host and account, then prints OS-specific instructions for adding the public key to GitHub as a **Signing Key**. It does not upload the key. The private key stays on the local machine and should remain private.

## Agent interface

`ghp mcp` serves `ghp.accounts.list` and `ghp.account.status` over stdio. It reports usernames and authentication status for the selected host and never returns tokens. Run `ghp agent setup` once to register the MCP globally for the current user; the installer does this automatically when Codex or Claude Code is already installed. Account switching is hidden by default because it changes the active GitHub CLI identity. `ghp agent remove` removes the registration and managed instructions.

## Updates and privacy

The repository includes update and uninstall scripts for supported operating systems. Release archives are checksummed, and platform-specific updaters verify the archive before replacing the executable and shell wrapper. GitHub CLI retains authentication; `ghp` does not store tokens, and generated signing keys remain local.
