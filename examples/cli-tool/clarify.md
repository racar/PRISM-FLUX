# Clarify — logpilot
_Date: 2026-02-20_

## Problem
Developers working with containerized microservices spend too much time switching between terminal tabs to tail logs from different services. When debugging an issue that spans multiple services, they need to manually correlate timestamps across separate log streams. Existing tools like `docker compose logs` show all logs mixed together with no filtering or highlighting.

## Out of Scope (v1)
- Remote log collection (only local Docker containers)
- Log persistence or storage
- Web UI or TUI dashboard
- Log parsing for specific formats (structured JSON, etc.)
- Alerting or notifications
- Integration with log aggregation services (Datadog, ELK)

## Stack
- Language: Rust
- CLI framework: clap v4
- Docker interaction: bollard (async Docker API client)
- Terminal output: crossterm for colored output
- Async runtime: tokio

## Constraints
- Must work on Linux and macOS (Windows is out of scope for v1)
- Single binary with no runtime dependencies beyond Docker
- Must handle 50+ containers without noticeable lag
- Output must be pipe-friendly (work with grep, jq, etc.)
- Solo developer, evenings only (~2 hours/day)

## Success in 30 Days
A developer can run `logpilot --filter "api,worker"` and see interleaved, color-coded logs from their Docker containers whose names match the filter, with timestamps aligned and the ability to pipe the output to other tools.
