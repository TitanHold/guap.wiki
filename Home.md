# GUAP Flagship Appliance (`guap`)

> [!WARNING]
> **Status: Active Development — Not Ready for Public Use.** GUAP is currently under active development; APIs, CLI flags, profiles, and packaging formats are subject to change and are not yet ready for production or public use.

Welcome to the wiki for **`guap`** — the flagship single-machine, pure-Rust offline AI + human IT administration appliance for the [GUAP (*Generalized Utility & Administration Platform*)](https://guap.ca/guap/) ecosystem.

## Overview

`guap` unifies all **10 GUAP domain suites (`326` MCP tools: `249` read-only + `77` mutating)** behind a single portable control plane:

- **6 Deterministic IT Triage Runbooks (`<200ms`):** Structured diagnostics across security posture, startup/slowdown, crash/EVTX postmortem, storage/SMART/backup, network/LAN, and mail/browser/mobile rescue.
- **6-Meta-Tool (`~800`-Token) Lazy MCP Gateway:** Exposes `guap_host_summary`, `guap_run_runbook`, `guap_find_tools`, `guap_call_readonly`, `guap_stage_fix`, and `guap_manage_schedule` over `stdio` JSON-RPC 2.0 (`2024-11-05`).
- **Tiered Autonomy & Human Approval Cards:** Read-only tools (`249`) run freely; mutating fixes (`77`) run a non-destructive `dry_run` preview first and create a SQLite **Approval Card** requiring explicit human sign-off.
- **Loopback-Only Offline AI (`guap ask`):** Drives a local `llama-server` (`127.0.0.1:9931`) with zero external API keys and physical loopback enforcement.
- **Dual Desktop Consoles:** Native zero-GPU Win32 (`guap-win32`) and cross-platform Iced 0.14 (`guap-iced` with `tiny-skia` software rendering).
- **Planned Dual-Mode Expansion (`live-host` + `usb-forensics`):** Extends the appliance with a hard-locked read-only Live-Boot-USB forensic profile (`usb-forensics.toml`), Runbook #7 (`usb_offline_triage`), and pre-boot to post-boot Merkle custody chaining — see [[Roadmap]].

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
