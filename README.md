# drain

A Redis Core-compatible, pipelined RESP2 server written from scratch in [Rain](https://github.com/robertguss/rain) (`0.9.0`), with deterministic VOPR fault simulation (`rain sim`), group-commit AOF persistence, and zero external C dependencies.

## Verified Milestone 1 Snapshot

| Metric | Verified Result |
| --- | --- |
| Codebase | **3,175 LOC** across 8 zero-comment `.rain` modules (`rain format --check --forbid-comments`) |
| Release binary size (`--release`) | **352 KB** (x86_64 Linux, zero external C deps) |
| Idle / post-bench RSS | **3.3 MB** idle, **3.75 MB** in-memory / **4.1 MB** AOF `everysec` under 16 clients |
| Throughput (in-memory, 16c `P=16`) | **729,561 `SET` ops/sec**, **761,814 `GET` ops/sec** |
| Throughput (in-memory, 1c `P=1`) | **41,682 `SET` ops/sec**, **45,839 `GET` ops/sec** |
| Throughput (AOF `everysec`, 16c `P=16`) | **510,724 `SET` ops/sec**, **870,492 `GET` ops/sec** |
| External client compatibility | **24/24** live `redis-py 8.2.1` checks (`NOAUTH`, `WRONGPASS`, binary 8KB payloads, pipelines, `BGREWRITEAOF`, `SIGTERM` drain + AOF restart recovery) |
| Unit & sanitized live leak checks | **5/5** modules pass under `RAIN_CHECK_LEAKS=1` + ASan/UBSan/LSan; live server `SIGTERM` exits `rc=0` with **0 leaks** |
| Deterministic VOPR (`rain sim`) | **200/200** sanitized seeds passed (`0` failures, `0` overflows, `7,945` events, `1,191` injected faults across `net,files,clock,oom,sched,crash`) |

## Architecture

- [`src/resp.rain`](src/resp.rain): Zero-copy RESP2 + inline pipelined parser (`ArgSpan` slices directly into the connection receive buffer) and RESP2 wire encoder.
- [`src/glob.rain`](src/glob.rain): Full Redis glob matcher (`*`, `?`, `[abc]`, `[^a]`, `[a-z]`, `\x` escapes).
- [`src/store.rain`](src/store.rain): Zero-copy `GET` via `map_get_view`, separate TTL expiration map, lazy + active expiry sweep, and canonical AOF snapshot generation.
- [`src/aof.rain`](src/aof.rain): Torn-tail-safe AOF replay and atomic `BGREWRITEAOF` (`tmp` -> `fsync` -> `rename`).
- [`src/server.rain`](src/server.rain): `Evented` M:N fiber TCP server, single-`when` pipelined batch execution across `Cown`-owned state, dedicated group-commit AOF writer fiber (`always`/`everysec`/`no`), background `BGREWRITEAOF`, periodic TTL sweep, and graceful `SIGTERM`/`SIGINT` drain.
- [`src/sim_vopr.rain`](src/sim_vopr.rain): Deterministic `rain sim` harness exercising concurrent clients, `BGREWRITEAOF`, `sim_crash_recover()`, `clock_tick()`, AOF replay, and TTL expiry under combined fault injection.

## Supported Commands (Milestone 1)

- **Strings:** `GET`, `SET` (`EX`, `PX`, `EXAT`, `PXAT`, `KEEPTTL`, `NX`, `XX`, `GET`), `SETEX`, `PSETEX`, `SETNX`, `MGET`, `MSET`, `MSETNX`, `INCR`, `DECR`, `INCRBY`, `DECRBY`, `INCRBYFLOAT`, `APPEND`, `STRLEN`, `GETDEL`, `GETSET`
- **Keyspace & TTL:** `DEL`, `UNLINK`, `EXISTS`, `TYPE`, `EXPIRE`, `PEXPIRE`, `EXPIREAT`, `PEXPIREAT`, `TTL`, `PTTL`, `PERSIST`, `RENAME`, `RENAMENX`, `KEYS`, `SCAN`, `DBSIZE`, `FLUSHDB`, `FLUSHALL`
- **Connection & Server:** `PING`, `ECHO`, `AUTH`, `INFO`, `COMMAND`, `CLIENT` (`SETNAME`, `GETNAME`, `SETINFO`, `ID`, `PING`), `CONFIG` (`GET`), `TIME`, `SELECT`, `QUIT`, `BGREWRITEAOF`

## Usage

```bash
rain build --release -o /tmp/drain
/tmp/drain --host 127.0.0.1 --port 6379 --aof /tmp/drain.aof --fsync everysec
```

CLI options:
- `--host <addr>` (default `127.0.0.1`)
- `--port <port>` (default `6379`)
- `--aof <path>` (optional append-only log path; disabled if omitted)
- `--fsync <always|everysec|no>` (default `everysec`)
- `--requirepass <password>` (optional `AUTH` password)

## Verification

```bash
rain format --check --forbid-comments
RAIN_CHECK_LEAKS=1 ASAN_OPTIONS=detect_leaks=1 UBSAN_OPTIONS=halt_on_error=1 rain test --sanitize
RAIN_CHECK_LEAKS=1 UBSAN_OPTIONS=halt_on_error=1 rain sim --jobs 8 --seeds 200 --faults net,files,clock,oom,sched,crash --rate 15 --sanitize --json src/sim_vopr.rain
```

See [`GAPS.md`](GAPS.md) for the prioritized list of Rain `0.9.0` compiler, stdlib, and CLI gaps discovered while building `drain`.
