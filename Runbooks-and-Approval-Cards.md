# Runbooks and Approval Cards

## Six Core v1 Deterministic IT Runbooks

1. `health_and_security_posture` — Defender/WSC posture, critical services/drivers, and SMART volume health.
2. `slowdown_and_startup_triage` — Top CPU/RAM processes, logon startup autoruns, scheduled tasks, and disk I/O counters.
3. `crash_and_event_postmortem` — WER crash reports, minidumps, boot/shutdown EVTX events, and Prefetch execution timeline.
4. `storage_and_backup_audit` — Mounted volumes, SMART telemetry, folder growth, and Robocopy backup validation readiness.
5. `network_and_lan_triage` — Active TCP/UDP sockets, routing table, DNS latency, and LAN connectivity.
6. `mail_browser_device_rescue` — Browser profile discovery, PST/mailbox readiness, and Android ADB/Fastboot environment checks.

## Human Approval Cards

Any remediation staged via `guap stage` or `guap_stage_fix` executes `dry_run: true` first (or synthesizes a safe non-executing preview if the downstream schema lacks `dry_run`) and inserts a `pending` row in `approval_cards`. A human operator reviews and approves it via `guap approvals approve <card_id>`.
