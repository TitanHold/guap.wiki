# Dual GUI Guide (`guap-win32` & `guap-iced`)

`guap` ships two desktop consoles exposing the same 7 `TableProvider` tabs:

1. `catalog.suites` — Discovered GUAP suites, versions, readiness, and MCP launch targets
2. `catalog.tools` — All 326 indexed tools with access tiers and JSON schemas in the detail pane
3. `runbooks.catalog` — Six deterministic IT triage runbooks
4. `runbooks.findings` — Live/cached diagnostic step findings
5. `router.approvals` — Staged remediation Approval Cards
6. `router.jobs` — Deterministic recurring Job Profiles
7. `router.custody` — Append-only SHA-256/512 Merkle custody ledger

## Launch Flags

Both `guap-win32` and `guap-iced` accept `--offline`, `--light`, `--tool <TAB_ID>`, `--workspace-root <PATH>`, `--state-dir <PATH>`, `--help`, and `--version`.
