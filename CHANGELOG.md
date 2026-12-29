# Changelog

All notable changes to this package are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/). The notes of versions up to 0.1.1 are in the
[releases](https://github.com/eskiu-packages/compress/releases).

## [Unreleased]

### Changed

- Finding a file of a zip by name uses a hash index: extracting every file of a large one by name was
  quadratic.

### Fixed

- `extract_all` has a limit for the total size (`total_limit`, 16 GB unless changed) and refuses
  files that share their data.
- Names Windows gives a meaning (`CON`, `NUL`, `a.txt:x`) are refused there.
- Several threads may read archives at the same time.
