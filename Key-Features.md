# Key Features

### ✅ Production-Implemented

| Category | Implementation in code |
|---|---|
| **SQL DDL** | `CREATE TABLE` (incl. `CREATE PARTITIONED TABLE`, `CREATE SHARDED TABLE`), `DROP TABLE` (with CASCADE), `ALTER TABLE ADD/DROP COLUMN` (DEFAULT backfill, CASCADE/RESTRICT), `CREATE INDEX` (6 types + `BITMAP`, `GIN`, `FTS`), `DROP INDEX`, `CREATE SEQUENCE`/`DROP SEQUENCE`, `TRUNCATE TABLE`, `CREATE VIEW` / `DROP VIEW`, `CREATE MATERIALIZED VIEW`, `CREATE/DROP TRIGGER`, `CREATE/DROP FUNCTION`, `CREATE TYPE` (ENUM), `CREATE POLICY`, `CREATE USER`, `CREATE ROLE`, `CREATE TENANT`, `GRANT`, `REVOKE`, `ALTER USER`, `CREATE PUBLICATION`/`CREATE SUBSCRIPTION` |
| **SQL DML** | `INSERT INTO ... VALUES`, `INSERT INTO ... SELECT`, `INSERT ... ON CONFLICT` (upsert), `UPDATE`, `DELETE`, `RETURNING` for INSERT/UPDATE/DELETE, `TRUNCATE TABLE`, `BULK INSERT FROM CSV/TSV/JSONL/AVRO` (batching, ON ERROR, progress), `COPY FROM`/`COPY TO` (+ psql `\copy`) |
| **SQL DQL** | `SELECT` with `WHERE` (11 operators), 7+ JOIN types incl. `FULL OUTER JOIN`, `LATERAL JOIN`, `CROSS APPLY`/`OUTER APPLY`, `GROUP BY`, `HAVING` (aggregates), `ORDER BY`, `LIMIT`/`OFFSET`, `DISTINCT`, `AS`, scalar + IN-list subqueries, derived tables, CTE (`WITH`, `WITH RECURSIVE`, `MATERIALIZED` hints), window functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`, `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, `NTH_VALUE`, aggregates `OVER` with `ROWS`/`RANGE` frames), set operations (`UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT` with precedence), full-text `MATCH`/`AGAINST` with BM25 scoring, JSONB operators, sequence functions (`NEXTVAL`/`CURRVAL`) |
| **Constraints** | `FOREIGN KEY` (+ `CASCADE` / `SET NULL` / `RESTRICT`, multi-level), `CHECK` (incl. named, composite), `NOT NULL`, `DEFAULT` expressions, `ADD CONSTRAINT NOT VALID` + background validation, `DROP CONSTRAINT` with dependency check |
| **Views** | `CREATE VIEW` / `OR REPLACE`, updatable views (INSERT/UPDATE/DELETE rewrite), `WITH CHECK OPTION`, `DROP TABLE ... CASCADE` dependency handling |
| **Materialized views** | `CREATE MATERIALIZED VIEW`, `REFRESH` (MANUAL / ON COMMIT / EVERY cron), `CONCURRENTLY` (shadow swap), incremental delta journal, CBO query rewrite with freshness gate, `EXPLAIN` shows MV scans |
| **Triggers** | `BEFORE`/`AFTER` row triggers (`NEW`/`OLD` access, NEW modification), `FOR EACH STATEMENT`, priority ordering, catalog persistence, `DROP TRIGGER` |
| **Partitioning** | `PARTITION BY RANGE/LIST/HASH`, partition pruning in the optimizer, `EXCHANGE PARTITION`, subpartitioning |
| **Transactions** | `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE SAVEPOINT`, `ROLLBACK TO SAVEPOINT`, `SET AUTOCOMMIT`, `SET TRANSACTION ISOLATION LEVEL`, `BEGIN BATCH` / `END BATCH` |
| **Isolation levels** | `READ_UNCOMMITTED` (default), `READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE` — see [Development Status](Development-Status) for semantics notes |
| **Indexes** | 10 types: `BTREE`, `UNIQUE`, `HASH`, `UNIQUE CLUSTERED`, `COMPOSITE`, `COVERING`/`INCLUDE` (+ `AVRO` for Avro storage), `BITMAP` (WAH compression), `GIN` (JSONB/ARRAY), `FTS` (inverted), + MVCC `VisibilityMap` fast path for index-only scans |
| **Meta** | `SHOW TABLES`, `SHOW CREATE TABLE`, `SHOW CREATE INDEXES`, `BULK STATUS` |
| **Admin** | `EXPLAIN [ANALYZE] [VERBOSE]` (CBO access paths + MV rewrite + runtime stats), `ANALYZE TABLE` (statistics), `VACUUM`, `VACUUM TABLE`, `ALTER STATUS`, `FLUSH CACHE`, `SET max_parallel_workers`, `/* MAX_ROWS=N */` hint |
| **Prepared statements** | Server-side (`?`-placeholders, LRU plan cache) |
| **Server-side cursors** | `OPEN_CURSOR`, `FETCH_CURSOR`, `CLOSE_CURSOR` |
| **Storage backends** | `in_memory` (default), `csv`, `tsv`, `jsonl` (streaming + block + delta), `avro` (58-class subsystem) |
| **Compression codecs** | `zstd`, `lz4`, `snappy` (CSV/TSV/JSONL); `BZip2`, `Deflate`, `Snappy optimized`, `ZStandard` (AVRO) |
| **Crash recovery** | ARIES (Analysis → Redo → Undo), segmented WAL, group commit, async writer, 4 fsync policies, WAL archiver, checkpoint manager |
| **Concurrency** | MVCC (tuple-level), SSI `ConflictDetector`, `LockManager` (5 modes IS/IX/S/X/SIX), `WaitForGraph` deadlock detector (daemon), `LockTimeoutManager`, `SavepointManager` + nested stack |
| **Online ALTER** | `ALGORITHM=DEFAULT/COPY/INPLACE` + `LOCK=NONE/SHARED/EXCLUSIVE`, `DualWriteCoordinator`, `ALTER STATUS` monitoring, `Database.cancelAlter()` |
| **Security** | RBAC (8 actions, users, roles, tenants), `Authenticator` + `PasswordHasher` (constant-time), `Session`/`SessionToken`, async `AuditLogger` (bounded queue + 90-day retention + gzip archive), Row-Level Security (`CREATE POLICY`, PERMISSIVE/RESTRICTIVE, `BYPASSRLS`, `current_tenant()`), column-level privileges + masking policies, TDE (AES-256-GCM pages, KMS/Vault keys, rotation) |
| **TLS** | TLS 1.3/1.2 AEAD-only, mTLS (`none`/`request`/`require`), SNI multi-tenant (per-hostname keystore) |
| **Network** | Binary protocol v2 (DSEL magic, CRC32, 21 message types), ZSTD/GZIP wire compression, legacy v1 protocol on port 5440 (deprecated, scheduled for removal); libpq protocol (port 5432) with SCRAM-SHA-256 for psql/JDBC/Python/Node/Go/Rust clients |
| **Backup** | `PhysicalBackup` + `PhysicalRestore` (with `BackupManifest` JSON + checksums), `IncrementalBackup` (page-level CRC delta + parent-linked manifest), `BackupScheduler` (5-field cron, default daily 02:00), `AvroBackupManager` + `AvroRestoreManager` |
| **Monitoring** | 9 JMX MBeans (`diesel:type=...`), `QueryProfiler` with per-phase breakdown (parse/plan/execute/sort), slow query log; `MetricsRegistry` (lock-free `LongAdder` counters, bucketed p50/p95/p99 histograms), `PrometheusExporter` + `MetricsHttpServer` on `/metrics` (port 9090), `HealthCheck`/`LivenessCheck`/`ReadinessCheck` on `/health`/`/health/live`/`/health/ready` |
| **Query optimizer** | Adaptive (`QueryOptimizer`) with LRU plan cache + fingerprint normalization + replan threshold, **plus a full cost-based optimizer** (`diesel.optimizer`, 27 classes): `StatisticsCollector`, `ColumnStatistics` + `Histogram`, `CostEstimator`, `JoinCostModel`, `JoinOrderEnumerator`, `PredicatePushDown`, `SubqueryUnnester`, `SeqScanPath`/`IndexScanPath`/`BitmapScanPath`, `CteMaterializationPlanner`, `PlanCache`, `AdaptiveJoinExecutor` (runtime hash ↔ nested-loop switching), `RuntimeStatisticsCollector` (actual vs estimated + auto-ANALYZE), `PlanFeedback` (persistent cardinality corrections), `ParallelCostModel` |
| **Vectorized execution** | Columnar `Batch` + SIMD filter/project/expressions/aggregate/group-by via `jdk.incubator.vector` (`executor.mode = row|vectorized`); opt-in parallel scan + parallel aggregation + adaptive/partition-aware parallelism (`parallel_scan.enabled`, `max_parallel_workers`) |
| **Aggregates** | `COUNT`, `MIN`, `MAX`, `AVG`, `SUM` — SIMD-vectorized via `jdk.incubator.vector` |
| **Schema versioning** | `SchemaVersion` (immutable), `SchemaVersionRegistry` (bounded history + pin-based protection), `AlterAlgorithm` enum, `AlterLockMode` enum |
| **CLI** | `CliRepl` interactive REPL with `HELP`, `DUMP`, `BACKUP`, `PHYSICAL-RESTORE`, `RESTORE` meta-commands; interactive login/password prompt via `System.console().readPassword()` (no echo), piped-stdin fallback |
| **Replication** | Physical streaming (WalSender/WalReceiver on `replication.port` 5433, PostgreSQL standby convention), replication slots (`ReplicationSlotRegistry`), synchronous standby ACK (`replication.role = standby` + `WITH (sync=true)`), logical CDC via `LogicalDecoder` + `CREATE PUBLICATION`/`CREATE SUBSCRIPTION`, **Raft consensus** (`RaftNode`, `RaftLog`, `RaftState`, `RaftNetwork`, leader election, quorum) |
| **PITR** | `PitrManager` + `PointInTimeRecovery` — recovery via commit-timestamped WAL replay (RECOVERY_TARGET_TIME) |
| **Checksummed pages** | `CRC32C` (hardware-accelerated), `ChecksummedPage` with corruption detection, `PageValidator`, background `PageScrubber` + `CheckpointStrategy` (sharp/fuzzy) |
| **Full-text search** | `diesel.fts` (13 classes): `Tokenizer`, Snowball-style stemmers (Porter2 EN + Snowball RU), stop-word lists (en/ru), `TsVector`/`TsQuery`, inverted `FullTextIndex`, `CREATE FTS INDEX`, `MATCH`/`AGAINST` (boolean + phrase), Okapi BM25 scoring, `ORDER BY relevance`, `snippet()` highlighter |
| **JSONB** | `JSONB` column type, `->`/`->>`/`@>`/`?` operators, `jsonb_set`, GIN index |
| **Extended types** | `UUID` v4/v7 (`gen_random_uuid()`, `uuidv7()`), `ARRAY` (`&&`/`@>`/`<@`/`||` + GIN), `ENUM` (`CREATE TYPE` + persistence), `INTERVAL` literals/arithmetic, `INET`/`CIDR` (containment + subnet ops), `BIT`/`BIT VARYING` (bitwise ops) |
| **Stored functions** | `CREATE FUNCTION`/`DROP FUNCTION`, overloads, IMMUTABLE/STABLE/VOLATILE with parse-time inlining, expression indexes on function results, TABLE-returning functions in `FROM`, named/default args, `generate_series` |
| **Sharding & 2PC** | `CREATE SHARDED TABLE` + `ShardMap`, distributed query planner (push-down, fan-out merge, distributed aggregates/joins), 2PC coordinator (persistent log, startup recovery, timeouts, retries, heuristic resolution) |
| **Row-Level Security** | `CREATE POLICY`/`DROP POLICY`, `ENABLE ROW LEVEL SECURITY`, PERMISSIVE/RESTRICTIVE, `BYPASSRLS`, `current_tenant()`, `SET ROLE`; column-level `GRANT`/`REVOKE` + masking policies |
| **TDE** | AES-256-GCM page cipher + sidecar IV/tag, file/KMS/Vault master-key providers, background key rotation, per-tablespace encryption, AES-GCM WAL segments |
| **Drivers** | JDBC (`diesel-jdbc`, Hibernate-compatible `DatabaseMetaData`), Python (`diesel-python`, psycopg2-compatible asyncio + sync), Node.js (`diesel-node`, pg-compatible Promise/async), Go (`diesel-go`, `database/sql` + lib/pq-style), Rust (`diesel-rs`, tokio-postgres-style) |
| **BufferPool O(1)** | `LruEvictionPolicy` with unpinned-page queue (O(1) eviction under pinned-head), `CatalogTable` with LinkedHashMap name index (O(1) getTableSchema/dropTableSchema), `BufferPool` LinkedHashSet dirty-page index (O(1) getDirtyPageCount/flushDirtyMatching), inverse position-to-rowId maps in `DelimitedIndexManager`/`JsonlIndexManager` (O(1) instead of O(R) entry-set scan) |

