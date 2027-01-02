# sql-builder

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency, type-safe SQL query builder (`SELECT` / `INSERT` / `UPDATE` / `DELETE` / `JOIN` / subqueries) and a deterministic versioned migration planner for PostgreSQL, MySQL, and SQLite.

All rendered SQL is paired with an ordered `List[SqlParam]` that maps 1:1 to the workspace database drivers, so business values never get interpolated into SQL text.

## Features

- **Three dialects with exact placeholder and quoting rules**:
  - `Dialect.Postgres`: `$1, $2, ...` placeholders and `"double-quoted"` identifiers (`postgres.QueryParams(sql, List[PgValue])`).
  - `Dialect.Mysql`: `?` placeholders and `` `backtick-quoted` `` identifiers (`mysql.QueryParams(sql, List[MysqlValue])`).
  - `Dialect.Sqlite`: `?` placeholders and `"double-quoted"` identifiers (`sqlite.Query(sql, List[Value])`).
- **Values and identifiers are strictly separated**:
  - Every business value is bound through `SqlParam` (`Null`, `Bool`, `Int`, `Float`, `Text`, `Bytes`) with helpers `OfNull/OfBool/OfInt/OfFloat/OfStr/OfText/OfBytes`.
  - `QuoteIdent(dialect, name)` rejects empty identifiers, NUL bytes, ASCII control characters, `;`, names longer than 128 bytes, empty segments (`a..b`, `.a`, `a.`), and more than two segments. Supported `table.column` names are quoted per segment with SQL-standard quote doubling (`""` or `` `` ``).
  - `Expr.RawUnsafe(sql, params)` / `Cond.RawUnsafe(sql, params)` is the only explicit, auditable raw-SQL escape hatch.
- **Fluent immutable builders**:
  - `SelectBuilder`: `From`, `Columns`/`Column`, `Distinct`, `Join`, `Where`, `WhereEq`, `WhereIn`, `WhereNotIn`, `GroupBy`, `Having`, `OrderBy`, `Limit`, `Offset`, `ForUpdate`, `Build`/`BuildWith`.
  - `InsertBuilder`: `Table`/`Into`, `Columns`/`Column`, `Value`/`Values`, `OnConflictDoNothing`, `Returning`, `Build`/`BuildWith`.
  - `UpdateBuilder`: `Table`, `Set`/`SetNull`, `Where`, `Returning`, `AllowFullTable`, `UnsafeUpdateWithoutWhere`.
  - `DeleteBuilder`: `Table`/`From`, `Where`, `Returning`, `AllowFullTable`, `UnsafeDeleteWithoutWhere`.
- **Full-table safety guard**: `UPDATE` and `DELETE` without a `WHERE` clause return `.UnsafeUpdateWithoutWhere` unless the caller explicitly opts in with `.AllowFullTable()` or `.UnsafeUpdateWithoutWhere()` / `.UnsafeDeleteWithoutWhere()`.
- **Safe empty-set semantics**: `WhereIn(col, [])` renders `1 = 0` (never invalid `IN ()`); `WhereNotIn(col, [])` renders `1 = 1`.
- **Conditions and subqueries**: `Eq/Ne/Lt/Lte/Gt/Gte/In/NotIn/Like/IsNull/IsNotNull/Between/And/Or/Not`, plus `Subquery`, `Exists`, `InSubquery`, and `NotInSubquery` with shared placeholder numbering and parameter budgets.
- **Hard budgets (`SqlLimits.Default()`)**: `maxParams = 4096`, `maxColumns = 256`, `maxJoins = 32`, `maxSubqueryDepth = 16`, `maxSqlBytes = 262144` (256 KiB). Adjacent threshold behavior is exact: `limit` passes, `limit + 1` returns `.LimitExceeded`.
- **Sans-IO migration planner (`migration.lin`)**:
  - `Migration { version, name, upSql, downSql }`, `AppliedMigration { version, name, checksum }`.
  - `Checksum(migration)` computes a canonical SHA-256 hex checksum over version, name, `upSql`, and `downSql` via `std.hash.Sha256`.
  - `PlanUp(migrations, applied)` sorts deterministically by version, rejects duplicate versions (`.DuplicateMigration`), verifies applied checksums (`.ChecksumMismatch`), and returns pending migrations in ascending version order.
  - `PlanDown(migrations, applied, steps)` returns the most recently applied migrations in descending version order.
  - `MigrationsTableDdl(dialect)` provides dialect-specific `schema_migrations` DDL.
