# Rain Gaps Surfaced While Building `drain`

Building `drain` Milestones 1–2 (7,423 LOC across 14 modules: concurrent `Evented` M:N fibers, `Cown`/`when` state, Strings, Hashes, Lists + `BLPOP`/`BRPOP`, Sets, ZSETs, `MULTI`/`EXEC`, Pub/Sub, group-commit AOF + `BGREWRITEAOF`, and 200-seed sanitized VOPR) surfaced concrete Rain compiler, runtime, and CLI gaps.

## Resolved in Rain `0.9.1-dev` (PR #23)

1. **Struct-field `Map` / `Set` / `ByteBuf` / `Bytes` mutation (`R302`) — FIXED:** `map_put(inout db.strings, ...)`, `set_add(inout s.index, ...)`, `buf_append_slice(inout s.rx, ...)`, etc. now work cleanly on rooted struct-field paths while preserving root mutability (`R302`) and borrow locks (`R104`). Enabled encapsulating all 5 Redis data types inside `linear struct Db` and per-type `HashStore`/`ListStore`/`SetStore`/`ZSetStore`.
2. **`map_get_view` on struct fields (`R101`) — FIXED:** `map_get_view(read db.strings, ksl)` now locks `db` for the view's lifetime.
3. **`rain format <dir>` `IsADirectoryError` — FIXED:** `rain format --write src/` and `rain format --check --forbid-comments src/` now walk `*.rain` recursively.
4. **Missing `buf_consume_front` — FIXED:** Eliminated `compact_rx` temp-buffer allocations in `src/server.rain`; boosted 16c `P=16` `SET` throughput from `729k` to `970k` ops/sec (+33%).
5. **Missing `rem_checked` — FIXED:** Used directly in Redis `TIME` (`src/store.rain`).

## Newly Discovered in Milestone 2 (Open Candidates for `0.9.2` / `0.10.0`)

### 6. Transitive private-field `.raini` type leak (`R307`) — P0
- **Symptom:** `Db` (`src/db.rain`) has private fields of types `HashStore`, `ListStore`, `SetStore`, `ZSetStore` defined in `RHash`/`RList`/`RSet`/`ZSet`. Any downstream module (`Store`, `Aof`, `Server`, `SimVopr`) that imports `Db` and treats `Db` opaquely fails with `R307: unknown type name in declaration` unless it also explicitly imports `RHash`, `RList`, `RSet`, `ZSet`.
- **Workaround in `drain`:** Added redundant `import RHash / RList / RSet / ZSet` in `store.rain`, `aof.rain`, `server.rain`, `sim_vopr.rain`.
- **Target fix:** Resolve/emit opaque transitive type references in `.raini` without requiring downstream consumers to import private field modules.

### 7. `Sort.sort_by` conservatively flagged with `R606` inside `when` — P1
- **Symptom:** Calling `Sort.sort_by(inout xs, pure_cmp)` transitively inside a `when` block fails with `R606: cannot call '...' inside when (uses cown sync or blocking I/O)` even when `pure_cmp` is a pure top-level function with zero sync/I/O.
- **Workaround in `drain`:** Implemented `Ord` for `ZEntry` and switched `Store` and `ZSet` to `Sort.sort_list` (which uses `Ord.cmp` directly and compiles cleanly inside `when`).
- **Target fix:** Propagate concrete monomorphized callback sync-freedom in the `R606` callgraph check.

### 8. Built-in trait name (`Hash`) shadows module name (`import Hash`) — P1
- **Symptom:** Defining `module Hash` and calling `Hash.make()` fails with `R315: trait 'Hash' has no method 'make'` because built-in trait lookup (`Eq`, `Hash`, `Ord`) shadows imported modules of the same name.
- **Workaround in `drain`:** Renamed `src/hash.rain` (`module Hash`) to `src/rhash.rain` (`module RHash`).
- **Target fix:** Check imported modules before (or disambiguate against) built-in trait names when a method isn't a trait method, or warn on module names colliding with prelude traits.

## Previously Logged Language Ergonomics (Open for `0.10.0`)

### 9. Lexical borrow scope in loops (`R105`) — P1
- Non-escaped slice borrows live until block end rather than last use (no NLL), requiring helper extraction (`key_matches_glob`, `target_matches_channel`).

### 10. No `if` / `match` value expressions (`R002`) — P2
- Requires declaring `var x = default` before `if`/`match` statements.

### 11. Wuffs field-projection guards & multi-resource `with`-transfer (`R205`) — P2
- Struct field projections (`sp.off`, `sp.len`) must be bound to locals before Wuffs guards; multi-resource constructors (`make_db`, `make_server_init`) require nested `match` cleanup pyramids because `with var` resources cannot be moved into a returned struct or `with cown`.
