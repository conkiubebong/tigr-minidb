# tigr-minidb

In-memory relational storage with a scoped SQL subset for small Tigr applications. Supports CREATE TABLE, INSERT, SELECT (with JOIN, WHERE, ORDER BY, LIMIT), UPDATE, DELETE and upsert via ON CONFLICT. No SQLite dependency; all data lives in process memory.

## Install

```
daomai install tigr-minidb
```

## Quick start

```tigr
import minidb

# Open a named handle (in-memory; path is used as an identifier)
db = minidb.connect(":memory:")

# Create a table
minidb.execute(db, "CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT NOT NULL, score INTEGER DEFAULT 0)")

# Insert rows
minidb.execute(db, "INSERT INTO users (name, score) VALUES ('Alice', 100)")
minidb.execute(db, "INSERT INTO users (name, score) VALUES ('Bob', 80)")

# Query rows (each result row is a "|"-separated string of field values)
rows = minidb.query(db, "SELECT name, score FROM users ORDER BY score DESC")
for row in rows:
    print(row)  # "Alice|100"

# Update
minidb.execute(db, "UPDATE users SET score = score + 10 WHERE name = 'Bob'")

# Delete
minidb.execute(db, "DELETE FROM users WHERE score < 50")

# Check for errors
err = minidb.get_last_error()
if err != "":
    print("error:", err)

minidb.close(db)
```

## API

### `connect(path: str) -> int`
Open (or reopen) a named in-memory database. Returns an integer handle. The same path returns the same open handle.

### `execute(handle: int, sql: str) -> None`
Execute a DML or DDL statement (CREATE TABLE, INSERT, UPDATE, DELETE, BEGIN, COMMIT, ROLLBACK). Call `get_last_error()` afterwards to detect failures.

### `query(handle: int, sql: str) -> list[str]`
Execute a SELECT and return matching rows. Each row is a `"|"`-separated string of field values in column order.

### `close(handle: int) -> None`
Mark a handle closed. Data is in-memory only; nothing is written to disk.

### `get_last_error() -> str`
Return the error message from the last failed `execute` or `query` call. Returns "" when no error occurred.

## Platform support

| Platform | Status |
|----------|--------|
| Windows x64 | ✅ |
| Linux x64 | ✅ |
| Android ARM64 | ❌ |

## License
MIT or Apache-2.0 — see LICENSE files.
