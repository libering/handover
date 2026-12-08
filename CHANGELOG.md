# Changelog

All notable changes to `handover-skill` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2026-12-06

### Breaking Changes
- **Retired monolithic `*handoverbook*.md` files**: `/handover` no longer creates or appends to workspace-root `<project>_handoverbook.md` dumps of volatile test/progress/TODO state.
- **Trigger isolation**: Added `disable-model-invocation: true` and removed `handoff` / `pausing tasks` triggers so `/handover` stays separated from upstream `/handoff`.

### Added
- **Dual-Track Milestone Reflection (`SKILL.md` + `references/templates.md`)**:
  - Track A: capped `<repo>/AGENTS.md` (`<= 120` lines) and deduplicated `<repo>/GOTCHAS.md` (`<= 150` lines / `<= 20` entries).
  - Track B: portable Markdown reflection notes under `docs/decisions/` (or user-configured note directory).
- **Zero-dependency standalone skill package**: Pure Markdown instructions with MIT license and cross-harness installation docs.

## [1.0.0] - 2026-07-29

### Added
- Initial release of the workspace-level `handover` checkpoint skill with `<project_name>_handoverbook.md` naming and secret sanitization rules.
