# KodNestCareers – Agent Instructions

This document provides guidance for AI agents working in this codebase.

## Project Overview

KodNestCareers is a local-first modular monolith with a Next.js web app and BullMQ worker process. It helps users track job applications, assess readiness, manage resumes, and receive notifications.

## Structure

- **apps/web**: Next.js app (UI + API routes)
- **apps/worker**: BullMQ workers (ingestion, relevance, readiness, resume, notifications, analytics)
- **packages/db**: Prisma schema and repositories
- **packages/modules**: Domain modules (auth-profile, job-tracker, readiness, resume, notifications, analytics)
- **packages/ai-gateway**: Free-model routing and fallback
- **packages/events**, **shared**, **config**: Cross-cutting concerns

## Conventions

- Use TypeScript strictly.
- Prefer ASCII in source files.
- Keep modules loosely coupled; use contracts for cross-boundary communication.
- Run `pnpm install` at root; use `pnpm -F <package> <script>` for package-specific commands.

## Key Paths

- API routes: `apps/web/src/app/api/v1/`
- Worker jobs: `apps/worker/src/jobs/`
- DB schema: `packages/db/prisma/schema.prisma`
- Shared types: `packages/shared/src/types/`
