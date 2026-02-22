# Plan — logpilot
_Date: 2026-02-20 | Constitution: approved_

## Architecture

```
┌──────────────────────────────────────────────────┐
│                   logpilot CLI                    │
│                                                   │
│  ┌─────────┐   ┌──────────┐   ┌──────────────┐  │
│  │  Args   │──▶│  Filter  │──▶│   Renderer   │  │
│  │ Parser  │   │  Engine  │   │  (stdout)    │  │
│  └─────────┘   └────┬─────┘   └──────────────┘  │
│                     │                  ▲          │
│                     ▼                  │          │
│              ┌─────────────┐   ┌──────┴───────┐  │
│              │  Container  │──▶│    Log       │  │
│              │  Discovery  │   │   Merger     │  │
│              └──────┬──────┘   └──────────────┘  │
│                     │                             │
└─────────────────────┼─────────────────────────────┘
                      │
                      ▼
              ┌──────────────┐
              │ Docker API   │
              │ (bollard)    │
              └──────────────┘
```

- **Args Parser:** clap-based CLI argument parsing.
- **Container Discovery:** Lists running containers, applies name/label filters.
- **Filter Engine:** Matches containers against user-provided patterns.
- **Log Merger:** Attaches to container log streams, merges by timestamp.
- **Renderer:** Formats and color-codes output per container. Detects TTY vs pipe.

## Stack
CLI framework: clap v4 with derive macros — ergonomic arg parsing with auto-generated help
Docker client: bollard — async, well-maintained Rust Docker API client
Async runtime: tokio — required by bollard, handles concurrent log streams
Terminal: crossterm — cross-platform terminal colors, detects pipe mode
Error handling: anyhow — simple error propagation for CLI applications

## Decisions Made
**bollard over shelling out to `docker`:** Direct API access avoids parsing docker CLI output. Also faster and more reliable.
**tokio over async-std:** bollard requires tokio. No reason to fight the dependency.
**No config file:** All options via CLI flags. A config file adds complexity for minimal gain in a focused tool.
**Color per container, not per severity:** The primary use case is distinguishing which service produced which log line, not log levels.
**Timestamp normalization:** All timestamps displayed in local time with millisecond precision, regardless of container timezone.

## Development Phases
**Phase 1 — Core pipeline:** Connect to Docker, list containers, attach to log streams, print merged output to stdout.
**Phase 2 — Filtering & formatting:** Container name/label filters, color-coded output, timestamp alignment, TTY detection.
**Phase 3 — Polish & release:** Error handling for edge cases (container restart, Docker unavailable), CI pipeline, binary releases for Linux and macOS.

## Risks
**Docker socket permissions:** Some systems require sudo for Docker access. Mitigation: document in README, suggest adding user to docker group.
**Log stream backpressure:** A very chatty container could flood the merger. Mitigation: use bounded channels with drop-oldest policy.
**Timestamp parsing variability:** Docker log timestamps may vary across log drivers. Mitigation: normalize on Docker's default RFC3339Nano format, fall back to received-time.
