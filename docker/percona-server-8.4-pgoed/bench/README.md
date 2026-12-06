# Sysbench Head-To-Head For Docker Images

This harness compares:

- the community PGOed image built from this repository
- the upstream `percona/percona-server` image

Covered workloads:

- `oltp_point_select`
- `oltp_read_only`
- `oltp_read_write`

## Prerequisites

- `docker`
- optional: `sysstat` for `iostat` and `pidstat`

## Run

From the repository root:

```bash
bash docker/percona-server-8.4-pgoed/bench/run_head2head_sysbench.sh
```

The script uses `--network host` and expects to bind `127.0.0.1:3306`, so run it on a host without another MySQL instance listening there.

Default tunables:

- `OFFICIAL_IMAGE=percona/percona-server:8.4.8-8.1`
- `PGOED_IMAGE=ps-8.4.8-8-pgoed:latest`
- `SB_TABLES=16`
- `SB_TABLE_SIZE=500000`
- `SB_THREADS_LIST="1 4 8 16"`
- `SB_TIME=60`
- `SB_WARMUP_TIME=30`
- `SB_MYSQL_SSL=required`
- `SYSBENCH_IMAGE=perconalab/sysbench:latest`
- `OFFICIAL_JEMALLOC=0`
- `JEMALLOC_LIB_PATH=/usr/lib64/libjemalloc.so.2`

Output directory:

- `docker/percona-server-8.4-pgoed/bench/runs/<RUN_ID>/`
  - `env.md`
  - `params.env`
  - `sysbench-version.txt`
  - `official/`
  - `pgoed/`
  - `summary.json`
  - `summary.md`

## Allocator Fairness (jemalloc for the official image)

The PGOed image preloads jemalloc in its entrypoint, while the upstream
`percona/percona-server` image — although it ships `libjemalloc.so.2`
inside — runs on glibc malloc by default. A plain image-vs-image run
therefore measures two things at once: the PGO build difference and the
allocator difference.

Set `OFFICIAL_JEMALLOC=1` to preload the bundled jemalloc inside the
official container as well (implemented as `LD_PRELOAD` via container
env; the script verifies the library exists in the image and aborts if
it does not). The setting is recorded in `params.env` of the run:

```bash
OFFICIAL_JEMALLOC=1 \
OFFICIAL_IMAGE=percona/percona-server:8.4 \
PGOED_IMAGE=ps-8.4.8-8-pgoed:latest \
bash docker/percona-server-8.4-pgoed/bench/run_head2head_sysbench.sh
```

Use `JEMALLOC_LIB_PATH` if the library lives at a different path in your
official image.

## Shared Benchmark Config

- `docker/percona-server-8.4-pgoed/bench/zz-benchmark.cnf`

This config intentionally relaxes durability for throughput comparison. It is not a production recommendation.
