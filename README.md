# skill_neat_up

A personal fork of [khazix-skills / neat-freak](https://github.com/KKKKhazix/khazix-skills/tree/main/neat-freak) — an end-of-session knowledge base synchronization skill for AI agents.

---

## What it does

After a working session, your project docs and agent memory often fall out of sync with what was actually built. Code changed seven times but docs are still in their original state. Memory says "using SQLite" but PostgreSQL was adopted three sessions ago. CLAUDE.md lists routes that don't match the actual API.

**This skill fixes that.** Run `/neat` or `整理一下` at the end of a session, and it will:

1. **Inventory** — scan all docs, memory files, and project markdown
2. **Identify changes** — figure out which files are affected by what happened in this session
3. **Actually edit files** — use Edit/Write tools to update docs, not just describe what would change
4. **Self-check** — verify nothing was missed (new API routes appear in both integration-guide and architecture, new env vars appear in both runbook and project root markdown, etc.)
5. **Summarize** — give you a clean change report

---

## Why it matters

In AI-assisted development, code is easy to rewrite but **docs and memory are the only bridge across sessions**. If memory has stale information, the next agent (Claude, Codex, or any other AI) will make decisions based on wrong premises. If `docs/` is missing or confusing, teammates and downstream developers waste time figuring out how the system works.

This skill keeps all three knowledge layers clean and current:

| Layer | Audience | What lives here |
|-------|----------|-----------------|
| Agent memory | The AI itself | Preferences, non-obvious facts, cross-project references |
| `CLAUDE.md` / `AGENTS.md` | Future AI in this project | Conventions, structure, red lines, env vars, route lists |
| `docs/` + `README.md` | Humans & external agents | Onboarding guides, architecture, runbooks, API reference |

---

## Trigger

- `/neat`
- `整理一下`

(Trigger list is intentionally minimal to avoid overlap with git-related phrases like "sync up" or "同步一下".)

---

## Customization roadmap

This is a personal fork with planned additions:

- [ ] Chinese-language change summary output
- [ ] Selective sync mode (memory-only or docs-only)
- [ ] Dry-run preview before applying changes
- [ ] Project-specific doc templates
- [ ] Cross-session consistency check (detect contradictory memories)

---

## Original

Forked from [khazix-skills / neat-freak](https://github.com/KKKKhazix/khazix-skills) by [@KKKKhazix](https://github.com/KKKKhazix).

The original is a **cross-platform skill** compatible with:
- Claude Code
- OpenAI Codex
- OpenCode
- OpenClaw
