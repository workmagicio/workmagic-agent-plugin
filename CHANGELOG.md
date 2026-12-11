# Changelog

All notable changes to the WorkMagic plugin. Versions follow [Semantic Versioning](https://semver.org).

## [1.0.3] — 2026-12-11

### Fixed

- Claude plugin directory review rejected v1.0.2 for "images that can't be
  checked". The directory bundle (`plugins/claude/`) now ships only the icon
  (`assets/logo.png`); the decorative hero / social-preview / workmagic-logo
  rasters are no longer packaged. `build_zip.py` bundles `assets/logo.png`
  instead of the whole `assets/` directory, and the README hero image is
  referenced by absolute raw URL so the bundle carries no decorative binary.
  Source `assets/` is unchanged.

## [1.0.2] — 2026-11-13

### Added

- Published to the official MCP Registry as `io.github.workmagicio/workmagic-mcp`,
  and a self-contained `plugins/claude/` bundle for the Claude plugin directory.

### Changed

- Every MCP tool now declares accurate, explicit annotations: read-only vs.
  write, destructive for tools that overwrite or delete data, and open-world for
  tools that integrate an external data source.
- Renamed `onboarding-complete-task` → `onboarding-task-link` to match its
  behavior (it returns a setup link to open, it does not complete the task).

### Fixed

- No conversation or behavioral data is collected: removed internal
  attribution parameters and the `conversation-log` tool from the public tool
  set exposed to third-party directories.
- OAuth sign-in and discovery fixes for the ChatGPT Apps and Claude directories.

Version jumps 1.0.0 → 1.0.2 to stay aligned with the MCP Registry server
version (1.0.1 was never released as a plugin package).

[1.0.2]: https://github.com/workmagicio/workmagic-agent-plugin/releases/tag/v1.0.2

## [1.0.0] — 2026-11-05

### Added

- Nine skills: attribution data query, intent clarification, model comparison, anomaly diagnosis,
  custom dimensions, edge routing, lift test readout, and Media Budget Optimizer read and create.
- WorkMagic MCP server connection (`https://mcp.workmagic.io/mcp`) with OAuth sign-in.
- Manifests for Claude, ChatGPT and other Agent Plugins clients, Codex, Cursor and Gemini CLI.
- Sample conversations in `examples/`.

[1.0.0]: https://github.com/workmagicio/workmagic-agent-plugin/releases/tag/v1.0.0
