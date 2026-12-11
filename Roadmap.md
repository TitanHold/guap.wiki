# Dual-Mode Roadmap (`live-host` + `usb-forensics`)

> [!WARNING]
> **Status: Active Development — Not Ready for Public Use.** GUAP is currently under active development; APIs, CLI flags, profiles, and packaging formats are subject to change and are not yet ready for production or public use.

This page tracks the planned Dual-Mode architecture combining **Live-Host Native OS Telemetry (`live-host.toml`)** and **Non-Destructive Live-Boot-USB Forensics (`usb-forensics.toml`)** across `guap`, `guap-kit`, `guap-e2e`, and all 10 domain suites.

---

## Operational Profiles

| Dimension | `live-host` Mode (Active) | `usb-forensics` Mode (Planned) |
| --- | --- | --- |
| **Primary Use Case** | Active host triage, health/security posture checks, approval-gated remediation | Air-gapped dead-box & incident-response triage from a minimal Linux Live USB |
| **Target Execution** | Native Win32/WMI/COM/ETW, Linux POSIX/procfs/sysfs, macOS | Minimal Linux Live-Boot USB (`x86_64-unknown-linux-gnu`) running in RAM |
| **Evidence & Writes** | Host access with dry-run SQLite Approval Cards | Evidence root verified fail-closed via `guap-volume` (`ro,noatime,nodev,noexec,nosuid` on Linux/macOS; `FILE_READ_ONLY_VOLUME` + write-protected disk on Windows); writes isolated to `/custody/<case_id>/` |
| **Parsers** | Live OS APIs & suite probes | Pure-Rust offline parsers (NTFS/ext4/APFS, Registry hives, EVTX, SQLite, PST/MBOX, PCAP) |
| **GUI Rendering** | Win32 `winsafe` + `guap-iced` | Zero-GPU `guap-iced` software rendering (`tiny-skia`) |
| **Policy Engine** | `ReadOnlyOnly` default; `ApprovalRequired` for staged fixes | Hard-locked `PolicyMode::ReadOnlyOnly` (JSON-RPC `-32003` refusal on writes) |
| **Custody** | Dual SHA-256 + SHA-512 Merkle `CustodyManifest` | Dual Merkle receipts chained across pre-boot baseline and post-boot USB triage |

---

## Cross-Suite Capability Matrix (`329` MCP Tools)

| Suite | MCP Tools | Read-Only | Mutating | `live-host` Mode | `usb-forensics` Mode | Refusal in `usb-forensics` |
| --- | ---: | ---: | ---: | --- | --- | --- |
| `forensics2rust` | 45 | 45 | 0 | Live EVTX / Registry / Prefetch | Offline Hive / Artifact Parsing | N/A (Read-Only) |
| `fs2rust` | 32 | 24 | 8 | Active FS & Handle Inspection | `/mnt/evidence` Static Scans | `-32003` on Write |
| `sys2rust` | 70 | 48 | 22 | Live Process / Driver Telemetry | Offline HKLM / System Triage | `-32003` on Mutate |
| `winctl2rust` | 40 | 24 | 16 | Win32 Service / Policy Config | Offline SAM / SYSTEM Registry | `-32003` on Mutate |
| `robocopy2rust` | 9 | 6 | 3 | Real-Time Mirror / Sync | Offline Image Stream Extract | `-32003` on Copy/Del |
| `net2rust` | 68 | 55 | 13 | Active Socket / Packet Capture | Offline PCAP / Net Config | `-32003` on Interface Mod |
| `chrome2rust` | 29 | 27 | 2 | Running Profile Extraction | Offline SQLite History / Cache | `-32003` on Mutate |
| `mail2rust` | 15 | 8 | 7 | Live MAPI / OST Telemetry | Offline PST / OST / Mbox | `-32003` on Mutate |
| `mail2mail` | 8 | 4 | 4 | Relay Transport Inspection | EML / MSG Stream Analysis | `-32003` on Mutate |
| `android2rust` | 13 | 9 | 4 | Active ADB Stream Audit | Static Physical / Backup Audit | `-32003` on Mutate |
| **Totals** | **329** | **250** | **79** | **Full System Access (Approval-Gated)** | **Read-Only Non-Destructive** | **Enforced `-32003`** |

---

## Runbook #7: `usb_offline_triage`

