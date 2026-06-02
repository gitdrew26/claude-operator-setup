# Claude Operator Setup

How to configure Claude Code as your personal AI operator — not just a chat tool.

This is the setup that replaces what agencies charge $3k-10k/month for.

---

## What This Does

Turns Claude Code into a system that:
- Knows who you are and how you work
- Remembers decisions across sessions
- Executes tasks without needing constant direction
- Routes work to the right tools automatically

---

## Files

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Your operator system prompt — tells Claude who you are, what you're building, and how to behave |
| `memory/MEMORY.md` | Memory index — Claude reads this at the start of every session |
| `memory/examples/` | Example memory files to get you started |
| `hooks/` | Automation hooks that fire on Claude Code events |

---

## Installation

1. Copy `CLAUDE.md` to `~/.claude/CLAUDE.md`
2. Copy `memory/` to `~/.claude/projects/<your-project>/memory/`
3. Customize everything to your situation
4. Open Claude Code and test with: "Read your memory files and catch up"

---

## The CLAUDE.md Template

The included `CLAUDE.md` is a blank template with all the sections you need:

- **Who you are** — role, business, goals
- **How to communicate** — tone, format, what to skip
- **Your tools** — what platforms and software you use
- **Your businesses** — what you're building and why
- **Non-negotiables** — rules Claude must never break
- **Daily rhythm** — when you work and what to have ready

Fill in each section honestly. The more specific you are, the better Claude performs.

---

## The Memory System

Claude stores facts between sessions in `/memory/`. Types of memory:

| Type | What It Stores |
|------|---------------|
| `user` | Your role, expertise, preferences |
| `feedback` | What worked, what to never do again |
| `project` | Active goals, deadlines, decisions |
| `reference` | Where to find things (tools, docs, dashboards) |

---

## Quick Test

After setup, ask Claude:
```
"What do you know about me and what I'm working on?"
```

If it gives you a specific, accurate answer — the system is working.

---

## Part of the Faceless AI Toolkit

[→ See the full toolkit](https://github.com/gitdrew26/faceless-ai-toolkit)
