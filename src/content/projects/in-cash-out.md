---
locale: en
translationKey: in-cash-out
pathSlug: in-cash-out
published_at: "2026-12-10"
updated_at: "2026-12-12"
title: "in-cash-out: Local Household Finance App Foundation"
description: "A local development foundation for a household finance app, with a web client, authentication, PostgreSQL, worker, migrations, and seeded data."
seo_title: "in-cash-out | Household Finance App Foundation | Lucas Bedatty"
seo_description: "Explore the local-only in-cash-out finance app foundation and its Docker Compose stack for web, authentication, PostgreSQL, migrations, and tests."
technologies:
  - Next.js 16
  - React 19
  - TypeScript 5
  - Node.js 22
  - PostgreSQL
  - GoTrue
  - Docker Compose
  - SQL
  - Playwright
github_link: "https://github.com/Bedatty-Engineering/in-cash-out"
architecture_notes: "A TypeScript npm-workspaces monorepo separates the Next.js 16/React 19 web app, a Node.js worker, shared contracts, domain logic, and PostgreSQL access. GoTrue handles authentication and PostgreSQL is the system of record, updated through ordered SQL migrations and repeatable seed jobs. Docker Compose wires service health and startup dependencies, with Mailpit capturing local email. Playwright and smoke checks run inside the same network. The checked-in environment is local development, not production hosting."
---

## Overview

in-cash-out is the local development foundation for a household finance application. Its Compose stack brings up the web app, authentication service, PostgreSQL database, worker, Mailpit inbox, migrations, and sample identities together for development.

## 🧭 Local stack

~~~mermaid
flowchart LR
  User["👨‍👩‍👧 Household users"] --> Web["🖥️ Next.js app"]
  Web --> Auth["🔐 GoTrue"]
  Web --> DB[("🐘 PostgreSQL")]
  Worker["⚙️ Worker"] --> DB
  Migrations["🧱 Versioned migrations"] --> DB
  Seed["🌱 Sample data"] --> DB
  Tests["🧪 Browser and smoke checks"] --> Web
  Tests --> Auth
  Tests --> Worker
~~~

## Development and verification

Migrations apply in order and record checksums before dependent services start. The seed job creates repeatable sample households and finance data. Playwright browser flows exercise household sharing and isolation, while health checks cover the web, worker, and authentication services.

The checked-in setup is explicitly local-only. It does not configure production hosting, Kubernetes, or external email delivery, making the repository a foundation for developing and verifying the application stack on a workstation.

## Application architecture

The repository is an npm workspaces monorepo using TypeScript across the web, worker, shared contracts, domain package, database package, and browser-test tooling. The web application uses Next.js 16 and React 19 on Node.js 22. The worker is a separate Node.js process for background work and health reporting. Shared packages keep request/response contracts and financial behavior out of the UI, while the database package owns PostgreSQL access, SQL migrations, and seed logic.

PostgreSQL is the persistent store. Versioned migrations run as a dedicated Compose service before dependent services start, and the seed job creates deterministic sample households and finance records. GoTrue provides authentication; in this local stack, its recovery emails route to Mailpit rather than a real mail provider. Docker Compose supplies service discovery, health checks, persistent database storage, and the dependency order so the same topology supports development and integration checks.

## Domain and validation boundaries

The application models household-scoped users and financial records, including accounts, categories, transactions, recurring items, installment plans, and the currently documented budget, vault, loan, and dashboard workflows. Shared contracts define boundaries between the web app and worker, while the domain package contains reusable calculations and rules. Database changes are introduced through ordered SQL migrations rather than runtime schema creation.

The repository's browser flow uses isolated sign-ins to check that records are shared inside one household and hidden from another. Compose smoke checks exercise the web, worker, and authentication health endpoints; unit and database integration tests cover package behavior. These checks run against the local stack. Production hosting, infrastructure, and external email delivery remain outside the repository's current scope.
