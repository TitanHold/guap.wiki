# GUAP Flagship Appliance (`guap`)

Welcome to the wiki for **`guap`** — the flagship single-machine, pure-Rust offline AI + human IT administration appliance for the [GUAP (*Generalized Utility & Administration Platform*)](https://guap.ca/guap/) ecosystem.

## Overview

`guap` unifies all **10 GUAP domain suites (`326` MCP tools)** behind a single portable control plane:

- **6 Deterministic IT Triage Runbooks (`<200ms`):** Structured diagnostics across security posture, startup/slowdown, crash/EVTX postmortem, storage/SMART/backup, network/LAN, and mail/browser/mobile rescue.
- **6-Meta-Tool (`~800`-Token) Lazy MCP Gateway:** Exposes `guap_host_summary`, `guap_run_runbook`, `guap_find_tools`, `guap_call_readonly`, `guap_stage_fix`, and `guap_manage_schedule` over `stdio` JSON-RPC 2.0 (`2024-11-05`).
- **Tiered Autonomy & Human Approval Cards:** Read-only tools (`249`) run freely; mutating fixes (`77`) run a non-destructive `dry_run` preview first and create a SQLite **Approval Card** requiring explicit human sign-off.
- **Loopback-Only Offline AI (`guap ask`):** Drives a local `llama-server` (`127.0.0.1:9931`) with zero external API keys and physical loopback enforcement.
- **Dual Desktop Consoles:** Native zero-GPU Win32 (`guap-win32`) and cross-platform Iced 0.14 (`guap-iced`).

## Quick Links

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