- **Structured errors**: `SqlBuilderErrorKind { InvalidIdentifier; EmptyQuery; EmptySet; LimitExceeded; DuplicateMigration; ChecksumMismatch; UnsafeUpdateWithoutWhere }` and `SqlBuilderError { kind, message }`.

## Installation

```toml
[dependencies]
"lin-community/sql-builder" = "0.1.6"
```

```bash
lin fetch
```

Requires Lin `>=0.22.0`. This package is 100% pure Lin with zero third-party dependencies and zero `unsafe` in package source. Recent releases include single-pass `AppendIdentBytes`, zero-alloc `*Into` APIs, persistent clause chains, stack-coalesced batch `INSERT`, and modular DML/migration files.

## Quick Start

```lin
import sql_builder

pub fun Main() -> I64 {
	let roles: List[sql_builder.SqlParam] = [
		sql_builder.SqlParam.Text("admin"),
		sql_builder.SqlParam.Text("editor")
	]
	let builder = sql_builder.SelectBuilder.New()
		.From("users")
		.Columns(["users.id", "users.name"])
		.Distinct()
		.Join(.Left, "orders", "orders.user_id", "users.id")
		.WhereEq("users.active", sql_builder.SqlParam.Bool(true))
		.WhereIn("users.role", roles)
		.Where(sql_builder.Cond.Or([
			sql_builder.Cond.Eq("users.country", sql_builder.SqlParam.Text("US")),
			sql_builder.Cond.Gt("users.age", sql_builder.SqlParam.Int(30))
		]))
		.OrderBy(sql_builder.OrderBy.Desc("users.id"))
		.Limit(20)
		.Offset(0)

	let built = match builder.Build(.Postgres) {
		.Ok(v) => v
		.Err(e) => {
			Println("sql-builder error: " + e.ToString())
			return 1
		}
	}
	Println(built.sql)
	// SELECT DISTINCT "users"."id", "users"."name" FROM "users"
	// LEFT JOIN "orders" ON "orders"."user_id" = "users"."id"
	// WHERE "users"."active" = $1 AND "users"."role" IN ($2, $3)
	// AND ("users"."country" = $4 OR "users"."age" > $5)
	// ORDER BY "users"."id" DESC LIMIT 20 OFFSET 0
	0
}
```

## Driver Parameter Mapping

`SqlParam` maps directly to the workspace drivers without importing any FFI driver into this pure package:

| `SqlParam` | `postgres.PgValue` | `mysql.MysqlValue` | `sqlite.Value` |
| :--- | :--- | :--- | :--- |
| `Null` | `PgValue.Null` | `MysqlValue.Null` | `Value.Null` |
| `Bool(v)` | `PgValue.Bool(v)` | `MysqlValue.Bool(v)` | `Value.Integer(if v { 1 } else { 0 })` |
| `Int(v)` | `PgValue.Int(v)` | `MysqlValue.Int(v)` | `Value.Integer(v)` |
| `Float(v)` | `PgValue.Float(v)` | `MysqlValue.Float(v)` | `Value.Float(v)` |
| `Text(v)` | `PgValue.Text(v)` | `MysqlValue.Text(v)` | `Value.Text(v)` |
| `Bytes(v)` | `PgValue.Bytes(v)` | `MysqlValue.Bytes(v)` | `Value.Blob(v)` |

## Migrations

```lin
import sql_builder

pub fun Main() {
	let migrations: List[sql_builder.Migration] = [
		sql_builder.Migration.New(2, "add_email", "ALTER TABLE users ADD COLUMN email TEXT", "ALTER TABLE users DROP COLUMN email"),
		sql_builder.Migration.New(1, "create_users", "CREATE TABLE users (id INTEGER PRIMARY KEY)", "DROP TABLE users")
	]
	let applied: List[sql_builder.AppliedMigration] = []
	let plan = match sql_builder.PlanUp(migrations, applied) {
		.Ok(p) => p
		.Err(e) => {
			Println(e.ToString())
			return
		}
	}
	Println(plan[0].name) // create_users (sorted deterministically by version)
	let ddl = sql_builder.MigrationsTableDdl(.Postgres)
	Println(ddl)
}
```

## Security Model

