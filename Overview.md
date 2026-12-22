# Overview

DieselDB is a production-grade embeddable and client-server DBMS written in Java 21 (LTS). It implements a modern production database architecture with an emphasis on reliability, performance and security:

- **ARIES recovery** (Analysis → Redo → Undo) with 25+ test classes covering crash scenarios
- **Segmented WAL** with CRC32C checksums, group commit (5 ms / 64 batch), async writer with 4 fsync policies
- **Page-based storage** with BufferPool (LRU eviction, pin/unpin), slotted page layout, tombstone reuse, defrag, O_DIRECT support
- **5 storage backends**: in-memory, CSV, TSV, JSONL (streaming + block manager + delta compaction), AVRO (a 58-class subsystem)
- **MVCC** with tuple-level versioning (`xmin`/`xmax`/`commandId`), SSI `ConflictDetector` for SERIALIZABLE
- **Granular LockManager** with 5 modes (IS/IX/S/X/SIX) + `WaitForGraph` deadlock detector (daemon thread + cycle detection + victim selection)
- **Online `ALTER TABLE`** (DEFAULT/COPY/INPLACE + LOCK=NONE/SHARED/EXCLUSIVE + `DualWriteCoordinator`)
- **10 index types**: BTree, BTreeClustered, CompositeBTree, CoveringBTree (index-only scans + `INCLUDE`), Hash, Unique, Bitmap (WAH compression), GIN (JSONB/ARRAY), FTS (inverted), BloomFilter
- **Cost-based query optimizer** (`diesel.optimizer`, 27 classes): `StatisticsCollector` + `ANALYZE TABLE`, `CostEstimator`, join order enumeration, predicate push-down, subquery unnesting, LRU `PlanCache`, access-path selection (SeqScan / IndexScan / BitmapScan / IndexOnly), CTE materialization planning, `AdaptiveJoinExecutor`, `RuntimeStatisticsCollector` + `PlanFeedback`, `ParallelCostModel`, `BitmapScanCostModel`
- **Full SQL layer**: CTE with `WITH RECURSIVE` + `MATERIALIZED`/`NOT MATERIALIZED` hints, window functions (ranking, navigation, aggregates with frames), `UNION`/`INTERSECT`/`EXCEPT`, `FULL OUTER JOIN`, `LATERAL JOIN`, `CROSS APPLY`/`OUTER APPLY`, `ON CONFLICT` upsert, `RETURNING`, foreign keys with CASCADE, CHECK/NOT NULL/DEFAULT constraints, updatable views with `WITH CHECK OPTION`, materialized views with refresh policies and CBO query rewrite, BEFORE/AFTER row and statement triggers, `PARTITION BY RANGE/LIST/HASH` with partition pruning, `EXCHANGE PARTITION` and subpartitioning
- **RBAC** with 8 actions (SELECT/INSERT/UPDATE/DELETE/CREATE/DROP/ALTER/ADMIN), users, roles, tenants
- **TLS 1.3/1.2 AEAD-only** + mTLS + SNI multi-tenant (cipher allow-list, not deny-list — SSL Labs A+ compliant)
- **Async audit log** with bounded queue + retention + gzip archive
- **Binary wire protocol v2** with 21 message types, CRC32 footer, ZSTD/GZIP compression
- **libpq wire protocol** (port 5432) with SCRAM-SHA-256 auth and psql meta-commands
- **5 official drivers**: JDBC (Hibernate-compatible `diesel-jdbc`), Python (`diesel-python`, psycopg2-compatible), Node.js (`diesel-node`, pg-compatible), Go (`diesel-go`, `database/sql`, lib/pq-style), Rust (`diesel-rs`, tokio-postgres-style)
- **Physical streaming replication** (WalSender/WalReceiver, port 5433) + replication slots + synchronous standby ACK + **Raft consensus** (`diesel.replication.raft`, 16 classes) + logical replication (CDC) via Publication/Subscription
- **PITR** (Point-in-Time Recovery) via commit-timestamped WAL replay
- **Incremental physical backup** + `BackupScheduler` with 5-field cron
- **CRC32C checksummed pages** + background `PageScrubber` + `CheckpointStrategy` (sharp/fuzzy)
- **9 JMX MBeans** for monitoring (BufferPool, BufferPoolFlusher, CheckpointManager, RecoveryManager, QueryProfiler, WALWriter, AsyncWALWriter, GroupCommitCoordinator, VacuumManager)
- **Prometheus `/metrics`** + `/health`/`/health/live`/`/health/ready` endpoints + `MetricsRegistry` (lock-free counters, p50/p95/p99 latency histograms)
- **SIMD-vectorized aggregates** (COUNT/MIN/MAX/AVG/SUM via `jdk.incubator.vector`)
- **Adaptive Query Optimizer** with plan cache (LRU) and fingerprint normalization, integrated with the CBO
- **Full-text search** (`diesel.fts`, 13 classes): `Tokenizer`, Snowball-style stemmers (Porter2 EN + Snowball RU), stop-word lists (en/ru), `TsVector`/`TsQuery`, inverted index (`FullTextIndex`), `CREATE FTS INDEX`, `MATCH`/`AGAINST` with boolean and phrase queries, Okapi BM25 relevance scoring, `ORDER BY relevance` and the `snippet()` highlight function
- **JSONB column type** (`diesel.jsonb` + `diesel.types`): `->`/`->>`/`@>`/`?` operators, `jsonb_set`, GIN index over JSONB documents
- **Extended types**: UUID v4/v7 (`gen_random_uuid()`/`uuidv7()`), SQL `ARRAY` with `&&`/`@>`/`<@`/`||` operators + GIN index, `ENUM` with `CREATE TYPE` persistence, `INTERVAL` literals/arithmetic, `INET`/`CIDR` (subnet operators) and `BIT`/`BIT VARYING` (bitwise operators)
- **SQL stored functions** (`diesel.function`): `CREATE FUNCTION`/`DROP FUNCTION` with overloads, volatility classes (IMMUTABLE/STABLE/VOLATILE) with parse-time inlining, TABLE-returning functions in `FROM`, named and default arguments, `generate_series`
- **Sharding + 2PC** (`diesel.sharding` + `diesel.tx`): `CREATE SHARDED TABLE` + `ShardMap` with remote-node routing, distributed query planner (WHERE push-down, fan-out merge, distributed aggregates/joins), two-phase commit coordinator (PREPARE/COMMIT/ROLLBACK PREPARED, persistent coordinator log, startup recovery, per-phase timeouts + exponential-backoff retries + heuristic DBA resolution)
- **Row-Level Security** (`diesel.security.rls` + `diesel.security.column`): `CREATE POLICY`/`DROP POLICY`, `ENABLE ROW LEVEL SECURITY`, PERMISSIVE (OR) / RESTRICTIVE (AND) policy combination, `BYPASSRLS` role attribute, `current_tenant()`, column-level `GRANT`/`REVOKE` + data-masking policies
- **TDE at rest** (`diesel.security.tde`): AES-256-GCM page cipher with sidecar IV/tag, file/KMS/Vault master-key providers, background key rotation with journal, per-tablespace encryption policies, AES-GCM-encrypted WAL segments
- **Vectorized execution** (`diesel.executor`): columnar `Batch` container + typed columns, SIMD filter/project/expressions/aggregate/group-by via `jdk.incubator.vector` (`executor.mode = row|vectorized`, batch size 1024)
- **Parallel query execution** (`diesel.executor.parallel`): opt-in parallel scan (`RangeSplitter`/`ParallelScanExecutor`/`GatherNode`), fused parallel aggregation (`PartialAggregate`/`AggregateMerger`), adaptive/partition-aware splitting + CBO parallel cost model, `SET max_parallel_workers`
- **Bitmap indexes** (`diesel.index.bitmap`): in-house WAH (Word-Aligned Hybrid) compression, `CREATE BITMAP INDEX` with a dedicated NULL bitmap, bitwise AND/OR/NOT for combined WHERE, `BitmapScanExecutor` + CBO bitmap cost model with combined bitmap+B-tree plans
- **Adaptive runtime feedback** (`diesel.optimizer`): `AdaptiveJoinExecutor` (runtime hash ↔ nested-loop switching), `RuntimeStatisticsCollector` (EXPLAIN ANALYZE actual vs estimated cardinality, >10x divergence triggers auto-ANALYZE, `DIESEL_STATS_HISTORY`), persistent `PlanFeedback` (90-day decay, CBO estimate correction)
- **Index-only scans + MVCC VisibilityMap**: `INCLUDE (...)` covering indexes, standalone `IndexOnlyScanExecutor` (zero heap reads), per-table visibility map fast path
- **SELECT result cache** (`diesel.cache`): TTL + LRU with per-table DML invalidation, `EXPLAIN` cache counters, `FLUSH CACHE`
- **Sequences**: standalone `CREATE SEQUENCE`/`DROP SEQUENCE` with `NEXTVAL`/`CURRVAL`, cache blocks, `CYCLE`/`MAXVALUE`/`MINVALUE`
- **Bulk loading**: `BULK INSERT FROM CSV/TSV/JSONL/AVRO` (streaming readers, atomic rollback, deferred index maintenance), PostgreSQL `COPY FROM`/`COPY TO` + psql `\copy` over libpq, `WITH (BATCH SIZE n, ON ERROR = stop|continue, PROGRESS)` options + `BULK STATUS`
- **Deadlock prevention policies** (`diesel.concurrency`): `lock.prevention.policy = detection | wait_die | wound_wait | no_wait` with client retry on `no_wait`
- **Virtual Threads** (Java 21): client handlers on `concurrency.mode = platform | virtual | hybrid` (10,000-connection acceptance tests)
- **DDL completion**: `TRUNCATE TABLE` (O(1) bulk clear + sequence reset + minimal WAL), `DROP INDEX` (transactional, dependency-checked), `ALTER TABLE ADD COLUMN DEFAULT` with existing-row backfill, `ALTER TABLE DROP COLUMN ... CASCADE/RESTRICT`
- **Benchmarks** (`diesel.benchmarks`): TPC-C workload (10 warehouses, 5 transaction types, ACID + kill-9 durability checks, tpmC), TPC-H (22 canonical queries at SF=1 with reference verification), weekly CI benchmark run with a >10% regression gate and cross-engine comparison against PostgreSQL/MySQL/ClickHouse
- **Web admin UI** (`admin-ui/`, Next.js): dashboard, schema viewer, SQL editor with EXPLAIN visualizer + query history, user/backup/replication management, trace viewer — served via the JSON Admin API on the metrics port (`admin-ui.enabled`)
- **O(1) BufferPool eviction** (unpinned-page queue), O(1) catalog lookup (LinkedHashMap name index), O(1) dirty-page index (LinkedHashSet), inverse position-to-rowId maps in CSV/TSV/JSONL index managers

### Why DieselDB?

DieselDB is a **production-grade database engine** implementing:

- Page-based storage engine with BufferPool LRU (like InnoDB / Postgres shared_buffers)
- ARIES recovery with a complete three-phase implementation (Analysis → Redo → Undo)
- MVCC with SSI conflict detection (like Postgres Serializable Snapshot Isolation)
- Online schema changes with a dual-write coordinator (like MySQL 8.0+)
- Multi-tenant TLS with SNI-based keystore routing (like modern enterprise API gateways)
- A cost-based optimizer with statistics, histograms and access-path selection (like the Postgres planner)

The project is under active development (current version `3.6.54`), moving toward a v4.0.0 stable release. The entire prompt4 production-readiness roadmap (159 prompts) is implemented: the core subsystems (storage, WAL, recovery, concurrency, security, network, replication, observability), the full SQL layer (CTE, windows, set ops, views, triggers, JSONB, FTS, stored functions, sharding/2PC, RLS, TDE), and the performance layer (CBO, vectorized + parallel execution, bitmap indexes) are production-implemented and covered by a test suite of **743 test classes**. A small number of high-level features (geo types, BLOB/TEXT types, logical auto-failover, connection pooling) are on the roadmap — see [§ Roadmap](Roadmap).
