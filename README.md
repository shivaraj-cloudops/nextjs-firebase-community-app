# Discussion Web App — Next.js Containerization Reference

![Type: Application/container reference](https://img.shields.io/badge/Type-Application%2Fcontainer%20reference-305B82?style=flat-square) ![Stack: Next.js](https://img.shields.io/badge/Stack-Next.js-475569?style=flat-square) ![Stack: TypeScript](https://img.shields.io/badge/Stack-TypeScript-475569?style=flat-square) ![Stack: Firebase](https://img.shields.io/badge/Stack-Firebase-475569?style=flat-square) ![Stack: Docker](https://img.shields.io/badge/Stack-Docker-475569?style=flat-square)

> A Next.js discussion application with TypeScript, Firebase-related code, UI components and a Dockerfile. Intended as a reference for packaging a web application.

## Why this repository exists

Shows how a web frontend can be built and placed in a container before adding environment-specific service and ingress configuration.

## Technology stack

- Next.js
- TypeScript
- Firebase
- Docker

## Repository guide

| File or directory | What it contains |
| :--- | :--- |
| [`src`](src) | Application pages and components |
| [`package.json`](package.json) | Package scripts |
| [`Dockerfile`](Dockerfile) | Container definition |
| [`functions`](functions) | Firebase Functions project |
| [`firebase.json`](firebase.json) | Firebase configuration |

## Getting started

Inspect dependencies and Firebase setup first. Use a compatible Node.js runtime and configure only your own test Firebase project.

```bash
npm ci
npm run dev
```

The development server uses port 3000. The Dockerfile also exposes port 3000; it uses an old Node image and development startup, so modernize it before deploying.

Kubernetes deployment, service and ingress manifests are not present in this checkout. Create and validate your own manifests rather than following older commands referring to missing files.

## Status & limitations

Historical upstream application fork; not an original social-platform product or verified live Kubernetes deployment. Runtime validation and dependency updates remain pending.

## Attribution

Restored public fork of [reddit-clone-k8s-ingress](https://github.com/shivarajkonnur45/reddit-clone-k8s-ingress). Original commit history, upstream contributors, and any existing license remain intact. This README summarizes the checked-out materials; it does not claim sole authorship or production deployment.

The original README references [the upstream tutorial repository](https://github.com/LondheShubham153/reddit-clone-k8s-ingress). The earlier deployment instructions are available in commit history.

---

[Repository directory and engineering profile](https://github.com/shivarajknr1997-hub)
