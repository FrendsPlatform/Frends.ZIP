# Changelog

## [2.2.0] - 2026-12-21

### Important

- This package adds migration file (migration.json) for automatic migration of parameters from the previous major version to 2.0.0. At the time of writing, this Frends feature is not available and will be added in a future Frends release.

## [2.1.0] 2026-11-04

### Fixed

- Reject ZIP entries with rooted paths or paths that escape the destination directory.

## [2.0.0] - 2026-11-03

### Changed

- Task now targets .NET 8.
- **[Breaking Change]** Task now returns a `Result` object with `Success`, `ExtractedFiles` and `Error` properties.
- **[Breaking Change]** Renamed the `Unzip Input Properties` and `Unzip Options` parameters to `Input` and `Options`.

### Added

- Added `ThrowErrorOnFailure` and `ErrorMessageOnFailure` options to control error handling. By default errors are still thrown.

## [1.4.0] - 2026-05-25

### Fixed

- Fix separators when extracting between different operating systems (e.g. Windows and Linux) to ensure correct file paths.

## [1.3.0] - 2025-12-29

### Fixed

- Fix repository url in metadata

## [1.2.0] - 2024-12-13

### Changed

- Drop DotNetZip in favour of ProDotNetZip because of security reasons
- DotNetZip has a HIGH severity directory traversal vulnerability (CVE reported Nov 2024) affecting versions 1.10.1
  through 1.16.0 with no patch available (package is deprecated)
- The migration to ProDotNetZip 1.20.0 addresses this security concern

## [1.1.0] - 2024-10-22

### Fixed

- Fixed issue with rename option writing the extracted files to wrong directory.

### Added

- DeleteZipFileAfterExtract option to enable the deletion of the source file.

## [1.0.3] - 2022-02-23

### Changed

- Added documentation link to task description

## [1.0.2] - 2022-02-23

### Changed

- Added package description

## [1.0.1] - 2022-02-23

- Maintenance

## [1.0.0] - 2022-02-23

### Added

- Initial implementation
