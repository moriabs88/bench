## ldbench replay: cache on

Replay of `iceberg.audit.trino_events` from 2026-12-13T18:22:00+00:00 to 2026-12-13T18:23:00+00:00 (546 queries after filters), identity `single-user`.

Workload `replay-415a79b8d8ed`. Machine: External Trino 484 replaytest (1w/2n), http://127.0.0.1:18090.

- **cluster/default**: Trino 484; notes: Alluxio file system cache on, 2GB per node

### speed 1.0x, multiplier 1x (`s1-m1`)

| run | executions | ok | QPS | p50 | p95 [95% CI] | p99 | queued p95 | lag p95 | peak running / queued | peak CPU | peak heap | GC | spill |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | 546 | 100% | 8.98 | 531 ms [452 ms, 612 ms] | 1.84 s [1.67 s, 2.08 s] | 2.84 s | 1.10 s | 3 ms | 6 / 7 | 65% | 92% | 7.55 s | 0 B |

- cluster/default: queries waited in the queue: queued p95 1.10 s of wall p95 1.84 s; heap reached 92% on a node

Resource groups (running and queued from telemetry samples; queries from the query events):

| run | group | limits | peak / mean running | at limit | peak / mean queued | with queue | queries | rejected | queued p50 / p95 | wall p95 | CPU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | `global` | run ≤30, queue ≤1000, mem 4.1 GB, fair | 7 / 4.7 | 0% | 6 / 1.9 | 50% | 0 | 0 | – / – | – | 0 ms |
| cluster/default | `global.adhoc` | run ≤2, queue ≤200, mem 1.4 GB, fair | 2 / 1.1 | 42% | 2 / 0.5 | 33% | 186 | 0 | 4 ms / 1.05 s | 1.78 s | 28.09 s |
| cluster/default | `global.bi` | run ≤3, queue ≤200, mem 2.3 GB, fair | 3 / 2.0 | 50% | 4 / 0.7 | 25% | 267 | 0 | 2 ms / 649 ms | 1.62 s | 40.89 s |
| cluster/default | `global.etl` | run ≤1, queue ≤200, mem 2.3 GB, fair | 1 / 0.6 | 58% | 4 / 0.8 | 33% | 93 | 0 | 118 ms / 2.50 s | 3.00 s | 16.77 s |
| cluster/default | `global.harness` | run ≤5, queue ≤100, mem 451.0 MB, fair | 1 / 1.0 | 0% | 0 / 0.0 | 0% | 0 | 0 | – / – | – | 0 ms |

### speed 2.0x, multiplier 1x (`s2-m1`)

| run | executions | ok | QPS | p50 | p95 [95% CI] | p99 | queued p95 | lag p95 | peak running / queued | peak CPU | peak heap | GC | spill |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | 546 | 100% | 8.67 | 19.10 s [17.12 s, 20.14 s] | 32.37 s [32.09 s, 33.13 s] | 33.43 s | 31.97 s | 14 ms | 6 / 295 | 67% | 98% | 9.46 s | 0 B |

- cluster/default: queries waited in the queue: queued p95 31.97 s of wall p95 32.37 s; heap reached 98% on a node; the median query took 24.95x its own original time

Resource groups (running and queued from telemetry samples; queries from the query events):

| run | group | limits | peak / mean running | at limit | peak / mean queued | with queue | queries | rejected | queued p50 / p95 | wall p95 | CPU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | `global` | run ≤30, queue ≤1000, mem 4.1 GB, fair | 7 / 7.0 | 0% | 295 / 156.8 | 100% | 0 | 0 | – / – | – | 0 ms |
| cluster/default | `global.adhoc` | run ≤2, queue ≤200, mem 1.4 GB, fair | 2 / 2.0 | 100% | 105 / 56.3 | 100% | 186 | 0 | 18.70 s / 32.77 s | 33.28 s | 28.79 s |
| cluster/default | `global.bi` | run ≤3, queue ≤200, mem 2.3 GB, fair | 3 / 3.0 | 100% | 137 / 73.6 | 100% | 267 | 0 | 17.98 s / 29.57 s | 30.18 s | 41.64 s |
| cluster/default | `global.etl` | run ≤1, queue ≤200, mem 2.3 GB, fair | 1 / 1.0 | 100% | 53 / 26.9 | 100% | 93 | 0 | 18.40 s / 32.28 s | 32.64 s | 17.01 s |
| cluster/default | `global.harness` | run ≤5, queue ≤100, mem 451.0 MB, fair | 1 / 1.0 | 0% | 0 / 0.0 | 0% | 0 | 0 | – / – | – | 0 ms |

### Compared with the original executions

| run | level | matched | wall ratio p50 / p95 | 2x slower | newly failing | failing now and then | rows differ | note |
|---|---|---:|---:|---:|---:|---:|---:|---|
| cluster/default | s1-m1 | 546 | 0.76 / 3.29 | 64 | 0 | 0 | 0 |  |
| cluster/default | s2-m1 | 546 | 24.95 / 229.81 | 524 | 0 | 0 | 0 |  |

### SQL groups with the most CPU

| group | cluster/default | template |
|---|---:|---|
| `f7f2fb517807` | 232x, CPU 90.92 s (52%, orig 53%), p95 31.91 s | `SELECT l_returnflag, l_linestatus, SUM(l_quantity), SUM(l_extendedprice), AVG(l_discount), COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.lineitem WHERE l_shipdat` |
| `ff6bedca333c` | 178x, CPU 51.89 s (30%, orig 30%), p95 31.11 s | `SELECT c_mktsegment, COUNT(*), SUM(o_totalprice) FROM iceberg.tpch_sf1_unpartitioned.customer JOIN iceberg.tpch_sf1_unpartitioned.orders ON c_custkey = o_custke` |
| `5531c10466f9` | 148x, CPU 26.23 s (15%, orig 15%), p95 31.28 s | `SELECT SUM(l_extendedprice * l_discount) FROM iceberg.tpch_sf1_unpartitioned.lineitem WHERE l_discount BETWEEN ? AND ? AND l_quantity < ?` |
| `4a29f43e97b8` | 154x, CPU 2.47 s (1%, orig 1%), p95 31.94 s | `SELECT o_orderpriority, COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.orders WHERE o_orderdate >= CAST(? AS DATE) AND o_orderdate < CAST(? AS DATE) GROUP BY ?` |
| `a25ea76ab5ec` | 176x, CPU 941 ms (1%, orig 1%), p95 31.86 s | `SELECT p_brand, AVG(p_retailprice) FROM iceberg.tpch_sf1_unpartitioned.part GROUP BY ? ORDER BY ? DESC LIMIT ?` |
| `3059326afe51` | 204x, CPU 754 ms (0%, orig 0%), p95 28.95 s | `SELECT n_name, COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.supplier JOIN iceberg.tpch_sf1_unpartitioned.nation ON s_nationkey = n_nationkey GROUP BY ?` |

