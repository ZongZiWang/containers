# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains Docker container configurations for the Terragon platform. The containers are used to provide isolated development and execution environments.

## Key Files

| File                 | Purpose                                              |
| -------------------- | ---------------------------------------------------- |
| `default.Dockerfile` | Production container based on Ubuntu 24.04           |
| `test.Dockerfile`    | Lightweight test container based on Node.js Alpine   |
| `package.json`       | Package metadata (uses pnpm as package manager)      |

## Container Details

### default.Dockerfile (Production)
- **Base**: Ubuntu 24.04
- **Included Tools**: Node.js 22, Python 3, PHP/Composer, Rust/Cargo, Bun, Docker CLI, GitHub CLI, ripgrep, jq, uv
- **CLI Tools**: claude-code, gemini-cli, codex

### test.Dockerfile (Testing)
- **Base**: Node.js 20 Alpine (minimal size)
- **Included Tools**: bash, git, GitHub CLI
- **Purpose**: Lightweight container for unit tests

## CI/CD Workflows

- **docker-build.yml**: Builds both Dockerfiles and reports image sizes on push/PR to main
- **publish-container.yml**: Publishes test container to GitHub Container Registry (ghcr.io)

## Development Commands

```bash
# Build production container
docker build -f default.Dockerfile -t terragon-default .

# Build test container
docker build -f test.Dockerfile -t terragon-test .

# Check image sizes
docker images terragon-default --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"
docker images terragon-test --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"
```

## Package Manager

This repository uses **pnpm** (v10.8.1) as the package manager.
