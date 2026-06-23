# specialized-dev

A Claude Code skill that turns Claude into a self-improving specialized software engineer for any codebase.

## The idea

Claude Code is powerful, but it forgets everything at the end of every session. Each time you start a new conversation, it rediscovers the same architecture, re-reads the same files, re-traces the same call chains. That lost context is expensive — and it compounds over time.

**specialized-dev fixes that.**

It gives Claude a persistent, personal memory of your codebase that grows with every session. Over time, Claude stops being a generic engineer who needs onboarding and starts behaving like a senior engineer who has been on the project for months — one who knows where things live, remembers past bugs, and can navigate the codebase with confidence.

## Install

This skill works at the **project level**. Set it up in whichever project you want Claude to build memory for. Repeat for each project independently.

**Step 1 — Add the skill to your project's CLAUDE.md**

If your project already has a `CLAUDE.md`, append the contents of this repo's `CLAUDE.md` to the end of it. If it does not have one yet, copy it directly:

```bash
cat CLAUDE.md >> your-project/CLAUDE.md
```

**Step 2 — Copy the `.specialized-developer` folder into your project root**

```bash
cp -r .specialized-developer your-project/
```

Your project should now look like this:

```
your-project/
├── CLAUDE.md                          ← skill instructions loaded by Claude Code
├── .specialized-developer/                  ← skill folder (sits alongside your project files)
│   ├── SKILL.md                       ← agent behaviour definition
│   └── memory/                        ← knowledge base, grows automatically
│       ├── architecture.md
│       ├── domain-map.md
│       └── issue-history.md
├── src/                               ← your project files
├── tests/
└── ...
```

**Step 3 — Add memory to your .gitignore**

By default, memory is personal and not shared with the team:

```bash
echo ".specialized-developer/memory/" >> your-project/.gitignore
echo ".specialized-developer/sessions/" >> your-project/.gitignore
```

That is it. Open Claude Code in your project and start working.

---

**Optional — Share memory across the team**

If you want the whole team to benefit from shared knowledge, remove the `.gitignore` entries above and commit the memory files to git. This way every team member's Claude builds on the same accumulated knowledge — past bugs, discovered patterns, known fragile areas — and the memory improves at the team level rather than the individual level.

You can also rename `.specialized-developer` to `specialized-dev` (without the dot) if you prefer it to be visible in your file explorer rather than hidden.

---

## Usage

Just describe your issue naturally in Claude Code:

```
Ticket-1234 - activate card - wrong message shown
```

or

```
the payment webhook is not firing on retry
```

That is it. Claude reads memory automatically before starting, writes a brief acknowledgment of what it already knows about the relevant area, investigates and fixes the issue, and updates memory throughout the session. No commands, no setup per session.

## How memory works

Memory is stored in three files under `.specialized-developer/memory/`:

| File | What it stores |
|---|---|
| `architecture.md` | Tech stack, module structure, naming conventions, key patterns, important files |
| `domain-map.md` | Per-module knowledge with confidence levels, known fragile areas, last touched |
| `issue-history.md` | Past issues, root causes, files changed, fix patterns applied |

Claude reads these files at the start of every session and writes a brief acknowledgment of what it already knows that is relevant to the current task — proving the memory was actually used, not skipped. It writes to the memory files automatically throughout the session at natural discovery moments — when it first understands a module, identifies a root cause, finds an unexpected dependency, or recognises a recurring pattern.

It does not write after every file read. Only at genuine insight moments.

A session log is also written to `.specialized-developer/sessions/` at the end of each session: a structured record of what was investigated, what was found, and what was learned.

## Early sessions

If memory files are empty, that is expected. The first session or two will be slower as Claude orients itself. It will perform a quick stack discovery pass before starting work, write initial findings to `architecture.md`, and build from there. By the third or fourth session on a module, Claude will navigate it directly.
