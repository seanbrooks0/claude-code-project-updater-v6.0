# Migration Matrix — v5.0 → v6.0

The exact before→after the Updater applies. Categorized by severity. Each is propose-then-confirm.

## 🔴 Critical
| Find | Replace | Why |
|---|---|---|
| `claude-opus-4-7` / `4-6` as main | `claude-opus-4-8` | Stale flagship |
| version floor `2.1.140` (or lower) | `2.1.185+` | Old floor |
| `paths:` in `.claude/rules/*` frontmatter | `globs:` | `paths:` is buggy (#17204/#16853/#21858) |
| `CLAUDE_CODE_FORK_SUBAGENT=1` | remove → `context: fork` in skill frontmatter | Unverified env var |
| `/output-style` command refs | `/config` or `outputStyle` settings key | Removed v2.1.91 |
| "save state" wording | "checkpoint" / `/rewind` | No such feature; auto-checkpointing via `/rewind` |
| "Dreaming"/`/dream` as native | `/consolidate` custom skill (labeled) | Not a native feature |

## 🟠 High (add if missing)
| Capability | File(s) added |
|---|---|
| Gap-analyzer | `.claude/skills/gap-analyzer/SKILL.md` + `.claude/agents/gap-analyzer.md` |
| Live dashboard | `.claude/hooks/build-dashboard.sh` + `dashboard/` + `/dashboard` skill |
| Telemetry | `.claude/hooks/update-telemetry.sh` + `telemetry/` + OTEL env in settings.json |
| Permission strategy | `.claude/rules/permission-strategy.md` |
| Self-learning loop | `.learnings/*` + reflect/consolidate skills + historian upkeep |
| Phase loops | `.claude/skills/goal-loop/SKILL.md` |

## 🟡 Medium
| Find | Replace |
|---|---|
| Opus on executor subagents | Sonnet 4.6 |
| Missing `CLAUDE_CODE_SUBAGENT_MODEL` | add `claude-sonnet-4-6` |
| Compaction override only in settings.json | also export in shell (#18264) |
| Missing `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | add `80` |

## 🟢 Low
| Find | Replace |
|---|---|
| CLAUDE.md > 200 lines | trim, move detail to `@refs` |
| Stale dates / version strings | refresh |

## Process guarantees
- Backup `.claude` + `CLAUDE.md` before editing.
- Per-category consent; per-item approval for irreversible changes.
- Hand-tuned sections diffed and confirmed before overwrite.
- Product code never touched — recommendations only.
