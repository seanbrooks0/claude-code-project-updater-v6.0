# v6.0 Canonical Permissions (verified June 2026)

## Modes (full set)
`default` · `acceptEdits` · `plan` · `dontAsk` · `bypassPermissions` (== `--dangerously-skip-permissions`) · `auto` (classifier-gated research preview)

## Set via
`permissions.defaultMode` (settings.json) · `--permission-mode` · Shift+Tab

## Graduated strategy
| Context | Mode |
|---|---|
| Phase 0 planning; deploys; migrations; prod; money/secrets | plan / default (ask) |
| Low-risk build in worktree/sandbox, no secrets | acceptEdits / auto |
| Cheap reversible isolated batch, git-checkpointed | bypassPermissions |

## Hard rules
- Deny rules + `rm -rf /`-class circuit-breakers always win, even under bypass.
- Subagents INHERIT parent bypass/acceptEdits/auto; they cannot escalate beyond it, and bypass propagates down.
- `git commit` before any bypass phase.
- Prefer `auto` over blanket bypass.
- Admins can disable via `disableBypassPermissionsMode` / `disableAutoMode`.

## Replace on sight
- Any "always bypass" / blanket `--dangerously-skip-permissions` default → graduate by risk.
- Missing deny rules for `.env`, `.git`, `.claude/settings.json` → add.
