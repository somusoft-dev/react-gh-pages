---
title: Azure Hosting and Build Compatibility PRD
description: Requirements for hosting the React site on Azure Static Web Apps
author: somusoft-dev
ms.date: 2026-11-29
ms.topic: concept
keywords:
  - Azure Static Web Apps
  - React
  - static hosting
estimated_reading_time: 5
---

## Purpose

Define the Azure hosting target and ensure the existing React build works
from the Azure site root while retaining GitHub Pages support.

## Problem

The current Create React App project builds a static site for GitHub Pages.
Its `homepage` setting includes the `/react-gh-pages/` project path, which
can prefix generated asset URLs. Azure Static Web Apps serves this site from
the root path, so the Azure build must not reuse incompatible asset paths.

## Scope

### Included

- Host the static production site on Azure Static Web Apps
- Configure an Azure-specific build with root-compatible asset paths
- Keep the current GitHub Pages build and deployment behavior intact
- Configure SPA route fallback if client-side routes are introduced

### Excluded

- Changing React features, page content, or visual design
- Adding server-side APIs, databases, authentication, or containers
- Retiring GitHub Pages
- Choosing a custom domain without DNS-owner approval

## Requirements

- The Azure site serves the existing production React application over
  HTTPS.
- The Azure deployment receives the static output in `build/`.
- The Azure build emits asset URLs that resolve correctly at the site root.
- The Azure-specific build configuration does not silently alter
  `npm run build` or `npm run deploy` behavior for GitHub Pages.
- If client-side routes are added, direct navigation to a route serves the
  application entry point.
- The selected service plan, region, and expected cost are approved before
  Azure resources are provisioned.
- The deployment does not require an always-on server or backend service.

## Acceptance Criteria

- The approved Azure Static Web Apps resource serves the app at its root URL.
- JavaScript, CSS, icons, and public assets load without path errors.
- The GitHub Pages project path continues to work with its existing deploy
  command, unless a separate migration is approved.
- The deployment plan records the approved subscription, resource group,
  region, plan, and site URL.
- Any SPA fallback configuration is tested with a direct route request
  before client-side routes are released.

## Dependencies and Decisions

- Confirm subscription, resource group, region, plan, and resource owner.
- Confirm whether GitHub Pages remains active.
- Confirm whether a custom domain is required.
- Complete this hosting workstream before implementing the Azure deployment
  workflow in [AZURE-CI-CD-PRD.md](./AZURE-CI-CD-PRD.md).
