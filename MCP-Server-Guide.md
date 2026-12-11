# MCP Server Guide

Instead of injecting 329 raw tool schemas (~50,000+ prompt tokens) into an LLM's context window, `guap mcp` (and `guap-mcp`) exposes **6 compact meta-tools (`~800` tokens / strictly `< 4,800` bytes)** over JSON-RPC 2.0 (`2024-11-05`) `stdio`:

1. `guap_host_summary` — Host OS/CPU, discovered suites, tool counts, and pending Approval Cards.
2. `guap_run_runbook` — Runs one of the deterministic IT runbooks and returns a `<1,500`-token digest + Merkle root.
3. `guap_find_tools` — Ranked search returning `1..=5` matching tool JSON schemas on demand. Supports `query`, `domain`, `suite`, `read_only_only`, `available_only` (filters out live-only tools when running under `TargetProfile::UsbForensics`), and `limit`.
4. `guap_call_readonly` — Executes any read-only tool across the 10 suites with row/byte caps.
5. `guap_stage_fix` — Runs a non-destructive `dry_run` preview and creates a `pending` Approval Card (never mutates without human sign-off).
6. `guap_manage_schedule` — Lists, inspects, or stages deterministic maintenance Job Profiles.

## Pre-Spawn Schema Validation & Rollback Isolation

- **Pre-Spawn Validation (`SuiteCatalog::call_tool`)**: When a target suite is `SuiteAvailability::Ready` (live mode), `SuiteCatalog::call_tool()` enforces conditional-write `-32003` policy checks first and then validates caller arguments against the indexed `input_schema` via `guap_mcp::validate_against_schema()` **before** injecting bridge flags (`dry_run` / `confirm_destructive`) or spawning a child subprocess. Invalid arguments fail immediately with `-32602` (`INVALID_PARAMS`), while downstream `-32003` and `-32602` JSON-RPC error codes are preserved verbatim on live calls.
- **Human-Only Compensating Rollback**: Compensating rollback (`RollbackCardGuiAction` / `router.rollback_card` in `RouterEngine::gui_operator_actions()` and `guap approvals rollback`) is **strictly excluded from the 6 LLM meta-tools** so autonomous models can never trigger `guap/rollback` directly.
