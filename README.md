# tigr-minidb

In-memory relational storage with a small SQL subset for local Tigr applications.

## Capabilities

Install with `daomai install tigr-minidb`. Imports: `minidb`. Dependencies: `tigr-bytesutil` (`hexcodec`, `strbytes`). Verified targets: Windows x64 and Linux x64. See the [install commands and example](#import-and-use).

| Task | Public API | Source owner |
| --- | --- | --- |
| Create tables and read, insert, update or delete in-memory rows | `connect`, `execute`, `query`, `close`, `get_last_error` | `minidb.tg` |
| Encode and decode stored row fields with a null marker | `encode_field`, `decode_field`, `field_is_null`, `build_row`, `split_row` | `minidb.tg` |

SQL is an in-memory subset with no persistence or parameter binding. Transactions are no-ops. Text projections cannot distinguish NULL from empty text or escape the column delimiter.

## Install

```sh
daomai install tigr-bytesutil-0.1.5
daomai install tigr-minidb
```

## Import and use

The package import is `minidb`. A source checkout requires the `hexcodec` and `strbytes` imports from `tigr-bytesutil`.

Save as `app.tg` and run `daomai run app.tg`.

```tigr
from minidb import connect, execute, query, close, set_last_error, get_last_error

db = connect(":memory:")
set_last_error("")
execute(db, "CREATE TABLE items (name TEXT)")
execute(db, "INSERT INTO items (name) VALUES ('Tigr')")
rows = query(db, "SELECT name FROM items")
assert get_last_error() == ""
assert len(rows) == 1 and rows[0] == "Tigr"
close(db)
```

`connect(path)` uses the path as an in-memory identifier. No file is opened. `execute` runs a statement and discards returned rows. `query` returns text rows with projected columns separated by `|`. An empty field cannot distinguish SQL NULL from empty text, and values containing `|` are ambiguous in multi-column results. The separate row encoding helpers are for stored rows, which use comma-separated hex fields and a `~` null marker. `close` marks the handle closed. The shared error string can persist across successful calls, so clear it before an operation when you need to distinguish a fresh error.

The SQL subset includes basic `CREATE TABLE`, `INSERT`, `SELECT`, `UPDATE` and `DELETE`, with limited joins, filtering, ordering and `COUNT(*)`. Transaction statements are no-ops. Use trusted SQL text. There is no parameter binding or persistence.

## Licenses

- [LICENSE-MIT](LICENSE-MIT)
- [LICENSE-APACHE](LICENSE-APACHE)
## API reference

Use the database operations above for ordinary consumers. The following source signatures also include implementation helpers, grouped by their role in the module:

| Area | Functions and types |
| --- | --- |
| SQL tokenization | `Lexer`, `tokenize`, `lex_fail`, `lex_ntok`, `at_end`, `cur_kind`, `cur_val`, `is_kw`, `is_op`, `is_ident`, `advance`, `eat_kw`, `eat_op`, `eat_ident` maintain and consume a SQL token cursor. |
| Input conversion | `parse_int`, `is_digit_str`, `is_ident_start`, `is_ident_char`, `literal_is_null`, `is_literal_start`, `read_literal` classify identifiers and parse scalar input. |
| Row encoding | `encode_field`, `decode_field`, `field_is_null`, `build_row`, `split_row` convert a row between its encoded fields and wire representation. |
| Storage and schema | `Store`, `find_table`, `col_id_by_name`, `col_ordinal_by_name`, `col_count`, `col_id_at`, `row_field_value`, `row_field_null`, `fields_for_row`, `next_autoincrement`, `find_conflict_row` look up metadata and row data or derive a new integer key. |
| SQL schema parsing | `skip_balanced`, `skip_delete_action`, `parse_type_name`, `parse_composite_pk`, `parse_composite_unique`, `exec_create_table` process table definitions. |
| Predicates and projection | `resolve_colref`, `resolved_value`, `resolved_null`, `eval_operand`, `compare_values`, `cmp_result`, `eval_condition`, `eval_and`, `eval_or`, `make_dummy_fields`, `eval_where_row`, `skip_where_expr`, `is_reserved`, `join_side_is_null`, `join_side_value`, `project_value`, `build_result_row` implement expression evaluation, joins and output rows. |
| Ordering | `order_key_value`, `rows_less`, `sort_matches` compute sort keys and order matched records. |
| Statement execution | `find_index_str`, `apply_set_to_row`, `exec_insert`, `exec_select_count`, `exec_select`, `resolve_set_rhs_raw`, `apply_update_to_row`, `exec_update`, `exec_delete`, `exec_transaction_noop`, `exec_pragma_query`, `run_statement` implement the supported operations over the token cursor and in-memory store. |

### `minidb.tg`

- `parse_int(s: str) -> int` — Parse a decimal integer.
- `is_digit_str(s: str) -> int` — Test whether text consists of decimal digits.
- `is_ident_start(c: str) -> int` — Test whether a character can start an identifier.
- `is_ident_char(c: str) -> int` — Test whether a character can continue an identifier.
- `lex_fail(lx: Lexer, msg: str)` — Record a lexer or statement error.
- `tokenize(sql: str) -> Lexer` — Convert SQL text to a token cursor.
- `lex_ntok(lx: Lexer) -> int` — Return the number of tokens in the cursor.
- `at_end(lx: Lexer) -> int` — Report whether the cursor is at the end.
- `cur_kind(lx: Lexer) -> str` — Read the current token kind.
- `cur_val(lx: Lexer) -> str` — Read the current token value.
- `is_kw(lx: Lexer, kw: str) -> int` — Test whether the current token matches a keyword.
- `is_op(lx: Lexer, op: str) -> int` — Test whether the current token matches an operator.
- `is_ident(lx: Lexer) -> int` — Test whether the current token is an identifier.
- `advance(lx: Lexer) -> str` — Consume the current token and return its value.
- `eat_kw(lx: Lexer, kw: str) -> int` — Consume a matching keyword and report success.
- `eat_op(lx: Lexer, op: str) -> int` — Consume a matching operator and report success.
- `eat_ident(lx: Lexer) -> str` — Consume the current identifier.
- `set_last_error(msg: str)` — Replace the shared error text.
- `get_last_error() -> str` — Read the shared error text.
- `find_table(handle: int, name: str) -> int` — Find a table by handle and name.
- `col_id_by_name(table_id: int, name: str) -> int` — Look up the stored column ID by table and name.
- `col_ordinal_by_name(table_id: int, name: str) -> int` — Look up the zero-based column position by table and name.
- `col_count(table_id: int) -> int` — Count the columns of a table.
- `col_id_at(table_id: int, ordinal: int) -> int` — Find the stored column ID at the supplied ordinal.
- `encode_field(raw: str, is_null: int) -> str` — Encode one field as hex or the null marker.
- `field_is_null(encoded: str) -> int` — Test whether an encoded field is the null marker.
- `decode_field(encoded: str) -> str` — Decode a field to text.
- `split_row(row: str) -> list[str]` — Split a stored row into its encoded fields.
- `build_row(fields: list[str]) -> str` — Join encoded fields into a stored row.
- `literal_is_null(lx: Lexer) -> int` — Test whether the current literal is SQL NULL.
- `is_literal_start(lx: Lexer) -> int` — Test whether the cursor points to the start of a literal.
- `read_literal(lx: Lexer) -> str` — Consume a SQL literal and return its text value.
- `skip_balanced(lx: Lexer)` — Skip a balanced parenthesized section.
- `skip_delete_action(lx: Lexer)` — Skip the supported delete-action syntax in a schema definition.
- `parse_type_name(lx: Lexer) -> str` — Consume a SQL type name from the cursor.
- `parse_composite_pk(lx: Lexer, table_id: int)` — Parse a table-level composite primary key.
- `parse_composite_unique(lx: Lexer, table_id: int)` — Parse a table-level composite unique constraint.
- `exec_create_table(lx: Lexer, handle: int)` — Process a CREATE TABLE statement for the given database handle.
- `find_index_str(lst: list[str], v: str) -> int` — Find the first equal string in a list.
- `row_field_value(row_id: int, ordinal: int) -> str` — Read the decoded value at the given row and column position.
- `row_field_null(row_id: int, ordinal: int) -> int` — Test whether a stored row field is null.
- `next_autoincrement(table_id: int, ordinal: int) -> int` — Compute the next integer autoincrement value.
- `find_conflict_row(table_id: int, ordinal: int, raw_value: str) -> int` — Find a row with a conflicting column value.
- `apply_set_to_row(row_id: int, table_id: int, set_cols: list[str], set_raw: list[str], set_null: list[int])` — Apply the given column assignments and null flags to a stored row.
- `exec_insert(lx: Lexer, handle: int)` — Execute an INSERT statement.
- `resolve_colref(alias: str, colname: str, table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str) -> int` — Resolve a column reference against the available source tables.
- `resolved_value(packed: int, table_a: int, fields_a: list[str], has_b: int, table_b: int, fields_b: list[str]) -> str` — Read the value of a previously resolved column.
- `resolved_null(packed: int, table_a: int, fields_a: list[str], has_b: int, table_b: int, fields_b: list[str]) -> int` — Read the null state of a previously resolved column.
- `eval_operand(lx: Lexer, table_a: int, alias_a: str, fields_a: list[str], has_b: int, table_b: int, alias_b: str, fields_b: list[str]) -> str` — Read and evaluate an operand against the source rows.
- `compare_values(a: str, b: str) -> int` — Compare scalar text values using the engine’s comparison rules.
- `cmp_result(op: str, c: int) -> int` — Interpret a comparison result for the requested SQL operator.
- `eval_condition(lx: Lexer, table_a: int, alias_a: str, fields_a: list[str], has_b: int, table_b: int, alias_b: str, fields_b: list[str]) -> int` — Evaluate a SQL predicate with the current source rows.
- `eval_and(lx: Lexer, table_a: int, alias_a: str, fields_a: list[str], has_b: int, table_b: int, alias_b: str, fields_b: list[str]) -> int` — Evaluate an AND expression.
- `eval_or(lx: Lexer, table_a: int, alias_a: str, fields_a: list[str], has_b: int, table_b: int, alias_b: str, fields_b: list[str]) -> int` — Evaluate an OR expression.
- `make_dummy_fields(table_id: int) -> list[str]` — Build placeholder fields for the table’s column count.
- `fields_for_row(row_id: int) -> list[str]` — Read the encoded fields of a stored row.
- `eval_where_row(lx: Lexer, where_start: int, table_a: int, alias_a: str, row_a: int, has_b: int, table_b: int, alias_b: str, row_b: int) -> int` — Evaluate a WHERE expression for the supplied rows.
- `skip_where_expr(lx: Lexer, where_start: int, table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str) -> int` — Advance past a WHERE expression without selecting a row.
- `is_reserved(lx: Lexer) -> int` — Test whether the current token is reserved by SQL parsing.
- `join_side_is_null(alias: str, col: str, table_a: int, alias_a: str, row_a: int, table_b: int, alias_b: str, row_b: int) -> int` — Check whether the named field on a joined row is null.
- `join_side_value(alias: str, col: str, table_a: int, alias_a: str, row_a: int, table_b: int, alias_b: str, row_b: int) -> str` — Read the named field from a joined row.
- `project_value(alias: str, col: str, table_a: int, alias_a: str, row_a: int, has_b: int, table_b: int, alias_b: str, row_b: int) -> str` — Resolve and read one projected field.
- `build_result_row(sel_alias: list[str], sel_col: list[str], table_a: int, alias_a: str, row_a: int, has_b: int, table_b: int, alias_b: str, row_b: int) -> str` — Build the textual result row from the projected columns.
- `order_key_value(idx: int, match_a: list[int], match_b: list[int], table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str, colref: str) -> str` — Compute the sort key for one matched row.
- `rows_less(i_idx: int, j_idx: int, match_a: list[int], match_b: list[int], table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str, order_cols: list[str], order_dirs: list[str]) -> int` — Compare two matched rows against the ORDER BY columns and directions.
- `sort_matches(match_a: list[int], match_b: list[int], table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str, order_cols: list[str], order_dirs: list[str])` — Sort the matched row lists without losing their join correspondence.
- `exec_select_count(lx: Lexer, handle: int) -> list[str]` — Execute the COUNT(*) SELECT path.
- `exec_select(lx: Lexer, handle: int) -> list[str]` — Execute a SELECT statement and return its result rows.
- `resolve_set_rhs_raw(row_id: int, table_id: int, is_expr: int, base_raw: str, expr_col: str, expr_op: str, expr_rhs: str) -> str` — Resolve the right-hand side of an UPDATE assignment.
- `apply_update_to_row(row_id: int, table_id: int, set_cols: list[str], set_raw: list[str], set_null: list[int], set_is_expr: list[int], set_expr_col: list[str], set_expr_op: list[str], set_expr_rhs: list[str])` — Apply UPDATE assignments, evaluating supported expressions for the row.
- `exec_update(lx: Lexer, handle: int)` — Execute an UPDATE statement.
- `exec_delete(lx: Lexer, handle: int)` — Execute a DELETE statement.
- `exec_transaction_noop(lx: Lexer)` — Consume a supported transaction statement without changing transaction state.
- `exec_pragma_query(lx: Lexer) -> list[str]` — Parse a supported PRAGMA query and return its rows.
- `run_statement(lx: Lexer, handle: int) -> list[str]` — Dispatch a SQL statement and return any result rows.
- `connect(path: str) -> int` — Get or create an open connection handle for an in-memory identifier.
- `execute(handle: int, sql: str)` — Run a SQL statement and discard any result rows.
- `query(handle: int, sql: str) -> list[str]` — Run a SQL statement and return its text rows.
- `close(handle: int)` — Mark the specified database handle closed.


## Module map

See [MODULE_MAP.md](MODULE_MAP.md) for source ownership, public API signatures and import/dependency edges.

