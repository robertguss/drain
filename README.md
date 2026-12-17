# drain

A Redis Core-compatible, pipelined RESP2 server written from scratch in [Rain](https://github.com/robertguss/rain) (`v0.9.1`), with Strings, Hashes, Lists + `BLPOP`/`BRPOP`, Sets, Sorted Sets (ZSETs), `SCAN` (`TYPE`)/`HSCAN`/`SSCAN`/`ZSCAN`, `WATCH`/`UNWATCH` + `MULTI`/`EXEC`/`DISCARD`, Pub/Sub, group-commit AOF + `BGREWRITEAOF`, deterministic VOPR fault simulation (`rain sim`), and zero external C dependencies.

## Verified Milestone 3 Snapshot

| Metric | Verified Result |
| --- | --- |
| Codebase | **8,203 LOC** across 14 zero-comment `.rain` modules (`rain format --check --forbid-comments src/`) |
| Release binary size (`--release`) | **716 KB** (x86_64 Linux, zero external C deps; vs `2,563 KB` for `redis-server 7.0.15`) |
| Idle RSS | **3.6 MB** (vs `12.9 MB` for `redis-server 7.0.15`) |
| External client compatibility | Live `redis-py 8.2.1` suites passing across Strings, Hashes, Lists + `BLPOP`/`BRPOP` (`when ... retry`), Sets, ZSETs, `SCAN TYPE`/`HSCAN`/`SSCAN`/`ZSCAN`, `WATCH`/`UNWATCH` + `MULTI`/`EXEC`/`DISCARD` (including concurrent writes, `BLPOP`, `FLUSHDB`, and lazy TTL expiry aborts), `WRONGTYPE`, live Pub/Sub, `BGREWRITEAOF`, and `SIGTERM` drain + 5-type AOF recovery |
| Unit & sanitized live leak checks | **11/11** modules pass under `RAIN_CHECK_LEAKS=1` + ASan/UBSan/LSan; live sanitized server `SIGTERM` exits `rc=0` with **0 leaks** |
| Deterministic VOPR (`rain sim`) | **200/200** sanitized seeds passed (`0` failures, `0` overflows, `3,541` events, `510` injected faults across `net,files,clock,oom,sched,crash`) |

## Head-to-Head Benchmark vs `redis-server 7.0.15`

Measured sequentially on the same host (8-vCPU AMD EPYC 9554P, Ubuntu 24.04) with `redis-benchmark 7.0.15` against pure in-memory servers (`redis-server --save "" --appendonly no` vs `drain --release` without `--aof`), `-c 16`, `-r 10000` (50k warmup + `FLUSHALL` before each suite):

| Command (`P=16`, `16c`, `n=500k`) | `drain` ops/s (p50) | `redis-server 7.0.15` ops/s (p50) | Ratio |
| --- | --- | --- | --- |
| `PING_INLINE` | 1,282,051 (`0.111 ms`) | 1,533,742 (`0.127 ms`) | 0.84x |
| `SET` | **1,362,398** (`0.103 ms`) | 1,272,265 (`0.167 ms`) | **1.07x** |
| `GET` | 1,355,014 (`0.103 ms`) | 1,445,087 (`0.143 ms`) | 0.94x |
| `INCR` | 1,204,819 (`0.119 ms`) | 1,377,410 (`0.151 ms`) | 0.87x |
| `LPUSH` | 1,272,265 (`0.111 ms`) | 1,319,261 (`0.159 ms`) | 0.96x |
| `RPUSH` | **1,428,572** (`0.095 ms`) | 1,305,483 (`0.159 ms`) | **1.09x** |
| `LPOP` | **1,408,451** (`0.103 ms`) | 936,330 (`0.215 ms`) | **1.50x** |
| `RPOP` | **1,326,260** (`0.111 ms`) | 1,039,501 (`0.199 ms`) | **1.28x** |
| `SADD` | **1,326,260** (`0.103 ms`) | 1,285,347 (`0.167 ms`) | **1.03x** |
| `HSET` | 1,262,626 (`0.111 ms`) | 1,269,036 (`0.175 ms`) | 0.99x |
| `MSET` (10 keys) | **473,485** (`0.311 ms`) | 417,362 (`0.583 ms`) | **1.13x** |
| `ZADD` (`-r 1000`) | **1,149,425** (`0.119 ms`) | 871,080 (`0.271 ms`) | **1.32x** |

- **Non-pipelined (`P=1`, `16c`, `n=100k`):** `drain` measures `87k–104k ops/s` (`0.087–0.103 ms` p50), within `0.83x–1.10x` of stock `redis-server 7.0.15` (`91k–106k ops/s`, `0.079–0.095 ms` p50).
- **Honest trade-offs:**
  - **Post-benchmark RSS:** After `500k LPUSH + 500k RPUSH` followed by `LPOP`/`RPOP`, `drain` retained `67.1 MB` RSS vs Redis's `20.4 MB`, because `drain`'s slab `List(ListNode)` keeps its peak `1M`-node backing capacity on a freelist rather than shrinking back to the OS like Redis quicklists + jemalloc.
  - **`ZADD` vs large-ZSET reads:** `drain` achieves `1.32x` higher `ZADD` throughput because it updates an O(1) hash+slab index and sorts on `ZRANGE`/`ZRANK`/`ZSCAN`, whereas Redis maintains an O(log N) skiplist on every write (so Redis is faster for repeated `ZRANGE` queries on very large sorted sets).

## Architecture

- [`src/db.rain`](src/db.rain): Encapsulated `linear struct Db` composing `HashStore`, `ListStore`, `SetStore`, `ZSetStore`, unified `key_types`, shared `expires`, zero-overhead active `WATCH` key-version refcounts + `flush_epoch`, `WRONGTYPE` dispatch, `RENAME`, `FLUSHDB`, active TTL sweep, and canonical 5-type `BGREWRITEAOF` snapshots.
- [`src/rhash.rain`](src/rhash.rain): O(1) slab-indexed Redis Hashes (`HSET`, `HMSET`, `HSETNX`, `HGET`, `HMGET`, `HDEL`, `HEXISTS`, `HLEN`, `HGETALL`, `HKEYS`, `HVALS`, `HINCRBY`, `HINCRBYFLOAT`, `HSCAN`).
- [`src/rlist.rain`](src/rlist.rain): O(1) doubly-linked slab Redis Lists (`LPUSH`, `RPUSH`, `LPOP`, `RPOP`, `LLEN`, `LRANGE`, `LINDEX`, `LSET`, `LREM`, `LTRIM`) + blocking pop core (`BLPOP`/`BRPOP`).
- [`src/rset.rain`](src/rset.rain): O(1) slab-indexed Redis Sets (`SADD`, `SREM`, `SISMEMBER`, `SMISMEMBER`, `SCARD`, `SMEMBERS`, `SPOP`, `SUNION`, `SINTER`, `SDIFF`, `SSCAN`).
- [`src/zset.rain`](src/zset.rain): Slab-indexed Sorted Sets with `Ord`-sorted `(score, member)` ordering (`ZADD` with `NX`/`XX`/`GT`/`LT`/`CH`, `ZREM`, `ZSCORE`, `ZCARD`, `ZINCRBY`, `ZRANK`, `ZREVRANK`, `ZRANGE`/`ZREVRANGE` with `WITHSCORES`, `ZRANGEBYSCORE`, `ZCOUNT`, `ZSCAN`).
- [`src/pubsub.rain`](src/pubsub.rain): Dedicated `Cown(PubSub)` supporting exact (`SUBSCRIBE`/`UNSUBSCRIBE`) and glob-pattern (`PSUBSCRIBE`/`PUNSUBSCRIBE`) subscriptions, `PUBLISH`, and `PUBSUB CHANNELS/NUMSUB/NUMPAT`.
- [`src/resp.rain`](src/resp.rain) & [`src/glob.rain`](src/glob.rain): Zero-copy RESP2 + inline pipelined parser/encoder, shared `SCAN` option parser, and Redis glob matcher.
- [`src/store.rain`](src/store.rain), [`src/aof.rain`](src/aof.rain), [`src/server.rain`](src/server.rain): `Evented` M:N fiber TCP server, zero-alloc `buf_consume_front` receive framing, single-`when` pipelined batches, `WATCH`/`UNWATCH` optimistic `MULTI`/`EXEC`/`DISCARD`, `SCAN ... TYPE`, zero-polling `when ... retry` indefinite `BLPOP`/`BRPOP`, group-commit AOF writer + atomic `BGREWRITEAOF`, and graceful `SIGTERM`/`SIGINT` drain.
- [`src/sim_vopr.rain`](src/sim_vopr.rain): Deterministic `rain sim` VOPR harness verifying multi-type AOF durability, `BGREWRITEAOF`, `sim_crash_recover()`, `clock_tick()`, and TTL expiry under combined fault injection.

## Quickstart

Install Rain `v0.9.1` (macOS Apple Silicon/Intel or Linux):

```bash
brew install robertguss/tap/rain
rain version
```

Build and run `drain`:

```bash
rain build --release -o /tmp/drain
/tmp/drain --host 127.0.0.1 --port 6379 --aof /tmp/drain.aof --fsync everysec
```

Test with `redis-cli` or any RESP2 client:

```bash
redis-cli -p 6379 PING
redis-cli -p 6379 SET hello rain
redis-cli -p 6379 GET hello
```

CLI options:
- `--host <addr>` (default `127.0.0.1`)
- `--port <port>` (default `6379`)
- `--aof <path>` (optional append-only log path; disabled if omitted)
- `--fsync <always|everysec|no>` (default `everysec`)
- `--requirepass <password>` (optional `AUTH` password)

## Verification

```bash
rain format --check --forbid-comments src/
RAIN_CHECK_LEAKS=1 ASAN_OPTIONS=detect_leaks=1 UBSAN_OPTIONS=halt_on_error=1 rain test --sanitize
RAIN_CHECK_LEAKS=1 UBSAN_OPTIONS=halt_on_error=1 rain sim --jobs 8 --seeds 200 --faults net,files,clock,oom,sched,crash --rate 15 --sanitize --json src/sim_vopr.rain
```

See [`GAPS.md`](GAPS.md) for the Rain compiler/stdlib/CLI gaps surfaced across Milestones 1–2 (all 7 concrete gaps shipped in Rain `v0.9.1`).
