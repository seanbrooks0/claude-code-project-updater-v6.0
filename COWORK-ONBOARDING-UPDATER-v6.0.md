# Cowork Onboarding — CCPU v6.0

How to run the Updater in Claude Cowork.

## BLUF
Cowork reads your existing project folder + this Updater package, produces a categorized upgrade report, and — with your approval per category — applies the changes surgically to the operating layer only.

## Setup
1. **Place this folder** on your Desktop.
2. **Start a Cowork session.** Attach BOTH:
   - your existing project folder (the one to upgrade), and
   - `claude-code-project-updater-v6.0/` (this package).
3. **Prime it:**
   > "Use `UPDATER-SYSTEM-PROMPT-v6.0.md` as your operating instructions. Read everything in `reference/` first. Then scan my project at [path] and run the v6.0 upgrade. Do NOT touch product code — flag those as recommendations."
4. **Review the report.** It comes back categorized 🔴🟠🟡🟢. Tell it which categories to apply.
5. **Approve the backup**, then let it apply and verify.

## Why Cowork is a good fit
- It can read your whole repo to inventory the current operating layer.
- It writes the upgraded files to disk directly.
- It respects the hard boundary: framework files only, product code flagged.

## Safety reminders to give it
- "Back up `.claude` and `CLAUDE.md` before any edit."
- "Show me the diff for anything hand-tuned before overwriting."
- "Anything about my app's source/schema/logic — recommend, don't change."

## After the upgrade
```bash
cd your-project
chmod +x .claude/hooks/*.sh
claude
/status
/dashboard
/gap-check "an out-of-scope task"   # confirm gap-analyzer installed
```
