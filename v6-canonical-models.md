# v6.0 Canonical Models (verified June 2026)

| Role | Model | String | Notes |
|---|---|---|---|
| Main session | Claude Opus 4.8 | `claude-opus-4-8` | Flagship; `effort` defaults high |
| Subagents / executors | Claude Sonnet 4.6 | `claude-sonnet-4-6` | 1M context, 64K output |
| Explorer / historian | Claude Haiku 4.5 | `claude-haiku-4-5-20251001` | Fast/cheap, 200K context |
| Fallbacks | Opus 4.7 / 4.6 | `claude-opus-4-7` / `claude-opus-4-6` | Still callable; stability over newest |
| Mythos tier (optional) | Claude Fable 5 | `claude-fable-5` | DO NOT hard-depend — availability unstable (export-control suspension reported) |

## Replace on sight
- `claude-opus-4-7` / `claude-opus-4-6` as **main** → `claude-opus-4-8`
- Opus on executor subagents → Sonnet 4.6 (cost)
- Any model string older than the above → bump

## Env
- `CLAUDE_CODE_SUBAGENT_MODEL=claude-sonnet-4-6` caps subagent spend (keep).
