# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The **Unreleased** section accumulates changes as they land; its entries are
used verbatim as release notes when cutting a new release (the section is
then renamed to the new version and emptied).

## [Unreleased]

## [1.1.0] - 2026-12-29

### Changed

- Quota colors: percentages at 80 % and above are now shown in yellow,
  and at 95 % and above in red (previously the warning color started at
  80 % with a salmon/red tone and red only at 100 %).
- Updated dependencies (including reqwest 0.13 and httpmock 0.9) and
  refreshed the lockfile.
- Release archive now ships the settings binary; `install.sh` works from
  a source checkout and an extracted archive, from any cwd.
- CI actions updated (checkout v7.0.1, cache v6.1.0, upload-artifact
  v7.0.2, download-artifact v8.0.2, action-gh-release v3.1.1).

## [1.0.0] - 2026-11-25

### Added

- Multi-provider quota display: OpenCode Go and Z.ai Coding Plan side by
  side in the panel (logo + colored segments per provider).
- Settings window (own binary, spawned from the popup): provider
  dropdown, masked API-key input per row, sortable list with a divider
  line — rows above the line appear in the panel.
- API keys stored exclusively in the applet config (TOML, `0600`).
- Z.ai provider reads the (unofficial) monitor endpoint
  `api.z.ai/api/monitor/usage/quota/limit` — 5h/weekly token quotas plus
  the monthly MCP tool-call quota (popup only).

[Unreleased]: https://github.com/dennisreimann/cosmic-applet-token-quota/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/dennisreimann/cosmic-applet-token-quota/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/dennisreimann/cosmic-applet-token-quota/releases/tag/v1.0.0
