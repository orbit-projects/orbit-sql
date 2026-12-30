# Development

From the package directory, install development dependencies and run the local checks:

```bash
python -m pip install -e '.[dev]'
pip-audit --skip-editable --progress-spinner off
pytest
ruff check src tests
ruff format --check src tests
mypy
```

The test suite uses the SQLite provider for repository and unit-of-work integration cases. It does
not establish MySQL or PostgreSQL wire behavior, server durability, failover, TLS, or replica
consistency. Use each adapter's documented checks against disposable services for provider-specific
behavior. Report local checks, hosted CI, and live database evidence separately.

## Contributions

Add focused regression coverage for contract changes. Update the README and relevant guide when
parameter binding, transaction outcomes, row bounds, read routing, or resource ownership changes.
