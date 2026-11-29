---
title: Azure CI CD Workflow PRD
description: Requirements for validating and deploying the React site through GitHub Actions
author: somusoft-dev
ms.date: 2026-11-29
ms.topic: concepts for azure
keywords:
  - GitHub Actions
  - Azure Static Web Apps
  - CI/CD
estimated_reading_time: 6
---

## Purpose

Define an automated GitHub Actions workflow that validates pull requests
and deploys approved changes on `main` to Azure Static Web Apps.

## Scope

### Included

- Validate pull requests without publishing to production
- Deploy a successful production build after changes reach `main`
- Keep Azure asset-path configuration separate from GitHub Pages
- Protect and limit access to the Azure deployment credential

### Excluded

- Creating Azure resources
- Deploying pull request previews
- Replacing or retiring the GitHub Pages workflow
- Adding a new CI provider

## Workflow Requirements

- Install dependencies from the lockfile using `npm ci`.
- Run tests with `npm test -- --watchAll=false`.
- Build the application with the Azure root-path configuration.
- Run validation for pull requests and pushes to `main`.
- Do not publish from pull request workflows.
- Deploy only after validation succeeds for a push to `main`.
- Deploy the generated `build/` output to the approved Azure Static Web
  Apps resource.
- Report job status and deployment outcome in GitHub Actions.
- A failed install, test, or build must prevent deployment.

## Deployment Credential Requirements

- Store the Azure deployment token as a protected GitHub Actions secret.
- Expose the secret only to the production deployment step.
- Do not make the secret available to pull request code, especially code
  from forks.
- Never print the token or write it into source files, build output, or
  workflow artifacts.
- Document which maintainers can update the secret.

## Deployment Flow

```mermaid
flowchart TD
    A[Change proposed] --> B[GitHub Actions starts]
    B --> C[Install dependencies]
    C --> D[Run tests]
    D --> E[Build with Azure root asset paths]
    E --> F{Checks pass?}
    F -->|No| G[Fail workflow and block release]
    F -->|Yes| H{Event type?}
    H -->|Pull request| I[Report validation; do not deploy]
    H -->|Push to main| J[Deploy build using protected secret]
    J --> K[Verify the Azure deployment]
    K --> L[Report deployment status]
```

## Acceptance Criteria

- A pull request runs tests and an Azure-compatible production build.
- Pull request workflows do not publish to the production site or receive
  the deployment token.
- A failing validation job prevents production deployment.
- A successful push to `main` publishes the tested application build to
  Azure Static Web Apps.
- Workflow output identifies the source commit and deployment result
  without exposing credentials.
- The existing GitHub Pages deploy command still works.

## Dependencies and Decisions

- Complete the hosting decisions in
  [AZURE-HOSTING-PRD.md](./AZURE-HOSTING-PRD.md) first.
- Confirm the Azure Static Web Apps resource and production URL.
- Confirm who can manage the GitHub Actions deployment secret.
- This workflow supports the release requirements in
  [AZURE-OPERATIONS-PRD.md](./AZURE-OPERATIONS-PRD.md).
