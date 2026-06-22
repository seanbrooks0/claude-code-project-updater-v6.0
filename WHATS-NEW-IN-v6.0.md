# What's New in v6.0 (Updater context)

**BLUF:** The Updater brings any existing Claude Code project up to the same verified June-2026 standard the Creator ships — correcting stale facts and adding the five new capabilities — surgically, with backups, and without touching product code.

## What "v6.0 standard" means
- **Models:** main `claude-opus-4-8` · subagents `claude-sonnet-4-6` · explorer/historian `claude-haiku-4-5-20251001`. Fable 5 optional/unstable.
- **Platform:** Claude Code v2.1.185+, 1M context GA.
- **Rules:** `globs:` (never `paths:` — buggy).
- **Terminology:** checkpoint / `/rewind` (no "save state").
- **Permissions:** default · acceptEdits · plan · dontAsk · bypassPermissions · auto.
- **Telemetry:** OTEL via `CLAUDE_CODE_ENABLE_TELEMETRY=1`.

## The five capabilities CCPU adds if missing
1. **Gap-analyzer** (skill + agent, propose-then-confirm).
2. **Live HTML dashboard** (Stop hook reads plan.md → dashboard/index.html).
3. **OpenTelemetry telemetry** (lightweight or full Docker stack).
4. **Continuous self-learning loop** (capture→reflect→promote→consolidate, historian-owned).
5. **Graduated permission strategy** (permission-strategy.md + goal-loop).

## Corrections it hunts
Stale model strings, `paths:`→`globs:`, `CLAUDE_CODE_FORK_SUBAGENT` removal, `/output-style` removal, "save state"→`/rewind`, "Dreaming"→`/consolidate`, compaction override shell-export. See `MIGRATION-MATRIX-v5-to-v6.md` and `reference/v6-corrections-checklist.md`.

## What it will NOT do
Touch product code, schema, migrations, product tests, business logic, secrets, or `.git` internals. Those are flagged as recommendations only.
