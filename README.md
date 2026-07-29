# Handover Skill

This directory contains the `handover` skill, which provides persistent, workspace-scoped state checkpointing across development sessions and agents.

## Relationship with Matt Pocock's `handoff`

The `handover` skill was originally designed as a **complementary alternative** to [Matt Pocock's handoff skill](https://github.com/mattpocock/skills/blob/main/skills/productivity/handoff/SKILL.md), forming a **Tiered Memory Architecture**:

1. **`handoff` (Ephemeral Layer)**:
   - Writes to the OS temporary directory (`/tmp/` or `%Temp%`).
   - Best for rapid, single-session compaction when switching agents immediately.
   - **Weakness**: Lacks project-specific naming and disappears upon OS reboot. Prone to cross-project collision if run in multiple workspaces.

2. **`handover` (Persistent Layer)**:
   - Writes directly to `<project_name>_handoverbook.md` inside the active workspace root.
   - Best for concluding a working day, logging non-obvious debugging gotchas, and transferring structural state across long timeframes.
   - **Strengths**: 
     - **Deterministic Naming**: The `<project_name>` prefix guarantees isolation across multiple concurrent projects.
     - **Durability**: Checked into version control alongside the code, maintaining a permanent project audit log.
     - **Security-First**: Strictly forbids logging API keys or raw credentials to prevent Git leaks.
     - **Suggested Skills Pre-loading**: Incorporates Matt Pocock's concept of suggesting skills for the next agent, bridging the gap between persistent state and rapid cold-starts.

By using both skills appropriately, developers achieve clean, temporary handoffs during intense micro-tasks while securing major milestone checkpoints securely inside the project repository.
