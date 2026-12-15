# GUAP Flagship Appliance (`guap`)

> [!WARNING]
> [!WARNING]
> **Status: Active Development — Not Ready for Public Use.** GUAP is currently under active development; APIs, CLI flags, profiles, and packaging formats are subject to change and are not yet ready for production or public use.

Welcome to the wiki for **`guap`** — the flagship single-machine, pure-Rust offline AI + human IT administration appliance for the [GUAP (*Generalized Utility & Administration Platform*)](https://guap.ca/guap/) ecosystem.

## Overview

`guap` unifies all **10 GUAP domain suites (`329` MCP tools: `250` read-only + `79` mutating)** behind a single portable control plane:

- **7 Deterministic IT Triage Runbooks (6 Live-Host + Runbook #7 Offline):** Structured diagnostics across security posture, startup/slowdown, crash/EVTX postmortem, storage/SMART/backup, network/LAN, mail/browser/mobile rescue, and `usb_offline_triage`.
- **6-Meta-Tool (`~800`-Token / `< 4,800`-Byte) Lazy MCP Gateway:** Exposes `guap_host_summary`, `guap_run_runbook`, `guap_find_tools` (including `available_only` profile filtering), `guap_call_readonly`, `guap_stage_fix`, and `guap_manage_schedule` over `stdio` JSON-RPC 2.0 (`2024-11-05`), with pre-spawn `validate_against_schema()` validation on ready suites.
- **Tiered Autonomy, Human Approval Cards & Compensating Rollback:** Read-only tools (`250`) run freely; mutating fixes (`79`) run a non-destructive `dry_run` preview first (or record a simulated preview when the downstream tool lacks native `dry_run`) and create a SQLite **Approval Card** (`label (os-user=...)`, with `ApprovalStatus::Stale` re-validation before execution) requiring explicit human sign-off (`guap approvals approve` or Cockpit `Approve`). Executed cards with a restorable `RollbackSnapshot` support human-only compensating rollback via `guap approvals rollback <card_id> [--dry-run] [--json]` or Cockpit `1-Click Undo` (`RollbackCardGuiAction`, excluded from the 6 LLM meta-tools).
- **Loopback-Only Offline AI (`guap ask`):** Drives a local `llama-server` (`127.0.0.1:9931`) with zero external API keys and physical loopback enforcement.
- **Dual Desktop Consoles:** Native zero-GPU Win32 (`guap-win32`) and cross-platform Iced 0.14 (`guap-iced` with `tiny-skia` software rendering) wired to `GuapFlagshipHost` (`approve_mutating_card()`, `undo_executed_card()`).
- **Dual-Mode Architecture (`live-host` + `usb-forensics`):** Hard-locked read-only Live-Boot-USB forensic profile (`--profile usb-forensics`, `-32003` lockout on mutations/approvals/rollbacks), Runbook #7 (`usb_offline_triage`), and pre-boot to post-boot Merkle custody chaining — see [[Roadmap]].

## Quick Links

- [[Roadmap]]
- [[Architecture]]
- [[CLI-Reference]]
- [[Dual-GUI-Guide]]
- [[GUI-Framework-Decision-and-Comparison]]
- [[MCP-Server-Guide]]
- [[Runbooks-and-Approval-Cards]]
- [[Reports-and-Forensic-Exports]]
- [[Validation-Rules-and-Exit-Codes]]
- [[Building-Testing-and-CI-CD]]
- [[Security-and-Stability]]


> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.

<!-- GUAP-ALPHA-START -->
## v1 Alpha Pre-Release & Screenshots

- **Initial v1 Alpha Release (`2026.12.15-5897`)**: [GUAP v1 Alpha (2026.12.15-5897)](https://github.com/TitanHold/guap/releases/tag/2026.12.15-5897) *(Windows `x86_64` static CRT + Linux `x86_64`; macOS not currently supported; Windows Sandbox verified `20/20`)*.

| Native Win32 (`guap-win32.exe`) | Cross-Platform Iced 0.14 (`guap-iced`) |
| :---: | :---: |
| ![guap Win32 GUI](https://raw.githubusercontent.com/TitanHold/guap/main/docs/screenshots/guap-win32.png) | ![guap Iced GUI](https://raw.githubusercontent.com/TitanHold/guap/main/docs/screenshots/guap-iced.png) |
<!-- GUAP-ALPHA-END -->
