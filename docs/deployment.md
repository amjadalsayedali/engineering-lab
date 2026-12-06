# Deployment Documentation

## Overview

The Engineering Lab website uses an automated build and deployment workflow implemented with GitHub Actions.

Changes pushed to the main branch trigger the workflow.

Manual execution is also supported through workflow_dispatch.

## Deployment Pipeline

```mermaid
flowchart TD
    A[Push to main] --> B[Checkout Repository]
    B --> C[Setup Node.js]
    C --> D[Install Dependencies]
    D --> E[Build Website]
    E --> F[Validate Build]
    F --> G[Package Release]
    G --> H[SSH Deployment]
    H --> I[Personal Linux Server]
```

## Build Process

The workflow performs the following steps:

1. Checks out the repository.
2. Configures the Node.js environment.
3. Installs dependencies using npm ci.
4. Builds the Astro website.
5. Validates the generated index.html file.
6. Packages the build output into a ZIP archive.
7. Transfers the release to the server over SSH.

## Deployment Configuration

| Component | Configuration |
|---|---|
| CI/CD Platform | GitHub Actions |
| Runner | Ubuntu |
| Package Manager | npm |
| Build Command | npm run build |
| Build Output | dist/ |
| Release Format | ZIP |
| Deployment Protocol | SSH |
| Authentication | SSH private key |
| Deployment Branch | main |

## Security Measures

The deployment workflow includes:

- GitHub Actions Secrets for SSH credentials
- Strict SSH host key verification
- SSH key-based authentication
- Restricted GitHub Actions permissions
- Temporary SSH credential files
- Automatic cleanup of temporary files
- Actions pinned to specific commit hashes
- Deployment concurrency control

## Required GitHub Secrets

| Secret | Purpose |
|---|---|
| DEPLOY_SSH_KEY | SSH private key used for deployment |
| DEPLOY_KNOWN_HOSTS | Trusted SSH server host keys |

Secret values are configured in GitHub and are not stored directly in the repository.

## Local Build

The production build can also be generated locally:

```bash
npm ci
npm run build
```

The generated static website is available in the dist/ directory.

## Workflow

The complete GitHub Actions workflow is available at:

[deploy.yml](../.github/workflows/deploy.yml)

Server-side deployment scripts and sensitive infrastructure configuration are not included in this repository.