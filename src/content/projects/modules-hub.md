---
locale: en
translationKey: modules-hub
pathSlug: modules-hub
published_at: "2026-12-10"
updated_at: "2026-12-12"
title: "modules-hub: Shared GitHub Automation"
description: "Reusable GitHub Actions workflows and composite actions for validating, releasing, and maintaining engineering repositories."
seo_title: "modules-hub | Shared GitHub Actions | Lucas Bedatty"
seo_description: "See how modules-hub packages reusable GitHub workflows and composite actions with documented contracts and automated tests."
technologies:
  - GitHub Actions
  - YAML
  - JavaScript
  - Composite Actions
  - Reusable Workflows
  - Node.js
github_link: "https://github.com/Bedatty-Engineering/modules-hub"
architecture_notes: "Workflow definitions in YAML expose versioned workflow_call contracts to consumer repositories. Reusable workflows own job orchestration, permissions, runners, and secret flow; composite actions under composite/ package step-level capabilities, including JavaScript/Node.js actions. Caller guides document inputs and permissions, and contract tests verify these interfaces. Consumers adopt releases by tag so shared changes can be validated before rollout."
---

## Overview

modules-hub is the shared automation layer for Bedatty Engineering repositories. It packages GitHub Actions workflows and composite actions so repositories can use consistent validation, release, and maintenance behavior through a small caller workflow.

## 🧭 Reuse model

~~~mermaid
flowchart LR
  Caller["📄 Repository workflow"] --> Shared["🧭 Reusable workflow"]
  Shared --> Composite["🧩 Composite action"]
  Composite --> Result["✅ Validation, release, or maintenance"]
  Tests["🧪 Contract tests"] -. protect .-> Shared
  Guide["📚 Caller guide"] -. explains .-> Caller
~~~

## Contracts and operation

A caller supplies repository-specific triggers, inputs, and secrets. The reusable workflow owns job orchestration, permissions, runner selection, and conditions. Composite actions package step sequences for a single capability.

The repository documents caller requirements alongside the workflows and keeps contract tests for the shared interfaces. Consumers reference released versions, allowing shared changes to be validated and promoted before repositories adopt them.

modules-hub is designed as an automation foundation rather than a catalog of every repository or workflow. Its focus is the reusable contract between a consumer repository and the shared implementation.

## Workflow and action boundaries

The repository is primarily a collection of GitHub Actions workflow definitions in YAML and composite actions, with JavaScript and Node.js used where an action needs executable logic. A consumer repository calls a released reusable workflow through `workflow_call`; that workflow owns the job graph, runner selection, permissions, conditions, and declared secret inputs. This keeps repository-level files small while making the shared workflow the place where cross-repository policy is implemented.

Composite actions provide a lower-level reuse boundary. They package related steps under `composite/` so workflows can compose capabilities without duplicating setup or validation logic. Caller guides in `docs/` and action READMEs describe inputs, secrets, permissions, and expected behavior; consumers select the guide that matches the workflow they call.

## Versioning and contract validation

Consumers reference published tags instead of following unreviewed changes on the default branch. That release boundary lets the shared implementation evolve while each consumer controls when to adopt it. Contract tests exercise reusable workflow and composite-action interfaces, catching incompatible inputs or assumptions before a release is promoted. The result is a central automation layer whose main product is a stable, documented contract, not a single monolithic pipeline.
