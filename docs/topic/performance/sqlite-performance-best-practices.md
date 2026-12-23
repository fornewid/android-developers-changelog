---
title: https://developer.android.com/topic/performance/sqlite-performance-best-practices
url: https://developer.android.com/topic/performance/sqlite-performance-best-practices
source: md.txt
---

Android offers [built-in support for SQLite](https://developer.android.com/training/data-storage/sqlite.md.txt), an
efficient SQL database. Follow these best practices to optimize your app's
performance, ensuring it remains fast and predictably fast as your data grows.
By using these best practices, you also reduce the possibility of
encountering performance issues that are difficult to reproduce and
troubleshoot.

To achieve faster performance, follow these performance principles:

- **Read fewer rows and columns**: Optimize your queries to retrieve only the
  necessary data. Minimize the amount of data read from the database, because
  excess data retrieval can impact performance.

- **Push work to SQLite engine**: Perform computations, filtering, and sorting
  operations within the SQL queries. Using SQLite's query engine can significantly
  improve performance.

- **Modify the database schema**: Design your database schema to help SQLite
  construct efficient query plans and data representations. Properly index tables
  and optimize table structures to enhance performance.

Additionally, you can use the available troubleshooting tools to measure the
performance of your SQLite database to help identify areas that require
optimization.

We recommend using the [Jetpack Room library](https://developer.android.com/training/data-storage/room.md.txt).

## Configure the database for performance

Follow the guidance in this section to configure your database for optimal
performance in SQLite.

### Enable Write-Ahead Logging

SQLite implements mutations by appending them to a log, which it occasionally
compacts into the database. This is called [Write-Ahead Logging (WAL)](https://www.sqlite.org/wal.html).
![Rollback journal serializes readers and writers, whereas WAL runs them concurrently.](https://developer.android.com/static/topic/performance/images/sqlite-wal-vs-rollback.svg) **Figure 1.** Rollback journal and WAL concurrency.

[Enable WAL](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#enableWriteAheadLogging()) unless you are using [`ATTACH DATABASE`](https://www.sqlite.org/lang_attach.html).

Enable WAL through the framework instead of running `PRAGMA journal_mode=WAL`
yourself. Room enables WAL by default on devices that aren't low-RAM devices.
Without Room, use one of the following:

- The [`enableWriteAheadLogging`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#enableWriteAheadLogging()) method
- The [`ENABLE_WRITE_AHEAD_LOGGING`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#ENABLE_WRITE_AHEAD_LOGGING) open flag
- The [`setWriteAheadLoggingEnabled`](https://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper.md.txt#setWriteAheadLoggingEnabled(boolean)) method of `SQLiteOpenHelper`

For example, enable WAL in the constructor of your `SQLiteOpenHelper` subclass
so that it applies before the database opens:

```kotlin
class AppDatabaseHelper(context: Context) :
    SQLiteOpenHelper(context, "app.db", null, DATABASE_VERSION) {

    init {
        setWriteAheadLoggingEnabled(true)
    }

    override fun onCreate(db: SQLiteDatabase) {
        // Create tables and indexes
    }

    override fun onUpgrade(
        db: SQLiteDatabase,
        oldVersion: Int,
        newVersion: Int
    ) {
        // Migrate the schema
    }
}
```

When you enable WAL through the framework or Room, Android opens a pool of
connections so that reads can run concurrently with a write, and on Android 9
(API level 28) and higher it applies the WAL [synchronous mode](https://sqlite.org/pragma.html#pragma_synchronous) (`NORMAL` in
AOSP). In `FULL` mode, every commit issues an `fsync` to help ensure that data
reaches persistent storage, which slows down commits. With WAL, `NORMAL` skips
per-commit `fsync` calls and still protects the database from corruption. If
your app crashes, committed data still reaches persistent storage. If a device
loses power or hits a kernel panic, the most recent uncheckpointed commits might
be lost, although the database stays intact.

You don't need to configure synchronous mode manually when you enable WAL
through the framework or Room. If you run `PRAGMA journal_mode=WAL` yourself,
the framework still treats the database as a rollback journal database, opens a
single connection, and keeps `FULL` synchronous mode.

> [!CAUTION]
> **Caution:** Don't set `synchronous` to `NORMAL` on a database that doesn't use WAL. Rollback journal databases require `FULL` to avoid corruption after a power loss or system crash.

## Manage connections and memory

Every open database connection holds SQLite memory: a page cache, a lookaside
allocator, and a cache of compiled statements. The database file pages also
stay in the kernel page cache. Follow the practices in this section to keep
this memory in check without slowing down your queries.

### Open each database once

Use a single `SQLiteOpenHelper` or `RoomDatabase` instance per database file
for your whole process, for example by making it a singleton. Each instance has
its own connection pool, page caches, and statement caches, and two instances
that open the same file can't share them. In one benchmark, consolidating two
helpers that opened the same file into one cut SQLite page cache memory by
almost half and cut p95 query latency by more than half.

To find duplicate instances, check [`dumpsys dbinfo`](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#dumpsys-dbinfo) for the
same database path under more than one `Connection pool for` heading.

### Keep schema changes out of the open callback

The [`onOpen`](https://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper.md.txt#onOpen(android.database.sqlite.SQLiteDatabase)) callback of `SQLiteOpenHelper` runs every time the database
opens, and so does the [`onOpen`](https://developer.android.com/reference/androidx/room/RoomDatabase.Callback.md.txt#onOpen(androidx.sqlite.db.SupportSQLiteDatabase)) callback of `RoomDatabase.Callback`. Put
statements such as `CREATE TABLE IF NOT EXISTS` and `CREATE INDEX IF NOT EXISTS`
in [`onCreate`](https://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper.md.txt#onCreate(android.database.sqlite.SQLiteDatabase)) and [`onUpgrade`](https://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper.md.txt#onUpgrade(android.database.sqlite.SQLiteDatabase,%20int,%20int)), or in Room migrations. Don't call
`setVersion` in `onOpen`, because `SQLiteOpenHelper` already sets the version
after `onCreate` and `onUpgrade`. Even when the schema already exists, these
statements still run on every open, and `setVersion` writes to the database
file.

### Avoid repeated schema version checks

[`SQLiteDatabase.getVersion`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#getVersion()) looks like an in-memory getter, but it runs
`PRAGMA user_version;` against SQLite on every call. In Android 17 (API level
37) and lower, Android doesn't keep `PRAGMA` statements in the per-connection
prepared statement cache, so each `getVersion` call also compiles the pragma
again.

If you use `SQLiteOpenHelper`, don't call `getVersion` on hot paths.
`SQLiteOpenHelper` runs `onCreate`, `onUpgrade`, or `onDowngrade` and calls
`setVersion` before `onOpen` runs, or throws an exception if a read-only
database has a different version. After the helper opens the database, its
version matches the constant passed to the helper constructor:

```kotlin
// Avoid: runs PRAGMA user_version on every call.
if (db.getVersion() >= 3) {
    // Use v3 schema.
}

// Recommended with SQLiteOpenHelper: use the constructor version constant.
if (AppDatabaseHelper.DATABASE_VERSION >= 3) {
    // Use v3 schema.
}
```

If you open `SQLiteDatabase` directly without `SQLiteOpenHelper`, read
`getVersion` once right after opening the database, store the value alongside
the database handle, and clear it when you close the database.

> [!NOTE]
> **Note:** Keep the schema version in process memory only when a single process owns schema upgrades for that database file. If another process or raw `PRAGMA user_version` statement modifies the file externally, an in-memory value can become stale.

### Size the prepared statement cache

Android caches compiled statements for each connection in a least recently
used (LRU) cache. The cache holds 25 statements by default, and you can raise
it up to [`MAX_SQL_CACHE_SIZE`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#MAX_SQL_CACHE_SIZE) (100) with [`setMaxSqlCacheSize`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#setMaxSqlCacheSize(int)).

Increasing the cache size increases memory cost. Because the cache is per
connection, a WAL connection pool multiplies cached statement memory across
active connections, and compiled statements stay allocated until they're evicted
from the cache or the connection closes. Even so, if a database runs more than
25 distinct hot queries, keeping a larger cache and retaining more compiled
statements is better than running an undersized cache that misses and recompiles
SQL repeatedly.

Before you raise the limit, use the diagnostic tools to inspect what is filling
the cache rather than following a blanket rule:

1. Check `cache size`, `cache hits`, and `cache misses` under `PER CONNECTION STATS` in [`dumpsys meminfo`](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#dumpsys-meminfo). A miss count alone doesn't prove cache thrash, because statements that can't be cached still increment `cache misses` on every lookup. Look for connections whose `cache size` is pinned at the limit of 25 alongside growing `cache misses`, such as `settings.db` in the `dumpsys meminfo` sample.
2. Run `adb shell dumpsys dbinfo <package-name> -v` and inspect the cached SQL under `Prepared statement cache` in [`dumpsys dbinfo`](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#dumpsys-dbinfo) to check for cache misuse before raising the limit:
   - **Unparameterized literals** : Entries with `numParameters=0` that differ only in literal constants such as `WHERE id=1042` and `WHERE id=1043`. [Parameterize your queries](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#parameterize-queries) with `?` bind arguments because no cache size helps concatenated SQL.
   - **Variable-length placeholder lists** : Separate cache slots for `IN (?,?)`, `IN (?,?,?)`, `IN (?,?,?,?,?)`, and other list lengths. Batch to a fixed chunk size or use a temporary table so one statement handles all batches.
   - **Near-duplicate query shapes**: Logically identical queries with minor differences in whitespace, aliases, column order, or dynamically built clauses. Consolidate and share the SQL templates.
   - **Uncached statements** : `Prepared statement cache` holds only `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `REPLACE`, and, in Android 14 (API level 34) QPR2 and higher, `WITH` statements. Statements that can't be cached, such as `BEGIN`, `COMMIT`, `ROLLBACK`, DDL, and most `PRAGMA` statements, still count as `cache misses` even though they never enter the cache. In Android 17 (API level 37) and lower, `PRAGMA user_version;` from `getVersion` also misses the cache on every call. Inspect uncached statements in `Most recently executed operations` or Perfetto traces instead.

If a connection's `cache size` is at the limit of 25 and
`adb shell dumpsys dbinfo <package-name> -v` confirms 25 distinct, parameterized
hot statements, raise the cache size and compare `cache misses` growth and
memory usage before and after the change. On memory-constrained devices such as
low-RAM phones or TVs, make this decision per database from measured miss
reductions rather than raising every helper to 100.

To raise the cache size, override `onConfigure` in your `SQLiteOpenHelper`
subclass:

```kotlin
override fun onConfigure(db: SQLiteDatabase) {
    db.setMaxSqlCacheSize(SQLiteDatabase.MAX_SQL_CACHE_SIZE)
}
```

If you use Room, call the same method on [`SupportSQLiteDatabase`](https://developer.android.com/reference/androidx/sqlite/db/SupportSQLiteDatabase.md.txt#setMaxSqlCacheSize(kotlin.Int)) in the
`onOpen` callback of `RoomDatabase.Callback`.

### Close idle databases, but keep busy ones open

An open database keeps its connections, caches, and file descriptors even when
it's idle. In one benchmark, an idle Room database in WAL mode that stayed open
held about 678 KB of SQLite page cache memory and 5 file descriptors. If
you only use a database occasionally, for example during a daily sync, close it
when you're done.

To close idle databases safely, follow these guidelines:

- Room can close an idle database for you with [`setAutoCloseTimeout`](https://developer.android.com/reference/androidx/room/RoomDatabase.Builder.md.txt#setAutoCloseTimeout(kotlin.Long,java.util.concurrent.TimeUnit)), which is an experimental API. Room reopens the database on the next access and runs your `onOpen` callback again, so put any connection configuration there. In Room 2.x, don't combine `setAutoCloseTimeout` with [`enableMultiInstanceInvalidation`](https://developer.android.com/reference/androidx/room/RoomDatabase.Builder.md.txt#enableMultiInstanceInvalidation()), because Room's auto-close callback runs a database operation that can fail with `SQLiteDatabaseLockedException` (`SQLITE_BUSY`) if another write is active.
- Avoid the `setIdleConnectionTimeout` methods of `SQLiteOpenHelper` and `SQLiteDatabase.OpenParams.Builder`. They're deprecated in Android 10 (API level 29) because they close connections without restoring settings that you applied with `PRAGMA` statements.
- Don't close a database that you query every few seconds. A timeout that's shorter than the gap between your queries makes the database close and reopen repeatedly, which discards its page cache and statement cache every time and makes the next query slower.

### Account for SQLite memory

SQLite memory can be hard to spot. The SQLite page cache and statement cache are
native heap allocations. Android intentionally keeps SQLite's memory-mapped I/O
disabled by default (`mmap_size` 0) to protect apps from crashes caused by
storage faults or file truncation and to keep I/O predictable, so don't enable
memory-mapped I/O manually.

Because SQLite reads database files with standard file reads instead of mapping
them, the file blocks cached by the kernel stay as unmapped file pages.
`dumpsys meminfo` measures only memory mapped into your app's virtual address
space, so these unmapped pages don't count toward your app's PSS. On devices
that use cgroup v2 memory accounting, the kernel still charges these pages to
your app's memory cgroup. To reduce this hidden footprint, read fewer pages by
using indexes and reading only the rows and columns you need. Closing databases
you don't need also frees their SQLite caches.

## Define efficient table schemas

To optimize performance and minimize data consumption, define an efficient
table schema. SQLite constructs efficient query plans and data, leading to
faster data retrieval. This section provides best practices for creating table
schemas.

### Consider `INTEGER PRIMARY KEY`

For this example, define and populate a table as follows:

```sql
CREATE TABLE Customers(
  id INTEGER,
  name TEXT,
  city TEXT
);
INSERT INTO Customers Values(456, 'John Lennon', 'Liverpool, England');
INSERT INTO Customers Values(123, 'Michael Jackson', 'Gary, IN');
INSERT INTO Customers Values(789, 'Dolly Parton', 'Sevier County, TN');
```

The table output is as follows:

| rowid | id | name | city |
|---|---|---|---|
| 1 | 456 | John Lennon | Liverpool, England |
| 2 | 123 | Michael Jackson | Gary, IN |
| 3 | 789 | Dolly Parton | Sevier County, TN |

The column [`rowid`](https://www.sqlite.org/rowidtable.html) is
an index that preserves insertion order. Queries that
filter by `rowid` are implemented as a fast B-tree search, but queries that
filter by `id` are a slow table scan.

If you plan on doing lookups by `id`, you can avoid storing the
`rowid` column for less data in storage and an overall
faster database:

```sql
CREATE TABLE Customers(
  id INTEGER PRIMARY KEY,
  name TEXT,
  city TEXT
);
```

Your table now looks as follows:

| id | name | city |
|---|---|---|
| 123 | Michael Jackson | Gary, IN |
| 456 | John Lennon | Liverpool, England |
| 789 | Dolly Parton | Sevier County, TN |

Since you don't need to store the `rowid` column, `id` queries are fast. Note
that the table is now sorted based on `id` instead of insertion order.

### Accelerate queries with indexes

SQLite uses
[indexes](https://www.sqlite.org/queryplanner.html#_lookup_by_index)
to accelerate queries. When filtering (`WHERE`), sorting (`ORDER BY`), or
aggregating (`GROUP BY`) a column, if the table has an index for the column, the
query is accelerated.

In the previous example, filtering by `city` requires scanning the entire table:

```sql
SELECT id, name
FROM Customers
WHERE city = 'London, England';
```

For an app with a lot of city queries, you can accelerate those queries with an
index:

```sql
CREATE INDEX city_index ON Customers(city);
```

An index is implemented as an additional table, sorted by the index column and
mapped to `rowid`:

| city | rowid |
|---|---|
| Gary, IN | 2 |
| Liverpool, England | 1 |
| Sevier County, TN | 3 |

Note that the storage cost of the `city` column is now double, because it's
now present in both the original table and the index. Every index also slows
down writes (`INSERT`, `DELETE`, and any `UPDATE` that modifies an indexed
column) because SQLite must update the index table too. Since you are using the
index, these storage and write costs are worth the benefit of faster queries.
However, don't maintain an index that you're not using to avoid paying them for
no query performance gain.

### Create multi-column indexes

If your queries combine multiple columns, you can create
[multi-column indexes](https://www.sqlite.org/queryplanner.html#_multi_column_indices)
to fully accelerate the query. You can also use an index on an outside column
and let the inside search be done as a linear scan.

For example, given the following query:

```sql
SELECT id, name
FROM Customers
WHERE city = 'London, England'
ORDER BY city, name
```

You can accelerate the query with a multi-column index in the same order as
specified in the query:

```sql
CREATE INDEX city_name_index ON Customers(city, name);
```

However, if you only have an index on `city`, SQLite uses the index to filter
`city`, whereas sorting by `name` still requires a temporary B-tree sort.

An index on `Customers (city, name)` also accelerates prefix queries that
filter, order, or group by `city` alone, so you can drop a separate index on
`(city)`. However, that index doesn't accelerate queries that filter only on
`name`.

### Consider `WITHOUT ROWID`

By default, SQLite creates a `rowid` column for your table, where `rowid` is an
implicit `INTEGER PRIMARY KEY` (not `AUTOINCREMENT`, which adds overhead and is
rarely needed). If you already have a column that is `INTEGER PRIMARY KEY`, that
column becomes an alias of `rowid`.

For tables that have a primary key other than `INTEGER` or a composite of
columns, consider [`WITHOUT ROWID`](https://www.sqlite.org/withoutrowid.html).

> [!WARNING]
> **Warning:** Tables using `WITHOUT ROWID` can incur performance penalties if their primary keys are large, because every secondary index stores a copy of the full primary key. For more information, see the [use cases](https://www.sqlite.org/withoutrowid.html#when_to_use_without_rowid).

### Store small data as a `BLOB` and large data as a file

If you want to associate large data with a row, such as a thumbnail of an image
or a photo for a contact, you can store the data either in a `BLOB` column or in
a file, and then store the path in the column.

Files are generally rounded up to 4 KB increments. For small files, where
the rounding error is significant, it's more efficient to store them in the
database as a `BLOB`. SQLite minimizes file system calls and is
[faster than the underlying file system](https://www.sqlite.org/fasterthanfs.html) in some cases.

> [!NOTE]
> **Note:** On Android, consider using a file for any data that is several multiples of 4 KB. On Android 15 (API level 35) and higher, calling [`createRawStatement`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#createRawStatement(java.lang.String)) within an active transaction returns a [`SQLiteRawStatement`](https://developer.android.com/reference/android/database/sqlite/SQLiteRawStatement.md.txt) that reads columns directly without `CursorWindow` buffering. For more information, see [Avoid cursor window overhead on hot reads](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#avoid-cursor-window).

## Improve query performance

Follow these best practices to improve query performance in SQLite by minimizing
response times and maximizing processing efficiency.

> [!NOTE]
> **Note:** Many of the examples on this page include a `LIMIT` clause. This is good practice because queries that could return many rows have performance implications when returning large data sets. The exception to this is for queries that implicitly return a size constrained dataset. For example, searching on a field defined as `UNIQUE` can only return zero or one row.

### Read only the rows you need

Filters let you narrow down your results by specifying certain criteria,
such as date range, location, or name. Limits let you control the number
of results you see:

```kotlin
db.rawQuery("""
    SELECT name
    FROM Customers
    LIMIT 10;
    """.trimIndent(),
    null
).use { cursor ->
    while (cursor.moveToNext()) {
        // Process cursor data
    }
}
```

Don't limit rows in Kotlin code:

```kotlin
// Avoid: Cursor reads all matching rows before you break out of the loop.
db.rawQuery("""
    SELECT name
    FROM Customers;
    """.trimIndent(),
    null
).use { cursor ->
    var count = 0
    while (count < 10 && cursor.moveToNext()) {
        // Process cursor data
        count++
    }
}
```

Even though the loop stops after 10 rows, `SQLiteCursor` evaluates lazily and
fills a `CursorWindow` on first movement, and in Android 17 (API level 37) and
lower also counts all matching rows in SQLite. Add `LIMIT` in SQL so SQLite
stops scanning after it produces those rows.

### Analyze your database to inform the query planner

Without index statistics, SQLite's query planner relies on generic heuristics to
choose indexes and join orders. Gathering statistics gives the planner data
about value distribution so it picks faster query plans when multiple indexes
match a query.

Run [`PRAGMA optimize`](https://www.sqlite.org/pragma.html#pragma_optimize) when closing a database connection, after initial
bulk inserts or schema changes, and periodically for long-lived connections.
`PRAGMA optimize` is a near no-op on mature databases and re-analyzes only
unanalyzed indexes or tables whose row count changed by roughly 10x. For large
in-place updates that change value distribution without a 10x size change, run
`ANALYZE` directly. On Android 12 (API level 31) and higher, set
`PRAGMA analysis_limit` before `PRAGMA optimize` or `ANALYZE` to bound work on
SQLite 3.45 and lower, and run maintenance off latency-sensitive paths. SQLite
3.46 and higher bounds `PRAGMA optimize` by default.

For example, `LIMIT` lets SQLite stop early only when the chosen index already
returns rows in `ORDER BY` order. With `idx_customer_time` on
`(customer_id, created_at)` and `idx_customer_status` on
`(customer_id, status, created_at)`, the following query matches both indexes:

```sql
SELECT id, total_cents
FROM Orders
WHERE customer_id = ? AND status < ?
ORDER BY created_at DESC
LIMIT 20;
```

Without statistics, SQLite can pick `idx_customer_status` because that index
matches an extra filter column. Timestamps aren't ordered across status values,
so SQLite can't stop early and scans every matching index entry to maintain a
`LIMIT`-sized temporary B-tree:

    QUERY PLAN
    |--SEARCH Orders USING INDEX idx_customer_status (customer_id=? AND status<?)
    `--USE TEMP B-TREE FOR ORDER BY

After `PRAGMA optimize` records statistics, SQLite knows how selective each
index prefix is, switches to `idx_customer_time`, and stops after `LIMIT` rows:

    QUERY PLAN
    `--SEARCH Orders USING INDEX idx_customer_time (customer_id=?)

![Scanning every matching entry to maintain a bounded 20-row temporary B-tree versus stopping at LIMIT 20 on a time-ordered index.](https://developer.android.com/static/topic/performance/images/sqlite-temp-btree-vs-index.svg) **Figure 2.** Bounded top-N temporary B-tree scan versus ordered index scan.

Check the query plan of hot queries, and assert in tests that
`ORDER BY ... LIMIT` plans don't contain `USE TEMP B-TREE FOR ORDER BY`, even
when the first line reports `SEARCH ... USING INDEX`. If a query still chooses a
poor plan after collecting statistics, apply one of the following schema
changes:

- Make the index that matches `ORDER BY` [cover](https://www.sqlite.org/queryplanner.html#covidx) every column the query
  filters on and returns, for example
  `(customer_id, created_at, status, total_cents)`. Every secondary index
  already includes an `INTEGER PRIMARY KEY` column such as `id`, so you don't
  need to add it. With a covering index, SQLite prefers `idx_customer_time`
  even without statistics, skips table lookups, and stops after `LIMIT` rows:

      QUERY PLAN
      `--SEARCH Orders USING COVERING INDEX idx_customer_time (customer_id=?)

  Keep in mind the [storage and write costs of extra indexes](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#accelerate-queries): wider
  covering indexes duplicate more column data and slow down writes that touch
  any of those columns, so reserve them for hot reads.
- Drop indexes the query doesn't need, or replace an index on a
  low-selectivity column with a [partial index](https://www.sqlite.org/partialindex.html).

### Read only the columns you need

Avoid selecting unneeded columns, which can
slow down your queries and waste resources. Instead, only select columns
that are used.

In the following example, you select `id`, `name`, and `phone`:

```kotlin
// Avoid: reads id and phone columns even though only name is used.
db.rawQuery(
    """
    SELECT id, name, phone
    FROM Customers;
    """.trimIndent(),
    null
).use { cursor ->
    while (cursor.moveToNext()) {
        val name = cursor.getString(1)
        // Further processing
    }
}
```

However, you only need the `name` column:

```kotlin
db.rawQuery("""
    SELECT name
    FROM Customers;
    """.trimIndent(),
    null
).use { cursor ->
    while (cursor.moveToNext()) {
        val name = cursor.getString(0)
        // Further processing
    }
}
```

Also avoid `SELECT *` in production queries.

### Parameterize queries

Your query string might include a parameter that is only known at runtime, such
as the following:

```kotlin
// Avoid: string interpolation prevents statement reuse.
fun getNameById(id: Long): String? {
    db.rawQuery(
        "SELECT name FROM Customers WHERE id=$id", null
    ).use { cursor ->
        return if (cursor.moveToFirst()) {
            cursor.getString(0)
        } else {
            null
        }
    }
}
```

Instead, replace the `id` argument with a `?` [parameter](https://www.sqlite.org/lang_expr.html#varparam) and bind the
value with `selectionArgs`:

```kotlin
fun getNameById(id: Long): String? {
    db.rawQuery(
        """
          SELECT name
          FROM Customers
          WHERE id=?
        """.trimIndent(), arrayOf(id.toString())
    ).use { cursor ->
        return if (cursor.moveToFirst()) {
            cursor.getString(0)
        } else {
            null
        }
    }
}
```

The same applies to text queries, `ContentResolver` queries, and Room. Room
`@Query` methods bind `:arg` parameters as `?` placeholders, whereas
`SimpleSQLiteQuery` instances built with concatenated SQL cause the same issue:

```kotlin
// Avoid: evicts cached statements and introduces a SQL injection risk.
db.rawQuery("SELECT id FROM Customers WHERE city='$city'", null)
    .use { cursor ->
        // Process cursor data
    }

// Recommended: reuses one compiled statement safely.
db.rawQuery("SELECT id FROM Customers WHERE city=?", arrayOf(city))
    .use { cursor ->
        // Process cursor data
    }
```

Concatenating runtime literals into SQL is a common source of SQL injection
security vulnerabilities. Always use parameters for unescaped or unvalidated
data. Even if you mitigate security issues by other means, including variables
in SQL causes performance and diagnostics problems:

- **Statement cache eviction**: Each connection caches 25 prepared statements by default in an LRU cache. Every unique SQL string misses the cache, forces SQLite to compile the statement again, and evicts reusable parameterized statements from the other slots.
- **Unparameterized literals in Perfetto and `dumpsys`** : Android's `database` tracing and `dumpsys dbinfo` omit bound arguments and log only `?` placeholders. Any literal number or string visible in a Perfetto SQLite slice or `dumpsys dbinfo -v` cache dump comes from unparameterized SQL in app code. In Android 16 (API level 36) and lower, each distinct SQL string also spawns its own async track.

### Iterate in SQL, not in code

Use a single query that returns all targeted results instead of a programmatic
loop iterating on SQL queries to return individual results. A programmatic loop
can be orders of magnitude slower than a single SQL query.

### Use `DISTINCT` for unique values

Using the `DISTINCT` keyword can improve the performance of your queries by
reducing the amount of data that needs to be processed. For example, if you want
to return only the unique values from a column, use `DISTINCT`:

```kotlin
db.rawQuery("""
    SELECT DISTINCT name
    FROM Customers;
    """.trimIndent(),
    null
).use { cursor ->
    while (cursor.moveToNext()) {
        // Only iterate over distinct names in Kotlin
        // Process distinct name
    }
}
```

### Avoid cursor window overhead on hot reads

Every `rawQuery` or `query` call returns a `Cursor` backed by a native
`CursorWindow` buffer that copies row data out of SQLite before app code reads
it. On hot paths or single-value lookups, allocating and filling `CursorWindow`
buffers on every query creates avoidable native-heap churn.

On Android 15 (API level 35) and higher, use [`createRawStatement`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#createRawStatement(java.lang.String)) inside
an active transaction such as [`beginTransactionReadOnly`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#beginTransactionReadOnly()) to get a
[`SQLiteRawStatement`](https://developer.android.com/reference/android/database/sqlite/SQLiteRawStatement.md.txt). Prefer `SQLiteRawStatement` for both single-value
lookups and multi-row or multi-column hot reads. A `SQLiteRawStatement` steps
rows and reads columns directly from SQLite without `CursorWindow` buffering,
and lets you stop stepping after the rows you need without scanning the rest.
Parameter indices in bind calls start at 1, whereas column indices in column
getter calls start at 0.

```kotlin
db.beginTransactionReadOnly()
try {
    db.createRawStatement(
        "SELECT name FROM Customers WHERE city = ?"
    ).use { stmt ->
        stmt.bindText(1, city)
        while (stmt.step()) {
            val name = stmt.getColumnText(0)
            // Process name
        }
    }
} finally {
    db.endTransaction()
}
```

On Android 14 (API level 34) and lower, `SQLiteRawStatement` isn't available.
For single-value queries that return one integer or string, use
[`compileStatement`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#compileStatement(java.lang.String)) with [`simpleQueryForLong`](https://developer.android.com/reference/android/database/sqlite/SQLiteStatement.md.txt#simpleQueryForLong()) or
[`simpleQueryForString`](https://developer.android.com/reference/android/database/sqlite/SQLiteStatement.md.txt#simpleQueryForString()), or use `DatabaseUtils.longForQuery` and
`DatabaseUtils.stringForQuery`. These methods run without allocating a `Cursor`
or `CursorWindow`, and throw [`SQLiteDoneException`](https://developer.android.com/reference/android/database/sqlite/SQLiteDoneException.md.txt) when a query returns
zero rows.

For lookups that might not match, wrap the query in a scalar subquery so SQLite
always returns one row with `NULL` when no row matches, avoiding exception-based
control flow. With a scalar subquery, `simpleQueryForString` returns `null` for
SQL `NULL`. For `simpleQueryForLong`, SQL `NULL` converts to `0`, so use
`COALESCE((SELECT ...), -1)` when you need a distinct sentinel value. Aggregate
queries such as `SELECT COUNT(*)` and `SELECT EXISTS(...)` always return one
row.

For example, the following code wraps a lookup in a scalar subquery with
`simpleQueryForString`:

```kotlin
fun getNameById(db: SQLiteDatabase, id: Long): String? {
    return db.compileStatement(
        // Scalar subquery returns NULL instead of zero rows when unmatched.
        "SELECT (SELECT name FROM Customers WHERE id = ?)"
    ).use { stmt ->
        stmt.bindLong(1, id)
        stmt.simpleQueryForString()
    }
}
```

### Use aggregate functions whenever possible

Use aggregate functions for aggregate results without row data. For example, the
following code checks whether there is at least one matching row:

```kotlin
// Avoid: fetches rows when you only need to test whether a match exists.
db.rawQuery("""
    SELECT id, name
    FROM Customers
    WHERE city = 'Paris';
    """.trimIndent(),
    null
).use { cursor ->
    if (cursor.moveToFirst()) {
        // At least one customer from Paris
    } else {
        // No customers from Paris
    }
}
```

To only check whether a matching row exists, use `EXISTS()` to return `0` if a
matching row doesn't exist and `1` if one or more rows match. Using
`compileStatement` with `simpleQueryForLong` avoids allocating a `CursorWindow`
on all API levels. On Android 15 (API level 35) and higher, prefer
[`SQLiteRawStatement`](https://developer.android.com/reference/android/database/sqlite/SQLiteRawStatement.md.txt) as shown in
[Avoid cursor window overhead on hot reads](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#avoid-cursor-window):

```kotlin
val hasCustomer = db.compileStatement("""
    SELECT EXISTS (
        SELECT null
        FROM Customers
        WHERE city = ?
    );
    """.trimIndent()
).use { stmt ->
    stmt.bindString(1, "Paris")
    stmt.simpleQueryForLong() == 1L
}
if (hasCustomer) {
    // At least one customer from Paris
} else {
    // No customers from Paris
}
```

Use [SQLite aggregate functions](https://www.sqlite.org/lang_aggfunc.html) in your app
code:

- `COUNT`: counts how many rows are in a column.
- `SUM`: adds all numerical values in a column.
- `MIN` or `MAX`: determines the lowest or highest value for numeric and text columns. SQLite has no built-in `DATE` storage class, so dates sort chronologically only when stored as ISO-8601 text or numeric timestamps.
- `AVG`: finds the average numerical value.
- `GROUP_CONCAT`: concatenates strings with an optional separator.

### Use `COUNT()` instead of `Cursor.getCount()`

`SQLiteCursor` evaluates queries lazily when you first move the cursor or call
[`Cursor.getCount`](https://developer.android.com/reference/android/database/Cursor.md.txt#getCount()). Calling `getCount` forces SQLite to step through every
matching row (even past the first `CursorWindow`) to compute the total row
count. Whenever you only need the count, use SQL's `COUNT()` aggregate function:

```kotlin
// Avoid: forces SQLite to step through every row just to count them.
db.rawQuery("""
    SELECT id
    FROM Customers;
    """.trimIndent(),
    null
).use { cursor ->
    val count = cursor.getCount()
    // Use count
}
```

However, by using `COUNT()` with `compileStatement` and `simpleQueryForLong`,
the database returns only the count without allocating a `CursorWindow` on all
API levels. On Android 15 (API level 35) and higher, prefer
[`SQLiteRawStatement`](https://developer.android.com/reference/android/database/sqlite/SQLiteRawStatement.md.txt) as shown in
[Avoid cursor window overhead on hot reads](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#avoid-cursor-window):

```kotlin
val count = db.compileStatement("""
    SELECT COUNT(*)
    FROM Customers;
    """.trimIndent()
).use { stmt ->
    stmt.simpleQueryForLong()
}
// Use count
```

In Android 17 (API level 37) and lower, calling `getCount` right before
iterating every row in a `while (cursor.moveToNext())` loop adds no extra work
because the first move computes the count anyway. By contrast, calling
`cursor.getCount() > 0` for an existence check or `moveToFirst` without
`LIMIT 1` triggers a full scan instead of stopping at the first match, so prefer
`SELECT EXISTS(...)` or `LIMIT 1`.

### Nest queries instead of code

SQL is composable and supports subqueries, joins, and foreign key constraints.
You can use the result of one query in another query without going through app
code. This reduces the need to copy data from SQLite and lets the database
engine optimize your query.

In the following example, you can run a query to find which city has the most
customers, then use the result in another query to find all the customers from
that city:

```kotlin
// Avoid: runs two queries and copies intermediate results through app code.
db.rawQuery("""
    SELECT city
    FROM Customers
    GROUP BY city
    ORDER BY COUNT(*) DESC
    LIMIT 1;
    """.trimIndent(),
    null
).use { cursor ->
    if (cursor.moveToFirst()) {
        val topCity = cursor.getString(0)
        db.rawQuery("""
            SELECT name, city
            FROM Customers
            WHERE city = ?;
        """.trimIndent(),
        arrayOf(topCity)).use { innerCursor ->
            while (innerCursor.moveToNext()) {
                // Process inner cursor data
            }
        }
    }
}
```

To avoid the extra round trip and let SQLite optimize the whole lookup, use a
single SQL query with nested statements:

```kotlin
db.rawQuery("""
    SELECT name, city
    FROM Customers
    WHERE city IN (
        SELECT city
        FROM Customers
        GROUP BY city
        ORDER BY COUNT(*) DESC
        LIMIT 1
    );
    """.trimIndent(),
    null
).use { cursor ->
    while (cursor.moveToNext()) {
        // Process cursor data
    }
}
```

### Check uniqueness in SQL

If a column value must be unique in the table, enforce that uniqueness in SQL
instead of running a separate lookup in app code.

In the following example, one query is run to validate the row to be
inserted and another to insert:

```kotlin
// Avoid: runs two round trips instead of letting SQLite enforce uniqueness.
db.rawQuery(
    """
    SELECT EXISTS (
        SELECT null
        FROM Customers
        WHERE username = ?
    );
    """.trimIndent(),
    arrayOf(customer.username)
).use { cursor ->
    if (cursor.moveToFirst() && cursor.getInt(0) == 1) {
        throw AddCustomerException(customer)
    }
}
db.execSQL(
    "INSERT INTO Customers (id, name, username) VALUES (?, ?, ?)",
    arrayOf(
        customer.id,
        customer.name,
        customer.username
    )
)
```

Instead of checking uniqueness in Kotlin, enforce it in SQL with a unique
index:

```sql
CREATE TABLE Customers(
  id INTEGER PRIMARY KEY,
  name TEXT,
  username TEXT
);
CREATE UNIQUE INDEX CustomersUsername ON Customers(username);
```

Prefer `CREATE UNIQUE INDEX` over an inline table `UNIQUE` constraint when a
schema might evolve, because you can drop and recreate an index without
rebuilding the table.

> [!NOTE]
> **Note:** An index table is created for `username`, which uses extra storage. For more information about querying an index table, see [Accelerate queries with indexes](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#accelerate-queries).

Now you can insert a row and let SQLite check the constraint:

```kotlin
try {
    db.execSQL(
        "INSERT INTO Customers (id, name, username) VALUES (?, ?, ?)",
        arrayOf(customer.id, customer.name, customer.username)
    )
} catch (e: SQLiteConstraintException) {
    // Fires for any constraint violation on Customers, not only username.
    throw AddCustomerException(customer, e)
}
```

On Android 11 (API level 30) and higher, you can skip duplicate usernames
without exception-driven control flow by appending
`ON CONFLICT(username) DO NOTHING` to the `INSERT` statement.

> [!NOTE]
> **Note:** If you define [`INTEGER PRIMARY KEY`](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#consider-integer), then a unique constraint applies to that column and doesn't use an extra index table.

SQLite supports unique indexes with multiple columns:

```sql
CREATE TABLE Accounts(
  id INTEGER PRIMARY KEY,
  org_id INTEGER,
  email TEXT
);
CREATE UNIQUE INDEX unique_account_email ON Accounts(org_id, email);
```

SQLite validates constraints faster and with less overhead than Kotlin
code. Enforce uniqueness in SQLite rather than app code.

### Batch multiple insertions in a single transaction

A transaction commits multiple operations, which improves not
only efficiency but also correctness. To improve data consistency and
accelerate performance, you can batch insertions:

```kotlin
db.beginTransaction()
try {
    customers.forEach { customer ->
        db.execSQL(
            "INSERT INTO Customers (id, name, city) VALUES (?, ?, ?)",
            arrayOf(customer.id, customer.name, customer.city)
        )
    }
    db.setTransactionSuccessful()
} finally {
    db.endTransaction()
}
```

Outside of an explicit transaction, each write runs in its own implicit
transaction and pays the full cost of a commit, including an `fsync` in `FULL`
synchronous mode. Even when WAL and `NORMAL` synchronous mode are enabled,
unbatched writes still acquire and release write locks per statement, write
separate WAL frames, trigger periodic checkpoint `fsync` calls, and leave
partial updates if your app stops unexpectedly. Batching pays the commit cost
once, which can make a batch of writes an order of magnitude or more faster.
![Ten writes sharing one lock and commit inside a transaction versus 10 separate autocommit lock-and-commit barriers.](https://developer.android.com/static/topic/performance/images/sqlite-batched-vs-autocommit.svg) **Figure 3.** Batched transaction versus autocommit writes.

Keep non-database work out of the transaction. Don't hold an open write
transaction across blocking file I/O such as `File.delete`, network requests,
interprocess communication such as `ContentResolver` calls or broadcasts, or
lock acquisitions:

- Concurrent database writes block until the transaction ends, and without WAL, reads block too.
- Acquiring an app lock between [`beginTransaction`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#beginTransaction()) and [`endTransaction`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#endTransaction()) risks a deadlock if another thread holds that lock while waiting for a database connection.
- Rolling back a failed transaction doesn't undo external side effects such as deleted files, and broadcasts sent before `endTransaction` commits wake receivers before your changes are visible.

Prepare external inputs before calling `beginTransaction`, run only SQLite
operations between `beginTransaction` and `endTransaction`, and record any file
paths or payloads in memory to run cleanup or send broadcasts after
`endTransaction` commits.

If the database references immutable files, store them in one parent directory
and create, write, and sync each file under a unique name before starting the
transaction. Because file names are unique and the database is the source of
truth for active files, skip the atomic rename step. To clean up files left
behind by rolled-back transactions or replaced rows, schedule a periodic
[`WorkManager`](https://developer.android.com/reference/androidx/work/WorkManager.md.txt) job on the same sequential write executor (or under the same
explicit lock) that serializes database writes and file creation, so the cleanup
pass queries active rows and deletes unreferenced files without racing an
in-flight writer.

> [!NOTE]
> **Note:** Only one write transaction can occur at a time. Serialize writes on a single-threaded dispatcher such as `Dispatchers.IO.limitedParallelism(1)` or a sequential executor, and prefer [`beginTransaction`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#beginTransaction()) over `beginTransactionNonExclusive` unless WAL mode is enabled. In rollback-journal mode on Android 17 (API level 37) and lower, a `SQLITE_BUSY` failure on commit after `beginTransactionNonExclusive` can leave the connection in an open transaction, whereas both methods behave identically in WAL mode. On Android 15 (API level 35) and higher, use [`beginTransactionReadOnly`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#beginTransactionReadOnly()) for read-only transactions that need snapshot consistency across multiple queries, because it runs concurrently with other read-only transactions and with WAL writes.

## Use troubleshooting tools

SQLite provides the following troubleshooting tools to help measure performance.

### StrictMode

Don't run SQLite operations on the main thread. Even a fast query can block on
storage I/O or wait for a connection that another thread holds, which causes
jank and ANRs. Enable [`StrictMode`](https://developer.android.com/reference/android/os/StrictMode.md.txt) in debug builds to catch these
operations:

```kotlin
if (BuildConfig.DEBUG) {
    StrictMode.setThreadPolicy(
        StrictMode.ThreadPolicy.Builder()
            .detectDiskReads()
            .detectDiskWrites()
            .penaltyLog()
            .build()
    )
}
```

Android reports every statement on a file-backed database as a disk read or
disk write, so `StrictMode` flags SQLite operations on the main thread even when
they finish quickly.

### Use SQLite's interactive prompt

Run SQLite on your machine to run queries and learn.
Different Android platform versions use different revisions of SQLite. To use
the same engine that's on an Android-powered device, use `adb shell` and
run `sqlite3` on your target device.

You can ask SQLite to time queries:

    sqlite> .timer on
    sqlite> SELECT ...
    Run Time: real ... user ... sys ...

### `EXPLAIN QUERY PLAN`

You can ask SQLite to explain how it intends to answer a query by using
[`EXPLAIN QUERY PLAN`](https://www.sqlite.org/eqp.html):

```sql
sqlite> EXPLAIN QUERY PLAN
SELECT id, name
FROM Customers
WHERE city = 'Paris';
QUERY PLAN
`--SCAN Customers
```

The previous example requires a full table scan without an index to find all
customers from Paris. This is called *linear complexity*. SQLite needs to read
all the rows and only keep the rows that match customers from Paris. To fix
this, you can add an index:

```sql
sqlite> CREATE INDEX Idx1 ON Customers(city);
sqlite> EXPLAIN QUERY PLAN
SELECT id, name
FROM Customers
WHERE city = 'Paris';
QUERY PLAN
`--SEARCH Customers USING INDEX Idx1 (city=?)
```

A `SEARCH ... USING INDEX` line alone doesn't mean a query is bounded when you
combine `ORDER BY` with `LIMIT`. Check the remaining plan lines for
`USE TEMP B-TREE FOR ORDER BY`, which indicates that SQLite scans every matching
index entry to maintain a temporary B-tree instead of stopping after `LIMIT`
rows. For more information, see
[Analyze your database to inform the query planner](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#analyze-query-planner).

If you're using the interactive shell, you can ask SQLite to always explain
query plans:

    sqlite> .eqp on

To inspect stored planner statistics, run:

```sql
SELECT tbl, idx, stat FROM sqlite_stat1;
```

If `sqlite_stat1` doesn't exist yet, neither `ANALYZE` nor `PRAGMA optimize` has
run on that database.

For more information, see [Query Planning](https://www.sqlite.org/queryplanner.html).

### SQLite Analyzer

SQLite offers the [`sqlite3_analyzer`](https://www.sqlite.org/sqlanalyze.html) command-line interface (CLI) to dump
additional information that can be used to troubleshoot performance. To install,
visit the [SQLite Download Page](https://sqlite.org/download.html).

You can use `adb pull` to download a database file from a target device to your
workstation for analysis:

```bash
adb pull /data/data/<app_package_name>/databases/<db_name>.db
```

### SQLite Browser

You can also install the GUI tool [SQLite Browser](https://sqlitebrowser.org/) on the SQLite
[Downloads page](https://sqlitebrowser.org/dl/).

### Database Inspector

On devices running Android 8.0 (API level 26) and higher, Android Studio's
Database Inspector lets you browse tables and run custom SQL queries against a
running debuggable app without root access or `adb pull`. Open a custom query
tab to run `EXPLAIN QUERY PLAN` or inspect `sqlite_stat1` directly on both plain
SQLite and Room databases that use the platform SQLite library. For more
information, see [Debug your database with the Database Inspector](https://developer.android.com/studio/inspect/database.md.txt).

### Android logging

Android times SQLite queries and logs them for you. To enable query time
logging, set `log.tag.SQLiteTime` to `VERBOSE`:

```bash
adb shell setprop log.tag.SQLiteTime VERBOSE
```

When you finish, reset `log.tag.SQLiteTime` to `ERROR` to disable logging:

```bash
adb shell setprop log.tag.SQLiteTime ERROR
```

In Android 13 (API level 33) and higher, you can also log only the slow
operations. Set a threshold in milliseconds, then restart your app so that it
reads the log tag:

```bash
adb shell setprop log.tag.SQLiteSlowQueries VERBOSE
adb shell setprop db.log.slow_query_threshold 100
adb shell am force-stop <package-name>
```

Slow operations appear in logcat under the `SQLiteConnection` tag with their
duration, SQL, and database path. To set the threshold for a single app, use
`db.log.slow_query_threshold.<uid>`, where `<uid>` is the UID of the app.

In Android 15 (API level 35) QPR1 and higher, Android also logs
`Long db operation` (rate-limited) for any database operation or transaction
that takes longer than 2 seconds, and keeps the last 10 such operations in
[`dumpsys dbinfo`](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#dumpsys-dbinfo).

### Perfetto tracing

When [configuring Perfetto](https://perfetto.dev/docs/concepts/config), add the `database` atrace category to include
SQLite operations in the trace. To see what each thread is doing while it runs
SQL, also add the scheduler events:

```protobuf
data_sources {
  config {
    name: "linux.ftrace"
    ftrace_config {
      ftrace_events: "sched/sched_switch"
      ftrace_events: "sched/sched_waking"
      ftrace_events: "sched/sched_blocked_reason"
      atrace_categories: "database"
    }
  }
}
```

Android traces each database operation as a slice named after the operation
and its SQL, for example
`executeForCursorWindow SELECT * FROM message WHERE body LIKE ?`. The SQL keeps
its `?` placeholders and is truncated to 256 characters. Bind arguments aren't
included. Operations include `open`, `close`, `prepare`, `execute`, and the
`executeFor` variants. A `prepare` slice doesn't mean that the statement cache
missed.

The track layout depends on the Android version:

- In Android 17 (API level 37) and higher, each connection has an async track in the app process named `SQLiteConnection-` followed by a connection identifier. Transactions appear as `TRANSACTION-EXCLUSIVE`, `TRANSACTION-IMMEDIATE`, or `TRANSACTION-DEFERRED` slices, with the statements that ran in them nested underneath. The thread that runs an operation also gets `START-` and `END-` instant events on its thread track, for every transaction and for every statement outside a transaction. The names of these events end with the connection track name, for example `-SQLiteConnection-0`.
- In Android 16 (API level 36) and lower, each distinct SQL statement has its own async track in the app process, and transactions aren't traced.

In Android 17, connections in the same process share the `SQLiteConnection-0`
track, so concurrent operations across connections or databases can interleave
or truncate async slices. Measure durations with the `START-` and `END-` events
on the thread tracks.

You can analyze these slices with [PerfettoSQL](https://perfetto.dev/docs/analysis/perfetto-sql-getting-started) in the Perfetto UI or with
`trace_processor`. The following query finds the most frequent SQLite
operations in each process. This query works on all Android versions:

```sql
INCLUDE PERFETTO MODULE slices.with_context;

SELECT process_name, name AS operation, COUNT(*) AS count
FROM process_slice
WHERE name GLOB 'open *' OR name GLOB 'close *'
  OR name GLOB 'prepare *' OR name GLOB 'execute*'
  OR name GLOB 'TRANSACTION-*'
GROUP BY process_name, name
ORDER BY count DESC
LIMIT 10;
```

The following query ranks SQLite operations by total and maximum wall time
across all threads in Android 17 and higher, catching slow queries that
frequency counts miss:

```sql
INCLUDE PERFETTO MODULE slices.with_context;

WITH marks AS (
  SELECT process_name, thread_name, utid, ts, name,
    LEAD(ts) OVER (PARTITION BY utid ORDER BY ts) AS end_ts,
    LEAD(name) OVER (PARTITION BY utid ORDER BY ts) AS end_name
  FROM thread_slice
  WHERE name GLOB 'START-*' OR name GLOB 'END-*'
),
ops AS (
  SELECT process_name, thread_name,
    end_ts - ts AS dur,
    substr(name, 7, instr(name, '-SQLiteConnection-') - 7) AS operation
  FROM marks
  WHERE name GLOB 'START-*'
    AND end_name = 'END-' || substr(name, 7)
    AND instr(name, '-SQLiteConnection-') > 0
)
SELECT process_name, thread_name,
  COUNT(*) AS count,
  ROUND(SUM(dur) / 1e6, 1) AS total_ms,
  ROUND(MAX(dur) / 1e6, 1) AS max_ms,
  operation
FROM ops
GROUP BY process_name, thread_name, operation
ORDER BY total_ms DESC
LIMIT 10;
```

The following query breaks down what each thread in your app was doing while
running SQLite operations, such as running on CPU versus waiting for I/O, in
Android 17 and higher. Before running the query, replace `com.example.app` with
your package name:

```sql
INCLUDE PERFETTO MODULE slices.with_context;
INCLUDE PERFETTO MODULE sched.states;

WITH marks AS (
  SELECT thread_name, utid, ts, name,
    LEAD(ts) OVER (PARTITION BY utid ORDER BY ts) AS end_ts,
    LEAD(name) OVER (PARTITION BY utid ORDER BY ts) AS end_name
  FROM thread_slice
  WHERE (name GLOB 'START-*' OR name GLOB 'END-*')
    AND process_name = 'com.example.app'
),
ops AS (
  SELECT thread_name, utid, ts, end_ts FROM marks
  WHERE name GLOB 'START-*'
    AND end_name = 'END-' || substr(name, 7)
    AND instr(name, '-SQLiteConnection-') > 0
)
SELECT
  ops.thread_name,
  sched_state_io_to_human_readable_string(s.state, s.io_wait) AS sched_state,
  ROUND(SUM(MIN(s.ts + s.dur, ops.end_ts) - MAX(s.ts, ops.ts)) / 1e6, 1)
    AS ms
FROM ops
JOIN thread_state s
  ON s.utid = ops.utid AND s.dur > 0
  AND s.ts < ops.end_ts AND s.ts + s.dur > ops.ts
GROUP BY ops.thread_name, sched_state
ORDER BY ms DESC
LIMIT 20;
```

The following query finds threads that write outside an explicit transaction,
where every write pays for its own commit, in Android 17 and higher:

```sql
INCLUDE PERFETTO MODULE slices.with_context;

WITH ops AS (
  SELECT process_name, thread_name, utid, name,
    upper(ltrim(substr(name, instr(name, ' ') + 1))) AS sql
  FROM thread_slice
  WHERE name GLOB 'START-*'
    AND instr(name, '-SQLiteConnection-') > 0
)
SELECT process_name, thread_name,
  SUM(name GLOB 'START-TRANSACTION-*') AS transactions,
  SUM(name GLOB 'START-execute*' AND (sql GLOB 'INSERT *'
    OR sql GLOB 'UPDATE *' OR sql GLOB 'DELETE *' OR sql GLOB 'REPLACE *'))
    AS autocommit_writes
FROM ops
GROUP BY process_name, thread_name, utid
HAVING autocommit_writes > 0
ORDER BY autocommit_writes DESC
LIMIT 10;
```

### `dumpsys meminfo`

`adb shell dumpsys meminfo <package-name>` prints stats related to the app's
memory usage, including details about SQLite in the `DATABASES` section. For
example, this trimmed sample output from `com.example.app` shows per-connection
and pool statistics:

    DATABASES
          pgsz     dbsz   Lookaside(b) cache hits cache misses cache size  Dbname
    PER CONNECTION STATS
             4       52             45     8    41     6  .../databases/cache.db
             4        8                    0     0     0    (attached) temp
             4       52             56     5    23     6  .../databases/cache.db (1)
             4      252             95   233   124    12  .../databases/sync.db
             4        8                    0     0     0    (attached) temp
             4      252             17     0    17     1  .../databases/sync.db (1)
             4     9280            105 103169 69805   25  .../databases/settings.db
             4       20                    0     0     0    (attached) temp
             4     9280            108 13877  6394    25  .../databases/settings.db (2)
             4        8                    0     0     0    (attached) temp
             4     9280            105 12548  5519    25  .../databases/settings.db (3)
             4        8                    0     0     0    (attached) temp
             4     9280            107 18328  7886    25  .../databases/settings.db (1)
             4        8                    0     0     0    (attached) temp
             4      300             40  2111    24     5  .../databases/events.db
             4      300             39     3    17     4  .../databases/events.db (1)
    POOL STATS
         cache hits  cache misses    cache size  Dbname
                 13            68            81  .../databases/cache.db
                233           145           378  .../databases/sync.db
             147921         89616        237537  .../databases/settings.db
               2114            43          2157  .../databases/events.db

Android 14 (API level 34) and higher print the `PER CONNECTION STATS` and
`POOL STATS` tables shown in the example. Android 13 (API level 33) and lower
print only the per-connection table, with the cache stats combined into a single
`cache` column as `hits/misses/size`.

Under `PER CONNECTION STATS`, you'll find:

- `pgsz`: the size of one database page, in KB.
- `dbsz`: the size of the entire database file, in KB.
- `Lookaside(b)`: the number of [lookaside memory slots](https://www.sqlite.org/malloc.html#lookaside) that the connection uses. Despite the `(b)` in the header, this is a count of slots, not bytes.
- `cache hits`, `cache misses`, and `cache size`: stats for the prepared statement cache of the connection. These values count compiled SQL statements, not database pages.
- `Dbname`: the path to the database file. Additional connections to the same database have a number in parentheses appended, such as `(1)`. With WAL, a database can have several connections so that reads can run in parallel. `pgsz`, `dbsz`, and `Lookaside(b)` are populated only for idle connections.

Under `POOL STATS`, you'll find the prepared statement cache stats for each
connection pool:

- `cache hits`: SQLite caches prepared statements and attempts to reuse them when running queries, to save some effort and memory in compiling SQL statements. This is the number of statement cache hits.
- `cache misses`: the number of statement cache misses.
- `cache size`: in Android 16 QPR2 and higher, the number of prepared statements in the cache, summed across the idle connections of the pool. In Android 14 through Android 16 QPR1, this value is the sum of hits and misses, and doesn't represent the cache size.

Use these stats to decide what to fix:

- Growing `cache misses` can come from uncacheable statements such as transactions and `PRAGMA` statements, or from SQLite compiling statements repeatedly. Inspect `adb shell dumpsys dbinfo <package-name> -v` for SQL built with string concatenation and [parameterize it](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#parameterize-queries). If your queries are already parameterized and the per-connection `cache size` is at the limit of 25, [raise the cache size](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#statement-cache).
- A database path that appears more than once without a `(1)`-style suffix means that your app opened the same file twice. [Open each database once](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#open-once).
- A database that your app rarely uses still holds memory while it's open. [Close it when you're done](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#close-idle).

### `dumpsys dbinfo`

`adb shell dumpsys dbinfo <package-name>` prints the state of every connection
pool in your app. Add `-v` after `<package-name>` to also list the statements in
the prepared statement cache of each connection. The following example output is
from Android 17 (API level 37), with paths and long lines shortened:

> [!NOTE]
> **Note:** Always place `<package-name>` before `-v`, such as `adb shell dumpsys dbinfo com.example.app -v`. Passing `-v` first skips package filtering and dumps every process on the device.

    ** Database info for pid 2705 [com.example.app] **
    Connection pool for /data/user/0/com.example.app/databases/settings.db:
      Open: true
      Max connections: 4
      Total execution time (ms): 4963
      Total statements executed: 231239
      Average time per statement (ms): 0
      Configuration: openFlags=805306368, ..., journalMode=WAL, syncMode=NORMAL
      IsReadOnlyDatabase: false
      Available primary connection:
        <none>
      Available non-primary connections:
        <none>
      Acquired connections:
        <none>
      Connection waiters:
        <none>
    Connection pool for /data/user/0/com.example.app/databases/events.db:
      Open: true
      Max connections: 1
      Total execution time (ms): 842
      Total statements executed: 840
      Average time per statement (ms): 1
      Configuration: openFlags=268435456, ..., journalMode=TRUNCATE, syncMode=FULL
      IsReadOnlyDatabase: false
      Available primary connection:
        Connection #0:
          isPrimaryConnection: true
          onlyAllowReadOnlyOperations: false
          totalLongOperations: 0
          Most recently executed operations:
            0: [10-26 04:22:32.133] executeForChangedRowCount took 0ms -
               succeeded, sql="DELETE FROM params WHERE app_id=?", path=...
            1: [10-26 04:22:32.133] prepare took 0ms - succeeded,
               sql="DELETE FROM params WHERE app_id=?", path=...
            ...

Look for the following:

- `Configuration`: the journal mode and synchronous mode of the pool. In Android 13 and higher, this line shows the modes that the framework applied, including platform defaults. In the example, `events.db` uses the rollback journal with `FULL` synchronous mode, so every commit waits for a full sync. This line doesn't reflect `PRAGMA` statements that you run yourself.
- `Max connections`: a value of 1 for a writable database means that the framework doesn't consider the database to be in WAL mode, so reads and writes share a single connection.
- `Total execution time`, `Total statements executed`, and `Average time per statement`: available in Android 13 and higher. Use them to find your busiest databases.
- `Most recently executed operations`: the last 20 operations on each connection, with their duration and SQL. Look for patterns such as the same query running in a loop, or many writes in a row outside of a transaction. In Android 15 QPR1 and higher, this list also includes explicit transactions.
- `totalLongOperations` and `Operations exceeding 2000ms`: available in Android 15 QPR1 and higher. They show how many operations and transactions took longer than 2 seconds, and list the last 10 of them.
- `Acquired connections` and `Connection waiters`: connections that are in use and threads that are waiting for a connection. Waiters indicate contention, such as a long write transaction that blocks other writes.
- `Prepared statement cache`: printed with `-v`, listing each cached statement's
  parameter count, type, read-only flag, and SQL string. For example:

        Prepared statement cache:
          0: statementPtr=0x7b4c012400, numParameters=0, type=1, readOnly=true,
             sql="SELECT name FROM Customers WHERE id=1042"
          1: statementPtr=0x7b4c012800, numParameters=0, type=1, readOnly=true,
             sql="SELECT name FROM Customers WHERE id=1043"
          2: statementPtr=0x7b4c012c00, numParameters=2, type=1, readOnly=true,
             sql="SELECT name FROM Customers WHERE id IN (?,?)"
          3: statementPtr=0x7b4c013000, numParameters=5, type=1, readOnly=true,
             sql="SELECT name FROM Customers WHERE id IN (?,?,?,?,?)"

  Look for `numParameters=0` entries that differ only in literal constants
  (string concatenation), variable-length `IN (?, ...)` lists consuming multiple
  slots, or near-duplicate query shapes before you
  [raise the statement cache size](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#statement-cache).
- The same path under more than one `Connection pool for` heading means that
  your app opened the same file twice.

## Additional resources

### Views content

- [Best practices for SQLite performance (Views)](https://developer.android.com/topic/performance/views/sqlite-performance-best-practices-views.md.txt)

## Recommended for you

- Note: link text is displayed when JavaScript is off
- [Run benchmarks in Continuous Integration](https://developer.android.com/topic/performance/benchmarking/benchmarking-in-ci.md.txt)
- [Frozen frames](https://developer.android.com/topic/performance/issues/render.md.txt#frozen-frames)
- [Create and measure Baseline Profiles without Macrobenchmark](https://developer.android.com/topic/performance/baselineprofiles/manually-create-measure.md.txt)