# Architecture

```mermaid
flowchart TB
    subgraph Client["Client layer"]
        Cli["CliRepl (REPL)"]
        DbClient["DatabaseClient<br/>binary v2 wire protocol"]
    end

    subgraph Server["Server layer"]
        DbServer["DatabaseServer<br/>port 3306, pool 100"]
        Legacy["LegacyProtocolAdapter<br/>port 5440 (DEPRECATED)"]
        Libpq["LibpqServer<br/>port 5432 (SCRAM-SHA-256)"]
        Auth["Authenticator + RBAC"]
        Audit["AuditLogger (async)"]
    end

    subgraph Drivers["Drivers (separate modules)"]
        JDBC["diesel-jdbc<br/>(Hibernate-compatible)"]
        Py["diesel-python (psycopg2)"]
        Node["diesel-node (pg)"]
        Go["diesel-go (database/sql)"]
        Rust["diesel-rs (tokio-postgres)"]
    end

    subgraph SQLLayer["SQL Layer"]
        Cte["CTE engine<br/>CteRegistry, RecursiveCteIterator,<br/>MaterializationHint"]
        Window["Window functions<br/>ROW_NUMBER / RANK / LAG / LEAD,<br/>frames + AggregateOver"]
        SetOp["Set operations<br/>UNION / INTERSECT / EXCEPT<br/>+ precedence"]
        Views["Views + Materialized Views<br/>ViewExpander, DML rewrite,<br/>CheckOption, Refresh policies"]
        Triggers["Triggers<br/>BEFORE/AFTER row,<br/>FOR EACH STATEMENT"]
        Constraints["Constraints<br/>FK + CASCADE, CHECK,<br/>NOT NULL, DEFAULT"]
        Partition["Partitioning<br/>Range / List / Hash,<br/>Pruner, Exchange, Subpartition"]
        FTS["Full-text search<br/>InvertedIndex, MATCH/AGAINST,<br/>BM25, snippet(), GIN"]
    end

    subgraph Optimizer["Query Optimizer"]
        Adaptive["QueryOptimizer (adaptive)<br/>+ QueryCache (AST)"]
        CBO["Cost-Based Optimizer<br/>CostEstimator, JoinCostModel,<br/>JoinOrderEnumerator, PredicatePushDown,<br/>SubqueryUnnester"]
        Stats["StatisticsCollector<br/>+ Histograms (ANALYZE TABLE)"]
        Runtime["RuntimeStats + PlanFeedback<br/>(auto-ANALYZE, cardinality<br/>corrections, ParallelCostModel)"]
        PlanCache["PlanCache (LRU)"]
        Profiler["QueryProfiler (JMX)"]
    end

    subgraph Executor["Executor"]
        Select["SelectQuery executor<br/>(joins, subqueries, window<br/>+ set-operation plumbing)"]
        JoinExec["Join executors<br/>FullOuterJoin, LateralJoin,<br/>CrossApply, OuterApply,<br/>AdaptiveJoin (hash/loop switch)"]
        AvroExec["AvroQueryExecutor"]
        Agg["AggregateFunctions (SIMD)"]
        VecExec["Vectorized executor<br/>Batch + SIMD filter/project/<br/>aggregate/group-by"]
        ParExec["Parallel executor<br/>RangeSplitter, ParallelScanExecutor,<br/>GatherNode, parallel aggregation"]
        BitmapExec["BitmapScanExecutor<br/>+ IndexOnlyScanExecutor"]
    end

    subgraph Storage["Storage"]
        Factory["StorageFactory"]
        Backends["5 backends:<br/>InMemory / CSV / TSV / JSONL / AVRO"]
        Page["Page-based layer:<br/>Page + BufferPool (LRU, O_DIRECT)<br/>+ SlottedPageLayout + Defrag<br/>+ PageManager + CheckpointManager"]
        Catalog["CatalogTable (multi-page, page 0)"]
    end

    subgraph Tx["Transaction"]
        Transaction["Transaction + UndoLog"]
        TxTracker["TxStatusTracker"]
        TupleVis["TupleVisibility (MVCC)"]
        Conflict["ConflictDetector (SSI)"]
    end

    subgraph Concurrency["Concurrency"]
        LockMgr["LockManager (IS/IX/S/X/SIX)"]
        Deadlock["DeadlockDetector + WaitForGraph"]
        Savepoint["SavepointManager"]
    end

    subgraph WAL["WAL + ARIES"]
        WALMgr["WALManager (segmented)"]
        AsyncWriter["AsyncWALWriter + GroupCommitCoordinator"]
        ARIES["ARIESAlgorithm<br/>(Analysis → Redo → Undo)"]
    end

    subgraph Replication["Replication & HA"]
        WalSender["WalSender (master :5433)"]
        WalReceiver["WalReceiver (standby)"]
        Slots["ReplicationSlotRegistry"]
        Sync["Sync standby ACK"]
        Logical["LogicalDecoder + Publication/Subscription"]
        Raft["Raft consensus<br/>RaftNode / RaftLog / RaftState<br/>leader election + quorum"]
        Sharding["Sharding + 2PC<br/>ShardMap, DistributedQueryPlanner,<br/>TwoPhaseCommitCoordinator"]
        Pitr["PitrManager (PITR)"]
    end

    subgraph Checksum["Checksum"]
        CRC32C["CRC32C (hw-accelerated)"]
        CkPage["ChecksummedPage + PageValidator"]
        Scrubber["PageScrubber (background)"]
        CkStrategy["CheckpointStrategy (sharp/fuzzy)"]
    end

    subgraph Observability["Observability"]
        Metrics["MetricsRegistry<br/>(LongAdder + p50/p95/p99 histograms)"]
        Prom["PrometheusExporter<br/>/metrics on :9090"]
        Health["HealthCheck<br/>/health /live /ready"]
    end

    subgraph Security["Security"]
        RBAC["Privilege (8 actions)<br/>+ column-level GRANT/REVOKE + masking"]
        Rls["Row-Level Security<br/>CREATE POLICY, BYPASSRLS,<br/>current_tenant()"]
        Users["User + Role + TenantStore"]
        TLS["TLS 1.3/1.2 + mTLS + SNI"]
        TDE["TDE at rest<br/>AES-256-GCM pages + WAL segments,<br/>file/KMS/Vault keys, rotation"]
    end

    Client --> Server
    Drivers --> Libpq
    Server --> SQLLayer
    SQLLayer --> Optimizer
    Optimizer --> Executor
    Executor --> Storage
    Executor --> Tx
    Storage --> Page
    Storage --> Catalog
    Tx --> Concurrency
    Tx --> WAL
    Server --> Security
    Server --> Observability
    WAL --> Replication
    WAL --> Checksum
    Replication --> Pitr
    Checksum --> Page
```

