# Runbooks and Approval Cards

## Seven Deterministic IT Runbooks (6 Live-Host + Runbook #7 Offline)

1. `health_and_security_posture` — Defender/WSC posture, critical services/drivers, and SMART volume health.
2. `slowdown_and_startup_triage` — Top CPU/RAM processes, logon startup autoruns, scheduled tasks, and disk I/O counters.
3. `crash_and_event_postmortem` — WER crash reports, minidumps, boot/shutdown EVTX events, and Prefetch execution timeline.
4. `storage_and_backup_audit` — Mounted volumes, SMART telemetry, folder growth, and Robocopy backup validation readiness.
5. `network_and_lan_triage` — Active TCP/UDP sockets, routing table, DNS latency, and LAN connectivity.
6. `mail_browser_device_rescue` — Browser profile discovery, PST/mailbox readiness, and Android ADB/Fastboot environment checks.
7. `usb_offline_triage` (Runbook #7, `--profile usb-forensics`) — Non-destructive Live-Boot-USB offline artifact triage (`verify_mounts` via `guap-volume`, refusing immediately if the evidence root fails host read-only/write-protection checks; followed by non-destructive offline existence checks for hives, event logs, and browser profiles, plus `generate_manifest`) with `--evidence-root` / `--custody-dir` write separation, edge-case status reporting (`VOLUME_ENCRYPTED`, `HIBERNATION_ACTIVE`, `SYSTEM_HIVE_MISSING`, `LIVE_ONLY_SKIPPED`), and chained `CustodyManifest` output.

## Human Approval Cards & Compensating Rollback

Any remediation staged via `guap stage` or `guap_stage_fix` executes `dry_run: true` first (or records an explicit simulated preview if the downstream schema lacks native `dry_run`) and inserts a `pending` row in `approval_cards` recording `label (os-user=...)`. Before execution, `guap approvals approve <card_id>` (or the Cockpit `Approve` button) re-validates the live preview and marks the card `stale` (`ApprovalStatus::Stale`) if target state drifted; on clean approval it executes the fix and writes `<card_id>.receipt.json` and `<card_id>.custody.json`.

### Human-Only Compensating Rollback Lifecycle (`RouterEngine::rollback_card`)
Executed Approval Cards whose `execution_result.rollback_snapshot` is marked `restorable: true` can be rolled back strictly by a human operator (via `guap approvals rollback <card_id> [--dry-run] [--json]` or Cockpit `1-Click Undo` / `RollbackCardGuiAction`; never exposed to the 6 LLM meta-tools):

1. **Profile Lockout**: Blocked with JSON-RPC `-32003` (`RouterError::PolicyDenied`) when `TargetProfile::UsbForensics` is active.
2. **Strict Receipt & Merkle Verification**: Before replaying any rollback, `RouterEngine::rollback_card()` runs `verify_custody_manifest_strict()` against `<card_id>.custody.json` and verifies `<card_id>.receipt.json` byte length, SHA-256, SHA-512, `card_id`, `status == "executed"`, and SQLite `custody_merkle_sha256` parity. Any tampered or missing receipt is rejected (`RouterError::CustodyChainTampered`).
3. **Preview (`--dry-run`) vs. Atomic State Transition**: With `--dry-run`, invokes downstream `guap/rollback` in `DryRunPreview` mode without mutating SQLite or host state. For live rollback, claims the card atomically inside `BEGIN IMMEDIATE` (`executed -> rolling_back`), invokes `SuiteCatalog::rollback_tool()` (`guap/rollback`), and transitions to `rolled_back` or `rollback_failed`.
4. **Chained Rollback Custody**: Persists `<card_id>.rollback.receipt.json` and `<card_id>.rollback.custody.json` parent-chained from the approval `CustodyManifest` (`manifest.chain_from_parent(&approval_manifest)`) and appends `rollback_card:<status>` to `custody_log`.
