# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Workspace Structure

This workspace (`openclawAntigravity`) contains two subprojects:

- **`openclaw/`** — The OpenClaw product: a TypeScript/Node.js multi-channel AI messaging gateway (Telegram, Discord, Slack, Signal, iMessage, WhatsApp web, and more). Full guidance is in `openclaw/CLAUDE.md`.
- **`openclawmimo/`** — Personal AI agent workspace for "Леночка" (Lenochka): an AI assistant with identity, memory, heartbeat, and skills. Not a software product — it's a configured agent runtime environment.

## `openclaw/` Quick Reference

See `openclaw/CLAUDE.md` for the complete guide. Key commands:

```bash
cd openclaw
pnpm install          # install deps
pnpm build            # type-check + build
pnpm check            # lint + format (local dev gate)
pnpm test             # run tests (vitest, forks pool)
pnpm test -- <path>   # run a single test file
pnpm tsgo             # TypeScript-only check
pnpm format:fix       # auto-fix formatting
pnpm openclaw ...     # run CLI in dev mode
```

- Node 22+ required; prefer Bun for script/dev execution.
- Package manager: `pnpm` (lockfile is `pnpm-lock.yaml`).
- Pre-commit hook: `prek install` to set up; `FAST_COMMIT=1` to skip during fast loops.

## `openclawmimo/` Overview

This is a stateful agent workspace, not a buildable project. Key files:

- `SOUL.md` / `IDENTITY.md` — agent personality definition
- `AGENTS.md` — session startup protocol and workspace rules
- `MEMORY.md` — long-term curated memory (main session only)
- `memory/YYYY-MM-DD.md` — daily session logs
- `HEARTBEAT.md` — checklist for periodic background checks
- `skills/` — tool integrations (`lenochka-crm`, `lenochka-memory`, `lenochka-response`)

No build step. Edits here are configuration and memory management for the agent.