### Main packages

| Package | .java files | Role |
|---|---|---|
| `diesel` (root) | 178 | Engine core: `Database`, `QueryParser`, `SelectQuery`, index classes, `Table`, `LibpqServer`, `DatabaseServer`, `DatabaseClient`, `CliRepl`, `VacuumManager`, query objects (`TruncateTableQuery`, `BulkInsertQuery`, `CopyQuery`, `CreateSequenceQuery`, `CreateFtsIndexQuery`, `CreateBitmapIndexQuery`, `CreateGinIndexQuery`, `CreateShardedTableQuery`, ...) |
| `diesel.optimizer` | 27 | Cost-based optimizer: `StatisticsCollector`, `CostEstimator`, `JoinCostModel`, `JoinOrderEnumerator`, `PredicatePushDown`, `SubqueryUnnester`, access paths, `PlanCache`, `AdaptiveJoinExecutor`, `RuntimeStatisticsCollector` + `PlanFeedback`, `ParallelCostModel`, `BitmapScanCostModel` |
| `diesel.executor` | 23 | Vectorized + parallel execution: columnar `Batch` + typed columns, `SimdAccelerator`, `VectorizedScan`/`Filter`/`Project`/`Expression`/`Aggregate`/`GroupBy`, `RowBatchAdapter`, `RangeSplitter`/`ParallelScanExecutor`/`GatherNode`, `ParallelAggregationExecutor`/`PartialAggregate`/`AggregateMerger`, `AdaptiveParallelismDecider`, `PartitionAwareParallelScan` |
| `diesel.cte` | 5 | CTE engine: `CommonTableExpression`, `CteRegistry`, `RecursiveCteIterator`, `RecursiveCteTerminator`, `MaterializationHint` |
| `diesel.window` | 15 | Window functions: ranking (`RowNumber`, `Rank`, `DenseRank`, `Ntile`), navigation (`Lag`, `Lead`, `FirstValue`, `LastValue`, `NthValue`), `AggregateOverFunction`, frame evaluation |
| `diesel.setop` | 10 | `UNION`/`INTERSECT`/`EXCEPT`: query objects, streaming `SetOperationExecutor`, precedence, parser |
| `diesel.join` | 4 | `FullOuterJoinExecutor`, `LateralJoinExecutor`, `CrossApplyExecutor`, `OuterApplyExecutor` |
| `diesel.constraint` | 22 | `ForeignKeyConstraint`, `CheckConstraint`, `NotNullConstraint`, `CascadeExecutor`, `ValidateConstraintQuery`, `DropConstraintQuery`, `DependencyChecker` |
| `diesel.view` | 14 | `CreateViewQuery`, `ViewRegistry`, `ViewExpander`, `ViewDmlRewriter`, `UpdatableViewChecker`, `CheckOptionValidator`, `ViewDependencyChecker` |
| `diesel.materializedview` | 10 | `CreateMaterializedViewQuery`, `MaterializedViewManager`/`Refresher`/`RefreshScheduler`/`DeltaJournal`, CBO `QueryRewriter`, `RefreshPolicy` |
| `diesel.trigger` | 8 | `Trigger`, `TriggerManager`, `TriggerExecutor` (BEFORE/AFTER row + statement), `CreateTriggerQuery`, `DropTriggerQuery` |
| `diesel.partition` | 8 | `PartitionManager`, `RangePartition`, `ListPartition`, `HashPartition`, `PartitionPruner`, `PartitionExchange`, subpartitioning |
| `diesel.fts` | 13 | Full-text search: `Tokenizer`, `Stemmer` (Porter2 EN / Snowball RU), `StopWords`, `TsVector`/`TsQuery`/`TsQueryParser`, `InvertedIndex`, `FullTextIndex`, `Bm25Calculator`/`RelevanceScorer`, `Highlighter`, `FtsPredicate` |
| `diesel.jsonb` | 5 | JSONB: `JsonbSql` (operator evaluation), `JsonbPredicate`, `JsonbProjection`, `JsonbGinIndex`, `JsonbSetExpression` |
| `diesel.types` | 11 | Extended types: `JsonbType`/`JsonbValue`, `ArrayType`, `EnumType`, `IntervalType`, `UuidType`, `InetType`/`CidrType`, `BitType`/`BitVaryingType`, `TypeOperatorSql` |
| `diesel.function` | 15 | Stored functions: `FunctionRegistry` (overloads), `CreateFunctionQuery`/`DropFunctionQuery`, `FunctionVolatility`, `FunctionInliningRewriter`, `TableReturningFunction`, named/default args |
| `diesel.expression` | 15 | Expression engine: `FunctionExpression` (incl. `NEXTVAL`), `ExpressionParser`, `EXCLUDED.col` references, evaluators |
| `diesel.index` | 7 | Index contracts + bitmap scan: `CoveringIndex`, `IndexOnlyScanExecutor`, `BitmapIndex`, `BitmapOperations`, `BitmapScanExecutor`, `CompressedBitmap`, `WahCompressor` |
| `diesel.mvcc` | 1 | `VisibilityMap` — per-table committed-page fast path for MVCC visibility |
| `diesel.sequence` | 3 | Standalone sequences: `Sequence`, `SequenceCache`, `SequenceFunctionSelectQuery` |
| `diesel.sharding` | 14 | Sharding: `ShardMap`/`ShardRouter`/`ShardPlacement`, `DistributedQueryPlanner`/`DistributedJoinPlanner`/`DistributedAggregate`, `BroadcastJoinExecutor`, `ColocatedJoinChecker`, `ResultMerger` |
| `diesel.tx` | 10 | Two-phase commit: `TwoPhaseCommitCoordinator`, `CoordinatorLog`/`CoordinatorState`, `ParticipantVote`/`TransactionParticipant`, `TwoPcTimeoutManager`, heuristic resolution |
| `diesel.bulk` | 13 | Bulk loading: `BulkLoader`/`BulkInsertQuery`/`BulkStatusQuery`, `BulkBatchCommitter`/`BulkErrorHandler`/`BulkProgressReporter`, CSV/JSONL/AVRO readers, `CopyFromExecutor`/`CopyToExecutor`/`CopyOptions` |
| `diesel.cache` | 4 | SELECT result cache: `QueryResultCache`, `CacheKey`, `CachedResult`, `CacheInvalidator` |
| `diesel.array` | 2 | SQL `ARRAY`: `ArraySql` (operators), `ArrayGinIndex` |
| `diesel.benchmarks` | 16 | TPC benchmarks: TPC-C (`TpcCWorkload`, ACID checker, tpmC), TPC-H (22 queries, SF=1 streaming generator, reference verifier), `BenchmarkMetrics`/`BenchmarkReportGenerator` |
| `diesel.storage` | 143 | `StorageFactory`, `RowStorage` interface, all 5 backends, `CompressionFactory` |
| `diesel.storage.avro` | 58 | AVRO subsystem: `AvroRowStorage`, `AvroBackupManager`, `AvroRecoveryManager`, `AvroBloomFilter`, `SchemaEvolutionManager`, `AvroTypeMapper` (UUID/ARRAY/ENUM/MAP), etc. |
| `diesel.storage.page` | 32 | Page-based: `Page`, `BufferPool`, `PageManager`, `SlottedPageLayout`, `CatalogTable` (multi-page), `PageScrubber`, `AdaptiveFlushStrategy`, `AtomicFileWriter`, `O_DIRECT_BufferPool`, JMX MBeans |
| `diesel.storage.json` | 15 | Streaming JSON (library-neutral): `JsonStreamParser`, Jackson/Gson adapters |
| `diesel.storage.tablespace` | 3 | `Tablespace` + `TablespaceFile` + `TablespaceRegistry` (in development) |
| `diesel.net` | 53 | `WireProtocol`, `MessageType`, TLS handlers, compression handshake — `net.messages` 37 (wire v2 message+codec pairs, 21 message types), `net.libpq` 4 (libpq protocol, `ScramSha256`) |
| `diesel.security` | 57 | RBAC (`Privilege`, `User`, `Role`, `TenantStore`), `Authenticator`, `AuditLogger`; `security.rls` 8 (policies, `RlsApplier`, `BypassRlsChecker`), `security.column` 8 (column grants, masking policies), `security.tde` 17 (`TdeCipher`, KMS/Vault providers, `KeyRotationManager`, `WalCipher`) |
| `diesel.wal` | 20 | `WALManager`, `WALSegment`, `AsyncWALWriter`, `GroupCommitCoordinator`, `WALArchiver` |
| `diesel.recovery` | 20 | ARIES: `ARIESAlgorithm`, `AnalysisPhase`, `RedoPhase`, `UndoPhase`, `SharpCheckpoint`/`FuzzyCheckpoint`, `CheckpointStrategy`, `PointInTimeRecovery`/`PitrManager` |
| `diesel.concurrency` | 22 | `LockManager`, `DeadlockDetector`, `WaitForGraph`, `ConflictDetector`, `SavepointManager`, deadlock-prevention policies (wait-die / wound-wait / no-wait) |
| `diesel.backup` | 14 | `DieselBackup`, `PhysicalBackup`, `IncrementalBackup`, `BackupScheduler` (cron), `LogicalDump` (in development), `BackupManifest` |
| `diesel.replication` | 32 | `WalSender`/`WalReceiver`, `ReplicationSlot`/`ReplicationSlotRegistry`, `HotStandbyHandler`, `LogicalDecoder`/`Publication`/`Subscription`/`StreamingApplier` + **`replication.raft` 16 classes** (`RaftNode`, `RaftLog`, `RaftState`, `RaftNetwork`, election, messages) |
| `diesel.observability` | 15 | `MetricsRegistry` (lock-free `Counter`/`Gauge`/`Histogram`), `PrometheusExporter`, `MetricsHttpServer`, `HealthCheck`/`LivenessCheck`/`ReadinessCheck`, `HealthJson`, `AdminApi`/`AdminApiHandler` (web admin UI JSON API), `PlanNode` (EXPLAIN tree), `TraceStore` |
| `diesel.checksum` | 3 | `CRC32C` (hardware-accelerated), `ChecksummedPage`, `PageValidator` |
| `diesel.schema` | 5 | `SchemaVersion`, `SchemaVersionRegistry`, `AlterAlgorithm`, `AlterLockMode` |
| `diesel.logging` | 5 | Structured logging support |

**Totals: 842 main classes + 743 test classes ≈ 276,000 lines of code** (≈160K main + ≈116K test). Additionally: 5 separate driver modules in `drivers/` (JDBC, Python, Node.js, Go, Rust) and a Next.js admin UI in `admin-ui/`.
