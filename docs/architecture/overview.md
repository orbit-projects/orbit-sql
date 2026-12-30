# Architecture and contracts

`orbit-sql` defines provider-neutral async SQL contracts and supplies a typed repository and unit of
work. Database drivers live in separate SQLite, MySQL, and PostgreSQL adapters. Applications choose
and register a provider explicitly; the registry does not import packages or discover entry points.

Queries use positional `$1`, `$2`, … placeholders across providers. Provider adapters translate
those placeholders to native driver parameters. `SQLRepository` validates fixed table and column
identifiers and binds entity values. It does not parse arbitrary SQL or infer safe dynamic
identifiers.

Standalone writes commit before `execute()` returns. Explicit transaction contexts and
`SQLUnitOfWork` group operations atomically according to the selected provider. Cancellation or
connection loss during commit can leave the outcome unknown. `fetch_all()` returns detached rows up
to the supplied bound and rejects excess results.

Primary reads are the default. Providers may implement `SQLReadRouting` for explicit read-only
replica reads. Repository mutations and unit-of-work transactions stay on the primary. The contract
provides no driver, ORM, migration runner, schema discovery, automatic retry, or cross-database
transaction.
