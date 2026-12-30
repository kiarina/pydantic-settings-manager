# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),

## [Unreleased]

### Changed

- Raised the minimum `pydantic` requirement to 2.5.0. Older 2.x releases publish no
  CPython 3.12 wheels, so the previous `>=2.0.0` floor could not actually be resolved
  on the minimum supported interpreter.
- The `pydantic` floor is now set per interpreter: 2.5.0 on Python 3.12, 2.8.2 on 3.13 and
  2.12.0 on 3.14, the first releases whose `pydantic-core` publishes wheels for each one.
- Refreshed locked dependencies and pinned the mise version used by CI to 2026.12.20.

### Added

- CI now runs the test suite on Python 3.14 and in a `--resolution lowest-direct` job
  that installs the lowest declared dependency versions on Python 3.12, 3.13 and 3.14.

### Fixed

- Removed a duplicate `upgrade` target from the `Makefile`.

## [3.8.0] - 2026-06-29

### Added

- Added a runnable `examples/app/` project mirroring the README Quick Start.
- Added an `examples` dependency group (`click`, `pyyaml`) for running the examples (`uv sync --group examples`).
- User configuration validation failures now raise a friendly `UserConfigError` (exported from the package root) instead of a raw `pydantic.ValidationError`. The message renders the offending fields in the same commented-YAML format as the configuration template, with a comment describing each error and the rejected input value when available. The module path is resolved to the public location that re-exports the settings manager. The original `ValidationError` is preserved as `__cause__`, and the raw error is still raised when the manager cannot be located by its public module path.

## [3.7.2] - 2026-06-29

### Removed

- No longer re-export `BaseSettings` and `SettingsConfigDict` from the package root. Import them directly from `pydantic_settings` instead.

## [3.7.1] - 2026-06-29

### Fixed

- In multi mode, the synthetic `DEFAULT_KEY` settings entry is no longer generated when a `default` key is configured. Previously it was always instantiated, causing settings classes with required fields to raise during cache rebuild even though that entry was never used.

## [3.7.0] - 2026-06-26

### Added

- Added `missing_module_policy` to `load_user_configs()` with `"error"`, `"warn"`, and `"ignore"` behaviors for optional modules.

### Changed

- Renamed `load_user_configs(policy=...)` to `update_policy=...` and `ConfigPolicy` to `ConfigUpdatePolicy`.

## [3.6.0] - 2026-06-22

### Changed

- Indented `generate_user_configs_yaml()` field description comments to make them easier to distinguish from field titles.

## [3.5.0] - 2026-06-22

### Changed

- Updated `generate_user_configs_yaml()` field comments to include concise type information.

## [3.4.0] - 2026-06-22

### Changed

- Improved `generate_user_configs_yaml()` comments with clearer configuration block separators, title colons, and multiline docstring/description handling.

## [3.3.0] - 2026-06-21

### Added

- Added the `pydantic-settings-manager generate-user-configs` CLI command for writing user settings YAML templates to stdout.
- Added `generate_user_configs_yaml()` to generate commented `user_settings.yaml` templates from existing settings managers.

### Changed

- Refactored the internal package and test layout to follow Crystal Architecture while keeping the top-level public API stable.
- Moved shared manager resolution into `_operations/resolve_settings_manager.py` and removed non-public package re-export modules.
- Updated `generate_user_configs_yaml()` to emit the structured multi-configuration format for `SettingsManager(..., multi=True)`.

## [3.2.0] - 2026-06-10

### Added

- `multi=True` mode now automatically falls back to `DEFAULT_KEY` (`"default"`) when no active or default configuration is explicitly set.

### Changed

- Removed unreachable code in `SettingsManager.settings` that would raise an error when `DEFAULT_KEY` wasn't found in the cache.

## [3.1.0] - 2026-06-10

### Added

- Multi mode now automatically falls back to `DEFAULT_KEY` (`"default"`) when no active or default configuration is explicitly set.

## [3.0.0] - 2026-06-10

### Breaking Changes

- Removed direct multi configuration format.
- Replaced multi configuration fields `key` and `map` with `default` and `configs`.
- Removed `get_settings_by_key()`.
- Multi mode no longer falls back to the first configuration when no active/default configuration is set.
- Multi mode now requires `configs` in `user_config`.

### Added

- Added `default` field for selecting the initial active configuration in multi mode.
- Added strict validation for multi configuration structure.
- Added `reset_user_config()` for clearing user configuration state.

### Changed

- Updated README and examples to use the v3 structured multi configuration format.
- `load_user_configs(policy=...)` now validates policy values.

## [2.7.1] - 2026-06-10

### Changed
- No changes

## [2.7.0] - 2026-05-06

