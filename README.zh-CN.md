# sql-builder

[English](README.md) | 简体中文

纯 Lin、零依赖的类型安全 SQL 查询构建器（`SELECT` / `INSERT` / `UPDATE` / `DELETE` / `JOIN` / 子查询）与确定性版本化迁移规划器，对齐 PostgreSQL、MySQL 与 SQLite 三种方言。

所有生成的 SQL 都与有序的 `List[SqlParam]` 配对，并与本工作区数据库驱动参数类型 1:1 对应；业务值永不拼接进 SQL 文本。

## 功能特性

- **三种方言，精确对齐占位符与标识符引号**：
  - `Dialect.Postgres`：`$1, $2, ...` 占位符 + `"双引号"` 标识符（对应 `postgres.QueryParams(sql, List[PgValue])`）。
  - `Dialect.Mysql`：`?` 占位符 + `` `反引号` `` 标识符（对应 `mysql.QueryParams(sql, List[MysqlValue])`）。
  - `Dialect.Sqlite`：`?` 占位符 + `"双引号"` 标识符（对应 `sqlite.Query(sql, List[Value])`）。
- **值与标识符绝对隔离**：
  - 所有业务值通过 `SqlParam`（`Null`、`Bool`、`Int`、`Float`、`Text`、`Bytes`）绑定，并提供 `OfNull/OfBool/OfInt/OfFloat/OfStr/OfText/OfBytes` 快捷构造器。
  - `QuoteIdent(dialect, name)` 拒绝空标识符、NUL 字节、ASCII 控制字符、`;`、超过 128B 的名称、空段（`a..b`、`.a`、`a.`）以及超过 2 段的限定名；支持 `table.column` 两段式限定名并逐段加引号，内部引号按 SQL 标准双写转义（`""` 或 `` `` ``）。
  - `Expr.RawUnsafe(sql, params)` / `Cond.RawUnsafe(sql, params)` 是唯一显式且可审计的原始 SQL 逃生口。
- **不可变流式 Builder**：
  - `SelectBuilder`：`From`、`Columns`/`Column`、`Distinct`、`Join`、`Where`、`WhereEq`、`WhereIn`、`WhereNotIn`、`GroupBy`、`Having`、`OrderBy`、`Limit`、`Offset`、`ForUpdate`、`Build`/`BuildWith`。
  - `InsertBuilder`：`Table`/`Into`、`Columns`/`Column`、`Value`/`Values`、`OnConflictDoNothing`、`Returning`、`Build`/`BuildWith`。
  - `UpdateBuilder`：`Table`、`Set`/`SetNull`、`Where`、`Returning`、`AllowFullTable`、`UnsafeUpdateWithoutWhere`。
  - `DeleteBuilder`：`Table`/`From`、`Where`、`Returning`、`AllowFullTable`、`UnsafeDeleteWithoutWhere`。
- **全表操作安全保护**：未带 `WHERE` 的 `UPDATE`/`DELETE` 默认返回 `.UnsafeUpdateWithoutWhere`，除非显式调用 `.AllowFullTable()` 或 `.UnsafeUpdateWithoutWhere()` / `.UnsafeDeleteWithoutWhere()`。
- **空集合安全语义**：`WhereIn(col, [])` 生成 `1 = 0`（绝不生成非法 `IN ()`）；`WhereNotIn(col, [])` 生成 `1 = 1`。
- **条件与子查询**：`Eq/Ne/Lt/Lte/Gt/Gte/In/NotIn/Like/IsNull/IsNotNull/Between/And/Or/Not`，以及 `Subquery`、`Exists`、`InSubquery`、`NotInSubquery`，共享占位符编号与参数预算。
- **硬预算上限（`SqlLimits.Default()`）**：`maxParams = 4096`、`maxColumns = 256`、`maxJoins = 32`、`maxSubqueryDepth = 16`、`maxSqlBytes = 262144`（256 KiB）。阈值严格夹逼：`limit` 通过、`limit + 1` 返回 `.LimitExceeded`。
- **Sans-IO 迁移规划器（`migration.lin`）**：
  - `Migration { version, name, upSql, downSql }`、`AppliedMigration { version, name, checksum }`。
  - `Checksum(migration)` 通过 `std.hash.Sha256` 对 version、name、`upSql`、`downSql` 计算规范 SHA-256 十六进制校验和。
  - `PlanUp(migrations, applied)` 按 version 确定性排序、拒绝重复版本号（`.DuplicateMigration`）、校验已执行迁移 checksum 防篡改（`.ChecksumMismatch`），并返回升序待执行迁移队列。
  - `PlanDown(migrations, applied, steps)` 返回按 version 降序排列的最近已执行迁移（最多 `steps` 步）。
  - `MigrationsTableDdl(dialect)` 输出三种方言的 `schema_migrations` 建表 DDL。
