# Orbit SQL

`orbit-sql` defines Orbit's provider-neutral SQL contract and implements SQL repositories and
transaction-scoped units of work. It does not include a database driver. SQLite, MySQL and
PostgreSQL implementations are installed from `orbit-sql-sqlite`, `orbit-sql-mysql` and
`orbit-sql-postgres` respectively.

Install Orbit Core, Orbit Data, Orbit SQL, and one provider from the package source selected for the
application. Provider packages remain separate so applications can choose a database driver.

Applications use the same async `SQLDatabase`, bounded `SQLRow`, execution metadata and
`SQLTransaction` types for each provider. Queries use positional `$1`, `$2`, … placeholders. Provider
adapters bind those values safely using their native driver conventions. `SQLRepository` accepts
fixed table/column mappings and Pydantic entities; identifiers are validated and quoted, while
runtime values are always bound parameters. `SQLUnitOfWork` scopes repositories to one provider
transaction and commits on normal exit or rolls back on exceptions and cancellation.

Successful writes executed directly on `SQLDatabase` are committed before the call returns. Use
`database.transaction()` or `SQLUnitOfWork` when several statements must succeed or roll back as
one unit. A failure or cancellation during commit can leave the final outcome unknown; do not
blindly retry non-idempotent writes without an application-level deduplication strategy.

Read routing is primary by default. Providers that implement `SQLReadRouting` may expose weighted
replicas. Select them for a repository's `get()` and `list()` calls with
`SQLRepository(..., read_preference=SQLReadPreference.REPLICA)`; provider-level `fetch_one()`,
`fetch_all()`, and `transaction()` also accept the preference directly. Repository mutations
always use the primary. Replica requests must be server-enforced read-only and fail when no replica
is configured. The generic contract does not parse SQL or infer query safety. Primary reads remain
the default for read-your-writes behavior, and `SQLUnitOfWork` rejects replica-configured
repositories to keep transactional reads and writes on the primary.

Providers may register a lazy resource at `SQL_DATABASE_KEY` through Core's container lifecycle.
The registry selects trusted adapter objects explicitly and never scans entry points or imports
packages automatically. No migrations, ORM, schema discovery, or generated identifiers are implied.

## Documentation

The package-specific guides cover [architecture](docs/architecture/overview.md), [operations and security](docs/operations/README.md), and [development](docs/development/README.md), with [security guidance](docs/security/overview.md). The [documentation index](docs/README.md) links to the full package overview and project policies.

## Development

```bash
python -m pip install -e '.[dev]'
pytest
ruff check .
mypy
```

The unit suite uses the separately maintained SQLite adapter. Make that provider available in the
development environment before running the suite.

This package is in alpha and its API is not stable. Unit tests use the separate SQLite adapter;
provider wire behavior and deployment characteristics need validation against live MySQL and
PostgreSQL services. It supports Python 3.11 through 3.14.

Licensed under Apache-2.0.

