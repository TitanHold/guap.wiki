# Security and Stability

1. **Zero Attack Surface:** `guap` never opens listening network ports.
2. **Loopback Enforcement:** `guap-llm` rejects any non-loopback endpoint (`LlmError::NonLoopbackEndpoint`) before opening a socket.
3. **Memory Safety:** `#![forbid(unsafe_code)]` across all 7 workspace crates.
4. **R4 Clean-Room Compliance:** Passes all 56 `guap-e2e --r4-check` rules (zero credential dumping, zero injection, zero API hooking).
