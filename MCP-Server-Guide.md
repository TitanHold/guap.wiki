# MCP Server Guide

Instead of injecting 326 raw tool schemas (~50,000+ prompt tokens) into an LLM's context window, `guap mcp` (and `guap-mcp`) exposes **6 compact meta-tools (~800 tokens)** over JSON-RPC 2.0 (`2024-11-05`) `stdio`:

1. `guap_host_summary` — Host OS/CPU, discovered suites, tool counts, and pending Approval Cards.
2. `guap_run_runbook` — Runs one of the 6 deterministic IT runbooks and returns a `<1,500`-token digest + Merkle root.
3. `guap_find_tools` — Ranked search returning `1..=5` matching tool JSON schemas on demand.
4. `guap_call_readonly` — Executes any read-only tool across the 10 suites with row/byte caps.
5. `guap_stage_fix` — Runs a non-destructive `dry_run` preview and creates a `pending` Approval Card (never mutates without human sign-off).
6. `guap_manage_schedule` — Lists, inspects, or stages deterministic maintenance Job Profiles.
