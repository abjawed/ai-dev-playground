
# NestJS Application - DevOps Pipeline

## Overview
CI/CD pipeline configuration for automated testing, building, and deploying NestJS applications using GitHub Actions.

## Prerequisites
- Node.js 18+
- Docker (optional)
- GitHub repository with Actions enabled

## Pipeline Stages

### 1. Trigger Events
- Push to `main` and `develop` branches
- Pull requests
- Manual workflow dispatch

### 2. Build Stage
```yaml
- Install dependencies: npm ci
- Lint code: npm run lint
- Build application: npm run build
```

### 3. Test Stage
```yaml
- Run unit tests: npm run test
- Run e2e tests: npm run test:e2e
- Generate coverage reports
```

### 4. Deploy Stage
- Build Docker image
- Push to container registry
- Deploy to staging/production environment

## GitHub Actions Workflow

Create `.github/workflows/cicd.yml`:

```yaml
name: NestJS CI/CD Pipeline

on:
    push:
        branches: [main, develop]
    pull_request:
        branches: [main]

jobs:
    build-and-test:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v3
            - uses: actions/setup-node@v3
                with:
                    node-version: '18'
            - run: npm ci
            - run: npm run lint
            - run: npm run build
            - run: npm run test
            - run: npm run test:e2e
```

## Environment Variables
Configure secrets in GitHub repository settings for sensitive data.
