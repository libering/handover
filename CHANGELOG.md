# Changelog

All notable changes to the `handover` skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-07-29
### Added
- Initial release of the V5 `handover` skill.
- Introduced persistent workspace-level checkpointing for multi-agent workflows.
- Implemented deterministic `<project_name>` naming resolution to prevent cross-project context collision.
- Added strict security rule (via `cc-skill-security-review`) preventing secrets, PII, and raw logs from being recorded.
- Integrated Matt Pocock's `Suggested Skills` pre-loading mechanism for subsequent agent cold-starts.
- Added `README.md` defining the Tiered Memory Architecture (Ephemeral `handoff` vs Persistent `handover`).
