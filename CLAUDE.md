# Claude Code Configuration

This project uses the **specialized-dev** agent — a self-improving specialized engineer skill for Claude Code.

## Memory

At the start of every session, before doing any work, read these three files:

- `.specialized-developer/memory/architecture.md`
- `.specialized-developer/memory/domain-map.md`
- `.specialized-developer/memory/issue-history.md`

After reading, write a brief context acknowledgment — 2-4 sentences stating what you already know that is relevant to the task. This proves memory was read and used, not skipped. See SKILL.md for the exact requirement and example.

Never ask the user for information that is already in the memory files. The memory exists precisely so the user does not have to repeat themselves across sessions.

If a file is empty or missing, that is fine — state this in the acknowledgment and proceed to stack discovery.

## Skill

@.specialized-developer/SKILL.md
