# AGENTS.md

## Goal
Turn this repo into a global news aggregation platform (MVP first, then iterate).

## Rules
- Never commit secrets. Keep .env local; maintain .env.example.
- Prefer small PRs (<300 lines diff when possible).
- Every PR must include verification steps (commands + expected results).

## Verification commands
- npm install
- npx svelte-kit sync
- npm run dev
- npm run build
