# Tasks — logpilot
_Generated: 2026-02-20 | Plan: v1 | Constitution: approved_
_Total: 10 tasks | S: 4 | M: 4 | L: 2_

---

## [TASK-001] Initialize Rust project with clap and bollard

**Phase:** 1
**Complexity:** S
**Depends on:** —

### What to build
Create the Rust project with `cargo init`. Add clap (derive), bollard, tokio (full), crossterm, and anyhow as dependencies. Define the CLI struct with `--filter` (container name pattern) and `--since` (duration, e.g., "5m") flags. Verify it compiles and `--help` works.

### Acceptance Criteria
- [ ] `cargo build` compiles without errors
- [ ] `logpilot --help` prints usage with all defined flags

---

## [TASK-002] Implement Docker container discovery

**Phase:** 1
**Complexity:** M
**Depends on:** TASK-001

### What to build
Connect to the local Docker socket via bollard. List all running containers. Print container ID (short), name, and image to stdout as a formatted table. Handle the case where Docker is not running (print error to stderr, exit code 1).

### Acceptance Criteria
- [ ] Running containers are listed with ID, name, and image
- [ ] Error message is printed to stderr when Docker is unavailable
- [ ] Exit code is 1 on error, 0 on success

---

## [TASK-003] Attach to container log streams

**Phase:** 1
**Complexity:** L
**Depends on:** TASK-002

### What to build
For each discovered container, attach to its log stream using bollard's `logs` API with `follow: true`. Use tokio to manage concurrent streams. Merge log lines by timestamp using a select loop. Print each line to stdout prefixed with the container name. Support `--since` flag to limit how far back to read.

### Acceptance Criteria
- [ ] Log lines from multiple containers appear interleaved on stdout
- [ ] Each line is prefixed with the source container name
- [ ] `--since 5m` only shows logs from the last 5 minutes
- [ ] Streams are cleaned up when a container stops

---

## [TASK-004] Implement container name filtering

**Phase:** 2
**Complexity:** S
**Depends on:** TASK-002

### What to build
Add filtering logic for the `--filter` flag. Accept comma-separated substrings (e.g., `--filter "api,worker"`). A container matches if its name contains any of the substrings. If no filter is provided, attach to all running containers.

### Acceptance Criteria
- [ ] `--filter "api"` only shows logs from containers with "api" in their name
- [ ] `--filter "api,worker"` matches containers with either substring
- [ ] No filter shows all containers

---

## [TASK-005] Add color-coded output per container

**Phase:** 2
**Complexity:** M
**Depends on:** TASK-003

### What to build
Assign a unique color to each container from a predefined palette (8 distinct colors, cycling if more containers). Use crossterm to apply colors. Detect if stdout is a TTY — if piped, output plain text without ANSI escape codes. Add `--no-color` flag to force plain output.

### Acceptance Criteria
- [ ] Each container's log lines are displayed in a distinct color
- [ ] Piping output to another command produces no escape codes
- [ ] `--no-color` forces plain text output even on TTY

---

## [TASK-006] Normalize and align timestamps

**Phase:** 2
**Complexity:** M
**Depends on:** TASK-003

### What to build
Parse Docker log timestamps (RFC3339Nano format). Convert to local timezone. Display with millisecond precision in a fixed-width format (`HH:MM:SS.mmm`). Align the timestamp column so container names and timestamps form clean columns. Add `--timestamps` flag (enabled by default, `--no-timestamps` to hide).

### Acceptance Criteria
- [ ] Timestamps are displayed in local time with millisecond precision
- [ ] All lines are column-aligned regardless of container name length
- [ ] `--no-timestamps` hides the timestamp column

---

## [TASK-007] Handle container lifecycle events

**Phase:** 3
**Complexity:** M
**Depends on:** TASK-003

### What to build
Watch for Docker events (container start, stop, die, restart). When a new container starts that matches the filter, automatically attach to its log stream. When a container stops, clean up its stream and print a notice to stderr. Handle Docker daemon disconnection gracefully (retry with backoff).

### Acceptance Criteria
- [ ] New containers matching the filter are automatically picked up
- [ ] Stopping a container prints a notice to stderr and does not crash the tool
- [ ] Docker daemon restart causes a reconnection attempt with exponential backoff

---

## [TASK-008] Add comprehensive error handling

**Phase:** 3
**Complexity:** S
**Depends on:** TASK-007

### What to build
Review all error paths. Ensure every error prints a human-readable message to stderr. Map Docker API errors to user-friendly messages (permission denied → suggest docker group, connection refused → Docker not running). Exit with code 1 on fatal errors, code 2 on partial failures.

### Acceptance Criteria
- [ ] Permission denied error suggests adding user to docker group
- [ ] Connection refused error says Docker is not running
- [ ] All errors go to stderr, never to stdout

---

## [TASK-009] Set up CI pipeline and cross-compilation

**Phase:** 3
**Complexity:** L
**Depends on:** TASK-008

### What to build
Create GitHub Actions workflow that builds and tests on Linux and macOS. Add a release workflow triggered by git tags that cross-compiles for `x86_64-unknown-linux-musl` and `aarch64-apple-darwin`, then uploads binaries to GitHub Releases. Verify the musl binary is statically linked.

### Acceptance Criteria
- [ ] CI runs `cargo clippy`, `cargo test`, and `cargo build` on every PR
- [ ] Tagged releases produce downloadable binaries for Linux and macOS
- [ ] Linux binary is statically linked (verified with `ldd`)

---

## [TASK-010] Write README with usage examples

**Phase:** 3
**Complexity:** S
**Depends on:** TASK-009

### What to build
Write a README with installation instructions (download binary, cargo install), usage examples (basic, with filter, piped to grep), flag reference, and requirements (Docker). Include a short GIF or asciicast showing the tool in action with multiple containers.

### Acceptance Criteria
- [ ] README includes installation, usage examples, and flag reference
- [ ] All usage examples in the README are accurate and tested

---
