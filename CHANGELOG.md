# Changelog

## [1.0.0] — 2026-02-22

### Added

- Full Architect Agent protocol (`protocol/AGENT.md`) — self-contained, 4-phase planning
- Phase detail files: clarify, constitution, plan, tasks
- Output templates for all 4 phases
- Parser specification for `tasks.md` with regex patterns and invariants
- Integration block for PRISM context files
- Complete examples: `saas-app/` and `cli-tool/`
- Resume behavior: agent detects state from existing files and resumes automatically
- Edge case handling: skipped phases, constitution changes, corrupt files, existing code
