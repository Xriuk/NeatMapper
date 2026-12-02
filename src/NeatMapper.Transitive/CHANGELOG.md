# Changelog

## [6.5.0] - Unreleased

### Changed

- The assembly is now marked as CLSCompliant.
- Updated NeatMapper dependency version.


## [6.4.0] - 2026-08-04

### Changed

- Updated NeatMapper dependency version.

### Added

- .NET 10.0 support.


## [6.3.0] - 2026-03-05

### Changed

- Updated NeatMapper dependency version.

### Fixed

- `TransitiveMapper`/`AsyncTransitiveMapper` now correctly ignores itself in nested maps to avoid infinite recursion.


## [6.2.0] - 2026-02-24

### Changed

- Updated NeatMapper dependency version.


## [6.1.1] - 2025-12-29

### Changed

- Updated NeatMapper dependency version.


## [6.1.0] - 2025-12-23

### Changed

- Updated NeatMapper dependency version.


## [6.0.0] - 2025-08-05

### Removed

- .NET Framework 4.7 support.

### Changed

- Updated NeatMapper dependency version.

### Added

- .NET 9.0 support.


## [5.4.0] - 2025-05-31

### Changed

- Updated NeatMapper dependency version.


## [5.3.0] - 2025-05-24

### Changed

- Updated NeatMapper dependency version.


## [5.2.0] - 2025-05-19

### Changed

- Updated NeatMapper dependency version.

### Fixed

- Dependency Injection (DI) now uses `IOptionsMonitor<T>` instead of `IOptionsSnapshot<T>` to allow instantiating services for all the lifetime options.


## [5.1.0] - 2025-05-18

### Changed

- Updated NeatMapper dependency version.

### Fixed

- Added internal null checks.
- `params object[]` nullability in extensions overloads.


## [5.0.0] - 2024-11-03

- Initial version (version matching NeatMapper package)