# Rain `0.9.0` Gaps Surfaced While Building `drain`

Building `drain` Milestone 1 (3,175 LOC across 8 modules, concurrent `Evented` M:N fibers, `Cown`/`when` state, RESP2 + inline parser, AOF group commit + `BGREWRITEAOF`, and 200-seed sanitized VOPR) surfaced eight concrete compiler, stdlib, and CLI gaps in Rain `0.9.0`.

Every item below was hit directly in production-style code and verified against `rain 0.9.0 (linux-x86_64)`.

## P0 — High Impact (Direct Blockers for Clean Multi-Collection Architecture in Milestone 2)

### 1. Struct-field `Map` / `Set` mutation rejected (`R302`)
- **Symptom:** Calling `map_put(inout db.vals, k, v)`, `map_remove(inout db.vals, ksl)`, or `map_clear(inout db.vals)` on a `Map` field inside a `linear struct` fails with:
  ```text
  R302: inout Map must be mutable var
  ```
  `List` fields inside structs work (`Phase 3`), so `Map` and `Set` are asymmetric.
- **Workaround in `drain`:** Eliminated `linear struct Db` and threaded `vals: inout Map(Bytes, Bytes), expires: inout Map(Bytes, Int)` as separate parameters through ~40 functions in `src/store.rain` and `src/server.rain`.
- **Why this matters for Milestone 2:** Adding Hashes, Lists, Sets, ZSETs, and Pub/Sub will require 6+ maps/tables. Without struct-field `Map`/`Set` mutation, every command handler would have to accept 7+ separate `inout Map(...)` parameters.
- **Target fix (`v0.9.1`):** Allow `EX_FIELD` / `EX_INDEX` mutable lvalue paths in `map_put`, `map_remove`, `map_clear`, `set_insert`, `set_remove`, `set_clear` (matching `list_push` / `list_pop`).

### 2. `map_get_view` rejects struct fields (`R101`)
- **Symptom:** Zero-copy lookup `map_get_view(read db.vals, ksl)` fails with:
  ```text
  R101: map_get_view needs a stable Map owner
  ```
  Even though `bytes_slice` / `buf_slice` accept `EX_FIELD` paths since Phase B1.
- **Workaround in `drain`:** Same as #1 — passed `vals` as a top-level local/parameter instead of a struct field.
- **Target fix (`v0.9.1`):** Accept stable `EX_FIELD` paths in `map_get_view` (and `map_contains` / `map_len` / `map_keys` consistently).

### 3. `rain format <dir>` crashes with `IsADirectoryError`
- **Symptom:** Running `rain format --write src/` or `rain format --check src/` crashes with an unhandled Python `IsADirectoryError` at `tools/rain_format.py:472` (`Path.read_text()`), whereas `rain test src/` and `rain doc src/` walk directories cleanly.
- **Workaround in `drain`:** Run `rain format --write` with no path arguments (relying on `rain.toml` `src_dir`), or expand `src/*.rain` via the shell.
- **Target fix (`v0.9.1`):** Walk `*.rain` recursively when a positional path argument to `rain format` is a directory.

## P1 — Medium Impact (Ergonomics & Hot-Path Allocations)

### 4. Missing `ByteBuf` prefix consume (`buf_consume_front`)
- **Symptom:** Network stream parsers reading pipelined frames into a `ByteBuf` have no O(1) or in-place `memmove` way to drop `n` consumed prefix bytes when a partial frame remains in the buffer.
- **Workaround in `drain`:** `compact_rx` in `src/server.rain` clears `rx` with zero allocations when `consumed == buf_len(read rx)`, but must allocate a temporary `ByteBuf`, copy the tail slice, and copy back whenever a partial pipelined frame straddles `tcp_read` boundaries.
- **Target fix (`v0.9.1`):** Add `buf_consume_front(inout buf, n)` (or `buf_shift(inout buf, n)`) backed by `memmove` + length update in `runtime/rain_rt.c`.

### 5. No `rem_checked` / `mod_checked` builtin
- **Symptom:** Computing signed integer remainder requires `now_ms -% (secs *% 1000)` after `div_checked(now_ms, 1000)` (used in Redis `TIME` command) because there is no `rem_checked(a, b)` builtin alongside `div_checked(a, b)`.
- **Target fix (`v0.9.1`):** Add `rem_checked(a: Int, b: Int) -> Result(Int, Int)` handling `b == 0` and `INT64_MIN % -1` safely.

### 6. Lexical borrow scope in loops (`R105`)
- **Symptom:** Inside a `while` loop, taking a borrowed slice `let ksl = try bytes_slice(read k, 0, klen)`, using `ksl` only inside an `if`, and then moving `k` into `list_push(inout matched, k)` fails with:
  ```text
  R105: cannot move or free 'k' while borrowed by 'ksl'
  ```
  because `ksl` stays live until the end of the enclosing block rather than its last use (no NLL).
- **Workaround in `drain`:** Extracted `key_matches_glob(pat, read k)` in `src/store.rain` solely to give `ksl` a shorter lexical scope.
- **Target fix (`v0.9.1` / `v0.10.0`):** End non-escaped slice borrows at last use (or support explicit block expressions / early borrow release).

## P2 — Low Impact (Boilerplate & Interval Ergonomics)

### 7. No `if` / `match` value expressions (`R002`)
- **Symptom:** `let x = if cond { a } else { b }` and `let x = match res { ok(v) => v, err(e) => ... }` are rejected as syntax errors.
- **Workaround in `drain`:** Declare `var x = default;` followed by an imperative `if` or `match` statement, or extract one-off helper functions (`snapshot_in_when` in `src/server.rain`).
- **Target fix (`v0.10.0`):** Expression-position `if` / `match` (if consistent with `grammar/rain.y` IELR(1) 0-conflict invariant).

### 8. Wuffs interval tracking & multi-resource constructor cleanup
- **Interval propagation:** Struct field projections (`sp.off`, `sp.len`) are not tracked by Wuffs guards (must bind to local `let off = sp.off; let slen = sp.len`), wrapping `+%` resets lower bounds to `INT64_MIN`, and reassigning a guarded local (`end = end - 1`) drops `end <= n` until re-guarded.
- **Multi-resource ownership transfer (`R205`):** Moving a `with var`-managed linear value into a `with cown` or returned struct is rejected (`R205`), forcing nested `match` cleanup pyramids in `run_server_with_port` (`src/server.rain`) when initializing `init_vals`, `init_exps`, and `init_aof_buf` before moving them into cowns.
- **Target fix (`v0.10.0`):** Either `take(x)` / `with`-transfer semantics that disarm the scope destructor on move, or struct-field Wuffs interval facts.
