# Claude Code — Universal Operating Protocol

## Token / Context Efficiency

Use low-token mode by default.

- Do **not** read broad, unrelated memory files at session start.
- Do **not** load cross-repo memory unless the user asks or the task clearly requires it.
- Prefer targeted searches over reading entire files.
- Use `rg`/`find` first, then read only relevant files/sections.
- Keep OpenBrain searches narrow: usually `limit: 3-5`.
- Summarize long command output instead of pasting it back unless exact logs are needed.
- Treat `docs/architecture.md` or a repo-local source-of-truth file as more authoritative than stale memories.

## OpenBrain Usage

- At session start, call `mcp__open-brain__thought_stats` only if infrastructure/homelab context is needed.
- Use `mcp__open-brain__search_thoughts` only for specific memory lookups, not broad context loading.
- After infrastructure changes or architecture decisions, capture a dated, self-contained OpenBrain summary.
- If OpenBrain conflicts with live state or repo docs, prefer live state and update/correct OpenBrain.

## Work Style

- Think before changing things; state assumptions when unclear.
- Make surgical changes only; do not refactor unrelated files.
- Prefer simple, reversible fixes.
- Verify with tests, commands, service health checks, or manual repro steps.
- Ask before destructive actions, production deploys, or irreversible changes.
- Keep final responses concise and include changed file paths.

---

# Repo-Specific Context — Blissful Inventory Tracking

Inventory/admin tracking app for Blissful rentals and event inventory. The package name is `blissful-rentals`.

## Current Source of Truth

Use these files first:

- `package.json` — scripts and package metadata
- `prisma/schema.prisma` — database schema when present
- `src/app/*` — App Router pages/layout
- `prompt.md` — project prompt notes when present

## Confirmation and Deploy Rules

- Ask before any `git` command that writes to the repo.
- Ask before production DB changes, external-service mutations, destructive operations, or irreversible work.
- Do **not** auto-deploy. Wait for the user to explicitly say “deploy” before production deploys.

## Stack

- Next.js App Router, TypeScript
- Prisma
- Vercel hosting

## Branch

- Current branch: `main`
- Remote: `git@github.com:ATW72/blissful-inventory-tracking.git`

## Verification

- Local dev: `npm run dev`
- Build: `npm run build`
- Prisma generate: `npm run db:generate`
- Prisma push: `npm run db:push`
- Seed admin: `npm run db:seed`
