# v6.0 Canonical Hooks (verified June 2026)

## Real hook events (partial, 30+ exist)
SessionStart · Setup · SessionEnd · UserPromptSubmit · Stop · StopFailure · PreToolUse · PostToolUse · PostToolUseFailure · PreCompact · PostCompact · SubagentStart · SubagentStop · TaskCreated · TaskCompleted · PermissionDenied · FileChanged · CwdChanged · Notification · Elicitation · TeammateIdle

## Handler types
`command` · `http` · `mcp_tool` · `prompt` · `agent`

## Key facts
- Stop/SubagentStop can return `hookSpecificOutput.additionalContext` to feed Claude and continue the turn.
- Set `"async": true` for non-blocking hooks (e.g., dashboard/telemetry).
- Output >50K chars is saved to disk.
- PostToolUse/PostToolUseFailure carry `duration_ms`.

## Canonical universal hook set (8)
1. SessionStart → session-start.sh (1% Rule + load learnings)
2. Stop → stop-quality-gate.sh (+ build-dashboard.sh + update-telemetry.sh, async)
3. StopFailure → stop-failure-capture.sh
4. PreCompact → pre-compact.sh
5. PostCompact → post-compact.sh
6. PostToolUse (Write|Edit) → format-on-save.sh
7. PermissionDenied → permission-denied-log.sh

## Replace on sight
- Frameworks listing only ~7 events as "the hooks" → note the fuller set is available.
- Missing build-dashboard.sh / update-telemetry.sh on Stop → add (async).
