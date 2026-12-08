---
name: handover
description: >-
  Distill completed milestone lessons into (Track A) concise AI guardrails in
  AGENTS.md/GOTCHAS.md and (Track B) a human-digestible reflection note in
  docs/decisions/ or the user's chosen Markdown location. Use ONLY when a
  milestone or stage is complete, or when explicitly prompted with /handover,
  or stage postmortem. NEVER use for mid-task pauses or temporary session
  switches (use ephemeral /handoff instead).
disable-model-invocation: true
---

# Handover — Dual-Track Milestone Reflection & Guardrail Router

## Hard Rules

1. **NEVER create or append to monolithic `*handoverbook*.md` logs.**
2. **NEVER record volatile state** (test pass counts, build status, `%` progress, directory trees, short-term TODOs) or secrets, tokens, or PII.
3. **Respect size caps before editing:** deduplicate, merge, or prune stale entries instead of letting `AGENTS.md` (`<= 120` lines) or `GOTCHAS.md` (`<= 150` lines / `<= 20` entries) grow unbounded.
4. **Keep repository notes portable:** cite repo-relative paths, symbols, or commit SHAs instead of machine-specific paths.

## Workflow

1. **Track A — Repo-Local AI Guardrails ("Do Not Break What Works")** *(code repositories only)*:
   - Update `<repo>/AGENTS.md` (`<= 120` lines) only when the milestone established permanent invariants or repo-wide conventions.
   - Update `<repo>/GOTCHAS.md` (`<= 150` lines / `<= 20` entries) for verified, reproducible debugging traps (`Symptom -> Root Cause -> Fix -> Ref`). Deduplicate by topic/title before adding.
2. **Track B — Human Milestone Reflection Note**:
   - Write a standalone note to `docs/decisions/YYYY-MM-DD-<slug>.md` (or the repository's configured notes/ADR path; if the user keeps an external Markdown vault/hub specified in repo rules, route there).
   - Capture context, reasoning, key trade-offs, and pointers to commits, specs, or ADRs for human review.

## Templates & Migration

See [references/templates.md](references/templates.md) for the `GOTCHAS.md` entry schema, reflection note frontmatter, and legacy `*handoverbook*.md` migration steps.
