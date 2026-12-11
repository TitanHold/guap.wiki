# CLI Reference

## Global Options

- `--offline`: Run against deterministic synthetic offline suite fixtures.
- `--profile <live-host|usb-forensics>`: Select operational execution profile (`usb-forensics` locks `ReadOnlyOnly` and blocks mutations, approvals, and rollbacks with `-32003`).
- `--evidence-root <PATH>` / `--custody-dir <PATH>`: Declare read-only DFIR evidence root and isolated writable custody output directory.
- `--workspace-root <PATH>`: Override sibling GUAP suites root directory.
- `--state-dir <PATH>`: Override SQLite state & custody directory.

## Subcommands

| Subcommand | Description |
| --- | --- |
| `guap status [--json]` | Display host posture, local `llama-server` status, discovered suites, indexed tools, and pending Approval Cards |
| `guap suites [--format md\|json\|csv\|tsv\|html] [--json]` | Export discovered GUAP domain suites table |
| `guap tools [--search <Q>] [--domain <D>] [--suite <S>] [--readonly] [--json]` | Search or browse the 329 federated tools |
| `guap call <SUITE/TOOL> [--args <JSON>] [--max-rows <N>] [--json]` | Invoke any read-only suite tool |
| `guap runbook list [--json]` / `guap runbook run <ID> [--format md\|json\|csv\|html] [--json]` | Execute deterministic IT triage runbooks with Merkle custody receipts |
| `guap stage <SUITE/TOOL> --rationale <TEXT> [--rollback <TEXT>] [--args <JSON>] [--json]` | Run non-destructive `dry_run` preview and stage a pending Approval Card |
| `guap approvals list\|inspect\|approve\|reject [--json]` | Review, approve, or reject pending Approval Cards (list supports `--status pending\|executed\|rolled_back\|rollback_failed\|rejected\|failed`) |
| `guap approvals rollback <CARD_ID> [--dry-run] [--json]` | Execute (or preview with `--dry-run`) human-only compensating rollback for an `executed` Approval Card after strict Merkle custody verification |
| `guap job list\|approve\|run [--json]` | Manage and execute deterministic maintenance Job Profiles |
| `guap custody [--json]` | Inspect the SHA-256/512 Merkle custody audit ledger |
| `guap ask "<QUESTION>" [--json]` | Troubleshoot via local loopback `llama-server` |
| `guap mcp [--tools]` | Run the 6-meta-tool MCP `stdio` server |
| `guap bundle create --out <DIR> [--bin-dir <DIR>] [--llama-server <FILE>] [--gguf <FILE>] [--include-cuda] [--json]` | Assemble a self-contained `guap-portable` folder/USB bundle with companion DLLs and SHA-256/512 Merkle `CustodyManifest` |
| `guap bundle verify [--dir <DIR>] [--json]` | Verify every artifact and dual SHA-256/512 Merkle root inside a `guap-portable` bundle |
