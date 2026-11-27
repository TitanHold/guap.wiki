# Building, Testing, and CI/CD

## Offline Build & Verification

```powershell
cargo fmt --all -- --check
cargo test --workspace --offline
cargo clippy --workspace --all-targets --offline -- -D warnings
```

- Windows MSVC and GNU targets embed a `16 MiB` stack size (`.cargo/config.toml`) and a `Microsoft.Windows.Common-Controls` `6.0.0.0` `app.manifest` in `guap-win32/build.rs`.
