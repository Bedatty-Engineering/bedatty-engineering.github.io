---
locale: en
translationKey: context-manager
pathSlug: context-manager
published_at: "2026-12-10"
updated_at: "2026-12-12"
title: "ctx: Ready-to-use Engineering Contexts"
description: "A context manager that prepares AWS, GitHub, environment variables, and optional VPN settings for developers and AI agents."
seo_title: "ctx Context Manager | Lucas Bedatty"
seo_description: "Explore ctx, a CLI for activating reusable engineering contexts across AWS, GitHub, environment variables, VPNs, and AI agent workflows."
technologies:
  - Go
  - JSON
  - Bash
  - Zsh
  - AWS CLI
  - GitHub CLI
  - Model Context Protocol
  - Shell Integration
  - TUI
github_link: "https://github.com/Bedatty-Engineering/context-manger"
architecture_notes: "A Go 1.22+ CLI reads named contexts from a permission-restricted local JSON file. Provider adapters prepare AWS settings through awsp and GitHub settings through ghp, then apply them only to a child command or shell. A small Bash/Zsh integration is sourced when the parent shell itself must change. The MCP stdio server exposes context discovery and planning without returning variable values; command execution is a separate opt-in."
---

## Overview

ctx groups the accounts and settings for an engineering environment into a named, reusable context. Instead of repeating setup details for each task, developers can prepare a context once and activate it from the terminal.

A context can select an AWS profile through awsp, choose a GitHub identity through ghp, set environment variables, and run optional VPN connect and disconnect commands. Configuration stays in a local JSON file and can be managed through the guided terminal interface or a code editor.

## 🧭 Context flow

~~~mermaid
flowchart LR
  User["👩‍💻 Developer"] --> CLI["🧩 ctx CLI and TUI"]
  Agent["🤖 Codex or Claude"] --> MCP["🔌 MCP stdio server"]
  CLI --> Config[("📄 Local context config")]
  MCP -. "read-only discovery and plan" .-> Config
  MCP -. "execution only with --allow-exec" .-> CLI
  Config --> AWS["☁️ AWS profile"]
  Config --> GitHub["🐙 GitHub identity"]
  Config --> Env["🔧 Environment and VPN"]
  AWS --> Session["🚀 Prepared shell or command"]
  GitHub --> Session
  Env --> Session
~~~

## Developer and agent workflows

The CLI can activate a context in the current shell, run one command with its settings, or open an interactive shell. Switching contexts also replaces the environment variables associated with the previous context; clearing the session removes them.

MCP clients can discover configured contexts. Execution is an explicit opt-in, so an agent can navigate available environments without automatically receiving permission to run commands.

## Setup and operations

The interactive menu supports creating, editing, selecting, and deleting contexts. AWS profiles and GitHub accounts can be selected from awsp and ghp when those tools are installed; users can also enter values manually. Configuration can be reviewed with a plan before activation.

ctx is designed to work with existing command-line tools rather than owning their credentials. AWS and GitHub authentication remain managed by the AWS CLI and GitHub CLI, while ctx coordinates which settings are active for a task.

## Implementation and shell boundary

`ctx` is implemented in Go 1.22+ as a local CLI and terminal interface. Context definitions live in a JSON file under the operating system's user configuration directory. The `plan` command previews the settings before execution; `exec` and `shell` start child processes with the selected AWS profile, GitHub identity, environment variables, and optional VPN lifecycle commands.

A child process cannot change its parent shell, so changing the current session uses a small shell integration sourced by Bash or Zsh. That integration delegates the requested context change to the CLI and applies the returned environment changes in the existing shell. When running a child command, ctx instead limits those settings to that process and leaves the parent environment unchanged.

## Agent interface and credential ownership

The MCP server communicates over stdio. By default it supports read-only discovery and planning, and it does not return environment variable values. Direct command execution is exposed only when the server starts with `--allow-exec`, making that capability a separate operator choice.

The tool coordinates existing credential managers instead of storing cloud credentials: AWS authentication remains with AWS CLI and `awsp`, while GitHub authentication remains with GitHub CLI and `ghp`. Selected tokens are passed to a child command when needed; ctx does not contact a hosted service. This keeps the context definition portable while making clear that any configured environment values and VPN commands remain local configuration that the operator must protect.