### Added
- **Config Merge Policy**: Added `policy` parameter to `load_user_configs()` to control how configurations are applied
  - `"replace"` (default): replaces the existing `user_config` entirely (existing behavior, fully backward-compatible)
  - `"merge"`: deep-merges into the existing `user_config`; dicts are merged recursively, all other types (None, bool, int, float, str, list) are replaced
  - Useful when calling `load_user_configs()` multiple times on the same manager, e.g. applying a global config first and then environment-specific overrides
- Added `ConfigPolicy` type alias (`Literal["replace", "merge"]`) and exported it from the main package API

## [2.6.0] - 2026-03-01

### Added
- **Config Cleanup Helper**: Added `clear_user_configs()` to clear `user_config` for multiple modules in a single call
- Exported `clear_user_configs` from the main package API
- Added helper tests for `clear_user_configs()` including custom manager name handling
- Added `docs/README.md` to define document targets for internal docs flows

### Changed
- Refactored helper internals to share module/manager resolution and validation logic between `load_user_configs()` and `clear_user_configs()`
- Updated docs cheatsheet frontmatter to use `chat_model` and `tools_with_info` keys

## [2.5.1] - 2026-01-18

### Added
- Type aliases for better type safety and code clarity:
  - `ModuleName`: Type alias for module name strings
  - `UserConfig`: Type alias for single configuration dictionaries
  - `UserConfigs`: Type alias for multiple configurations (multi-mode)
- Exported new type aliases from main package for public use

## [2.5.0] - 2025-12-03

### Added
- **Configuration Aliases**: Multi-mode now supports aliases to reference the same configuration with different keys
  - Define aliases in `user_config` with `"aliases": {"dev": "development", ...}`
  - Supports multi-level aliases (alias of alias)
  - Circular reference detection with clear error messages
  - Useful for short names, service-specific keys, and migration scenarios
  - Works with both direct and structured configuration formats

## [2.4.0] - 2025-12-02

### Added
- `SettingsKey` type alias for better type safety and code clarity when working with configuration keys

### Changed
- **BREAKING**: Minimum Python version upgraded from 3.9 to 3.12
- Modernized codebase to use Python 3.12+ syntax (PEP 695):
  - `type` keyword for type aliases
  - Type parameter syntax for generic classes
- Updated CI to test only Python 3.12 and 3.13
- Updated mypy and ruff target versions to py312

### Removed
- **BREAKING**: Dropped support for Python 3.9, 3.10, and 3.11
- Removed `typing_extensions` dependency (no longer needed with Python 3.12+)

## [2.3.1] - 2025-10-13

### Fixed
- `get_settings()` now treats empty string `""` as `None`, returning current active settings instead of raising an error

## [2.3.0] - 2025-10-13

### Added
- **Bootstrap Pattern**: New `load_user_configs()` helper function for centralized configuration loading across multiple modules
- **Deep Merge Utility**: Exported `update_dict()` function for deep merging of nested configuration dictionaries
- **New Method**: `get_settings(key: str | None = None)` - More intuitive method for getting settings by key or current active settings
- Comprehensive documentation for Bootstrap Pattern with recommended implementation examples
- FAQ section covering common Bootstrap Pattern questions
- Project structure examples for multi-module applications
- Support for custom manager names in `load_user_configs()` (defaults to `settings_manager`)

### Changed
- **Documentation**: Major README restructure with improved organization and Table of Contents
- Enhanced Bootstrap Pattern section with production-ready examples
- Improved configuration file structure documentation with YAML examples
- Better separation between simple single-module and complex multi-module use cases

### Deprecated
- `get_settings_by_key(key: str | None)` - Use `get_settings(key)` instead (will be removed in v3.0.0)

### Removed
- Removed "Complex Settings with Nested Configuration" section from README (Pydantic-specific, not package-specific)

## [2.2.0] - 2025-09-08

### Added
- **Direct Configuration Format**: Multi-mode now supports direct configuration format `{"dev": {...}, "prod": {...}}` in addition to the existing structured format `{"key": "dev", "map": {...}}`
- Enhanced flexibility for multi-configuration setup with more intuitive API

### Changed
- `SettingsManager.user_config` setter in multi-mode now automatically detects configuration format
- Improved configuration format detection logic for better reliability
- Updated documentation and examples to showcase both configuration formats

### Fixed
- Simplified condition logic in configuration format detection
- Enhanced test coverage for both direct and structured configuration formats

## [2.1.0] - 2025-9-04

### Changed
- **API Enhancement**: `SettingsManager.get_settings_by_key()` now accepts `str | None` instead of just `str`
- When `None` is passed to `get_settings_by_key()`, it returns the current active settings (same behavior as empty string)
- Improved API consistency and flexibility for multi-mode configuration access

### Added
- Enhanced type annotations for better IDE support and type safety
- Additional test coverage for `None` parameter handling

## [2.0.0] - 2025-09-04

### Removed
- **BREAKING**: Removed deprecated classes as announced in v1.0.0:
  - `BaseSettingsManager`: Use `SettingsManager` instead
  - `SingleSettingsManager`: Use `SettingsManager(MySettings)` instead
  - `MappedSettingsManager`: Use `SettingsManager(MySettings, multi=True)` instead
