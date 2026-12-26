# Changelog

All notable changes use [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) structure. The project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

- Read bare hook booleans such as `enabled` and `parallel` as true while preserving explicitly empty values as false.
- Encode SARIF artifact locations as URI references, preserving special characters and Unicode paths; use file URIs for hooks outside the repository.
- Protect Git metadata, effective hook directories, inspected hooks/configuration, and symbolic links from report output.
- Reject report output to existing files with multiple hard links to prevent overwriting hooks or Git metadata through another filename.

### Added

- An evidence-first workflow for traditional and configured hook diagnosis.

### Security

- Pin every Action in copyable workflow examples to an immutable commit SHA and test the invariant.

## [0.1.0] - 2026-08-31

### Added

- Read-only diagnosis of effective traditional Git hook paths.
- File, symlink, executable-bit, exact-name, sample, BOM, CRLF, shebang, and interpreter checks.
- Provenance-aware parsing of `core.hooksPath` and configured hooks.
- Git 2.54 configured-hook and Git 2.55 event/parallel compatibility checks.
- Linked-worktree and shadowed-install diagnostics.
- Text, JSON, Markdown, and SARIF reports with stable rule IDs.
- Cross-platform CLI, Composite Action, examples, and release automation.

[Unreleased]: https://github.com/cuijialin8888-code/git-hook-doctor/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/cuijialin8888-code/git-hook-doctor/releases/tag/v0.1.0
