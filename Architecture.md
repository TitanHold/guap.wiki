# Architecture

## 7-Crate Workspace Layout

`guap` uses Cargo `resolver = "2"`, Rust `edition = "2024"` (`rust-version = "1.89"`), and `#![forbid(unsafe_code)]` across every crate:

1. **`guap-catalog`:** Discovers sibling/portable/installed GUAP suites (`sys2rust`, `net2rust`, `forensics2rust`, `winctl2rust`, `fs2rust`, `chrome2rust`, `mail2rust`, `mail2mail`, `android2rust`, `robocopy2rust`), indexes tool schemas via `--tools` or `metadata.json`, and executes bounded-timeout JSON-RPC 2.0 `stdio` calls.
2. **`guap-runbooks`:** Implements the 6 Core v1 deterministic IT runbooks, compacts outputs into `<1,500`-token digests, and generates SHA-256/SHA-512 Merkle `CustodyManifest` receipts via `guap-export`.
3. **`guap-router`:** Implements the 6-meta-tool lazy MCP gateway, SQLite state database (`approval_cards`, `job_profiles`, `custody_log`), and desktop `TableProvider` / `ActionCommand` surfaces.
4. **`guap-llm`:** Loopback-enforced (`127.0.0.1` / `localhost` / `::1`) HTTP/1.1 client and multi-turn OpenAI tool-calling loop for local `llama-server`.
5. **`guap-cli`:** Unified `guap` CLI and standalone `guap-mcp` binary.
6. **`guap-win32`:** Native Windows `SysListView32` console built on `guap-gui-win32` (`WinSafe` + ComCtl v6 manifest).
7. **`guap-iced`:** Cross-platform `iced 0.14` console built on `guap-gui-iced`.
