# Engineering Lab

My personal engineering website and central entry point to my technical projects and self-hosted applications.

**Live Website:** [www.amjadalsayedali.de](https://www.amjadalsayedali.de)

## Overview

Engineering Lab is a personal project focused on web development, self-hosting and IT infrastructure.

The website serves as a central platform for presenting my projects and providing access to applications running on my personal Linux server.

This repository contains the source code of the website.

## Technology Stack

### Website

- Astro
- TypeScript
- HTML
- CSS

### Hosting Infrastructure

- Linux
- Docker
- Nginx
- Reverse Proxy
- HTTPS
- Custom Domains and Subdomains

## Project Structure

```text
engineering-lab/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── public/
├── src/
│   ├── components/
│   ├── data/
│   ├── layouts/
│   ├── pages/
│   └── styles/
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

## Getting Started

### Prerequisites

- Node.js (>= 22.23.4)
- npm

### Installation

```bash
git clone https://github.com/amjadalsayedali/engineering-lab.git
cd engineering-lab
npm ci
```

### Local Development

```bash
npm run dev
```

The development server is available at:

http://localhost:4321

### Production Build

```bash
npm run build
```

### Preview

```bash
npm run preview
```

## Deployment

The website is hosted on my personal Linux infrastructure.

The repository includes a GitHub Actions deployment workflow.

Server-specific configurations and sensitive infrastructure details are not part of this public repository.

## Project Goals

- Gain practical experience with modern web development
- Explore self-hosting and Linux infrastructure
- Improve deployment and automation skills
- Document and showcase personal engineering projects

## Documentation

- [Infrastructure Architecture](docs/infrastructure.md)
- [CI/CD and Deployment](docs/deployment.md)
- [GitHub Actions Workflow](.github/workflows/deploy.yml)

## Author

**Amjad Alsayed Ali**

Computer Science Student at Heinrich Heine University Düsseldorf

- [GitHub](https://github.com/amjadalsayedali)
- [LinkedIn](https://www.linkedin.com/in/amjad-alsayed-ali)
- [Website](https://www.amjadalsayedali.de)