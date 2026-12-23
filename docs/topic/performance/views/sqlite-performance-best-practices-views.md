---
title: https://developer.android.com/topic/performance/views/sqlite-performance-best-practices-views
url: https://developer.android.com/topic/performance/views/sqlite-performance-best-practices-views
source: md.txt
---

[Concepts and Jetpack Compose implementation](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt)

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

Enable Write-Ahead Logging (WAL) through the framework or Room instead of
running `PRAGMA journal_mode=WAL` yourself. On Android 9 (API level 28) and
higher, enabling WAL through the framework or Room opens a connection pool and
applies the WAL synchronous mode (`NORMAL` in AOSP) without manual
configuration. For more information, see [Enable Write-Ahead Logging](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#enable-write-ahead).

> [!CAUTION]
> **Caution:** Don't set `synchronous` to `NORMAL` on a database that doesn't use WAL. Rollback journal databases require `FULL` to avoid corruption after a power loss or system crash.

![Rollback journal serializes readers and writers, whereas WAL runs them concurrently.](https://developer.android.com/static/topic/performance/images/sqlite-wal-vs-rollback.svg) **Figure 1.** Rollback journal and WAL concurrency.

For example, enable WAL in the constructor of your `SQLiteOpenHelper` subclass
so that it applies before the database opens:

### Kotlin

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

### Java

```java
public class AppDatabaseHelper extends SQLiteOpenHelper {
  public AppDatabaseHelper(Context context) {
    super(context, "app.db", null, DATABASE_VERSION);
    setWriteAheadLoggingEnabled(true);
  }

  @Override
  public void onCreate(SQLiteDatabase db) {
    // Create tables and indexes
  }

  @Override
  public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
    // Migrate the schema
  }
}
```

## Improve query performance

Follow these best practices to improve query performance in SQLite by minimizing
response times and maximizing processing efficiency.

> [!NOTE]
> **Note:** Many of the examples on this page include a `LIMIT` clause. This is good practice because queries that could return many rows have performance implications when returning large data sets. The exception to this is for queries that implicitly return a size constrained dataset. For example, searching on a field defined as `UNIQUE` can only return zero or one row.

### Read only the rows you need

Filters let you narrow down your results by specifying certain criteria,
such as date range, location, or name. Limits let you control the number
of results you see:

### Kotlin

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

### Java

```java
try (Cursor cursor = db.rawQuery("""
    SELECT name
    FROM Customers
    LIMIT 10;
    """, null)) {
  while (cursor.moveToNext()) {
    // Process cursor data
  }
}
```

Don't limit rows in Kotlin or Java code:

### Kotlin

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

### Java

```java
// Avoid: Cursor reads all matching rows before you break out of the loop.
try (Cursor cursor = db.rawQuery("""
    SELECT name
    FROM Customers;
    """, null)) {
  for (int i = 0; i < 10 && cursor.moveToNext(); i++) {
    // Process cursor data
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

### Kotlin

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

### Java

```java
// Avoid: reads id and phone columns even though only name is used.
try (Cursor cursor = db.rawQuery("""
    SELECT id, name, phone
    FROM Customers;
    """, null)) {
  while (cursor.moveToNext()) {
    String name = cursor.getString(1);
    // Further processing
  }
}
```

However, you only need the `name` column:

### Kotlin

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

### Java

```java
try (Cursor cursor = db.rawQuery("""
    SELECT name
    FROM Customers;
    """, null)) {
  while (cursor.moveToNext()) {
    String name = cursor.getString(0);
    // Further processing
  }
}
```

Also avoid `SELECT *` in production queries.

### Parameterize queries

Your query string might include a parameter that is only known at runtime, such
as the following:

### Kotlin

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

### Java

```java
// Avoid: string concatenation prevents statement reuse.
@Nullable
public String getNameById(long id) {
  try (Cursor cursor = db.rawQuery(
      "SELECT name FROM Customers WHERE id=" + id, null)) {
    if (cursor.moveToFirst()) {
      return cursor.getString(0);
    } else {
      return null;
    }
  }
}
```

Instead, replace the `id` argument with a `?` [parameter](https://www.sqlite.org/lang_expr.html#varparam) and bind the
value with `selectionArgs`:

### Kotlin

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

### Java

```java
@Nullable
public String getNameById(long id) {
  try (Cursor cursor = db.rawQuery("""
          SELECT name
          FROM Customers
          WHERE id=?
      """, new String[] {String.valueOf(id)})) {
    if (cursor.moveToFirst()) {
      return cursor.getString(0);
    } else {
      return null;
    }
  }
}
```

The same applies to text queries, `ContentResolver` queries, and Room. Room
`@Query` methods bind `:arg` parameters as `?` placeholders, whereas
`SimpleSQLiteQuery` instances built with concatenated SQL cause the same issue:

### Kotlin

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

### Java

```java
// Avoid: evicts cached statements and introduces a SQL injection risk.
try (Cursor cursor = db.rawQuery(
    "SELECT id FROM Customers WHERE city='" + city + "'", null)) {
  // Process cursor data
}

// Recommended: reuses one compiled statement safely.
try (Cursor cursor = db.rawQuery(
    "SELECT id FROM Customers WHERE city=?", new String[] {city})) {
  // Process cursor data
}
```

Concatenating runtime literals into SQL is a common source of SQL injection
security vulnerabilities. Always use parameters for unescaped or unvalidated
data. Even if you mitigate security issues by other means, including variables
in SQL causes performance and diagnostics problems:

- **Statement cache eviction**: Each connection caches 25 prepared statements by default in a least recently used (LRU) cache. Every unique SQL string misses the cache, forces SQLite to compile the statement again, and evicts reusable parameterized statements from the other slots.
- **Unparameterized literals in Perfetto and `dumpsys`** : Android's `database` [Perfetto tracing](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#perfetto-tracing) and [`dumpsys dbinfo`](https://developer.android.com/topic/performance/sqlite-performance-best-practices.md.txt#dumpsys-dbinfo) omit bound arguments and log only `?` placeholders. Any literal number or string visible in a Perfetto SQLite slice or `dumpsys dbinfo -v` cache dump comes from unparameterized SQL in app code. In Android 16 (API level 36) and lower, each distinct SQL string also spawns its own async track.

### Use `DISTINCT` for unique values

Using the `DISTINCT` keyword can improve the performance of your queries by
reducing the amount of data that needs to be processed. For example, if you want
to return only the unique values from a column, use `DISTINCT`:

### Kotlin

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

### Java

```java
try (Cursor cursor = db.rawQuery("""
    SELECT DISTINCT name
    FROM Customers;
    """, null)) {
  while (cursor.moveToNext()) {
    // Only iterate over distinct names in Java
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

### Kotlin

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

### Java

```java
db.beginTransactionReadOnly();
try (SQLiteRawStatement stmt = db.createRawStatement(
    "SELECT name FROM Customers WHERE city = ?")) {
  stmt.bindText(1, city);
  while (stmt.step()) {
    String name = stmt.getColumnText(0);
    // Process name
  }
} finally {
  db.endTransaction();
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

### Kotlin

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

### Java

```java
@Nullable
public String getNameById(SQLiteDatabase db, long id) {
  try (SQLiteStatement stmt = db.compileStatement(
      // Scalar subquery returns NULL instead of zero rows when unmatched.
      "SELECT (SELECT name FROM Customers WHERE id = ?)")) {
    stmt.bindLong(1, id);
    return stmt.simpleQueryForString();
  }
}
```

### Use aggregate functions whenever possible

Use aggregate functions for aggregate results without row data. For example, the
following code checks whether there is at least one matching row:

### Kotlin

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

### Java

```java
// Avoid: fetches rows when you only need to test whether a match exists.
try (Cursor cursor = db.rawQuery("""
    SELECT id, name
    FROM Customers
    WHERE city = 'Paris';
    """, null)) {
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
[Avoid cursor window overhead on hot reads](https://developer.android.com/topic/performance/views/sqlite-performance-best-practices-views.md.txt#avoid-cursor-window):

### Kotlin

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

### Java

```java
boolean hasCustomer;
try (SQLiteStatement stmt = db.compileStatement("""
    SELECT EXISTS (
      SELECT null
      FROM Customers
      WHERE city = ?
    );
    """)) {
  stmt.bindString(1, "Paris");
  hasCustomer = stmt.simpleQueryForLong() == 1L;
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

### Kotlin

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

### Java

```java
// Avoid: forces SQLite to step through every row just to count them.
try (Cursor cursor = db.rawQuery("""
    SELECT id
    FROM Customers;
    """, null)) {
  int count = cursor.getCount();
  // Use count
}
```

However, by using `COUNT()` with `compileStatement` and `simpleQueryForLong`,
the database returns only the count without allocating a `CursorWindow` on all
API levels. On Android 15 (API level 35) and higher, prefer
[`SQLiteRawStatement`](https://developer.android.com/reference/android/database/sqlite/SQLiteRawStatement.md.txt) as shown in
[Avoid cursor window overhead on hot reads](https://developer.android.com/topic/performance/views/sqlite-performance-best-practices-views.md.txt#avoid-cursor-window):

### Kotlin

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

### Java

```java
long count;
try (SQLiteStatement stmt = db.compileStatement("""
    SELECT COUNT(*)
    FROM Customers;
    """)) {
  count = stmt.simpleQueryForLong();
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

### Kotlin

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

### Java

```java
// Avoid: runs two queries and copies intermediate results through app code.
try (Cursor cursor = db.rawQuery("""
    SELECT city
    FROM Customers
    GROUP BY city
    ORDER BY COUNT(*) DESC
    LIMIT 1;
    """, null)) {
  if (cursor.moveToFirst()) {
    String topCity = cursor.getString(0);
    try (Cursor innerCursor = db.rawQuery("""
        SELECT name, city
        FROM Customers
        WHERE city = ?;
        """, new String[] {topCity})) {
        while (innerCursor.moveToNext()) {
          // Process inner cursor data
        }
    }
  }
}
```

To avoid the extra round trip and let SQLite optimize the whole lookup, use a
single SQL query with nested statements:

### Kotlin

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

### Java

```java
try (Cursor cursor = db.rawQuery("""
    SELECT name, city
    FROM Customers
    WHERE city IN (
      SELECT city
      FROM Customers
      GROUP BY city
      ORDER BY COUNT(*) DESC
      LIMIT 1
    );
    """, null)) {
  while(cursor.moveToNext()) {
    // Process cursor data
  }
}
```

### Check uniqueness in SQL

If a column value must be unique in the table, enforce that uniqueness in SQL
instead of running a separate lookup in app code.

In the following example, one query is run to validate the row to be
inserted and another to insert:

### Kotlin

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

### Java

```java
// Avoid: runs two round trips instead of letting SQLite enforce uniqueness.
try (Cursor cursor = db.rawQuery("""
    SELECT EXISTS (
      SELECT null
      FROM Customers
      WHERE username = ?
    );
    """, new String[] { customer.username })) {
  if (cursor.moveToFirst() && cursor.getInt(0) == 1) {
    throw new AddCustomerException(customer);
  }
}
db.execSQL(
    "INSERT INTO Customers (id, name, username) VALUES (?, ?, ?)",
    new Object[] {
      customer.id,
      customer.name,
      customer.username,
    });
```

Instead of checking uniqueness in Kotlin or Java, enforce it in SQL with a
unique index:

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

### Kotlin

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

### Java

```java
try {
  db.execSQL(
      "INSERT INTO Customers (id, name, username) VALUES (?, ?, ?)",
      new Object[] {
        customer.id,
        customer.name,
        customer.username,
      });
} catch (SQLiteConstraintException e) {
  // Fires for any constraint violation on Customers, not only username.
  throw new AddCustomerException(customer, e);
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

SQLite validates constraints faster and with less overhead than Kotlin or Java
code. Enforce uniqueness in SQLite rather than app code.

### Batch multiple insertions in a single transaction

A transaction commits multiple operations, which improves not
only efficiency but also correctness. To improve data consistency and
accelerate performance, you can batch insertions:

### Kotlin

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

### Java

```java
db.beginTransaction();
try {
  for (Customer customer : customers) {
    db.execSQL(
        "INSERT INTO Customers (id, name, city) VALUES (?, ?, ?)",
        new Object[] {
          customer.id,
          customer.name,
          customer.city
        });
  }
  db.setTransactionSuccessful();
} finally {
  db.endTransaction();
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
> **Note:** Only one write transaction can occur at a time. Serialize writes on a single-threaded dispatcher such as `Dispatchers.IO.limitedParallelism(1)` or `Executors.newSingleThreadExecutor()`, and prefer [`beginTransaction`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#beginTransaction()) over `beginTransactionNonExclusive` unless WAL mode is enabled. In rollback-journal mode on Android 17 (API level 37) and lower, a `SQLITE_BUSY` failure on commit after `beginTransactionNonExclusive` can leave the connection in an open transaction, whereas both methods behave identically in WAL mode. On Android 15 (API level 35) and higher, use [`beginTransactionReadOnly`](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.md.txt#beginTransactionReadOnly()) for read-only transactions that need snapshot consistency across multiple queries, because it runs concurrently with other read-only transactions and with WAL writes.

## Recommended for you

- Note: link text is displayed when JavaScript is off
- [Run benchmarks in Continuous Integration](https://developer.android.com/topic/performance/benchmarking/benchmarking-in-ci.md.txt)
- [Frozen frames](https://developer.android.com/topic/performance/issues/render.md.txt#frozen-frames)
- [Create and measure Baseline Profiles without Macrobenchmark](https://developer.android.com/topic/performance/baselineprofiles/manually-create-measure.md.txt)