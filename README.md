<div align="center">

# NYRA

**Your System. Your Tools. Anywhere.**

[![NYRA Ops Toolkit cover featuring the live Cyber Cyan terminal](assets/readme/cover.svg)](#screenshots)

[![Interactive Web Simulator](https://img.shields.io/badge/Web_Simulator-demo--nyra.smart--th.com-00E5FF?style=for-the-badge&logoColor=000)](https://demo-nyra.smart-th.com)

![Rust](https://img.shields.io/badge/Rust-CLI%20%26%20TUI-dea584?logo=rust)
![Ratatui](https://img.shields.io/badge/Ratatui-Terminal_UI-222222)
![Tokio](https://img.shields.io/badge/Tokio-Async-222222)

</div>

## Overview

> Portable, offline-first System Administrator diagnostic toolkit built with Rust (`Ratatui` TUI + `Clap` CLI + `Tokio`). Inspired by cyberpunk terminal apps; original implementation.

**Status:** **v0.1.0-dev — Working CLI, TUI & TOML Workflow Runner.** Includes the shared tool registry, 12 built-in diagnostics (`net`, `web`, `tls`, `sys`, `file`), interactive Ratatui TUI with 4 built-in themes and custom theme import/export, offline command references (`knowledge`), Web Diagnostics with sanitized JSON/HTML/CSV export, and typed TOML workflow validation & sequential execution (`nyra workflow validate` / `nyra workflow run-file`).

**Verification:** Run the checks below locally and consult [GitHub Actions](https://github.com/somkid-s5/NYRA/actions) for current CI results. Recent changes include direct HTTP probes bypassing system proxies, local A/AAAA localhost resolution, and Windows CLI timeout fixes. GitHub Actions CI checks `ubuntu-latest` and `windows-latest` (MSVC).

NYRA is a portable IT operations companion used from a USB drive or downloaded as a platform-specific release. It combines a fast interactive terminal UI (TUI), a script-friendly direct CLI, diagnostic workflows, and an offline command knowledge base. Users search *what they want to inspect* (including curated English aliases) without needing to remember a command. Built-in Rust diagnostics are preferred; optional external or remote adapters are capability-gated. No AI account or network backend is required for core use.

## Features: three modes

- **Interactive:** `nyra` — browse/search tools, edit validated inputs, run and inspect results in a Ratatui UI.
- **Direct CLI:** `nyra net tcp <host> <port>` — predictable output, exit codes and JSON for automation.
- **Workflow:** `nyra workflow run web-unreachable --target https://example.com` — DNS, TCP, TLS and HTTP in one run.

Web Diagnostics and the custom-workflow CLI are implemented through the shared executor. The executable name is `nyra` (`nyra.exe` on Windows); future workflow templates and TUI workflow builder extensions are tracked in [docs/roadmap.md](docs/roadmap.md).

## Interactive Web Simulator

- **Live URL:** [https://demo-nyra.smart-th.com](https://demo-nyra.smart-th.com) (hosted on Cloudflare Workers from `web-demo/`).
- **Features:** Browser-based simulator replicating NYRA's Ratatui TUI (all 4 built-in themes: Cyber Cyan, Neo Tokyo, Acid Grid, Crimson Noir), 12 diagnostic tools with JSON/HTML/CSV report export previews, Direct CLI command console with presets, and Offline Knowledge Cards — no local Rust install required.

## Screenshots

Captured from NYRA running in a Linux terminal at 113 × 32 columns and rows. The same tool browser is shown in each of the four built-in themes.

| Cyber Cyan | Neo Tokyo |
| :---: | :---: |
| ![Tool browser in Cyber Cyan](assets/readme/screenshots/cyber-cyan.png) | ![Tool browser in Neo Tokyo](assets/readme/screenshots/neo-tokyo.png) |
| **Acid Grid** | **Crimson Noir** |
| ![Tool browser in Acid Grid](assets/readme/screenshots/acid-grid.png) | ![Tool browser in Crimson Noir](assets/readme/screenshots/crimson-noir.png) |

### Offline command reference

![NYRA offline command reference](assets/readme/screenshots/knowledge.png)

### Appearance settings

![NYRA appearance settings and theme preview](assets/readme/screenshots/appearance.png)

## Architecture

![NYRA diagnostic architecture](assets/diagrams/nyra-architecture.svg)

The CLI, TUI and workflow runner use the shared tool registry and executor. See [architecture and contracts](docs/architecture.md) for implementation boundaries.

## Tech stack

Rust 1.95 or newer (edition 2024), Clap 4.5, Ratatui 0.30, Crossterm 0.29, Tokio and TOML; Windows and Linux CI targets.

## Local development

With a Rust toolchain meeting [Cargo.toml](Cargo.toml) and a platform linker installed, run:

```sh
cargo build --locked
cargo run --locked -- --help
cargo run --locked -- tools list
cargo run --locked -- net tcp 127.0.0.1 443 --timeout 5 --output json
cargo run --locked -- net dns example.com --record-types A,AAAA
cargo run --locked -- web check https://example.com
cargo run --locked -- workflow run web-unreachable --target https://example.com --output json
cargo run --locked -- workflow run web-unreachable --target https://example.com --report-json ./web-report.json
cargo run --locked -- workflow run web-unreachable --target https://example.com --report-html ./web-report.html
cargo run --locked -- workflow run web-unreachable --target https://example.com --report-csv ./web-report.csv
cargo run --locked -- workflow validate examples/workflows/local-system-health.toml
cargo run --locked -- workflow run-file examples/workflows/local-system-health.toml --output text
cargo run --locked -- workflow run-file examples/workflows/local-system-health.toml --output json
cargo run --locked -- tls inspect example.com
cargo run --locked -- sys disk
cargo run --locked -- theme validate examples/custom-theme.toml
cargo run --locked -- theme import examples/custom-theme.toml
cargo run --locked -- theme export ./theme-backup.toml
cargo run --locked -- knowledge list
cargo run --locked -- knowledge search check port
cargo run --locked -- knowledge show linux.find-large-files
```

Knowledge cards are offline references only. NYRA displays their command text but never executes it.

Network checks accept one explicitly supplied hostname, address, or URL and use bounded timeouts. DNS uses the system resolver configuration; HTTP follows no redirects and omits URL query values from results; TLS inspection records normal system validation while sending no application data; ping requires the OS `ping` utility and may be affected by ICMP filtering. Text output is the default. Direct-tool `--output json` emits its `RunResult`; `workflow run-file --output json` emits schema-version-1 workflow status and step summaries without input values or raw tool output. For Web Diagnostics, choose one of `--report-json`, `--report-html`, or `--report-csv` with an explicit `<PATH>` to write a separate sanitized report. The path is relative to the current working directory, its parent must exist, and an existing file is never replaced. No report is written without an option. Reports redact the full target and omit observer identity and raw result data; each is limited to 64 KiB. `--output json` is separate from an exported report file. Usage errors go to stderr.

Optional diagnostic logs are disabled by default. Add `--log-level error|warn|info|debug` to a command to write logs to stderr; `debug` includes run start and completion events. Logs use an allowlist of tool ID, execution status, finding category, duration, and static error category. They omit target hosts, URL paths and queries, file paths, and raw error messages, so JSON remains parseable on stdout.

| Exit | Meaning |
|---|---|
| 0 | Positive diagnostic finding, such as an accepted connection or healthy HTTP status |
| 1 | Check completed with a negative finding, such as refusal, no DNS answer, or non-2xx HTTP status |
| 2 | Invalid command or input |
| 3 | Run could not complete because of a system or environment error |
| 4 | Run budget expired before a finding could be reported |
| 130 | Check cancelled |

## Read this first

Start with the [end-to-end design](docs/end-to-end-design.md) for user journeys, component boundaries, and the order of implementation.

1. [Product requirements](docs/product-requirements.md)
2. [Decision log](docs/decisions.md) — what has already been agreed
3. [Master roadmap and backlog](docs/roadmap.md)
4. [Architecture and contracts](docs/architecture.md)
5. [Interactive TUI and UX](docs/tui-ux.md)
6. [Tool catalog and discovery](docs/tool-catalog.md)
7. [Workflow and incident diagnostics](docs/workflows.md)
8. [Themes, animation and sound](docs/experience.md)
9. [Portability and security](docs/portability-security.md)
10. [Verification and release criteria](docs/testing-release.md)
11. [AI agent skills](docs/agent-skills.md)
12. [Design references + four editable TUI mockups](docs/design-references.md)
13. [Codex Cloud handoff](docs/CODEX_START_HERE.md)
14. [First Codex task: NYRA-001](docs/CODEX_TASK_001.md)
15. [Agent working agreement](AGENTS.md)
16. [Example configuration](examples/config.toml)
17. [Example workflow definition](examples/web-unreachable.toml)

## Baseline

- Rust stable + Clap + Ratatui/Crossterm + Tokio; Serde/TOML for config; native Rust tooling first.
- Four configurable cyberpunk themes: Cyber Cyan, Neo Tokyo, Acid Grid, Crimson Noir.
- Optional sound/animation with graceful fallback.
- Read-only by default; never silently change production systems or save plaintext credentials.
- Per-platform artifacts, not one binary for every OS.
- Windows and Linux first; macOS/ARM64 after platform validation, Solaris via SSH; older Windows is not promised.
- Separate roadmap stages from **implemented/tested** status. No feature is complete merely because it appears in a spec.

## License

NYRA is distributed under the [MIT License](LICENSE).

## Developer handoff

See [AGENTS.md](AGENTS.md) and the [roadmap](docs/roadmap.md) for current development boundaries. Historical Phase 0/1 starter tasks remain in the docs for traceability; they are not the current implementation status.

## Credits & boundaries

Capri is an aesthetic reference only. Do not copy proprietary artwork, sound effects, branding, or code without checking licenses. All referenced skills/libraries require independent verification and security review before installation.

**Repository:** https://github.com/somkid-s5/NYRA
