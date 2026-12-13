---
locale: en
translationKey: infra-cloudflare
pathSlug: infra-cloudflare
published_at: "2026-12-10"
updated_at: "2026-12-12"
title: "infra-cloudflare: Cloudflare Infrastructure as Code"
description: "Terraform modules and independent stacks for Cloudflare hosting, DNS, and deployment infrastructure."
seo_title: "infra-cloudflare | Cloudflare Terraform Infrastructure | Lucas Bedatty"
seo_description: "See how infra-cloudflare organizes Cloudflare infrastructure as code with reusable modules, isolated Terraform state, and per-stack CI."
technologies:
  - Terraform
  - HCL
  - Cloudflare
  - GitHub Actions
  - Terraform Cloud
  - Infrastructure as Code
github_link: "https://github.com/Bedatty-Engineering/infra-cloudflare"
architecture_notes: "Terraform modules define reusable Cloudflare resources, while each site or environment is an independent root under stacks/ with its own provider, variables, Terraform Cloud backend, and state. The Makefile provides the supported local command interface. GitHub Actions maps changed paths to stack-specific environments and runs plans in parallel; merges to main apply the corresponding stacks. Isolated state and credentials keep deployment changes scoped to each stack."
---

## Overview

infra-cloudflare manages Cloudflare hosting, DNS, and deployment infrastructure through Terraform. Shared modules provide reusable building blocks, while independent stacks define the infrastructure for each site or environment.

## 🧭 Stack workflow

~~~mermaid
flowchart LR
  Modules["🧱 Shared Terraform modules"] --> Stacks["📦 Independent stacks"]
  Stacks --> State["🗃️ Isolated state"]
  PR["🔎 Pull request"] --> Plan["🧮 Plan changed stacks"]
  Main["🚀 Merge to main"] --> Apply["☁️ Apply infrastructure"]
  Plan --> Apply
~~~

## Isolation and delivery

Each stack has its own Terraform root and state, limiting the impact of changes across sites. The Makefile provides the standard interface for local Terraform operations.

GitHub Actions plans only stacks affected by a pull request. Changes to shared modules trigger plans across all stacks, and successful changes merged to main are applied through the repository workflow.

## Terraform layout and state model

The configuration is written in Terraform HCL and separates reusable resource definitions from deployable roots. Code in `modules/` supplies building blocks such as DNS and Workers; a module is consumed by one or more stacks and is not applied directly. Each directory in `stacks/` is a Terraform root for a logical site or environment, with its own provider setup, input variables, backend configuration, and remote state in Terraform Cloud.

That separation gives each site an independent plan and state boundary. A change to a single stack does not automatically change the state of another site, while a shared-module change prompts validation across all consumers. The Makefile wraps common init, validate, plan, apply, formatting, and output commands so local operations follow the same stack-specific interface as CI.

## Pull request to deployment

GitHub Actions detects paths changed in a pull request and selects the affected stack jobs. A stack change runs only that stack; a shared-module change fans out to the full stack matrix. Plans run in parallel and use credentials from the matching GitHub Environment, while Terraform Cloud stores remote state. After merge to `main`, the corresponding apply jobs update Cloudflare resources. API tokens, account identifiers, zone identifiers, and domains are supplied through environment-scoped secrets and variables rather than committed Terraform files.
