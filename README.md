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
"lin-community/sql-builder" = "0.1.2"
```

```bash
lin fetch
```

Requires Lin `>=0.22.0`. This package is 100% pure Lin with zero third-party dependencies and zero `unsafe` in package source. Recent `0.1.2` optimizations include single-pass `AppendIdentBytes`, lazy builder lists, template batch `INSERT`, and zero-alloc migration checksums.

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
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## Performance Benchmarks

Measured on `aarch64-macos` (Apple Silicon) with `lin bench . --samples 5 --time 200ms` (`Lin 0.22.0-rc.1`, `0 unsafe`, pure Lin):

| Benchmark | `0.1.3` Baseline | `0.1.4` Optimized | Speedup | B/op (`0.1.3 -> 0.1.4`) | allocs/op (`0.1.3 -> 0.1.4`) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchSelectSimple3Params` | 2.9 us | 2.8 us | **1.04x** | 2.1 KB -> 1.4 KB | 14 -> 12 |
| `BenchSelectSimple3ParamsInto` (zero-alloc) | 2.9 us (allocating) | 1.3 us | **2.23x** | 2.1 KB -> **0 B** | 14 -> **0** |
| `BenchSelectComplex10Params2Joins` | 9.0 us | 7.5 us | **1.20x** | 5.7 KB -> 3.8 KB | 34 -> 25 |
| `BenchSelectComplex10Params2JoinsInto` (zero-alloc) | 9.0 us (allocating) | 4.2 us | **2.14x** | 5.7 KB -> **0 B** | 34 -> **0** |
| `BenchInsertBatch100Rows` | 12.6 us | 9.7 us | **1.30x** | 14.6 KB -> 16.5 KB | 11 -> 11 |
| `BenchInsertBatch100RowsInto` (zero-alloc) | 12.6 us (allocating) | 6.9 us | **1.83x** | 14.6 KB -> **0 B** | 11 -> **0** |
| `BenchMigrationPlan100Versions` | 27.9 us | 16.5 us | **1.69x** | 10.5 KB -> 9.6 KB | 10 -> 4 |

Notes:
- `0.1.4` removes the last `unsafe` block (`1 -> 0 unsafe`), adds zero-alloc `BuildInto`/`BuildWithInto` across `SelectBuilder`, `InsertBuilder`, `UpdateBuilder`, and `DeleteBuilder` plus `PlanUpInto`, introduces O(1) persistent clause chains, stack-coalesced identifier quoting & batch INSERT row formatting, and stack-bitset + coalesced SHA-256 migration planning.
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
