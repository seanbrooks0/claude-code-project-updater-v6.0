# v6.0 Corrections Checklist (hunt-and-fix)

Run through this against any existing project.

## 🔴 Critical (deprecated / fictional / broken)
- [ ] `claude-opus-4-7`/`4-6` as main → `claude-opus-4-8`
- [ ] Claude Code version floor < 2.1.185 → bump
- [ ] `paths:` in rules frontmatter → `globs:` (paths buggy #17204/#16853/#21858)
- [ ] `CLAUDE_CODE_FORK_SUBAGENT` → remove; use `context: fork`
- [ ] `/output-style` references → `/config` or `outputStyle` key (removed v2.1.91)
- [ ] "save state" language → "checkpoint" / `/rewind`
- [ ] "Dreaming"/`/dream` as native → relabel as custom `/consolidate` skill

## 🟠 High (missing v6.0 capabilities)
- [ ] gap-analyzer (skill + agent) present?
- [ ] live HTML dashboard (build-dashboard.sh + dashboard/) present?
- [ ] OTEL telemetry (CLAUDE_CODE_ENABLE_TELEMETRY=1 + stack) present?
- [ ] permission-strategy.md rule present?
- [ ] self-learning loop complete (capture→reflect→promote→consolidate)?
- [ ] phase loops (goal-loop skill) present?

## 🟡 Medium (cost / optimization)
- [ ] Opus on executor agents → Sonnet 4.6
- [ ] `CLAUDE_CODE_SUBAGENT_MODEL=claude-sonnet-4-6` set?
- [ ] `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=80` set (and exported in shell, #18264)?
- [ ] compaction override only in settings.json → also shell profile

## 🟢 Low (cosmetic / freshness)
- [ ] CLAUDE.md > 200 lines → trim, move detail to @refs
- [ ] Stale doc dates / version references
- [ ] Naming consistency

## Always verify live
Model strings @ platform.claude.com/docs/.../models/overview · features @ code.claude.com/docs/en/changelog. Mark `[verify]` anything unconfirmed.
