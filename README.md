# Claude Code Project Updater (CCPU) — v6.0

**BLUF:** Drop this folder on your Desktop, point Cowork/a Claude Project at it, and you have an expert that **surgically upgrades an existing Claude Code project's operating layer** to June-2026 v6.0 standards — correcting stale model strings, fixing buggy `paths:` rules, adding the gap-analyzer/dashboard/telemetry/permission-strategy — **without ever touching your product code.**

---

## What's in this folder

| File / folder | What it is |
|---|---|
| **`UPDATER-SYSTEM-PROMPT-v6.0.md`** | **The deliverable.** Paste into a Claude Project / give to Cowork. Turns Claude into the surgical upgrader. |
| `reference/` | The canonical v6.0 target state the updater migrates toward (models, hooks, permissions, corrections checklist). |
| `WHATS-NEW-IN-v6.0.md` | What v6.0 is, vs older frameworks. |
| `MIGRATION-MATRIX-v5-to-v6.md` | Exact before→after table the updater applies. |
| `COWORK-ONBOARDING-UPDATER-v6.0.md` | How to wire this into Cowork. |

---

## When to use CCPU vs CCPC
- **CCPU (this):** you already have a project (v5.0, older, or hand-rolled) and want it modernized **in place**.
- **CCPC (Creator):** you're starting a brand-new project from scratch.

---

## Quick start

1. **Put this folder on your Desktop.**
2. **Create a Claude Project** named "Project Updater v6.0".
3. **Paste `UPDATER-SYSTEM-PROMPT-v6.0.md`** into custom instructions.
4. **Add `reference/` as project knowledge** (the updater reads it before scanning).
5. **Start a chat, point it at your project:** *"Upgrade the project at `~/code/my-app` to v6.0."*

The updater runs: **Intake/guardrail → Scan → Gap-analyze → Propose-by-category → Backup → Apply → Verify → BLUF report.**

---

## The hard boundary (why this is safe)
CCPU only touches the **framework/operating layer**: `.claude/**`, `CLAUDE.md`, `.mcp.json`, `.learnings/**`, `telemetry/**`, `dashboard/**`, and framework `docs/`. It **never** modifies your application source, schema, migrations, product tests, or business logic. Anything product-related is **flagged as a recommendation** — never acted on. It backs up before editing and asks before applying each category.
