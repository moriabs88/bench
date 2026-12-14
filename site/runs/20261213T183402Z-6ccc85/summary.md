## ldbench replay: cache off

Replay of `iceberg.audit.trino_events` from 2026-12-13T18:22:00+00:00 to 2026-12-13T18:23:00+00:00 (546 queries after filters), identity `single-user`.

Workload `replay-415a79b8d8ed`. Machine: External Trino 484 replaytest (1w/2n), http://127.0.0.1:18090.

- **cluster/default**: Trino 484; notes: Alluxio file system cache off

### speed 1.0x, multiplier 1x (`s1-m1`)

| run | executions | ok | QPS | p50 | p95 [95% CI] | p99 | queued p95 | lag p95 | peak running / queued | peak CPU | peak heap | GC | spill |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | 546 | 100% | 5.39 | 32.27 s [30.45 s, 33.47 s] | 41.34 s [41.08 s, 41.93 s] | 42.54 s | 40.50 s | 6 ms | 6 / 274 | 61% | 55% | 11.83 s | 0 B |

- cluster/default: queries waited in the queue: queued p95 40.50 s of wall p95 41.34 s; the median query took 41.63x its own original time

Resource groups (running and queued from telemetry samples; queries from the query events):

| run | group | limits | peak / mean running | at limit | peak / mean queued | with queue | queries | rejected | queued p50 / p95 | wall p95 | CPU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | `global` | run ≤30, queue ≤1000, mem 90%, fair | 7 / 7.0 | 0% | 277 / 154.8 | 100% | 0 | 0 | – / – | – | 0 ms |
| cluster/default | `global.adhoc` | run ≤2, queue ≤200, mem 30%, fair | 2 / 2.0 | 100% | 95 / 51.1 | 100% | 186 | 0 | 28.14 s / 41.16 s | 41.98 s | 34.10 s |
| cluster/default | `global.bi` | run ≤3, queue ≤200, mem 50% | – / – | – | – / – | – | 267 | 0 | 32.94 s / 39.70 s | 40.54 s | 51.30 s |
| cluster/default | `global.etl` | run ≤1, queue ≤200, mem 50% | – / – | – | – / – | – | 93 | 0 | 29.88 s / 41.40 s | 42.10 s | 21.02 s |
| cluster/default | `global.harness` | run ≤5, queue ≤100, mem 10%, fair | 1 / 1.0 | 0% | 0 / 0.0 | 0% | 0 | 0 | – / – | – | 0 ms |

### speed 2.0x, multiplier 1x (`s2-m1`)

| run | executions | ok | QPS | p50 | p95 [95% CI] | p99 | queued p95 | lag p95 | peak running / queued | peak CPU | peak heap | GC | spill |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | 546 | 100% | 7.22 | 24.57 s [22.64 s, 26.87 s] | 44.01 s [43.55 s, 45.25 s] | 45.91 s | 43.40 s | 18 ms | 6 / 341 | 64% | 68% | 8.63 s | 0 B |

- cluster/default: queries waited in the queue: queued p95 43.40 s of wall p95 44.01 s; the median query took 34.88x its own original time

Resource groups (running and queued from telemetry samples; queries from the query events):

| run | group | limits | peak / mean running | at limit | peak / mean queued | with queue | queries | rejected | queued p50 / p95 | wall p95 | CPU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | `global` | run ≤30, queue ≤1000, mem 90%, fair | 7 / 6.6 | 0% | 334 / 162.1 | 94% | 0 | 0 | – / – | – | 0 ms |
| cluster/default | `global.adhoc` | run ≤2, queue ≤200, mem 30%, fair | 2 / 1.8 | 88% | 117 / 58.2 | 88% | 186 | 0 | 25.52 s / 44.97 s | 45.78 s | 31.17 s |
| cluster/default | `global.bi` | run ≤3, queue ≤200, mem 50% | – / – | – | – / – | – | 267 | 0 | 23.17 s / 41.11 s | 41.77 s | 45.48 s |
| cluster/default | `global.etl` | run ≤1, queue ≤200, mem 50% | – / – | – | – / – | – | 93 | 0 | 22.74 s / 44.84 s | 45.20 s | 18.64 s |
| cluster/default | `global.harness` | run ≤5, queue ≤100, mem 10%, fair | 1 / 1.0 | 0% | 0 / 0.0 | 0% | 0 | 0 | – / – | – | 0 ms |

### Compared with the original executions

| run | level | matched | wall ratio p50 / p95 | 2x slower | newly failing | failing now and then | rows differ | note |
|---|---|---:|---:|---:|---:|---:|---:|---|
| cluster/default | s1-m1 | 546 | 41.63 / 340.97 | 546 | 0 | 0 | 0 |  |
| cluster/default | s2-m1 | 546 | 34.88 / 312.89 | 533 | 0 | 0 | 0 |  |

### SQL groups with the most CPU

| group | cluster/default | template |
|---|---:|---|
| `f7f2fb517807` | 232x, CPU 101.95 s (51%, orig 53%), p95 43.33 s | `SELECT l_returnflag, l_linestatus, SUM(l_quantity), SUM(l_extendedprice), AVG(l_discount), COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.lineitem WHERE l_shipdat` |
| `ff6bedca333c` | 178x, CPU 59.67 s (30%, orig 30%), p95 42.43 s | `SELECT c_mktsegment, COUNT(*), SUM(o_totalprice) FROM iceberg.tpch_sf1_unpartitioned.customer JOIN iceberg.tpch_sf1_unpartitioned.orders ON c_custkey = o_custke` |
| `5531c10466f9` | 148x, CPU 32.73 s (16%, orig 15%), p95 42.72 s | `SELECT SUM(l_extendedprice * l_discount) FROM iceberg.tpch_sf1_unpartitioned.lineitem WHERE l_discount BETWEEN ? AND ? AND l_quantity < ?` |
| `4a29f43e97b8` | 154x, CPU 3.58 s (2%, orig 1%), p95 43.36 s | `SELECT o_orderpriority, COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.orders WHERE o_orderdate >= CAST(? AS DATE) AND o_orderdate < CAST(? AS DATE) GROUP BY ?` |
| `a25ea76ab5ec` | 176x, CPU 2.19 s (1%, orig 1%), p95 43.39 s | `SELECT p_brand, AVG(p_retailprice) FROM iceberg.tpch_sf1_unpartitioned.part GROUP BY ? ORDER BY ? DESC LIMIT ?` |
| `3059326afe51` | 204x, CPU 1.58 s (1%, orig 0%), p95 40.64 s | `SELECT n_name, COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.supplier JOIN iceberg.tpch_sf1_unpartitioned.nation ON s_nationkey = n_nationkey GROUP BY ?` |

