## ldbench replay: cache off, warm

Replay of `iceberg.audit.trino_events` from 2026-12-13T18:22:00+00:00 to 2026-12-13T18:23:00+00:00 (546 queries after filters), identity `single-user`.

Workload `replay-415a79b8d8ed`. Machine: External Trino 484 replaytest (1w/2n), http://127.0.0.1:18090.

- **cluster/default**: Trino 484; notes: Alluxio file system cache off, second run after the restart (warm JVM)

### speed 1.0x, multiplier 1x (`s1-m1`)

| run | executions | ok | QPS | p50 | p95 [95% CI] | p99 | queued p95 | lag p95 | peak running / queued | peak CPU | peak heap | GC | spill |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | 546 | 100% | 7.78 | 5.17 s [4.76 s, 5.67 s] | 11.07 s [10.67 s, 11.41 s] | 12.66 s | 10.31 s | 3 ms | 6 / 77 | 62% | 99% | 9.79 s | 0 B |

- cluster/default: queries waited in the queue: queued p95 10.31 s of wall p95 11.07 s; heap reached 99% on a node; the median query took 7.39x its own original time

Resource groups (running and queued from telemetry samples; queries from the query events):

| run | group | limits | peak / mean running | at limit | peak / mean queued | with queue | queries | rejected | queued p50 / p95 | wall p95 | CPU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | `global` | run ≤30, queue ≤1000, mem 90%, fair | 7 / 6.7 | 0% | 75 / 36.4 | 100% | 0 | 0 | – / – | – | 0 ms |
| cluster/default | `global.adhoc` | run ≤2, queue ≤200, mem 30%, fair | 2 / 1.9 | 93% | 31 / 12.1 | 86% | 186 | 0 | 3.51 s / 10.74 s | 11.17 s | 30.89 s |
| cluster/default | `global.bi` | run ≤3, queue ≤200, mem 50%, fair | 3 / 2.8 | 93% | 30 / 17.4 | 93% | 267 | 0 | 5.08 s / 7.66 s | 8.62 s | 44.60 s |
| cluster/default | `global.etl` | run ≤1, queue ≤200, mem 50%, fair | 1 / 1.0 | 100% | 16 / 6.7 | 86% | 93 | 0 | 3.80 s / 12.28 s | 12.61 s | 18.23 s |
| cluster/default | `global.harness` | run ≤5, queue ≤100, mem 10%, fair | 1 / 1.0 | 0% | 0 / 0.0 | 0% | 0 | 0 | – / – | – | 0 ms |

### speed 2.0x, multiplier 1x (`s2-m1`)

| run | executions | ok | QPS | p50 | p95 [95% CI] | p99 | queued p95 | lag p95 | peak running / queued | peak CPU | peak heap | GC | spill |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | 546 | 100% | 7.60 | 22.22 s [20.70 s, 24.10 s] | 40.20 s [39.43 s, 41.15 s] | 42.20 s | 39.66 s | 12 ms | 6 / 323 | 62% | 96% | 8.86 s | 0 B |

- cluster/default: queries waited in the queue: queued p95 39.66 s of wall p95 40.20 s; heap reached 96% on a node; the median query took 30.98x its own original time

Resource groups (running and queued from telemetry samples; queries from the query events):

| run | group | limits | peak / mean running | at limit | peak / mean queued | with queue | queries | rejected | queued p50 / p95 | wall p95 | CPU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | `global` | run ≤30, queue ≤1000, mem 90%, fair | 7 / 6.9 | 0% | 316 / 164.3 | 100% | 0 | 0 | – / – | – | 0 ms |
| cluster/default | `global.adhoc` | run ≤2, queue ≤200, mem 30%, fair | 2 / 2.0 | 100% | 105 / 54.0 | 93% | 186 | 0 | 19.90 s / 38.45 s | 39.74 s | 31.07 s |
| cluster/default | `global.bi` | run ≤3, queue ≤200, mem 50%, fair | 3 / 2.9 | 93% | 151 / 79.9 | 93% | 267 | 0 | 21.54 s / 38.95 s | 39.98 s | 45.43 s |
| cluster/default | `global.etl` | run ≤1, queue ≤200, mem 50%, fair | 1 / 1.0 | 100% | 60 / 30.6 | 100% | 93 | 0 | 23.40 s / 42.05 s | 42.54 s | 18.31 s |
| cluster/default | `global.harness` | run ≤5, queue ≤100, mem 10%, fair | 1 / 1.0 | 0% | 0 / 0.0 | 0% | 0 | 0 | – / – | – | 0 ms |

### Compared with the original executions

| run | level | matched | wall ratio p50 / p95 | 2x slower | newly failing | failing now and then | rows differ | note |
|---|---|---:|---:|---:|---:|---:|---:|---|
| cluster/default | s1-m1 | 546 | 7.39 / 62.07 | 482 | 0 | 0 | 0 |  |
| cluster/default | s2-m1 | 546 | 30.98 / 280.97 | 529 | 0 | 0 | 0 |  |

### SQL groups with the most CPU

| group | cluster/default | template |
|---|---:|---|
| `f7f2fb517807` | 232x, CPU 96.77 s (51%, orig 53%), p95 39.11 s | `SELECT l_returnflag, l_linestatus, SUM(l_quantity), SUM(l_extendedprice), AVG(l_discount), COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.lineitem WHERE l_shipdat` |
| `ff6bedca333c` | 178x, CPU 57.22 s (30%, orig 30%), p95 37.83 s | `SELECT c_mktsegment, COUNT(*), SUM(o_totalprice) FROM iceberg.tpch_sf1_unpartitioned.customer JOIN iceberg.tpch_sf1_unpartitioned.orders ON c_custkey = o_custke` |
| `5531c10466f9` | 148x, CPU 29.37 s (16%, orig 15%), p95 38.35 s | `SELECT SUM(l_extendedprice * l_discount) FROM iceberg.tpch_sf1_unpartitioned.lineitem WHERE l_discount BETWEEN ? AND ? AND l_quantity < ?` |
| `4a29f43e97b8` | 154x, CPU 2.93 s (2%, orig 1%), p95 37.67 s | `SELECT o_orderpriority, COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.orders WHERE o_orderdate >= CAST(? AS DATE) AND o_orderdate < CAST(? AS DATE) GROUP BY ?` |
| `a25ea76ab5ec` | 176x, CPU 1.19 s (1%, orig 1%), p95 39.36 s | `SELECT p_brand, AVG(p_retailprice) FROM iceberg.tpch_sf1_unpartitioned.part GROUP BY ? ORDER BY ? DESC LIMIT ?` |
| `3059326afe51` | 204x, CPU 1.05 s (1%, orig 0%), p95 35.92 s | `SELECT n_name, COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.supplier JOIN iceberg.tpch_sf1_unpartitioned.nation ON s_nationkey = n_nationkey GROUP BY ?` |

