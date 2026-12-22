# Releases

> 🚧 First tagged stable release (v4.0.0) is planned after Phase 1–2 completion. Current line is `3.6.x`.

DieselDB is in active development (current version `3.6.54` in `pom.xml`). There are:
- Driver publish pipelines shipped for `diesel-jdbc` (Maven Central), `diesel-python` (PyPI), `diesel-node` (npm), `diesel-go` (pkg.go.dev), `diesel-rs` (crates.io) — the engine artifact itself is not yet published
- 1300+ commits on `main` branch (current: `3.6.54 Fix Release on Push tag creation via Git Data API; pass vector module option to javadoc via additionalOptions`)
- The prompt4 plan (159 prompts) is fully complete; historical per-prompt status is in `PROMPT_STATUS.md`

Recent release highlights (3.5.70 → 3.6.54):
- **3.6.41–3.6.42** — Virtual Threads for client handlers (`platform`/`virtual`/`hybrid`), record/pattern-matching code modernization
- **3.6.37–3.6.40** — SELECT result cache (TTL/LRU + `FLUSH CACHE`), `BULK INSERT FROM` + `COPY FROM/TO` + psql `\copy`, batched/error-tolerant bulk loading with `BULK STATUS`
- **3.6.29–3.6.36** — `ALTER TABLE ADD COLUMN DEFAULT` backfill, `DROP COLUMN CASCADE/RESTRICT`, `DROP INDEX`, `TRUNCATE TABLE`, `CREATE/DROP SEQUENCE`
- **3.6.26–3.6.28** — Deadlock prevention policies: wait-die, wound-wait, no-wait + client retry, config-driven switch
- **3.6.22–3.6.24** — Web admin UI: Next.js dashboard, SQL editor + EXPLAIN visualizer + query history, user/backup/replication admin + trace viewer
- **3.6.19–3.6.21** — TPC-C workload (tpmC), TPC-H 22 queries at SF=1, weekly CI benchmark with regression gate + cross-engine comparison (PostgreSQL/MySQL/ClickHouse)
- **3.6.14–3.6.18** — Bitmap indexes (WAH compression, `CREATE BITMAP INDEX`), bitwise AND/OR/NOT + `BitmapScanExecutor`, bitmap CBO cost model, `INCLUDE` covering indexes + index-only scans + MVCC `VisibilityMap`
- **3.6.9–3.6.13** — Parallel query execution: parallel scan, parallel aggregation, adaptive/partition-aware parallelism + CBO parallel cost model (`SET max_parallel_workers`)
- **3.6.5–3.6.8** — Adaptive join executor (hash ↔ nested-loop), `RuntimeStatisticsCollector` (actual vs estimated + auto-ANALYZE), persistent `PlanFeedback` with CBO correction
- **3.5.99–3.6.4** — Vectorized execution: columnar `Batch`, SIMD filter/project/expressions, vectorized aggregate/group-by (`executor.mode`)
- **3.5.90–3.5.98** — Security hardening: Row-Level Security (policies, `BYPASSRLS`, `current_tenant()`), column-level privileges + masking, TDE (AES-256-GCM pages, KMS/Vault keys, rotation, encrypted WAL segments)
- **3.5.83–3.5.89** — Sharding: `CREATE SHARDED TABLE` + `ShardMap`, distributed query planner, 2PC coordinator with persistent log, recovery and heuristic resolution
- **3.5.79–3.5.82** — Stored functions: `CREATE/DROP FUNCTION`, volatility + inlining, TABLE-returning functions, named/default arguments, `generate_series`
- **3.5.74–3.5.78** — Data types: `JSONB` (operators + GIN + `jsonb_set`), UUID v4/v7 + `ARRAY` (+ GIN), `ENUM` + `INTERVAL`, `INET`/`CIDR` + `BIT`
- **3.5.71–3.5.73** — Full-text search: inverted `FullTextIndex` + `CREATE FTS INDEX` + `MATCH`/`AGAINST`, BM25 scoring, `snippet()` highlighter
- **3.5.67–3.5.69** — Views: `CREATE VIEW` / `OR REPLACE`, updatable views with DML rewrite, `WITH CHECK OPTION`, `DROP TABLE ... CASCADE` dependencies
- **3.5.63–3.5.66** — Triggers: BEFORE/AFTER row triggers, statement-level triggers, priority ordering, `DROP TRIGGER`
- **3.5.57–3.5.62** — Materialized views: `CREATE MATERIALIZED VIEW`, REFRESH (manual / ON COMMIT / EVERY + CONCURRENTLY), incremental delta journal, CBO query rewrite with `EXPLAIN` MV scan
- **3.5.4x–3.5.5x** — CTE (recursive + materialization hints), window functions (15 classes), UNION/INTERSECT/EXCEPT, LATERAL/APPLY joins, FK/CHECK/NOT NULL/DEFAULT constraints, partitioning (RANGE/LIST/HASH + pruning + EXCHANGE), UPSERT (`ON CONFLICT`) + `RETURNING`
- **3.5.3x–3.5.4x** — Cost-based optimizer: statistics collector, histograms, cost estimator, join order enumeration, predicate push-down, subquery unnesting, plan cache; partition pruning integrated
- **3.5.2x–3.5.3x** — Raft consensus (`diesel.replication.raft`), savepoints (`SAVEPOINT` / `ROLLBACK TO` / `RELEASE`), multi-page production catalog
- **3.3.99** — O(1) LRU eviction policy with unpinned-page queue
- **3.3.96 / 3.3.95 / 3.3.93** — Replication: sync standby ACK, replication slots, physical WAL streaming
- **3.3.85 / 3.3.84** — libpq v3 wire protocol + SCRAM-SHA-256 auth + psql meta-commands
- **3.3.87 / 3.3.86** — Drivers: Go, Rust, Python, Node.js, JDBC (Hibernate-compatible)
- **3.3.83 / 3.3.82 / 3.3.81** — CRC32C hardware-accelerated checksums, `ChecksummedPage`, background `PageScrubber` + `CheckpointStrategy`
- **3.3.74 / 3.3.69 / 3.3.68** — Health endpoints, Prometheus `/metrics`, `MetricsRegistry`
- **3.3.66** — PITR (Point-in-Time Recovery) via commit-timestamped WAL replay
- **3.3.63 / 3.3.44** — Incremental physical backup + `BackupScheduler` (5-field cron)

For installation today, use `mvn install` from source:

```bash
git clone https://github.com/Reider85/dieseldb.git
cd dieseldb
mvn install -DskipTests
```

Then in your `pom.xml` (local Maven repo only):

```xml
<dependency>
  <groupId>com.dieseldb</groupId>
  <artifactId>dieseldb</artifactId>
  <version>3.6.54</version>
</dependency>
```

Drivers (published to package registries):

```xml
<!-- JDBC driver (Maven Central) -->
<dependency>
  <groupId>com.dieseldb</groupId>
  <artifactId>diesel-jdbc</artifactId>
  <version>0.1.0</version>
</dependency>
```

```bash
# Python (PyPI)
pip install diesel-python

# Node.js (npm)
npm install diesel-node

# Go (pkg.go.dev)
go get github.com/Reider85/dieseldb/drivers/go/diesel-go

# Rust (crates.io)
cargo add diesel-rs
```
