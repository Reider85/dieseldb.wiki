# Roadmap

### Phase 0: Legal & Governance (1 month)

- [x] Add OSI-compatible LICENSE file (Apache-2.0 — [LICENSE](https://github.com/Reider85/dieseldb/blob/main/LICENSE))
- [x] Add [`CONTRIBUTING.md`](https://github.com/Reider85/dieseldb/blob/main/CONTRIBUTING.md)
- [ ] Add `CODE_OF_CONDUCT.md`, `SECURITY.md`
- [ ] Publish v0.1.0 with SemVer promise
- [x] Maven Central publication pipeline for `diesel-jdbc` (Prompt4 #55) — engine artifact still unpublished
- [x] PyPI publication for `diesel-python` (Prompt4 #56)
- [x] npm publication for `diesel-node` (Prompt4 #56)
- [x] pkg.go.dev publication for `diesel-go` (Prompt4 #57)
- [x] crates.io publication for `diesel-rs` (Prompt4 #57)
- [ ] Create `dieseldb.org` website with quickstart, API docs, FAQ
- [ ] Recruit additional core maintainers

### Phase 1: Polish existing subsystems (2 months)

- [ ] Implement `LogicalDump.execute()` — full SQL-level dump
- [ ] Implement `LogicalRestore.execute()` — restore from dump
- [ ] Implement `PhysicalBackup.triggerCheckpoint()` — real interaction with CheckpointManager
- [ ] Implement `TablespaceRegistry` — multi-tablespace
- [ ] Fix `executeBatch` race condition (`QueryExecutor`)
- [ ] Implement `TupleVisibility` with proper RC vs RR vs S semantics
- [ ] Change default isolation to `READ_COMMITTED`
- [ ] Remove `LegacyProtocolAdapter` (port 5440)
- [ ] Implement secret file / env var / stdin password input

### Phase 2: SQL Standard (4 months)

- [x] FOREIGN KEY constraints (CASCADE, SET NULL, RESTRICT) — `diesel.constraint` (3.5.x)
- [x] CHECK constraints — named + composite (3.5.x)
- [x] NOT NULL + DEFAULT in column definition (3.5.x)
- [x] CTE / WITH clause (recursive + non-recursive + MATERIALIZED hints) — `diesel.cte` (3.5.x)
- [x] Window functions (OVER, PARTITION BY, ROW_NUMBER, RANK, DENSE_RANK, NTILE, LAG, LEAD, FIRST_VALUE, LAST_VALUE, NTH_VALUE, frames) — `diesel.window` (3.5.x)
- [x] UNION / INTERSECT / EXCEPT — `diesel.setop` (3.5.x)
- [x] FULL OUTER JOIN / LATERAL JOIN / CROSS APPLY / OUTER APPLY — `diesel.join` (3.5.x)
- [x] CREATE VIEW / DROP VIEW (+ updatable views, CHECK OPTION) — `diesel.view` (3.5.67–3.5.69)
- [x] RETURNING clause (INSERT/UPDATE/DELETE) (3.5.x)
- [x] UPSERT (ON CONFLICT DO UPDATE / DO NOTHING) (3.5.x)
- [x] Triggers (BEFORE/AFTER INSERT/UPDATE/DELETE, row + statement) — `diesel.trigger` (3.5.63–3.5.66)
- [x] ADD CONSTRAINT NOT VALID + online validation (3.5.x)
- [x] TRUNCATE TABLE (3.6.33), DROP INDEX (3.6.32), CREATE/DROP SEQUENCE (3.6.35–3.6.36)
- [x] Stored functions (SQL-only bodies, volatility, TABLE-returning, named/default args) (3.5.79–3.5.82)
- [x] ALTER TABLE ADD COLUMN DEFAULT backfill (3.6.29), DROP COLUMN CASCADE/RESTRICT (3.6.30)
- [ ] HAVING with DISTINCT (COUNT(DISTINCT x))
- [ ] STDDEV, VARIANCE, GROUP_CONCAT
- [ ] EXISTS / ANY / ALL / SOME subqueries
- [ ] BETWEEN
- [ ] Regex operators (`~`, `REGEXP`)
- [ ] CASE expression, CAST
- [ ] RENAME TABLE / MODIFY COLUMN
- [ ] ALTER TABLE ALGORITHM=INSTANT (instant ADD COLUMN)
- [ ] NIST SQL Test Suite compliance

### Phase 3: Data Types (2 months)

- [x] JSON column type — `JSONB` with `->`/`->>`/`@>`/`?` operators, GIN index, `jsonb_set` (3.5.74)
- [x] Full-text search: `FullTextIndex` (inverted index) + `MATCH`/`AGAINST` (3.5.71) + BM25 scoring + `snippet()` highlighter (3.5.73)
- [x] UUID v4/v7 + ARRAY type with GIN index (3.5.76)
- [x] ENUM type with CREATE TYPE persistence + INTERVAL literals/arithmetic (3.5.77)
- [x] INET/CIDR + BIT types (3.5.78)
- [ ] BLOB / CLOB / BINARY / VARBINARY / TEXT types
- [ ] VARCHAR / NVARCHAR / DECIMAL(p,s) / NUMERIC
- [ ] TIMESTAMP / TIMESTAMPTZ / TIME
- [ ] MAP column type (SQL-level; AVRO storage-level support exists)
- [ ] Composite/custom types
- [ ] Geo / spatial (PostGIS-equivalent)
- [x] Vectorized batch execution engine (columnar Batch + SIMD scan/filter/project/aggregate, 3.5.99–3.6.3)

### Phase 4: Replication & HA (6 months)

- [x] WALStreamingReplicator (master → standby, physical) — `WalSender`/`WalReceiver` (Prompt4 #58)
- [x] Sync standby support — `replication.role = standby` + sync ACK (3.3.96)
- [x] LogicalReplicator (CDC, pub/sub) — `LogicalDecoder`/`Publication`/`Subscription` (3.3.95)
- [x] Raft consensus layer — `diesel.replication.raft` (leader election, quorum, replicated log)
- [x] PITR via SQL (RECOVERY_TARGET_TIME) — `PitrManager`/`PointInTimeRecovery` (Prompt4 #43)
- [x] Replication slot / lag monitoring — `ReplicationSlotRegistry` (3.3.95)
- [x] Sharding — `CREATE SHARDED TABLE` + `ShardMap` (3.5.83), distributed query planner (3.5.85)
- [x] 2PC — coordinator + persistent log + startup recovery (3.5.86–3.5.87), timeouts/retries/heuristics (3.5.89)
- [ ] Auto-failover tool on top of Raft (Patroni-equivalent)
- [ ] Read replicas (read-only scale-out pool)

### Phase 5: JDBC & Ecosystem (2 months)

- [x] JDBC driver (`java.sql.Driver` implementation) — `drivers/jdbc/diesel-jdbc` (Prompt4 #55, Hibernate-compatible `DatabaseMetaData`)
- [x] Hibernate dialect — verified via `HibernateTest` (Prompt4 #55)
- [ ] jOOQ support
- [ ] Flyway/Liquibase support
- [ ] GUI client (like pgAdmin / H2 web console)
- [ ] Docker image
- [x] K8s liveness/readiness probes — `k8s/dieseldb-probes.yaml` + `/health/live` + `/health/ready` (Prompt4 #46)
- [ ] Documentation: API docs (Javadoc), quickstart, tutorials

### Phase 6: Performance (3 months)

- [x] Cost-based optimizer — `diesel.optimizer`: StatisticsCollector, CostEstimator, join cost model, access paths, PlanCache (3.5.x)
- [x] Materialized views with CBO query rewrite (3.5.57–3.5.62)
- [x] Bitmap indexes + combined bitmap/B-tree CBO plans (3.6.14–3.6.16)
- [x] INCLUDE covering indexes + index-only scans + MVCC VisibilityMap (3.6.17)
- [x] Adaptive runtime optimization: AdaptiveJoinExecutor, RuntimeStatisticsCollector + auto-ANALYZE, persistent PlanFeedback (3.6.5–3.6.7)
- [x] Parallel single-query execution: parallel scan + parallel aggregation + adaptive/partition-aware parallelism with a CBO cost model (3.6.9–3.6.13)
- [x] TPC-C + TPC-H benchmarks with weekly CI regression gate and cross-engine comparison (3.6.19–3.6.21)
- [x] Web admin UI: Next.js dashboard, SQL editor + EXPLAIN visualizer, user/backup/replication admin (3.6.22–3.6.24)
- [x] Row-Level Security (3.5.90–3.5.93), column-level privileges + masking (3.5.95), TDE at rest (3.5.96–3.5.98)
- [ ] Parallel joins / work-stealing beyond scan + aggregation
- [ ] Columnar storage option
- [ ] Connection pooling (PgBouncer-equivalent protocol)

The development plan followed `analytics/prompt4.md` (159 numbered implementation prompts, R3-001..R3-045) — **all prompts are complete**; per-prompt history is tracked in `PROMPT_STATUS.md`.
