---
locale: en
translationKey: awsp
pathSlug: awsp
published_at: "2026-10-22"
updated_at: "2026-12-13"
title: "awsp: AWS CLI Profile Switcher"
description: "A cross-platform Go CLI for switching AWS profiles, managing SSO sessions, checking credentials, and applying profile regions to the current shell."
seo_title: "AWSP: AWS CLI Profile Switcher | Lucas Bedatty"
seo_description: "Switch AWS CLI profiles, check authentication, and manage AWS IAM Identity Center sessions with awsp, a cross-platform Go CLI with MCP support."
technologies:
  - Go 1.22+
  - AWS CLI v2
  - AWS IAM Identity Center (SSO)
  - fzf
  - Model Context Protocol
  - Bash
  - Zsh
  - PowerShell
  - Shell Integration
github_link: "https://github.com/Bedatty-Engineering/awsp"
architecture_notes: "A Go 1.22+ CLI reads existing AWS CLI profiles and delegates credential and SSO operations to AWS CLI v2. It checks authentication with AWS STS and returns shell updates to thin Bash, Zsh, or PowerShell wrappers, which apply profile and region values to the current session. Its stdio MCP server supports read-only profile discovery by default, with SSO login exposed only through an opt-in flag."
---

## Overview

`awsp` is a Go command-line tool for working across configured AWS CLI profiles. Choose a profile interactively with `fzf` or switch by name, check its authentication status, and start or clear AWS IAM Identity Center (SSO) sessions. Prebuilt releases support macOS, Linux, and Windows; shell wrappers connect the compiled command to the active Bash, Zsh, or PowerShell session.

## Shell integration

A child process cannot change the environment of its parent shell. `awsp` addresses this with small shell wrappers around the Go executable. Bash and Zsh use a sourced function, while Windows uses a PowerShell wrapper. The wrapper evaluates the state changes returned by the CLI, allowing profile selection, `awsp use`, `awsp clear`, and logout to update the current terminal's `AWS_PROFILE`, `AWS_REGION`, and `AWS_DEFAULT_REGION` values.

The profile's configured region is exported to both region variables. When a profile has no region, both are cleared so a previous profile's region is not retained.

## Profiles and authentication

The tool reads existing AWS CLI configuration and credentials. It does not create or edit credential files. Profiles can be configured with the AWS CLI or existing configuration management.

Authentication status is checked through AWS STS. When a selected profile uses SSO and its session is missing or expired, `awsp` starts `aws sso login` for that profile. Users can also start SSO login explicitly or log out of all SSO sessions.

## Requirements

The CLI is written in Go 1.22+ and release binaries are available for macOS, Linux, and Windows on amd64 and arm64. AWS CLI v2 is required for profile and SSO commands. The interactive picker uses [`fzf`](https://github.com/junegunn/fzf), but direct commands do not require it. Bash/Zsh integration is available on macOS and Linux; PowerShell integration is available on Windows.

## Installation

Install the latest version with the project's one-shot installer:

```sh
curl -fsSL https://raw.githubusercontent.com/Bedatty-Engineering/awsp/main/scripts/install.sh | bash
```

By default, the command is installed in `~/.local/bin` and the shell integration in `~/.local/share/awsp`. The installer configures the shell startup file and registers the user-scope MCP for Codex and Claude Code when either client is installed. This makes `awsp` available in all repositories and sessions after restarting the agent client.

For a custom shell setup, add `source "$HOME/.local/share/awsp/awsp.sh"` to `~/.zshrc` or `~/.bashrc`. The installer also supports custom install and data directories through `AWSP_INSTALL_DIR` and `AWSP_DATA_DIR`. Alternatively, clone the repository and run `./scripts/install.sh` from the checkout. On Windows, run `irm https://raw.githubusercontent.com/Bedatty-Engineering/awsp/main/scripts/install.ps1 | iex`. To build from source, install Go and run `make build`.

## Usage

With shell integration enabled, run `awsp` to open the interactive `fzf` picker. Select a profile to set it in the current terminal. You can also use these commands directly:

```sh
awsp                    # Choose a profile with fzf
awsp use my-profile     # Switch to a profile
awsp list               # List configured profiles
awsp status             # Show profile and STS authentication status
awsp login [profile]    # Start SSO login (defaults to AWS_PROFILE)
awsp logout             # Log out of all SSO sessions
awsp clear              # Clear profile and region variables
awsp mcp                # Start the read-only MCP server
awsp agent setup        # Configure Codex/Claude globally for this user
awsp agent remove       # Remove managed agent configuration
awsp help               # Show command help
```

Without shell integration, evaluate the output so changes apply to the current shell:

```sh
eval "$(awsp use my-profile)"
eval "$(awsp)"  # Interactive selection
```

The project includes update and uninstall scripts; the release updater verifies checksums before replacing binaries and shell integrations. If you added the `source` line to a shell startup file, remove it when uninstalling.

## Agent interface and design choices

`awsp mcp` exposes profile discovery, authentication status, and preparation data over stdio. It returns profile names, regions, SSO configuration status, authentication state, and non-secret environment values, but cannot change its MCP client's environment. Run `awsp agent setup` once to register the MCP globally for the current user; the installer does this automatically when Codex or Claude Code is already installed. SSO login is opt-in with `--allow-auth` because it modifies the local AWS SSO cache and may open a browser. `awsp agent remove` removes the registration and managed instructions.

The Go executable provides one implementation across operating systems; thin shell wrappers handle the environment boundary a standalone process cannot cross. `awsp` leaves profile and credential management to AWS CLI v2 and does not create or edit credential files.
