# Changelog

All notable changes to the SuperDB IntelliJ plugin will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [0.2.0.0] - 2026-03-03

### Added
- `CHARACTER` PostgreSQL type alias for syntax highlighting

### Changed
- Updated LSP server to v0.2.0.0
- Synced grammar with brimdata/super (commit 39d3320)
- Updated versioning scheme to match super's semver (0.2.0.0 = super 0.2.0, plugin release 0)
- Removed Windows platform from LSP binary downloads (not available upstream)
- Added curl-only fallback to download script (no gh/super CLI required)
- Updated /sync command for new versioning format

## [0.51231.1] - 2025-01-04

### Added
- `FILTER` SQL keyword for window function support (e.g., `count(*) FILTER (WHERE ...)`)
- `FLOAT` and `INT` PostgreSQL type aliases

### Changed
- Updated LSP server to v0.51231.1
- Synced grammar with brimdata/super (commit 5ea0cb5d)
