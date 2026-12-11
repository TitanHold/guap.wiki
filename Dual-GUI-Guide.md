# Dual GUI Guide (`guap-win32` & `guap-iced`)

`guap` ships two desktop consoles exposing the same 7 `TableProvider` tabs:

1. `catalog.suites` — Discovered GUAP suites, versions, readiness, and MCP launch targets
2. `catalog.tools` — All 329 indexed tools with access tiers and JSON schemas in the detail pane
3. `runbooks.catalog` — Six deterministic IT triage runbooks
4. `runbooks.findings` — Live/cached diagnostic step findings
5. `router.approvals` — Staged remediation Approval Cards
6. `router.jobs` — Deterministic recurring Job Profiles
7. `router.custody` — Append-only SHA-256/512 Merkle custody ledger

## Launch Flags

Both `guap-win32` and `guap-iced` accept `--offline`, `--light`, `--tool <TAB_ID>`, `--workspace-root <PATH>`, `--state-dir <PATH>`, `--help`, and `--version`.

## Cockpit `Approve` & `1-Click Undo` (`GuapFlagshipHost`)

Both desktop consoles are backed by `GuapFlagshipHost` implementing `guap_table::shell::SuiteWorkbenchHost`:
- **`approve_mutating_card()`**: Executes `RouterEngine::approve_card()` directly from the 5-zone Cockpit AI/Approval Drawer, updating card status to `Executed { custody_root_sha256, can_undo }` and surfacing `-32003 SAFETY REFUSAL` banners when `UsbForensics` or `ReadOnlyOnly` locks are active.
- **`undo_executed_card()`**: Exposed for `Executed { can_undo: true }` cards (`1-Click Undo`), invoking `RouterEngine::rollback_card(card_id, actor, false)` (equivalent to `RollbackCardGuiAction` in `RouterEngine::gui_operator_actions()`, which remains strictly excluded from the 6 LLM meta-tools).
