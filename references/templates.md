# Templates & Legacy Migration

## 1. Track A — `GOTCHAS.md` Entry Format

Keep `<repo>/GOTCHAS.md` within `<= 150` lines and `<= 20` entries. Record only verified, reproducible traps that would otherwise cause a future agent or engineer to break working code:

```markdown
### [<Title>]
- **Symptom**: <Observable failure, error message, or edge case>
- **Root Cause**: <Verified mechanism behind the failure>
- **Fix**: <Invariant or exact pattern that resolved it>
- **Ref**: `<relative/path/to/file#L10-L25>` or `<commit-sha>`
```

Before appending a new entry:
1. Check existing headings and merge if the trap updates an already-documented topic.
2. Prune entries whose underlying code or dependency has been removed if approaching the cap.

## 2. Track B — Milestone Reflection Note Format

Default path: `docs/decisions/YYYY-MM-DD-<slug>.md` (unless the repo specifies another `docs/` or external Markdown location):

```markdown
---
date: YYYY-MM-DD
project: <repo-or-project-name>
tags: [milestone, architecture]
summary: <One-line summary of the outcome and main trade-off.>
---

# <Milestone Title>

## Context & Reasoning
- Why this change or architecture choice was made.

## Key Trade-offs
- Option chosen vs. alternatives rejected and why.

## References
- Commits / PRs / specs / ADR paths (repo-relative).
```

## 3. Migrating an Existing `*handoverbook*.md`

When cleaning up legacy single-file handover logs:
1. Move permanent repo rules into `AGENTS.md` (`<= 120` lines) and verified traps into `GOTCHAS.md` (`<= 150` lines).
2. Summarize high-level architectural context and rejected alternatives into a dated note in `docs/decisions/`.
3. Discard volatile TODOs, outdated percentages, and raw test output logs, then delete or archive the legacy `*handoverbook*.md` file.
