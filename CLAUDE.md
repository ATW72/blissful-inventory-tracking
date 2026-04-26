# Blissful Inventory Tracking — Claude Code Instructions

## Session Start (do this immediately, every session, without being asked)
1. Call `mcp__open-brain__thought_stats` and summarize results for the user
2. Read all memory files listed in `/home/anwillia/.claude/projects/-home-anwillia-Documents-git-Asima/memory/MEMORY.md`

## Session End (do this automatically, without asking)
- Capture any key decisions, insights, or changes to open-brain via `mcp__open-brain__capture_thought`
- Update memory files if anything new was learned about the user, project, or workflow

## Confirmation Rules
**Always ask before executing the following:**
- Any `git` commands that write to the repo (commit, push, etc.)
- Any command that modifies the production database or external services
- Any destructive or irreversible operation
- `vercel --prod` deploys — wait for explicit user instruction, never auto-deploy

When in doubt, ask first.

## After completing any feature or fix
1. Commit to git with a descriptive message
2. Push to remote
3. **Wait for user to say "deploy"** before running `npx vercel --prod` — do NOT deploy automatically

## Stack
- Next.js (App Router, TypeScript) — package name: blissful-rentals
- Vercel for hosting
