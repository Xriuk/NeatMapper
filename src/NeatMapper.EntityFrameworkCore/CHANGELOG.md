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


## [6.2.0] - 2026-02-24

### Changed

- Updated NeatMapper dependency version.


## [6.1.1] - 2025-12-29

### Changed

- Updated NeatMapper dependency version.


## [6.1.0] - 2025-12-23

### Changed

- Updated NeatMapper dependency version.
- Reworked EF Core `IModel` retrieval in dependency injection, which allows greater flexibility in case the DbContext has other DI dependencies.


## [6.0.0] - 2025-08-05

### Removed

- .NET Framework 4.7 support.

### Changed

- Updated NeatMapper dependency version.
- Refactored internal code to improve reusability.

### Added

- .NET 9.0 support.


## [5.4.0] - 2025-05-31

### Changed

- Updated NeatMapper dependency version.
- Updated EntityFrameworkCore dependency version.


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

### Added

- `EntityFrameworkCoreOptions` and `EntityFrameworkCoreMappingOptions` `IgnoreNullEntities` which can prevent adding `null` entities to the destination collections, and only return found entities.
- `EntityFrameworkCoreMapper` can now convert keys (single, composite, collections) to predicate expressions (`Expression<Func<Entity, bool>>`).

### Fixed

- Upgraded `Microsoft.EntityFrameworkCore` dependency version to minimum (6.0.35 for .NET6/7 and 8.0.10 for .NET8) to fix [reported vulnerability with Microsoft.Extensions.Caching.Memory](https://github.com/advisories/GHSA-qj66-m88j-hmgj).
- `ServiceCollectionExtensions` `AddNeatMapperEntityFrameworkCore` fixed null check.
- Added internal null checks.
- Fixed null `MappingOptions` in merge maps.


## [5.0.0] - 2024-11-03

### Removed

- `EntitiesRetrievalMode.Remote` value removed.

### Changed

- `EntitiesRetrievalMode.Local` value renamed to `EntitiesRetrievalMode.LocalOnly`.
- `EntityFrameworkCoreMatcher` now matches owned types which have a primary key (those used inside collections). The key configuration must be the same for all owned type instances (excluding foreign primary keys to parent entity).
- Updated NeatMapper dependency version and corrected breaking changes (see NeatMapper changelog).
- Adjusted Dependency Injection configuration since now collection mappers of NeatMapper core package are added in PostConfiguration there's no need to check them before adding EF Core mappers.

### Added

- `AsyncEntityFrameworkCoreMapper` now supports `IAsyncEnumerable<T>`, as source or destination for new maps and as source for merge maps.

### Fixed

- Fields are now correctly supported as primary keys.
- `EntityFrameworkCoreMapper` and `AsyncEntityFrameworkCoreMapper` when mapping collections now correctly return the destination collection if source collection is null.


## [4.0.0] - 2024-07-16

### Changed

- Updated NeatMapper dependency version.


## [3.1.0] - 2024-04-26

### Changed

- Updated NeatMapper dependency version.
- `EntityFrameworkCoreMatcher` now handles shadow keys too, and now it requires a `DbContext` type and optionally a `ServiceProvider` in its constructor.
- Instead of `TaskCanceledException` which where caught and re-thrown directly by maps and mappers (instead of being wrapped in `MappingException` like the others) now `OperationCanceledException`s are caught and re-thrown, this is backwards compatible, since `TaskCanceledException` is derived from it, but now other exceptions can be caught too.
- `EntityFrameworkCoreProjector` no longer throws `MapNotFoundException` in case of a disposed `DbContext`, instead the exception is now wrapped in a `ProjectionException`.

### Added

- .NET 8.0 support.

### Fixed

- `AsyncEntityFrameworkCoreMapper` now correctly resolves the `DbContext` from an overridden `IServiceProvider` from `AsyncMapperOverrideMappingOptions` instead of `MapperOverrideMappingOptions`
- Added optional `IServiceProvider` parameter to `EntityFrameworkCoreProjector` to provide `DbContext` instances to project shadow keys during compilation
- Fixed some conditional null checks, which apparently worked even if broken somehow, and managed to pass the tests...
- `EntityFrameworkCoreMatcher` now correctly handles default values for keys (eg: allows to match an entity with a key with value 0)
- Fixed `EntityFrameworkCoreProjector`'s `DbContext` retrieval


## [2.2.0] - 2024-02-03

### Changed

- Updated NeatMapper dependency version.

### Added

- `EntityFrameworkCoreMapper` and `AsyncEntityFrameworkCoreMapper` now implement respectively `IMapperFactory` and `IAsyncMapperFactory`.
- `EntityFrameworkCoreMatcher` now implements `IMatcherFactory`.


## [2.1.0] - 2023-12-05

### Changed

- `EntityFrameworkCoreMapper` and `AsyncEntityFrameworkCoreMapper` will now map only keys to entities.
- Dependency Injection (DI) extension methods with lifetime parameters are now marked as obsolete, and will be removed in the next major version. The lifetime of the EF Core mappers/matcher/projector is now the same as the one of the corresponding core service (eg: `EntityFrameworkCoreMapper` will have the same lifetime as `IMapper` and all the other core mappers).
- Updated NeatMapper dependency version.

### Added

- `EntityFrameworkCoreProjector` which projects entities into their keys (even shadow ones), it is also used in `ProjectionMapper` and enables also mapping entities into their keys.

### Fixed

- `EntityFrameworkCoreMatcher` now correctly throws `MapNotFoundException` instead of `MatcherNotFound`.


## [2.0.0] - 2023-11-12

- Initial version (version matching NeatMapper package).