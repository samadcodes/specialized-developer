# Claude Code Configuration

This project uses the **specialized-developer** agent — a self-improving specialized engineer skill for Claude Code.

## Memory

At the start of every session, before doing any work, read these three files silently:

- `.specialized-developer/memory/architecture.md`
- `.specialized-developer/memory/domain-map.md`
- `.specialized-developer/memory/issue-history.md`

Use whatever is in these files to inform where to start. If a file is empty or missing, that is fine — it means this is an early session and memory will be built as work happens. Do not treat empty memory as an error.

## Skill

@.specialized-developer/SKILL.md
