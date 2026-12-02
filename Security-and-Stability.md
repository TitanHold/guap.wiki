# Security and Stability

1. **Zero Attack Surface:** `guap` never opens listening network ports.
2. **Loopback Enforcement:** `guap-llm` rejects any non-loopback endpoint (`LlmError::NonLoopbackEndpoint`) before opening a socket.
3. **Memory Safety:** `#![forbid(unsafe_code)]` across all 7 workspace crates.
4. **Pre-Spawn Schema Gate & Error Precedence:** `SuiteCatalog::call_tool()` validates arguments via `guap_mcp::validate_against_schema()` before spawning ready child processes, while enforcing conditional-write and `UsbForensics` `-32003` policy refusals before `-32602` parameter checks.
5. **Tamper-Proof & Human-Only Rollback:** `RouterEngine::rollback_card()` verifies `<card_id>.custody.json` + `<card_id>.receipt.json` via `verify_custody_manifest_strict()` before invoking `guap/rollback`, uses atomic SQLite `executed -> rolling_back` locks to prevent concurrent double-rollback, chains `.rollback.custody.json` from the approval manifest, and keeps `RollbackCardGuiAction` out of the 6 LLM meta-tools.
6. **R4 Clean-Room Compliance:** Passes all 56 `guap-e2e --r4-check` rules (zero credential dumping, zero injection, zero API hooking).
