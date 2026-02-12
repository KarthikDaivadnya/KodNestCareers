# KodNestCareers Monorepo (Scaffold)

This repository is a local-first modular monolith with worker processes for KodNestCareers. This README describes the basic structure and local development setup.

## Structure

- apps: application entrypoints (web, worker)
- packages: shared modules, db, ai gateway, config, events, shared utilities
- infra: docker and scripts for local infrastructure
- docs: product, architecture, runbooks, testing

## Local development (planned)

1. Install pnpm and Docker.
2. Install dependencies:
   - pnpm install
3. Start local infrastructure:
   - pnpm docker:up:local
4. Run apps (to be implemented):
   - pnpm dev

Further details will be added as features are implemented.
