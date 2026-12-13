---
locale: en
translationKey: amatoken
pathSlug: amatoken
published_at: "2026-12-10"
updated_at: "2026-12-12"
title: "amatoken: Local AI Usage and Cost Dashboard"
description: "A self-hosted dashboard that aggregates Claude Code and Codex session data, token usage, estimated costs, budgets, and pricing."
seo_title: "amatoken | AI Usage and Cost Dashboard | Lucas Bedatty"
seo_description: "Explore amatoken, a local dashboard for Claude Code and Codex usage, token costs, budgets, pricing, and session-level operations."
technologies:
  - Go 1.24+
  - Docker Compose
  - SQLite
  - JavaScript
  - Alpine.js
  - Chart.js
  - Claude Code
  - Codex
  - OpenRouter
github_link: "https://github.com/Bedatty-Engineering/amatoken"
architecture_notes: "A Go 1.24+ server separates local session ingestion, SQLite persistence, pricing, optional RTK telemetry, and HTTP handlers. Claude Code and optional Codex JSONL sources are incrementally scanned with filesystem notifications plus periodic reconciliation; message IDs and saved byte offsets make imports restart-safe. The API serves an embedded Alpine.js and Chart.js dashboard. Docker Compose mounts local inputs and a persistent database volume, keeping the service self-hosted."
---

## Overview

amatoken is a self-hosted dashboard for exploring AI coding usage and costs. It reads local Claude Code session history and can also ingest Codex sessions, then organizes token usage, estimated costs, and activity by project, session, and model.

## 🧭 Local data flow

~~~mermaid
flowchart LR
  Claude["🧠 Claude Code sessions"] --> Import["📥 Local ingestion"]
  Codex["🤖 Codex sessions"] --> Import
  Import --> DB[("🗄️ SQLite")]
  Pricing["💱 OpenRouter pricing"] --> Dashboard["📊 Local dashboard"]
  DB --> Dashboard
  RTK["📉 Optional RTK history"] --> Dashboard
~~~

## Usage views

The dashboard brings usage and pricing information together with budgets, savings, and session details. Optional local sources can add RTK usage history and Codex model metadata when available.

amatoken runs in a local container and persists its database in a Docker volume. Session files remain on the machine and are mounted for the operations the application supports. The project is intended for personal, self-hosted observability rather than a hosted usage service.

## Implementation and data lifecycle

The backend is written in Go 1.24+ and is organized around ingestion, storage, pricing, and HTTP API packages. Claude Code and Codex session logs are parsed locally; the scanner tracks file offsets and deduplicates assistant records by message ID. Filesystem notifications provide prompt updates, while a periodic reconciliation pass catches missed events. SQLite is embedded through a pure-Go driver, so the server does not need a separately managed database service.

The browser interface uses vanilla JavaScript with Alpine.js and Chart.js. Static assets and database migrations are embedded into the Go executable, which is packaged as a Docker image. The HTTP API feeds summary cards, time series, session details, budgets, and pricing views. SQLite stores normalized usage, import state, settings, and budget data in the named volume so container restarts preserve the dashboard history.

## Pricing and local integrations

Pricing is a separate part of the system from session parsing. An OpenRouter provider refreshes model prices; a registry applies source precedence so manual entries remain under the user's control, remote entries can be refreshed, and seed prices provide an offline starting point. A calculator resolves model identifiers and applies the matching rates to recorded token usage.

Codex session ingestion, Codex model metadata, and RTK savings history are optional inputs. Their absence does not prevent the main dashboard from working. The application runs on the user's machine, and the session database stays in its local Docker volume; external pricing synchronization is the network integration used by the app.
