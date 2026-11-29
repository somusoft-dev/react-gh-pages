---
title: Azure Deployment PRD
description: Requirements for deploying the React application to Azure Static Web Apps
author: somusoft-dev
ms.date: 2026-11-29
ms.topic: concept
keywords:
  - Azure
  - Azure Static Web Apps
  - React
  - deployment
estimated_reading_time: 7
---

## Product Summary

This PRD defines requirements to deploy the existing React application to
Azure. It addresses hosting, build and release automation, application
configuration, and operational verification. It does not redefine the
application's product features.

The recommended hosting target is Azure Static Web Apps. The application is
a client-rendered React site with a static production build and no backend
service or database.

## Problem Statement

The application currently builds with Create React App and publishes to
GitHub Pages. The repository has no Azure deployment workflow or Azure
hosting configuration. The team needs a repeatable, secure release process
for the existing site on Azure without introducing unnecessary runtime
infrastructure.

## Goals

- Host the production React site on Azure Static Web Apps
- Build and publish the site from the existing GitHub repository
- Keep deployment automated, repeatable, and verifiable
- Preserve the current application behavior and GitHub Pages deployment
  unless a separate migration is approved
- Avoid introducing backend services, databases, or container hosting

## Non-goals

- Changing the application UI or product functionality
- Replacing React or the existing build system
- Adding server-side APIs, authentication, or data storage
- Migrating DNS or purchasing a custom domain
- Decommissioning GitHub Pages as part of this deployment

## Current Implementation

- React application source is under `src/`
- Create React App produces the static site in `build/`
- `npm run build` runs the production build
- `npm run deploy` publishes the `build/` directory to GitHub Pages
- `package.json` sets `homepage` to the GitHub Pages project path
  `/react-gh-pages/`
- No API, database, or runtime server is present

The GitHub Pages `homepage` path can prefix generated asset URLs. Azure
Static Web Apps normally serves the application from the site root. The
Azure production build must therefore use root-compatible asset paths without
breaking the existing GitHub Pages build.

## Users and Stakeholders

- Site visitors who need reliable access to the application
- Maintainers who review changes and operate the deployment workflow
- Azure subscription owners responsible for resource access and billing

## Proposed Azure Solution

Deploy the static production output to Azure Static Web Apps. Use a GitHub
Actions workflow to install dependencies, run validation, build the
application with Azure-compatible public paths, and deploy the `build/`
output.

Pull requests should run validation without publishing production. Merges
to the approved production branch should publish the production build.
GitHub Actions should use a repository secret for the Static Web Apps
deployment token. The token must not appear in source, build logs, or
generated artifacts.

The production hostname, Azure region, resource group, subscription, and
branch policy must be confirmed before provisioning. This PRD does not
authorize Azure resource creation.

## Functional Requirements

| ID | Requirement | Priority | Acceptance Criteria |
| ---- | ------------- | ---------- | --------------------- |
| FR-1 | Host the React static site on Azure Static Web Apps | Must | The deployed site serves the production React application over HTTPS |
| FR-2 | Build the existing application for Azure | Must | The workflow runs the repository's production build and deploys `build/` |
| FR-3 | Use root-compatible asset paths | Must | JavaScript, CSS, and public assets load correctly from the Azure site root |
| FR-4 | Preserve GitHub Pages publishing | Must | The Azure build does not break `npm run deploy` or its project subpath |
| FR-5 | Validate pull requests | Must | Pull requests run tests and a production build without modifying production |
| FR-6 | Publish approved changes | Must | Merges to the agreed production branch publish the tested build |
| FR-7 | Support client-side navigation fallback | Should | If client-side routes are added, direct navigation to a route serves the application entry point |
| FR-8 | Support rollback | Must | Maintainers can restore the previous known-good deployment using deployment history or a redeploy of a known-good revision |
| FR-9 | Verify deployment health | Must | Release verification checks the public endpoint and confirms required assets load |
| FR-10 | Document deployment ownership | Should | Repository documentation identifies workflow ownership and required secrets |

## Non-functional Requirements