- Removed internal implementation files: `base.py`, `single.py`, `mapped.py`, `deprecated.py`, `types.py`
- Removed `nested_dict` utility function (was only used by deprecated `SingleSettingsManager`)

### Changed
- Simplified package structure with only the unified `SettingsManager` class
- Reduced package size by removing deprecated code paths
- Cleaner API surface with only the recommended `SettingsManager` class

### Migration
- All functionality is available through the unified `SettingsManager` class
- No breaking changes for users already using `SettingsManager`
- See migration guide in README for upgrading from deprecated classes

## [1.0.3] - 2025-08-15

### Added
- Added support for Python 3.13
- Enhanced CI/CD pipeline to test against Python 3.13

### Changed
- Updated project classifiers to include Python 3.13 support
- Improved compatibility testing across all supported Python versions (3.9-3.13)

## [1.0.2] - 2025-08-15

### Fixed
- Fixed `get_settings_by_key` method to properly validate single mode usage
- Added proper error handling when `get_settings_by_key` is called in single mode
- Improved docstring for `get_settings_by_key` to clarify multi-mode requirement and empty key behavior
- Enhanced API consistency by restricting multi-mode specific methods to multi-mode only

## [1.0.1] - 2025-08-15

### Fixed
- Fixed BaseSettingsManager export to use original implementation instead of deprecated wrapper
- BaseSettingsManager no longer shows deprecation warning (only child classes do)
- Maintained backward compatibility for existing BaseSettingsManager usage

## [1.0.0] - 2025-08-15

### Added
- **NEW**: Unified `SettingsManager` class that replaces all previous managers
- Thread-safe operations with proper locking mechanisms
- Property-based API for more intuitive configuration management
- Support for both single mode (`SettingsManager(MySettings)`) and multi mode (`SettingsManager(MySettings, multi=True)`)
- Comprehensive migration guide in README
- New `active_key` property for cleaner multi-configuration switching
- Enhanced error messages with clear usage instructions
- Thread safety tests and stress testing examples

### Changed
- **BREAKING**: `BaseSettingsManager`, `SingleSettingsManager`, and `MappedSettingsManager` are now deprecated
- **BREAKING**: CLI args now use dict assignment (`manager.cli_args = {...}`) instead of dict access (`manager.cli_args[key] = value`)
- **BREAKING**: Multi-mode configuration no longer requires `"map"` wrapper
- Improved internal implementation with consistent map-based approach
- Enhanced type safety with better generic type handling
- Simplified API with property-based operations

### Deprecated
- `BaseSettingsManager`: Use `SettingsManager` instead (will be removed in v2.0.0)
- `SingleSettingsManager`: Use `SettingsManager(MySettings)` instead (will be removed in v2.0.0)
- `MappedSettingsManager`: Use `SettingsManager(MySettings, multi=True)` instead (will be removed in v2.0.0)

### Fixed
- Thread safety issues in concurrent environments
- Cache invalidation edge cases
- Memory leaks in long-running applications

## [0.2.2] - 2025-06-28

### Changed
- Version bump: 0.2.1 → 0.2.2
- Internal version sync in __init__.py
- docs: add section on pydantic-config-builder in README


## [0.2.1] - 2025-06-28

### Changed
- Version bump: 0.2.0 → 0.2.1
- Internal version sync in __init__.py

## [0.2.0] - 2025-06-28

### Changed
- **BREAKING**: Migrated from Poetry to uv for dependency management
- Modernized development toolchain with unified linting using ruff
- Updated to use PEP 621 compliant project metadata format
- Introduced PEP 735 dependency groups for flexible development environments
- Enhanced CI/CD pipeline to use uv instead of Poetry
- Improved type checking configuration with stricter MyPy settings
- Updated all development dependencies to latest versions

### Added
- Comprehensive development documentation in README
- Support for modular dependency groups (test, lint, dev)
- Enhanced linting rules including pyupgrade and flake8-comprehensions
- Migration guide for developers updating their local environment

### Removed
- Poetry configuration files (poetry.lock, pyproject.toml Poetry sections)
- Separate black, isort, and flake8 configurations (replaced by ruff)

## [0.1.2] - 2024-03-12

### Added
- Added py.typed file for better type checking support
- Improved package configuration and build process

## [0.1.1] - 2024-03-12

### Added
- Added detailed documentation in README.md
- Added example code for both SingleSettingsManager and MappedSettingsManager

### Fixed
- Improved type hints and documentation

## [0.1.0] - 2024-03-11

### Added
- Initial release
- Implemented SingleSettingsManager for managing single settings object
- Implemented MappedSettingsManager for managing multiple settings objects
- Support for loading settings from multiple sources
- Command line argument overrides
- Settings validation through Pydantic
