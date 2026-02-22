# Constitution — logpilot
_Date: 2026-02-20 | Based on: clarify.md_

## Technical Principles
**Streaming first:** All log processing happens in a streaming pipeline. No buffering entire log outputs in memory.
**Unix philosophy:** Output plain text by default, support piping, exit with correct codes. Be a good citizen in shell pipelines.
**Zero configuration:** Works out of the box by connecting to the local Docker socket. No config files needed for basic usage.
**Predictable resource usage:** Memory and CPU usage should be proportional to the number of active containers, not to log volume.

## Out of Scope
- Remote Docker hosts or SSH-tunneled Docker sockets
- Writing logs to files or databases
- Any form of graphical interface (TUI, web, GUI)
- Parsing log content (JSON extraction, regex-based field parsing)
- Alert rules or notification systems
- Plugin or extension system

## Non-Negotiable Constraints
- Rust as the only language — no Python scripts, no shell wrappers
- Must compile to a single static binary on Linux (musl target)
- Must work with Docker Engine API v1.40+ (Docker 19.03+)
- stdout for log output, stderr for tool messages — never mix them
- Non-zero exit code on any error

## Definition of Done
- [ ] `cargo clippy` passes with no warnings
- [ ] `cargo test` passes all tests
- [ ] The binary runs on Linux (x86_64-unknown-linux-musl) and macOS (aarch64-apple-darwin)
- [ ] `--help` output documents all flags and options
- [ ] Output is valid UTF-8 and pipe-friendly (no raw terminal escape codes when piped)
