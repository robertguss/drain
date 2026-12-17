# drain

A Redis Core-compatible, pipelined RESP2 server written from scratch in [Rain](https://github.com/robertguss/rain) (`v0.9.1`), with Strings, Hashes, Lists + `BLPOP`/`BRPOP`, Sets, Sorted Sets (ZSETs), `MULTI`/`EXEC`/`DISCARD`, Pub/Sub, group-commit AOF + `BGREWRITEAOF`, deterministic VOPR fault simulation (`rain sim`), and zero external C dependencies.

## Verified Milestone 2 Snapshot

| Metric | Verified Result |
| --- | --- |
| Codebase | **7,411 LOC** across 14 zero-comment `.rain` modules (`rain format --check --forbid-comments src/`) |
| Release binary size (`--release`) | **652 KB** (x86_64 Linux, zero external C deps) |
| Idle / post-bench RSS | **3.6 MB** idle, **4.4 MB** post-bench under 16 concurrent clients |
| Throughput (in-memory, 16c `P=16`) | **970,459 `SET`/s** · **851,508 `GET`/s** · **985,737 `HSET`/s** · **912,448 `HGET`/s** · **1,048,796 `ZADD`/s** |
| External client compatibility | **16/16** live `redis-py 8.2.1` Milestone 2 suites (Strings, Hashes, Lists, `BLPOP`/`BRPOP` timeout + indefinite `when ... retry` wakeup, Sets, ZSETs, `WRONGTYPE`, `MULTI`/`EXEC`/`DISCARD`, live `SUBSCRIBE`/`PSUBSCRIBE`/`PUBLISH`, `BGREWRITEAOF`, `SIGTERM` drain + 5-type AOF restart recovery) |
| Unit & sanitized live leak checks | **10/10** modules pass under `RAIN_CHECK_LEAKS=1` + ASan/UBSan/LSan; live Milestone 2 server `SIGTERM` exits `rc=0` with **0 leaks** |
| Deterministic VOPR (`rain sim`) | **200/200** sanitized seeds passed (`0` failures, `0` overflows, `3,474` events, `497` injected faults across `net,files,clock,oom,sched,crash`) |

## Architecture

- [`src/db.rain`](src/db.rain): Encapsulated `linear struct Db` composing `HashStore`, `ListStore`, `SetStore`, `ZSetStore`, unified `key_types`, shared `expires`, `WRONGTYPE` dispatch, `RENAME`, `FLUSHDB`, active TTL sweep, and canonical 5-type `BGREWRITEAOF` snapshots.
- [`src/rhash.rain`](src/rhash.rain): O(1) slab-indexed Redis Hashes (`HSET`, `HMSET`, `HSETNX`, `HGET`, `HMGET`, `HDEL`, `HEXISTS`, `HLEN`, `HGETALL`, `HKEYS`, `HVALS`, `HINCRBY`, `HINCRBYFLOAT`).
- [`src/rlist.rain`](src/rlist.rain): O(1) doubly-linked slab Redis Lists (`LPUSH`, `RPUSH`, `LPOP`, `RPOP`, `LLEN`, `LRANGE`, `LINDEX`, `LSET`, `LREM`, `LTRIM`) + blocking pop core (`BLPOP`/`BRPOP`).
- [`src/rset.rain`](src/rset.rain): O(1) slab-indexed Redis Sets (`SADD`, `SREM`, `SISMEMBER`, `SMISMEMBER`, `SCARD`, `SMEMBERS`, `SPOP`, `SUNION`, `SINTER`, `SDIFF`).
- [`src/zset.rain`](src/zset.rain): Slab-indexed Sorted Sets with `Ord`-sorted `(score, member)` ordering (`ZADD` with `NX`/`XX`/`GT`/`LT`/`CH`, `ZREM`, `ZSCORE`, `ZCARD`, `ZINCRBY`, `ZRANK`, `ZREVRANK`, `ZRANGE`/`ZREVRANGE` with `WITHSCORES`, `ZRANGEBYSCORE`, `ZCOUNT`).
- [`src/pubsub.rain`](src/pubsub.rain): Dedicated `Cown(PubSub)` supporting exact (`SUBSCRIBE`/`UNSUBSCRIBE`) and glob-pattern (`PSUBSCRIBE`/`PUNSUBSCRIBE`) subscriptions, `PUBLISH`, and `PUBSUB CHANNELS/NUMSUB/NUMPAT`.
- [`src/resp.rain`](src/resp.rain) & [`src/glob.rain`](src/glob.rain): Zero-copy RESP2 + inline pipelined parser/encoder and Redis glob matcher.
- [`src/store.rain`](src/store.rain), [`src/aof.rain`](src/aof.rain), [`src/server.rain`](src/server.rain): `Evented` M:N fiber TCP server, zero-alloc `buf_consume_front` receive framing, single-`when` pipelined batches & atomic `MULTI`/`EXEC`/`DISCARD`, zero-polling `when ... retry` indefinite `BLPOP`/`BRPOP`, group-commit AOF writer + atomic `BGREWRITEAOF`, and graceful `SIGTERM`/`SIGINT` drain.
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