| Step | Action | Primary Mechanism | Objective / Behavior |
| --- | --- | --- | --- |
| **1** | `verify_mounts` | `guap-volume` | Fail-closed evidence-root probe (`ro,noatime,nodev,noexec,nosuid` via `/proc/mounts` on Linux or `statfs(2)` on macOS; `FILE_READ_ONLY_VOLUME` + `IOCTL_DISK_IS_WRITABLE` `ERROR_WRITE_PROTECT` on Windows); refuses to proceed if probe fails |
| **2** | `check_sys_hives` | Offline existence probe | Non-destructive existence check for `SYSTEM`, `SOFTWARE`, `SAM`, `NTUSER.DAT` hives (`SYSTEM_HIVE_MISSING` flagged when absent) |
| **3** | `check_event_logs` | Offline existence probe | Non-destructive existence check for `.evtx` log directories/files under `--evidence-root` |
| **4** | `check_browser_artifacts` | Offline existence probe | Non-destructive existence check for offline browser profile artifacts under `--evidence-root` |
| **5** | `generate_manifest` | `guap-export::custody_gen` | Write dual SHA-256 + SHA-512 Merkle `CustodyManifest` to `--custody-dir` |

### Edge-Case Status Codes
- `VOLUME_ENCRYPTED` — BitLocker/LUKS/FileVault volume detected without unlock key; halts without mounting.
- `HIBERNATION_ACTIVE` — Unclosed `hiberfil.sys` detected; restricts unsafe mounts.
- `SYSTEM_HIVE_MISSING` — Expected offline Windows `SYSTEM` hive not present under `--evidence-root`.
- `LIVE_ONLY_SKIPPED` — Operation requires a live kernel and is safely skipped offline.

---

## Phased Delivery Checklist (Planned)

### Phase 1: Target-Mode Metadata & Capability Classification
- [x] Extend `metadata.json` across all 10 suites with `target_mode` (`live-host` | `offline-artifact` | `dual`), `offline_args`, `supported_os`, `requires_elevation_live`, and `unavailable_reason_offline`.
- [x] Implement `TargetMode` parsing and `tools_for_profile()` filtering in `guap-catalog`.
- [x] Update `guap_find_tools` in `guap-router` to label `live-only` tools when `usb-forensics` is active.
- [ ] Surface mode-compatibility badges in `guap-table`, `guap-gui-win32`, and `guap-gui-iced`.

### Phase 2: `usb-forensics` Policy Locks, Mount Guards & Custody Chaining
- [x] Enforce `PolicyMode::ReadOnlyOnly` in `guap-router` and `guap-mcp`, returning JSON-RPC `-32003` for writes.
- [x] Validate host-specific read-only evidence-root posture via `guap-volume` (`ro,noatime,nodev,noexec,nosuid` on Linux/macOS; `FILE_READ_ONLY_VOLUME` + write-protected disk on Windows) on `--evidence-root` and enforce write-separation against `--custody-dir`.
- [x] Implement `guap custody chain` and `guap custody verify` to link pre-boot live baselines to post-boot USB manifests.

### Phase 3: Bundle Packaging, Runbook #7 & `guap-e2e` Verification
- [x] Implement Runbook #7 (`usb_offline_triage`) and edge-case status reporting in `guap-runbooks`.
- [x] Extend `guap bundle create --profile usb-forensics` and `guap bundle verify`.
- [ ] Update `guap-iced` (`tiny-skia`) and `guap-win32` with active profile badges and `RO PASS` / `RW ALERT` mount indicators.
- [ ] Add `guap-e2e` Tier-4 checks for catalog parity (`329` tools), `-32003` refusal, zero-write disk checksums, and cross-OS R4 compliance.

---

## Planned CLI Workflow Examples

```bash
guap bundle create --profile usb-forensics --out ./dist/guap-usb-forensics
guap bundle verify --dir ./dist/guap-usb-forensics
guap status --profile usb-forensics --evidence-root /mnt/evidence/CASE-001 --custody-dir /custody/CASE-001
guap runbook run usb_offline_triage --profile usb-forensics --evidence-root /mnt/evidence/CASE-001 --custody-dir /custody/CASE-001
guap custody chain --baseline /custody/CASE-001/preboot_baseline.json --manifest /custody/CASE-001/custody_manifest.json --out /custody/CASE-001/chained_custody.json
guap custody verify --chain /custody/CASE-001/chained_custody.json
```
