# Validation Rules and Exit Codes

## CLI Exit Codes

| Exit Code | Meaning |
| --- | --- |
| `0` | Command succeeded |
| `1` | Runtime, policy refusal, or downstream execution error |
| `2` | Invalid CLI flag or argument syntax |
| `130` | Interrupted by `Ctrl+C` (`SIGINT`) |

## MCP JSON-RPC Error Codes

- `-32700`: Parse error
- `-32600`: Invalid JSON-RPC 2.0 request
- `-32601`: Unknown tool, card (`CardNotFound`), or rollback action
- `-32602`: Invalid parameters (pre-spawn `validate_against_schema()` failure in `SuiteCatalog::call_tool()`, invalid card state, or non-restorable rollback snapshot)
- `-32003`: Policy refusal (attempting to call a mutating tool or conditional write argument via `guap_call_readonly`, or attempting `approve_card` / `rollback_card` / `RollbackCardGuiAction` under `TargetProfile::UsbForensics`)

> **Error-Code Precedence:** Policy refusals (`-32003`) are evaluated before schema validation (`-32602`), and downstream `-32003`/`-32602`/`-32601` JSON-RPC error codes are preserved across `SuiteCatalog::call_tool()`, `SuiteCatalog::rollback_tool()`, and `RouterEngine::gui_operator_actions()`.
