# Orbit SQL: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
pip-audit --skip-editable --progress-spinner off
```

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

## Release readiness

The package manifest currently declares `0.1.0a1`. CI validates the Python 3.11–3.14 matrix,
dependency audit, and wheel/source build, but has no package-publishing job. Package CI installs the
SQLite adapter; it does not establish MySQL or PostgreSQL wire behavior or release provenance.

Before a release:

- Update the package version and changelog. Review Python support, `orbit-data` and Pydantic
  dependency bounds, license metadata, and the packaged README.
- Require the hosted matrix, dependency audit, and both distribution builds on the exact release
  commit.
- Install and exercise the wheel and source distribution in a clean environment. Inspect archive
  contents and metadata, including `Requires-Python` and dependency constraints.
- Verify the SQL contract against each adapter version intended for the release. Cover bound values,
  transaction commit and rollback, cancellation, connection cleanup, conflict mapping, primary and
  replica routing, and ambiguous commit outcomes with deterministic tests. Record MySQL/PostgreSQL
  service evidence separately when required for an adapter release.
- Confirm compatible `orbit-data`, SQLite, MySQL, and PostgreSQL distributions are available on the
  configured package index before publishing a range that depends on them.
- Add and review a protected publishing workflow with artifact provenance and short-lived
  credentials, such as trusted publishing with OIDC where the registry supports it. Verify registry
  ownership and release permissions before enabling publication.

Do not infer adapter wire compatibility or database deployment readiness from this provider-neutral
contract's CI alone.

## Contribution expectations

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.