- **结构化错误**：`SqlBuilderErrorKind { InvalidIdentifier; EmptyQuery; EmptySet; LimitExceeded; DuplicateMigration; ChecksumMismatch; UnsafeUpdateWithoutWhere }` 与 `SqlBuilderError { kind, message }`。

## 安装

```toml
[dependencies]
"lin-community/sql-builder" = "0.1.6"
```

```bash
lin fetch
```

要求 Lin `>=0.22.0`。本包为 100% 纯 Lin、零第三方依赖，包源码零 `unsafe`。近期版本包含单遍 `AppendIdentBytes`、零分配 `*Into` API、持久化条件链、栈合并批量 `INSERT` 与模块化 DML/迁移拆分。

## 快速开始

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

## 驱动参数映射

`SqlParam` 在不引入任何 FFI 驱动依赖的前提下直接对齐工作区数据库驱动：

| `SqlParam` | `postgres.PgValue` | `mysql.MysqlValue` | `sqlite.Value` |
| :--- | :--- | :--- | :--- |
| `Null` | `PgValue.Null` | `MysqlValue.Null` | `Value.Null` |
| `Bool(v)` | `PgValue.Bool(v)` | `MysqlValue.Bool(v)` | `Value.Integer(if v { 1 } else { 0 })` |
| `Int(v)` | `PgValue.Int(v)` | `MysqlValue.Int(v)` | `Value.Integer(v)` |
| `Float(v)` | `PgValue.Float(v)` | `MysqlValue.Float(v)` | `Value.Float(v)` |
| `Text(v)` | `PgValue.Text(v)` | `MysqlValue.Text(v)` | `Value.Text(v)` |
| `Bytes(v)` | `PgValue.Bytes(v)` | `MysqlValue.Bytes(v)` | `Value.Blob(v)` |

## 迁移规划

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
	Println(plan[0].name) // create_users（按 version 确定性排序）
	let ddl = sql_builder.MigrationsTableDdl(.Postgres)
	Println(ddl)
}
```

## 安全模型

- **值永不拼接**：所有值一律输出方言占位符，并按 SQL 顺序追加到 `BuiltSql.params`。注入载荷（如 `' OR '1'='1'; DROP TABLE users;--`）只存在于 `params`，绝不会出现在 SQL 文本中。
- **标识符校验**：空名、NUL、控制字符、`;`、超长名、空段与超过两段均返回 `.InvalidIdentifier`；内部引号字符按标准双写转义。
- **仅显式原始 SQL**：`Expr.RawUnsafe` / `Cond.RawUnsafe` 以 `Unsafe` 命名保持调用点可审计。原始 SQL 文本按方言原生占位符原样输出，其绑定参数仍计入 `maxParams`，文本长度仍计入 `maxSqlBytes`。
- **全表操作默认拒绝**：缺少 `WHERE` 的 `UPDATE`/`DELETE` 默认报错，防止误操作全表。
- **预算校验**：在渲染/分配前或过程中执行，恰好在配置阈值返回 `.LimitExceeded`。

