---
title: Azure Release Operations PRD
description: Requirements for verifying and operating production releases of the React site on Azure
author: somusoft-dev
ms.date: 2026-11-29
ms.topic: concept
keywords:
  - Azure Static Web Apps
  - release operations
  - rollback
estimated_reading_time: 5
---

## Purpose

Define how maintainers verify Azure releases, identify the deployed revision,
respond to deployment failures, and restore a known-good version.

## Scope

### Included

- Automated post-deployment checks for the production URL and assets
- Deployment ownership and operational documentation
- Failure reporting and a maintainer-led rollback procedure
- Minimal privacy-conscious operational information

### Excluded

- Adding analytics, third-party monitoring, or visitor tracking
- Introducing additional production environments
- Changing application features or hosting architecture

## Release Verification

- Confirm the Azure production URL responds successfully over HTTPS.
- Confirm the application loads its JavaScript, CSS, and public assets.
- Check that asset URLs are not incorrectly prefixed with the GitHub Pages
  project path.
- Record the deployed commit and workflow run.
- Report a failed health check to maintainers and mark the release as
  requiring follow-up.

## Failure Response and Rollback

- A failed build or deployment must be visible in GitHub Actions.
- Production deployment must stop when validation fails.
- Maintainers must be able to identify a known-good commit.
- Document a safe procedure to redeploy a known-good revision.
- A failed post-deployment health check must alert the responsible
  maintainer, who decides whether to roll back.
- Test the rollback procedure before production handoff.

## Ownership and Privacy

- Assign owners for the Azure resource, deployment workflow, and
  GitHub Actions secret.
- Document the production URL, release steps, and rollback procedure in
  repository operations documentation.
- Do not add analytics or monitoring without approval of privacy impact and
  cost.
- Do not collect visitor data beyond standard platform diagnostics unless
  separately approved.

## Acceptance Criteria

- Each successful release has a recorded commit and workflow run.
- The production health check confirms HTTPS and required static assets.
- A failed health check is reported and has an assigned maintainer.
- A known-good revision can be redeployed using the documented procedure.
- Maintainers and resource owners are documented before production handoff.
- The release adds no unapproved visitor tracking or paid monitoring.

## Dependencies and Decisions

- Complete hosting work in
  [AZURE-HOSTING-PRD.md](./AZURE-HOSTING-PRD.md).
- Complete workflow work in
  [AZURE-CI-CD-PRD.md](./AZURE-CI-CD-PRD.md).
- Confirm the production URL and who owns release and rollback decisions.
