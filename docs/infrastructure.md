# Infrastructure Documentation

## Overview

Engineering Lab is a personal self-hosting environment used to explore Linux system administration, web hosting, deployment automation and application infrastructure.

The environment runs on a personal Linux server and provides access to multiple web applications through custom domains and subdomains.

## Infrastructure Architecture

```mermaid
flowchart TD
    U[Internet Users] -->|HTTPS| N[Nginx Reverse Proxy]

    subgraph Server[Personal Linux Server]
        N --> H[Engineering Lab Website]
        N --> B[BINNISH]
        N --> L[LabPDF]
        N --> P[Putzflow]

        P --> S[(SQLite)]
    end
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Linux | Server operating system |
| Nginx | Web server and reverse proxy |
| Docker | Containerization |
| systemd | Service and process management |
| HTTPS | Encrypted communication |
| DNS | Domain and subdomain management |
| GitHub Actions | Build and deployment automation |
| SSH | Remote server access and deployment |

## Hosted Applications

### Engineering Lab

Personal engineering website providing a central entry point to hosted applications and technical projects.

- Astro
- TypeScript
- GitHub Actions

URL: https://www.amjadalsayedali.de

### BINNISH

Self-hosted web application.

- Next.js
- Node.js
- Nginx

URL: https://binnish.amjadalsayedali.de

### LabPDF

Self-hosted browser-based PDF toolkit based on BentoPDF.

URL: https://pdf.amjadalsayedali.de

### Putzflow

Business application for cleaning schedules, employee management and time tracking.

- Node.js
- SQLite
- systemd

URL: https://putzflow.amjadalsayedali.de

## Networking

Nginx acts as a reverse proxy and routes incoming requests to the corresponding applications.

Custom domains and subdomains provide individual entry points to the hosted services.

HTTPS is used for encrypted public access.

## Deployment

The Engineering Lab website is built and deployed automatically using GitHub Actions.

For more information, see the [Deployment Documentation](deployment.md).

## Security

The public repository intentionally excludes sensitive infrastructure details.

Deployment credentials are managed using GitHub Actions Secrets.

SSH host verification is enabled in the deployment workflow.

Private keys, passwords and other sensitive credentials must not be committed to public repositories.

## Learning Objectives

- Linux system administration
- Self-hosting and application deployment
- Reverse proxy configuration
- Containerization
- DNS and HTTPS
- CI/CD automation
- Service and process management

## Scope

This repository contains the Engineering Lab website and its documentation.

The complete server configuration and the source code of all hosted applications are not included.