## 测试与基准

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin bench --opt speed --time 100ms --samples 3 .
```

## 性能基准

在 `aarch64-macos`（Apple Silicon）上使用 `lin bench --opt speed --time 100ms --samples 3 .` 实测（`Lin 0.22.0`，`0.1.6`，`0 unsafe`，纯 Lin）：

| 基准 | `0.1.6` 中位数 | 均值 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchSelectSimple3Params` | 3.2 us | 3.4 us | 1.4 KB | 12 |
| `BenchSelectSimple3ParamsInto`（零分配） | 1.4 us | 1.4 us | **0 B** | **0** |
| `BenchSelectComplex10Params2Joins` | 7.8 us | 7.8 us | 3.8 KB | 25 |
| `BenchSelectComplex10Params2JoinsInto`（零分配） | 4.6 us | 4.6 us | **0 B** | **0** |
| `BenchInsertBatch100Rows` | 10.3 us | 10.5 us | 16.5 KB | 11 |
| `BenchInsertBatch100RowsInto`（零分配） | 7.2 us | 7.2 us | **0 B** | **0** |
| `BenchMigrationPlan100Versions` | 19.5 us | 19.4 us | 9.6 KB | 4 |

说明：
- `0.1.6` 全面适配 `Lin 0.22.0` GA，将 DML（`insert.lin`、`insert_values.lin`、`update.lin`、`delete.lin`）与迁移规划（`migration.lin`、`migration_checksum.lin`、`migration_sort.lin`）拆分为高内聚无环模块并保持 100% SemVer 兼容（`0 breaking`），全包维持 `0 unsafe`。
- 完整保留 `SelectBuilder`/`InsertBuilder`/`UpdateBuilder`/`DeleteBuilder` 零分配 `BuildInto`/`BuildWithInto` 与 `PlanUpInto`、O(1) 持久化不可变条件链、栈合并标识符引号与批量 INSERT 行格式化，以及栈位图与合并 SHA-256 迁移规划。
- 所有基准每次迭代均完整执行标识符校验、引号转义、SQL 注释拦截、预算检查与 SHA-256 校验和验证。

## Known Limitations（已知限制）

- `RawUnsafe` 原样输出调用方 SQL；调用方需自行提供方言原生占位符并审计片段。优先使用类型化 `Cond` 变体。
- `SELECT` 必须提供 `From(table)`；v0.1.0 不建模 CTE、集合操作（`UNION`）、窗口函数或任意 FROM 子查询（`WHERE` 中的子查询通过 `Subquery`/`Exists`/`InSubquery`/`NotInSubquery` 支持）。
- MySQL 8 不支持 `RETURNING`；`InsertBuilder/UpdateBuilder/DeleteBuilder.Returning` 仍会输出确定性子句，因此在 MySQL 目标上应避免使用 `Returning` 或在驱动层适配。`OnConflictDoNothing` 在 MySQL 生成 `INSERT IGNORE`，在 PostgreSQL/SQLite 生成 `ON CONFLICT DO NOTHING`。
- SQLite 会忽略 `FOR UPDATE`；`SelectBuilder.ForUpdate` 按请求输出。
- 标识符会校验长度/控制字符/分号并始终安全加引号；标识符上限为 128 字节、最多 2 段点分。
- 迁移仅为规划器（Sans-IO）：事务执行、锁与持久化 `applied` 记录由调用方负责。已执行 checksum 可检测 version/name/upSql/downSql 篡改；已执行版本若不在提供的迁移集合中会返回 `.ChecksumMismatch`。
- Builder 采用值语义链式调用（修改时复制列表头），因此可跨协程安全共享只读模板。`InsertBuilder.Values` 复制外层行列表但保留对调用方行列表与参数的引用；传入后请将行/参数视为不可变。
- 为避免直接递归枚举载荷布局问题，`Cond.Not` 内部以 `NotOf(List[Cond])` 存储；公开的 `Cond.Not(cond)` 构造器保持不变。

## License

Apache-2.0. 见 [LICENSE](LICENSE)。
