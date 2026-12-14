## ldbench replay: per table, cache off

Replay of `iceberg.audit.trino_events_full` from 2026-12-13T19:02:00+00:00 to 2026-12-13T19:03:00+00:00 (365 queries after filters), identity `single-user`.

Workload `replay-5044987a8009`. Machine: External Trino 484 replaytest (1w/2n), http://127.0.0.1:18090.

- **cluster/default**: Trino 484; notes: Alluxio file system cache off

### speed 1.0x, multiplier 1x (`s1-m1`)

| run | executions | ok | QPS | p50 | p95 [95% CI] | p99 | queued p95 | lag p95 | peak running / queued | peak CPU | peak heap | GC | spill |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | 365 | 100% | 4.91 | 10.05 s [9.32 s, 11.02 s] | 15.52 s [15.18 s, 16.23 s] | 16.89 s | 14.49 s | 3 ms | 6 / 84 | 57% | 57% | 8.99 s | 0 B |

- cluster/default: queries waited in the queue: queued p95 14.49 s of wall p95 15.52 s; execution itself took p95 3.13 s; the median query took 11.31x its own original time

Resource groups (running and queued from telemetry samples; queries from the query events):

| run | group | limits | peak / mean running | at limit | peak / mean queued | with queue | queries | rejected | queued p50 / p95 | wall p95 | CPU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| cluster/default | `global` | run ≤30, queue ≤1000, mem 4.1 GB, fair | 7 / 6.5 | 0% | 85 / 42.6 | 93% | 0 | 0 | – / – | – | 0 ms |
| cluster/default | `global.adhoc` | – | 2 / 1.9 | – | 25 / 14.3 | 93% | 124 | 0 | 8.31 s / 12.96 s | 14.30 s | 24.99 s |
| cluster/default | `global.bi` | – | 3 / 2.7 | – | 42 / 19.6 | 87% | 182 | 0 | 8.35 s / 14.34 s | 15.53 s | 36.21 s |
| cluster/default | `global.etl` | – | 1 / 0.9 | – | 18 / 8.7 | 93% | 59 | 0 | 10.84 s / 15.92 s | 16.86 s | 12.73 s |
| cluster/default | `global.harness` | run ≤5, queue ≤100, mem 451.0 MB, fair | 1 / 1.0 | 0% | 0 / 0.0 | 0% | 0 | 0 | – / – | – | 0 ms |

### Compared with the original executions

| run | level | matched | wall ratio p50 / p95 | 2x slower | newly failing | failing now and then | rows differ | note |
|---|---|---:|---:|---:|---:|---:|---:|---|
| cluster/default | s1-m1 | 365 | 11.31 / 57.85 | 344 | 0 | 0 | 0 |  |

### SQL groups with the most CPU

| group | cluster/default | template |
|---|---:|---|
| `f7f2fb517807` | 62x, CPU 30.74 s (42%, orig 43%), p95 15.45 s | `SELECT l_returnflag, l_linestatus, SUM(l_quantity), SUM(l_extendedprice), AVG(l_discount), COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.lineitem WHERE l_shipdat` |
| `ff6bedca333c` | 69x, CPU 25.39 s (34%, orig 35%), p95 16.44 s | `SELECT c_mktsegment, COUNT(*), SUM(o_totalprice) FROM iceberg.tpch_sf1_unpartitioned.customer JOIN iceberg.tpch_sf1_unpartitioned.orders ON c_custkey = o_custke` |
| `5531c10466f9` | 59x, CPU 14.57 s (20%, orig 19%), p95 15.11 s | `SELECT SUM(l_extendedprice * l_discount) FROM iceberg.tpch_sf1_unpartitioned.lineitem WHERE l_discount BETWEEN ? AND ? AND l_quantity < ?` |
| `4a29f43e97b8` | 51x, CPU 1.53 s (2%, orig 2%), p95 14.87 s | `SELECT o_orderpriority, COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.orders WHERE o_orderdate >= CAST(? AS DATE) AND o_orderdate < CAST(? AS DATE) GROUP BY ?` |
| `a25ea76ab5ec` | 64x, CPU 1.04 s (1%, orig 1%), p95 14.28 s | `SELECT p_brand, AVG(p_retailprice) FROM iceberg.tpch_sf1_unpartitioned.part GROUP BY ? ORDER BY ? DESC LIMIT ?` |
| `3059326afe51` | 60x, CPU 673 ms (1%, orig 1%), p95 14.92 s | `SELECT n_name, COUNT(*) FROM iceberg.tpch_sf1_unpartitioned.supplier JOIN iceberg.tpch_sf1_unpartitioned.nation ON s_nationkey = n_nationkey GROUP BY ?` |

