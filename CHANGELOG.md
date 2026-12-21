# Changelog

All notable changes to Pure.Diagram.RichRelationalModel.EFCore are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [0.1.0-preview.4.0.0] — 2026-12-21

### Changed

- **Breaking:** updated `Pure.Diagram.RichRelationalModel.EFCore.Models.Configurations` to
  `0.1.0-preview.4.0.0`. The diagram → diagram type foreign key (`TypeId`) now uses
  `ON DELETE RESTRICT` instead of cascading: a diagram type that diagrams still use can no
  longer be deleted (previously deleting it silently deleted those diagrams and their
  series). Delete those diagrams first. Your next migration drops and re-adds this foreign
  key with `ON DELETE RESTRICT`; data is kept. The series → diagram foreign key still
  cascades.
- **Breaking:** the entity models now come from
  `Pure.Diagram.RichRelationalModel.EFCore.Models` `0.1.0-preview.4.0.0`, whose models throw
  `NotSupportedException` from `Equals`, `GetHashCode` and `ToString`. The package now
  brings Pure.Primitives 4.1.0.

## [0.1.0-preview.3.0.0] — 2026-12-17

### Changed

- **Breaking:** Updated `Pure.Diagram.RichRelationalModel.EFCore.Models.Configurations` to
  `0.1.0-preview.3.0.0`. Diagram series now carry a `Color` (a hex `#RRGGBB` string), and the
  series table gets a new required `Color` column (max length 7). Databases created with an
  earlier version need this column added.

## [0.1.0-preview.2.3.0] — 2026-11-11

### Added

- Added `net11.0` as a target framework. All existing target frameworks are kept.

### Changed

- Updated `Pure.Diagram.RichRelationalModel.EFCore.Models.Configurations` to
  `0.1.0-preview.2.3.0`.

## [0.1.0-preview.2.2.0] — 2026-10-24

- Maintenance release: dependency and build updates.
- Updated `Pure.Diagram.RichRelationalModel.EFCore.Models.Configurations` to
  `0.1.0-preview.2.2.0`.
- The package now includes `README.md`.

## [0.1.0-preview.2.1.0] — 2026-06-25

- Maintenance release: dependency and build updates.

## [0.1.0-preview.2.0.1] — 2026-06-10

- Maintenance release: dependency and build updates.

## [0.1.0-preview.2.0.0] — 2026-04-20

### Changed

- **Breaking:** `DiagramDbContext.Series` changed from `DbSet<SeriesEFCoreModel>` to
  `DbSet<DiagramSeriesEFCoreModel>`.
- **Breaking:** the configuration applied to the series entity in `OnModelCreating`
  changed from `SeriesConfiguration` to `DiagramSeriesConfiguration`.

## [0.1.0-preview.1.0.1] — 2026-02-18

- Maintenance release: dependency and build updates.

## [0.1.0-preview.1.0.0] — 2026-02-18

- Maintenance release: dependency and build updates.

## [0.1.0-preview.0.3.1] — 2026-02-18

- Maintenance release: dependency and build updates.

## [0.1.0-preview.0.3.0] — 2026-02-18

- Maintenance release: dependency and build updates.

## [0.1.0-preview.0.2.0] — 2026-02-17

### Fixed

- `DiagramDbContext` is now `public` (previously `internal`, so it could not be
  constructed or used from outside the assembly).

## [0.1.0-preview.0.1.0] — 2026-02-17

### Added

- Initial release: `DiagramDbContext`, an EF Core `DbContext` for the Pure.Diagram
  RichRelationalModel. Exposes `Diagrams` (`DiagramEFCoreModel`), `Types`
  (`DiagramTypeEFCoreModel`), and `Series` (`SeriesEFCoreModel`) `DbSet` properties,
  and applies `DiagramConfiguration`, `DiagramTypeConfiguration`, and
  `SeriesConfiguration` in `OnModelCreating`.