### 🚧 In Active Development (planned for v4.0.0)

- Geo / spatial types (PostGIS-equivalent)
- BLOB / CLOB / BINARY / TEXT / VARCHAR / DECIMAL(p,s) / NUMERIC / TIMESTAMP / TIME / MAP column types (`JSONB`, `ARRAY`, `ENUM`, `UUID`, `INTERVAL`, `INET`, `BIT` are already implemented)
- `EXISTS` / `ANY` / `ALL` / `SOME` subqueries, `BETWEEN`, `CASE` expression, `CAST`, regex operators (`~`, `REGEXP`), `STDDEV`/`VARIANCE`/`GROUP_CONCAT`, `COUNT(DISTINCT x)`
- Logical replication auto-failover (Patroni-equivalent) — physical streaming + sync standby + slots + Raft consensus are already implemented
- Connection pooling (server-side PgBouncer-equivalent)
- Parallel single-query execution beyond scan/aggregation (parallel joins, work-stealing)
- `LogicalDump` / `LogicalRestore` (currently stubs), `TablespaceRegistry` multi-tablespace
- `TupleVisibility` proper RC vs RR vs SERIALIZABLE semantics; default isolation switch to `READ_COMMITTED`

See [§ Roadmap](Roadmap) for the full list of planned features.