| ID | Requirement | Acceptance Criteria |
| ---- | ------------- | --------------------- |
| NFR-1 | Security | Deployment credentials are stored as GitHub Actions secrets and are unavailable to untrusted pull request code |
| NFR-2 | Transport security | The public site is served over HTTPS |
| NFR-3 | Reliability | Failed tests or builds prevent deployment |
| NFR-4 | Performance | Static assets are served through the managed static hosting platform without an always-on application server |
| NFR-5 | Accessibility | Hosting and deployment changes do not regress the application's existing accessibility behavior |
| NFR-6 | Maintainability | Deployment configuration is version-controlled and reviewed with application changes |
| NFR-7 | Cost control | The service plan and expected usage are confirmed against current Azure pricing before provisioning |

## Deployment Workflow Requirements

1. A pull request triggers dependency installation, automated tests, and a
   production build.
2. A failed validation job blocks deployment.
3. A merge to the agreed production branch triggers the Azure deployment.
4. The deployment job uses a protected GitHub Actions secret for its
   deployment credential.
5. The deployment action receives the static build output directory.
6. The release verifies the public URL and checks for missing or
   incorrectly prefixed assets.
7. Workflow logs report success or failure without printing credentials.

The Azure build must use configuration isolated from the GitHub Pages build.
The solution may use a separate build command or workflow environment, but
must not silently remove or change the current GitHub Pages path behavior.

## Operational Requirements

- Maintain one production deployment target until additional environments
  are approved
- Retain deployment history sufficient to identify the deployed revision
- Document who can update the production deployment secret and workflow
- Record the production URL and Azure resource ownership in repository
  operations documentation
- Define a rollback procedure before production launch
- Do not add analytics or monitoring services without an approved privacy
  and cost review

## Data and Privacy

The current application has no server-side data store or API. This
deployment should not introduce one. Do not collect visitor data beyond
standard hosting and platform diagnostics unless separately approved.

## Success Metrics

- The Azure production URL returns HTTP 200 after deployment
- The application loads without failed JavaScript, CSS, or public asset
  requests
- Pull request validation completes successfully before production release
- Deployment failures are visible in GitHub Actions
- A maintainer can identify the deployed commit and restore a known-good
  version

## Release Milestones

### Milestone 1: Deployment Decisions

- Confirm Azure subscription, resource group, region, and resource owner
- Confirm production branch and whether GitHub Pages remains active
- Confirm Azure Static Web Apps plan and budget
- Confirm Azure production hostname or custom-domain requirement

### Milestone 2: Workflow and Hosting Setup

- Create the Azure Static Web App after resource approval
- Configure a protected GitHub Actions deployment secret
- Add CI validation and Azure deployment workflow
- Ensure the Azure build uses root-compatible asset URLs

### Milestone 3: Verification and Handoff

- Validate pull request checks and production deployment
- Verify the public URL, HTTPS, and required assets
- Exercise rollback using an approved safe procedure
- Document ownership, release steps, and the final Azure URL

## Acceptance Criteria

The Azure deployment is ready for production when:

- The existing React application is hosted on the approved Azure Static Web
  Apps resource
- Required application assets load correctly from the Azure root URL
- GitHub Pages deployment still works, unless migration was explicitly
  approved
- Pull request tests and builds pass, and failures block production publish
- Production deployment credentials are stored outside the repository
- A merge to the approved branch triggers a successful deployment
- The public site serves HTTPS and passes the release health check
- The deployed revision and rollback steps are documented
- Azure subscription, resource group, region, plan, and budget have been
  approved by the resource owner

## Assumptions

- This repository's `my-app` directory is the React application root
- The target remains a static single-page React application
- GitHub is the source control and CI platform
- Azure Static Web Apps is the preferred service because the application
  only needs static hosting

## Open Decisions

- Which Azure subscription and resource group should own the site?
- Which Azure region and Static Web Apps plan are approved?
- Which branch should trigger production deployments?
- Should GitHub Pages remain a parallel deployment target?
- Is a custom domain required, and who controls its DNS?
- Who owns production access, deployment secrets, and rollback decisions?
