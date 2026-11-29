---
title: Azure Deployment Program PRD
description: Overview and implementation sequence for deploying the React application to Azure
author: somusoft-dev
ms.date: 2026-11-29
ms.topic: concept
keywords:
  - Azure
  - Azure Static Web Apps
  - React
  - deployment
estimated_reading_time: 4
---

## Purpose

This overview divides the Azure deployment requirements into smaller,
implementation-focused PRDs. The application is a static React site with no
backend or database. Azure Static Web Apps is the proposed hosting service.

These documents describe requirements only. They do not authorize Azure
resource creation or deployment.

## Application Baseline

- The React application is in this directory
- Create React App builds the production site into `build/`
- `npm run build` runs the production build
- `npm run deploy` publishes the build to GitHub Pages
- `package.json` sets a GitHub Pages project path of `/react-gh-pages/`
- The GitHub default branch is `main`
- The site has no API, database, or runtime server

The Azure build must use root-compatible asset paths without changing the
GitHub Pages build behavior.

## Implementation PRDs

Complete these workstreams in order:

1. [Azure hosting and build compatibility](./AZURE-HOSTING-PRD.md)
   defines Azure Static Web Apps hosting, the Azure build path, and the
   requirement to preserve GitHub Pages.
2. [Azure CI/CD workflow](./AZURE-CI-CD-PRD.md) defines pull request
   validation, production deployment from `main`, and deployment credential
   handling. It depends on the hosting decisions in the first PRD.
3. [Azure release operations](./AZURE-OPERATIONS-PRD.md) defines release
   verification, ownership, failure response, and rollback. It depends on
   the hosting and workflow being available.

## Shared Constraints

- Do not change the application's UI or product functionality as part of
  deployment work
- Do not add a backend, database, or container hosting
- Keep GitHub Pages available unless its retirement is explicitly approved
- Do not add analytics or monitoring services without privacy and cost review
- Confirm subscription, resource group, region, plan, and budget before
  provisioning

## Shared Decisions

- Confirm the Azure subscription, resource group, region, and resource owner
- Confirm the Static Web Apps plan and budget
- Decide whether GitHub Pages remains a parallel deployment target
- Decide whether a custom domain is required and identify its DNS owner
- Assign owners for production access, workflow credentials, and rollback
