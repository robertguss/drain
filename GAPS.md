# Rain Gaps Surfaced While Building `drain`

Building `drain` Milestones 1–2 (7,423 LOC across 14 modules: concurrent `Evented` M:N fibers, `Cown`/`when` state, Strings, Hashes, Lists + `BLPOP`/`BRPOP`, Sets, ZSETs, `MULTI`/`EXEC`, Pub/Sub, group-commit AOF + `BGREWRITEAOF`, and 200-seed sanitized VOPR) surfaced concrete Rain compiler, runtime, and CLI gaps.

## Resolved in Rain `0.9.1-dev` (PR #23)

1. **Struct-field `Map` / `Set` / `ByteBuf` / `Bytes` mutation (`R302`) — FIXED:** `map_put(inout db.strings, ...)`, `set_add(inout s.index, ...)`, `buf_append_slice(inout s.rx, ...)`, etc. now work cleanly on rooted struct-field paths while preserving root mutability (`R302`) and borrow locks (`R104`). Enabled encapsulating all 5 Redis data types inside `linear struct Db` and per-type `HashStore`/`ListStore`/`SetStore`/`ZSetStore`.
2. **`map_get_view` on struct fields (`R101`) — FIXED:** `map_get_view(read db.strings, ksl)` now locks `db` for the view's lifetime.
3. **`rain format <dir>` `IsADirectoryError` — FIXED:** `rain format --write src/` and `rain format --check --forbid-comments src/` now walk `*.rain` recursively.
4. **Missing `buf_consume_front` — FIXED:** Eliminated `compact_rx` temp-buffer allocations in `src/server.rain`; boosted 16c `P=16` `SET` throughput from `729k` to `970k` ops/sec (+33%).
5. **Missing `rem_checked` — FIXED:** Used directly in Redis `TIME` (`src/store.rain`).
6. **Transitive private-field `.raini` type leak (`R307`) — FIXED:** `tools/rain.py` and `tools/rain_lsp.py` now pass transitive dependency `.raini` interfaces while keeping `R401`/`R403` and interface-hash cutoff strict. Removed all 16 redundant `import RHash / RList / RSet / ZSet` lines from `store.rain`, `aof.rain`, `server.rain`, and `sim_vopr.rain`.
7. **Built-in trait name (`Hash`) shadows imported module (`R315`) — FIXED:** `src/mono.c` and `src/trait.c` now resolve imported module functions before built-in trait lookup while keeping trait dispatch (`Hash.hash(...)`) available.

## Design Contract Note (Not a Bug)

- **`Sort.sort_by` inside `when` (`R606`):** Rain's locked `docs/REFERENCE.md` closure/HOF contract intentionally rejects calling closures and higher-order functions inside `when` (`R606`). The sanctioned pattern inside `when` is `impl Ord` + `Sort.sort_list`, which monomorphizes directly without callback dispatch (used cleanly in `drain` for `ZEntry`).

## Previously Logged Language Ergonomics (Open for `0.10.0`)

### 8. Lexical borrow scope in loops (`R105`) — P1
- Non-escaped slice borrows live until block end rather than last use (no NLL), requiring helper extraction (`key_matches_glob`, `target_matches_channel`).

### 9. No `if` / `match` value expressions (`R002`) — P2
- Requires declaring `var x = default` before `if`/`match` statements.

### 10. Wuffs field-projection guards & multi-resource `with`-transfer (`R205`) — P2
- Struct field projections (`sp.off`, `sp.len`) must be bound to locals before Wuffs guards; multi-resource constructors (`make_db`, `make_server_init`) require nested `match` cleanup pyramids because `with var` resources cannot be moved into a returned struct or `with cown`.
