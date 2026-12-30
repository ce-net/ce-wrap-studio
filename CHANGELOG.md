# Changelog

All notable changes to `ce-wrap-studio` are documented in this file.

## [v1.0.0] - 2026-12-30

### Added
- Reference wrapped open-source `.cell/` capability templates (`apps/wrap`, `apps/t3-code`, `apps/canvas-oss`, `apps/docs-oss`) with `TRANA-CAP-CONTENT-1.0` discovery and `ce://market` listings.
- Dual open-source license (`MIT OR Apache-2.0`), `.gitignore`, and clean version control.

### Pending Port to Pure Blood / Rust (`src-commit` Gate)
- `bin/ce-wrap-cap` (held untracked locally pending Blood/Rust port per `src-commit` script gate)

### Verification
- Pre-push security scan: `0` real secrets, `0` personal paths, `0` large binaries, `src-commit` pre-commit hook PASSED without `--no-verify`.

### Rollback Target
- Initial release (`v1.0.0`). Revert via `git checkout v1.0.0`.
