# Changelog

All notable changes to Orbit SQL are recorded here.

## [Unreleased]

### Fixed

- Declare Pydantic as a runtime dependency because SQL repositories and adapters expose Pydantic
  models.
- Audit dependencies in CI and set the pytest asyncio fixture scope explicitly.
