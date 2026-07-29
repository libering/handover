---
name: handover
description: Document persistent project state and debugging gotchas in workspace root. Use when concluding sessions, pausing tasks, handing off to another agent, or when prompted with handover, handoff, 記錄handover, or 寫handoverbook.
---

# Handover Checkpoint

## Overview
Serialize current project state to `<project_name>_handoverbook.md` directly inside the workspace root. Unlike OS-tmp handoffs, this ensures durable, version-controlled continuity across multiple agents and working days.

## When to Use
- Concluding a working session or development phase
- Onboarding a succeeding agent or human operator
- Documenting architectural trade-offs and unresolved debugging gotchas
- **When NOT to use**: For temporary context resets (use OS-tmp handoff) or short-term per-feature step checklists (use `task.md`)

## Quick start

Bootstrap or update `<project_name>_handoverbook.md` enforcing this exact schema:

```md
# [Project-Name] - Handover Book
**Last Updated**: YYYY-MM-DD | **Commit/Ref**: [SHA / Dirty]

### 1. System Readiness
- **Build/Tests**: [Passing | Failing | Unverified]
- **Active Blockers**: [Obstacle description or "None"]

### 2. Module Status
- [ ] **[Module A]**: [WIP concise status]
- [x] **[Module B]**: [Verified completion] (Ref: [file.ts:L40](file:///path/to/file.ts#L40))

### 3. Recent Gotchas
- **[Date - Title]**: [Symptom] → [Verified Root Cause] → [Resolution & Trade-off]

### 4. Next Action Guide
- **Suggested Skills**: `[skill-a]`, `[skill-b]` *(Recommended tools for succeeding agent)*
- [ ] **Immediate Step**: [Actionable next technical task or verification command]
```

## Workflows

1. **Deterministic Naming**: Sanitize `<project_name>` strictly to alphanumeric, `-`, and `_` to prevent path traversal injection. Always inherit any preexisting prefix found in root.
2. **Snapshot over Append**: Overwrite outdated sections iteratively. Preserve deep technical mechanics only for the 3 newest gotchas; compress older items into 1-line historical references.
3. **Data Sanitization**: Never write API keys, passwords, tokens, raw stack traces, or PII into this document. Summarize architectural phenomena safely for Git compliance.
