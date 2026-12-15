# Building, Testing, and CI/CD

## Offline Build & Verification

Requires **Rust `1.89+`** (`edition = "2024"`).

```powershell
cargo fmt --all -- --check
cargo test --workspace --offline
cargo clippy --workspace --all-targets --offline -- -D warnings
```

- Windows MSVC and GNU targets embed a `16 MiB` stack size (`.cargo/config.toml`) and a `Microsoft.Windows.Common-Controls` `6.0.0.0` `app.manifest` in `guap-win32/build.rs`.

## GitHub Actions CI, CodeQL & Policy G10 Releases

- **`.github/workflows/ci.yml`**: Cross-platform CI (`ubuntu-latest`, `windows-latest`) running `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test --workspace`, release builds, and `cargo-deny` (`advisories bans licenses sources`).
- **`.github/workflows/codeql.yml`**: Automated GitHub CodeQL static security scanning covering Rust source code and GitHub Actions workflows on pushes, pull requests, and weekly schedules.
- **`.github/workflows/release.yml`**: Multi-platform release pipeline governed by **GUAP Policy G10** (`YYYY.MM.DD-<h4 >` UTC date + 4-character lowercase commit SHA Git tags; Cargo SemVer `YYYY.M.D+<h4 >`) with protected `release-approval` environments, MSVC CFG + `/CETCOMPAT` hardening, `SBOM-crates.txt`, and `SHA256SUMS.txt`.


> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.
