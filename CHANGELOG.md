# Changelog

All notable changes to `@arpadroid/tools` will be documented in this file.

## 1.1.3 - 2026-12-30

### Changed

- Synchronized every package version at `1.1.3`.
- Replaced local development file references with registry-resolvable ranges: `@arpadroid/module` at `^1.1.2` and other internal packages at `^1.1.0`.

## 1.1.2 - 2026-12-30

### Changed

- Synchronized the package and internal Arpadroid requirements with the coordinated `1.1.2` suite release.

## 1.1.1 - 2026-12-30

### Changed

- Synchronized the package version and release metadata with the coordinated Arpadroid `1.1.1` suite release.

## 1.1.0 - 2026-12-25

### Changed

- Aligned this package and its `@arpadroid` dependency requirements with the coordinated `1.1.0` release.

## 0.1.2 - 2026-12-24

### Fixed

- Allow `@arpadroid/tools-iso` versions from `0.0.3` through the end of the `0.0.x` line.

## 0.1.1 - 2026-12-24

### Fixed

- Removed the `NodeJS.Timeout` dependency from browser-facing search declarations.

## 0.1.0 - 2026-12-23

- Published the expanded ESM utility library and generated declaration entry points.

## 0.0.2 - 2026-12-23

- Corrected the `./object` export to target the browser object utility module.
- Added documented root, object, node, and HTML import paths.
- Added clean, lint, type-check, test, and publish lifecycle gates.
- Aligned development engine requirements with the shared Arpadroid build toolchain.
- Excluded tests and generated test/configuration declarations from the package tarball.
- Replaced outdated API documentation with examples for the published package.

### Migration

No runtime migration is required for root imports. Consumers that previously followed the nonexistent `src/objectTool` target should import browser object helpers from `@arpadroid/tools/object` and isomorphic object helpers from `@arpadroid/tools-iso/objectTool`.
