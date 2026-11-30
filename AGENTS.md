# OpenCode Agent Instructions - speedtest-tui

This guide is designed for AI agents working on `speedtest-tui` to prevent common assumptions and accelerate development.

## 🛠️ Developer Commands & Tooling

- **Primary Commands:**
  - Run TUI app: `cargo run`
  - Build project: `cargo build`
  - Format code: `cargo fmt`
  - Lint/Analyze code: `cargo clippy -- -D warnings`
- **Testing Constraints:**
  - There are **no unit or integration tests** in this codebase (zero instances of `#[test]`).
  - Running `cargo test` has no effect. Verify modifications manually by running the binary.

## 🐛 Debugging & Log Inspection

- **TUI Logging:**
  - Standard output/error is reserved for terminal rendering via `ratatui`/`crossterm`. Standard print macros (`println!`, `eprintln!`) or panic traces will corrupt the UI layout.
  - To debug without TUI corruption, write debug/trace logs to a file:
    ```bash
    RUST_LOG=debug cargo run 2>debug.log
    ```
    Then inspect `debug.log` in a separate terminal.

## 🌐 Network & Endpoint Quirks

- **Hardcoded Server Selection:**
  - Only one server is returned by `get_server_list()` in `src/network/server.rs` (Cloudflare Global Anycast with host `speed.cloudflare.com`).
- **IP Metadata & Rate Limits:**
  - Hits `https://ipwho.is/` for geo-IP lookup.
  - Under high frequency, it easily gets rate-limited (HTTP `429`). The lookup logic features a rate-limit cooldown tracker (`ip_lookup_cooldown`) to prevent hitting the endpoint until the `Retry-After` duration passes.
- **Parallelism Discrepancy (TUI vs Quiet Mode):**
  - **TUI Mode:** Measures sequentially: `Ping` -> `Download` -> `Upload` (unless `--no-upload` is flag-disabled).
  - **Quiet Mode (`--quiet`):** Spawns download and upload tasks **concurrently in parallel** using separate `tokio::spawn` calls. This may cause local bandwidth congestion and skew speed measurements compared to sequential TUI mode.
- **Quiet Mode Limitations:**
  - Skips the ping, jitter, and packet loss measurements (emits as `0.0`).
  - Skips quality score and quality grade (emits as `0.0` and `"N/A"` respectively).

## ⚙️ Core Architecture & State Quirks

- **Quality Grade Calculation (`src/app/state.rs`):**
  - Grades are evaluated by casting the average float score to `u32` (floor rounding):
    - `5` -> `"A"`, `4` -> `"B"`, `3` -> `"C"`, `2` -> `"D"`, others -> `"F"`.
    - This means an average score of `4.99` floor-casts to `4` and yields `"B"`, not `"A"`.
- **PNG Export Placeholder (`src/storage/export.rs`):**
  - While `--export png` is a valid CLI flag, the actual implementation is a placeholder that prints `PNG export: not yet implemented.` to stderr.
- **Config & History Paths:**
  - Config file: Platform config directory (e.g., `~/.config/speedtest-tui/config.toml` on Linux/macOS)
  - History file: Platform data directory (e.g., `~/.local/share/speedtest-tui/history.json` on Linux)
  - History records are bounded at a hard limit of `1000` entries.
