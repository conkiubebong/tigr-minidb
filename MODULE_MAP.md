# Module map

Generated from the current .tg source tree for **tigr-minidb**.

- Distribution/import identifiers: `minidb`

## Capabilities

Install with `daomai install tigr-minidb`. Imports: `minidb`. Dependencies: `tigr-bytesutil` (`hexcodec`, `strbytes`). Verified targets: Windows x64 and Linux x64. See the [install commands and example](README.md#import-and-use).

| Task | Public API | Source owner |
| --- | --- | --- |
| Create tables and read, insert, update or delete in-memory rows | `connect`, `execute`, `query`, `close`, `get_last_error` | `minidb.tg` |
| Encode and decode stored row fields with a null marker | `encode_field`, `decode_field`, `field_is_null`, `build_row`, `split_row` | `minidb.tg` |

SQL is an in-memory subset with no persistence or parameter binding. Transactions are no-ops. Text projections cannot distinguish NULL from empty text or escape the column delimiter.

## Source ownership

- `minidb.tg`

## Public API

- `minidb.tg` — `advance(lx: Lexer)`
- `minidb.tg` — `apply_set_to_row(row_id: int, table_id: int, set_cols: list[str], set_raw: list[str], set_null: list[int])`
- `minidb.tg` — `apply_update_to_row(row_id: int, table_id: int, set_cols: list[str], set_raw: list[str], set_null: list[int], set_is_expr: list[int], set_expr_col: list[str], set_expr_op: list[str], set_expr_rhs: list[str])`
- `minidb.tg` — `at_end(lx: Lexer)`
- `minidb.tg` — `build_result_row(sel_alias: list[str], sel_col: list[str], table_a: int, alias_a: str, row_a: int, has_b: int, table_b: int, alias_b: str, row_b: int)`
- `minidb.tg` — `build_row(fields: list[str])`
- `minidb.tg` — `close(handle: int)`
- `minidb.tg` — `cmp_result(op: str, c: int)`
- `minidb.tg` — `col_count(table_id: int)`
- `minidb.tg` — `col_id_at(table_id: int, ordinal: int)`
- `minidb.tg` — `col_id_by_name(table_id: int, name: str)`
- `minidb.tg` — `col_ordinal_by_name(table_id: int, name: str)`
- `minidb.tg` — `compare_values(a: str, b: str)`
- `minidb.tg` — `connect(path: str)`
- `minidb.tg` — `cur_kind(lx: Lexer)`
- `minidb.tg` — `cur_val(lx: Lexer)`
- `minidb.tg` — `decode_field(encoded: str)`
- `minidb.tg` — `eat_ident(lx: Lexer)`
- `minidb.tg` — `eat_kw(lx: Lexer, kw: str)`
- `minidb.tg` — `eat_op(lx: Lexer, op: str)`
- `minidb.tg` — `encode_field(raw: str, is_null: int)`
- `minidb.tg` — `eval_and(lx: Lexer, table_a: int, alias_a: str, fields_a: list[str], has_b: int, table_b: int, alias_b: str, fields_b: list[str])`
- `minidb.tg` — `eval_condition(lx: Lexer, table_a: int, alias_a: str, fields_a: list[str], has_b: int, table_b: int, alias_b: str, fields_b: list[str])`
- `minidb.tg` — `eval_operand(lx: Lexer, table_a: int, alias_a: str, fields_a: list[str], has_b: int, table_b: int, alias_b: str, fields_b: list[str])`
- `minidb.tg` — `eval_or(lx: Lexer, table_a: int, alias_a: str, fields_a: list[str], has_b: int, table_b: int, alias_b: str, fields_b: list[str])`
- `minidb.tg` — `eval_where_row(lx: Lexer, where_start: int, table_a: int, alias_a: str, row_a: int, has_b: int, table_b: int, alias_b: str, row_b: int)`
- `minidb.tg` — `exec_create_table(lx: Lexer, handle: int)`
- `minidb.tg` — `exec_delete(lx: Lexer, handle: int)`
- `minidb.tg` — `exec_insert(lx: Lexer, handle: int)`
- `minidb.tg` — `exec_pragma_query(lx: Lexer)`
- `minidb.tg` — `exec_select_count(lx: Lexer, handle: int)`
- `minidb.tg` — `exec_select(lx: Lexer, handle: int)`
- `minidb.tg` — `exec_transaction_noop(lx: Lexer)`
- `minidb.tg` — `exec_update(lx: Lexer, handle: int)`
- `minidb.tg` — `execute(handle: int, sql: str)`
- `minidb.tg` — `field_is_null(encoded: str)`
- `minidb.tg` — `fields_for_row(row_id: int)`
- `minidb.tg` — `find_conflict_row(table_id: int, ordinal: int, raw_value: str)`
- `minidb.tg` — `find_index_str(lst: list[str], v: str)`
- `minidb.tg` — `find_table(handle: int, name: str)`
- `minidb.tg` — `get_last_error()`
- `minidb.tg` — `is_digit_str(s: str)`
- `minidb.tg` — `is_ident_char(c: str)`
- `minidb.tg` — `is_ident_start(c: str)`
- `minidb.tg` — `is_ident(lx: Lexer)`
- `minidb.tg` — `is_kw(lx: Lexer, kw: str)`
- `minidb.tg` — `is_literal_start(lx: Lexer)`
- `minidb.tg` — `is_op(lx: Lexer, op: str)`
- `minidb.tg` — `is_reserved(lx: Lexer)`
- `minidb.tg` — `join_side_is_null(alias: str, col: str, table_a: int, alias_a: str, row_a: int, table_b: int, alias_b: str, row_b: int)`
- `minidb.tg` — `join_side_value(alias: str, col: str, table_a: int, alias_a: str, row_a: int, table_b: int, alias_b: str, row_b: int)`
- `minidb.tg` — `lex_fail(lx: Lexer, msg: str)`
- `minidb.tg` — `lex_ntok(lx: Lexer)`
- `minidb.tg` — `literal_is_null(lx: Lexer)`
- `minidb.tg` — `make_dummy_fields(table_id: int)`
- `minidb.tg` — `next_autoincrement(table_id: int, ordinal: int)`
- `minidb.tg` — `order_key_value(idx: int, match_a: list[int], match_b: list[int], table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str, colref: str)`
- `minidb.tg` — `parse_composite_pk(lx: Lexer, table_id: int)`
- `minidb.tg` — `parse_composite_unique(lx: Lexer, table_id: int)`
- `minidb.tg` — `parse_int(s: str)`
- `minidb.tg` — `parse_type_name(lx: Lexer)`
- `minidb.tg` — `project_value(alias: str, col: str, table_a: int, alias_a: str, row_a: int, has_b: int, table_b: int, alias_b: str, row_b: int)`
- `minidb.tg` — `query(handle: int, sql: str)`
- `minidb.tg` — `read_literal(lx: Lexer)`
- `minidb.tg` — `resolve_colref(alias: str, colname: str, table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str)`
- `minidb.tg` — `resolve_set_rhs_raw(row_id: int, table_id: int, is_expr: int, base_raw: str, expr_col: str, expr_op: str, expr_rhs: str)`
- `minidb.tg` — `resolved_null(packed: int, table_a: int, fields_a: list[str], has_b: int, table_b: int, fields_b: list[str])`
- `minidb.tg` — `resolved_value(packed: int, table_a: int, fields_a: list[str], has_b: int, table_b: int, fields_b: list[str])`
- `minidb.tg` — `row_field_null(row_id: int, ordinal: int)`
- `minidb.tg` — `row_field_value(row_id: int, ordinal: int)`
- `minidb.tg` — `rows_less(i_idx: int, j_idx: int, match_a: list[int], match_b: list[int], table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str, order_cols: list[str], order_dirs: list[str])`
- `minidb.tg` — `run_statement(lx: Lexer, handle: int)`
- `minidb.tg` — `set_last_error(msg: str)`
- `minidb.tg` — `skip_balanced(lx: Lexer)`
- `minidb.tg` — `skip_delete_action(lx: Lexer)`
- `minidb.tg` — `skip_where_expr(lx: Lexer, where_start: int, table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str)`
- `minidb.tg` — `sort_matches(match_a: list[int], match_b: list[int], table_a: int, alias_a: str, has_b: int, table_b: int, alias_b: str, order_cols: list[str], order_dirs: list[str])`
- `minidb.tg` — `split_row(row: str)`
- `minidb.tg` — `tokenize(sql: str)`

## Dependencies

- `minidb.tg` → `hexcodec`
- `minidb.tg` → `strbytes`