- **No value interpolation**: values are always emitted as dialect placeholders and pushed onto `BuiltSql.params` in SQL order. Injected payloads such as `' OR '1'='1'; DROP TABLE users;--` only exist in `params` and never appear in SQL text.
- **Identifier validation**: empty names, NUL, control characters, `;`, overlength names, empty segments, and more than two segments are rejected with `.InvalidIdentifier`. Embedded quote characters are escaped by doubling.
- **Explicit raw SQL only**: `Expr.RawUnsafe` / `Cond.RawUnsafe` is named `Unsafe` so call sites remain auditable. Raw SQL text is emitted verbatim with dialect-native placeholders; its bound params still count toward `maxParams` and its size toward `maxSqlBytes`.
- **Fail-closed full-table guards**: accidental `UPDATE`/`DELETE` without `WHERE` is rejected by default.
- **Budget enforcement**: checks occur before/during rendering and allocation; `.LimitExceeded` is returned at the exact configured thresholds.

## Testing & Benchmarks

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin bench --opt speed --time 100ms --samples 3 .
```

## Performance Benchmarks

Measured on `aarch64-macos` (Apple Silicon) with `lin bench --opt speed --time 100ms --samples 3 .` (`Lin 0.22.0`, `0.1.6`, `0 unsafe`, pure Lin):

| Benchmark | `0.1.6` Median | Mean | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchSelectSimple3Params` | 3.2 us | 3.4 us | 1.4 KB | 12 |
| `BenchSelectSimple3ParamsInto` (zero-alloc) | 1.4 us | 1.4 us | **0 B** | **0** |
| `BenchSelectComplex10Params2Joins` | 7.8 us | 7.8 us | 3.8 KB | 25 |
| `BenchSelectComplex10Params2JoinsInto` (zero-alloc) | 4.6 us | 4.6 us | **0 B** | **0** |
| `BenchInsertBatch100Rows` | 10.3 us | 10.5 us | 16.5 KB | 11 |
| `BenchInsertBatch100RowsInto` (zero-alloc) | 7.2 us | 7.2 us | **0 B** | **0** |
| `BenchMigrationPlan100Versions` | 19.5 us | 19.4 us | 9.6 KB | 4 |

Notes:
- `0.1.6` upgrades fully to `Lin 0.22.0` GA, splits DML (`insert.lin`, `insert_values.lin`, `update.lin`, `delete.lin`) and migration (`migration.lin`, `migration_checksum.lin`, `migration_sort.lin`) into cohesive acyclic modules with 100% SemVer compatibility (`0 breaking`), and keeps zero `unsafe` blocks.
- Zero-alloc `BuildInto`/`BuildWithInto` across `SelectBuilder`, `InsertBuilder`, `UpdateBuilder`, and `DeleteBuilder` plus `PlanUpInto`, O(1) persistent clause chains, stack-coalesced identifier quoting & batch INSERT row formatting, and stack-bitset + coalesced SHA-256 migration planning all remain intact.
- All benchmarks enforce full identifier validation, quoting, SQL-comment rejection, limits checks, and SHA-256 checksum verification on every iteration.

## Known Limitations

- `RawUnsafe` emits caller SQL verbatim; the caller must supply dialect-native placeholders and audit the fragment. Prefer typed `Cond` variants.
- `SELECT` requires `From(table)`; v0.1.0 does not model CTEs, set operations (`UNION`), window functions, or arbitrary FROM subqueries (subqueries in `WHERE` are supported via `Subquery` / `Exists` / `InSubquery` / `NotInSubquery`).
- MySQL 8 does not support `RETURNING`; `InsertBuilder/UpdateBuilder/DeleteBuilder.Returning` still emits the requested deterministic clause, so avoid `Returning` on MySQL targets or adapt at the driver layer. `OnConflictDoNothing` renders `INSERT IGNORE` on MySQL and `ON CONFLICT DO NOTHING` on PostgreSQL/SQLite.
- SQLite ignores `FOR UPDATE`; `SelectBuilder.ForUpdate` emits it when requested.
- Identifiers are validated for length/control characters/semicolons and safely quoted, but SQL reserved words must still be used with the quoting provided (which is always applied). Identifiers max out at 128 bytes and 2 dot-separated segments.
- Migrations are planning-only (Sans-IO): transactional execution, locking, and recording applied rows remain the caller's responsibility. Applied checksums detect tampering with version/name/upSql/downSql; applied versions missing from the supplied migration set are rejected as `.ChecksumMismatch`.
- Builders use value-semantic method chaining (lists are copied on mutation) so a builder can be shared read-only across coroutines. `InsertBuilder.Values` copies the outer row list but keeps references to caller row lists and values; treat passed rows/params as immutable after handing them to a builder.
- `Cond.Not` is stored internally as `NotOf(List[Cond])` to avoid direct recursive enum payload layout issues; the public `Cond.Not(cond)` constructor remains available.

## License

Apache-2.0. See [LICENSE](LICENSE).
