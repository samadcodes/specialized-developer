# specialized-developer

A Claude Code skill that turns Claude into a self-improving specialized software engineer for any codebase.

## The idea

Claude Code is powerful, but it forgets everything at the end of every session. Each time you start a new conversation, it rediscovers the same architecture, re-reads the same files, re-traces the same call chains. That lost context is expensive — and it compounds over time.

**specialized-developer fixes that.**

It gives Claude a persistent, personal memory of your codebase that grows with every session. Over time, Claude stops being a generic engineer who needs onboarding and starts behaving like a senior engineer who has been on the project for months — one who knows where things live, remembers past bugs, and can navigate the codebase with confidence.

The memory is yours. It lives in your project, is gitignored by default, and builds automatically as Claude works.

## Install

```bash
# Clone the repo
git clone https://github.com/your-org/specialized-developer.git

# Copy the agent files into your project root
cp -r specialized-developer/.specialized-developer your-project/
cp specialized-developer/CLAUDE.md your-project/

# Add the gitignore entries to your project's .gitignore
echo ".specialized-developer/memory/" >> your-project/.gitignore
echo ".specialized-developer/sessions/" >> your-project/.gitignore
```

That's it. The `.specialized-developer/SKILL.md` file is tracked by your project's git — it defines the agent behavior. The `memory/` and `sessions/` directories are gitignored — they are yours alone.

## Usage

Just describe your issue naturally in Claude Code:
```
TICKET-1234 - activate card - wrong message shown
```

or
```
the payment webhook is not firing on retry
```

That's it. The agent reads memory automatically before starting, investigates and fixes the issue, and updates memory throughout the session. No commands, no setup per session.

## How memory works

Memory is stored in three files under `.specialized-developer/memory/`:

| File | What it stores |
|---|---|
| `architecture.md` | Tech stack, module structure, naming conventions, key patterns, important files |
| `domain-map.md` | Per-module knowledge with confidence levels, known fragile areas, last touched |
| `issue-history.md` | Past issues, root causes, files changed, fix patterns applied |

Claude reads these files silently at the start of every session and uses them to inform where to start looking. It writes to them automatically throughout the session at natural discovery moments — when it first understands a module, identifies a root cause, finds an unexpected dependency, or recognizes a recurring pattern.

It does not write after every file read. Only at genuine insight moments.

A session log is also written to `.specialized-developer/sessions/` at the end of each session: a structured record of what was investigated, what was found, and what was learned.

## Memory is personal

The `memory/` and `sessions/` directories are gitignored. This is intentional.

Each developer on your team builds their own specialized knowledge of the codebase through their own sessions. Memory is not shared — it reflects the issues you personally worked on, the modules you personally explored, and the patterns you personally discovered.

If you want to share knowledge, document it the normal way: in code comments, wikis, or ADRs. Memory is a tool for accelerating your own work, not a substitute for team documentation.

## Early sessions

If memory files are empty, that is expected. The first session or two will be slower as Claude orients itself. It will perform a quick stack discovery pass before starting work, write initial findings to `architecture.md`, and build from there. By the third or fourth session on a module, Claude will navigate it directly.

## Project structure

```
.specialized-developer/
├── SKILL.md          # Agent behavior definition (tracked in git)
└── memory/           # Personal knowledge base (gitignored)
    ├── architecture.md
    ├── domain-map.md
    └── issue-history.md
```
