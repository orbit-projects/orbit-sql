# Changelog

All notable changes to Orbit SQL are recorded here.

## [Unreleased]

### Fixed

- Remove workspace-specific install commands from public guides and the runnable example.
- Declare Pydantic as a runtime dependency because SQL repositories and adapters expose Pydantic
  models.
- Audit dependencies in CI and set the pytest asyncio fixture scope explicitly.
- Replace manifest and source inventories and release checklists with the actual SQL contracts,
  transaction semantics, and provider verification boundaries.
