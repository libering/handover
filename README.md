# handover-skill

A zero-dependency milestone reflection skill for AI coding agents (**Claude Code**, **Codex**, **Antigravity**, **Kiro**, **Cursor**, **OpenCode**).

## Why Split Half-Lives?

Monolithic `handoverbook.md` files rot because they mix information with completely different lifespans into one ever-growing log: session TODOs, build status, permanent debugging traps, and narrative design notes.

`handover-skill` keeps mid-task switching separate and splits completed milestone output into two capped tracks:

| Situation | Tool | Destination | Lifespan |
| :--- | :--- | :--- | :--- |
| Mid-task pause or agent switch | Upstream [`/handoff`](https://github.com/mattpocock/skills/tree/main/skills/productivity/handoff) | OS temp file | Hours–days (ephemeral) |
| Completed milestone — AI guardrails | **`/handover` (Track A)** | `<repo>/AGENTS.md` (`<= 120L`), `<repo>/GOTCHAS.md` (`<= 150L`) | Months–permanent (repo-local) |
| Completed milestone — Human context | **`/handover` (Track B)** | `docs/decisions/YYYY-MM-DD-<slug>.md` *(or custom Markdown path)* | Long-term archive |

## Installation

### Via skills.sh (recommended once published)

```bash
npx skills@latest add libering/handover
```

### Manual Copy (Any Agent Harness)

Copy `SKILL.md` and `references/` into your agent's skill directory (`handover/`):

- **Shared Agents standard**: `~/.agents/skills/handover/`
- **Claude Code**: `~/.claude/skills/handover/`
- **Codex CLI**: `~/.codex/skills/handover/`
- **Antigravity**: `~/.gemini/config/skills/handover/`
- **Kiro IDE**: `~/.kiro/skills/handover/`

Pair it with Matt Pocock's upstream `/handoff` (`npx skills@latest add mattpocock/skills --skill=handoff`) for temporary context switches.

## Customizing Track B (Optional)

By default, Track B writes narrative milestone notes to `docs/decisions/YYYY-MM-DD-<slug>.md`. To route notes to a personal Obsidian vault, external repo, or custom CLI instead, declare the destination in your repository or user `AGENTS.md`—the skill itself stays dependency-free.

## Templates

See [references/templates.md](references/templates.md) for `GOTCHAS.md`, milestone reflection frontmatter, and legacy `*handoverbook*.md` migration steps.

## License

MIT
