## ldbench replay: per table, cache on

Replay of `iceberg.audit.trino_events_full` from 2026-12-13T19:02:00+00:00 to 2026-12-13T19:03:00+00:00 (365 queries after filters), identity `single-user`.

Workload `replay-5044987a8009`. Machine: External Trino 484 replaytest (1w/2n), http://127.0.0.1:18090.

- **cluster/default**: Trino 484; notes: Alluxio file system cache on

### speed 1.0x, multiplier 1x (`s1-m1`)

| run | executions | ok | QPS | p50 | p95 [95% CI] | p99 | queued p95 | lag p95 | peak running / queued | peak CPU | peak heap | GC | spill |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | 365 | 100% | 6.08 | 354 ms [298 ms, 431 ms] | 1.68 s [1.44 s, 1.78 s] | 1.95 s | 589 ms | 2 ms | 5 / 3 | 56% | 65% | 5.54 s | 0 B |

- cluster/default: queries waited in the queue: queued p95 589 ms of wall p95 1.68 s; execution itself took p95 1.37 s

Resource groups (running and queued from telemetry samples; queries from the query events):

| run | group | limits | peak / mean running | at limit | peak / mean queued | with queue | queries | rejected | queued p50 / p95 | wall p95 | CPU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | `global` | run ≤30, queue ≤1000, mem 4.1 GB, fair | 7 / 3.8 | 0% | 3 / 0.9 | 58% | 0 | 0 | – / – | – | 0 ms |
| cluster/default | `global.adhoc` | run ≤2, queue ≤200, mem 1.4 GB, fair | 2 / 1.0 | 50% | 2 / 0.5 | 42% | 124 | 0 | 2 ms / 502 ms | 1.72 s | 19.02 s |
| cluster/default | `global.bi` | run ≤3, queue ≤200, mem 2.3 GB, fair | 3 / 1.3 | 25% | 1 / 0.2 | 17% | 182 | 0 | 2 ms / 360 ms | 1.44 s | 30.22 s |
| cluster/default | `global.etl` | run ≤1, queue ≤200, mem 2.3 GB, fair | 1 / 0.4 | 42% | 1 / 0.2 | 25% | 59 | 0 | 3 ms / 966 ms | 1.78 s | 10.44 s |
| cluster/default | `global.harness` | run ≤5, queue ≤100, mem 451.0 MB, fair | 1 / 1.0 | 0% | 0 / 0.0 | 0% | 0 | 0 | – / – | – | 0 ms |

### Compared with the original executions

| run | level | matched | wall ratio p50 / p95 | 2x slower | newly failing | failing now and then | rows differ | note |
|---|---|---:|---:|---:|---:|---:|---:|---|
| cluster/default | s1-m1 | 365 | 0.50 / 1.46 | 4 | 0 | 0 | 0 |  |

### SQL groups with the most CPU

| group | cluster/default | template |
|---|---:|---|
| `f7f2fb517807` | 62x, CPU 27.04 s (45%, orig 43%), p95 1.43 s | `SELECT l_returnflag, l_linestatus, SUM(l_quantity), SUM(l_extendedprice), AVG(l_discount), COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.lineitem WHERE l_shipdat` |
| `ff6bedca333c` | 69x, CPU 20.17 s (34%, orig 35%), p95 1.96 s | `SELECT c_mktsegment, COUNT(*), SUM(o_totalprice) FROM iceberg.tpch_sf1_unpartitioned.customer JOIN iceberg.tpch_sf1_unpartitioned.orders ON c_custkey = o_custke` |
| `5531c10466f9` | 59x, CPU 10.88 s (18%, orig 19%), p95 863 ms | `SELECT SUM(l_extendedprice * l_discount) FROM iceberg.tpch_sf1_unpartitioned.lineitem WHERE l_discount BETWEEN ? AND ? AND l_quantity < ?` |
| `4a29f43e97b8` | 51x, CPU 885 ms (1%, orig 2%), p95 860 ms | `SELECT o_orderpriority, COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.orders WHERE o_orderdate >= CAST(? AS DATE) AND o_orderdate < CAST(? AS DATE) GROUP BY ?` |
| `a25ea76ab5ec` | 64x, CPU 420 ms (1%, orig 1%), p95 795 ms | `SELECT p_brand, AVG(p_retailprice) FROM iceberg.tpch_sf1_unpartitioned.part GROUP BY ? ORDER BY ? DESC LIMIT ?` |
| `3059326afe51` | 60x, CPU 289 ms (0%, orig 1%), p95 767 ms | `SELECT n_name, COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.supplier JOIN iceberg.tpch_sf1_unpartitioned.nation ON s_nationkey = n_nationkey GROUP BY ?` |

