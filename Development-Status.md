# Development Status

DieselDB is in active development toward a v4.0.0 stable release. The prompt4 production-readiness roadmap (159 prompts, R3-001..R3-045) is **fully implemented**: the core engine subsystems, the extended SQL layer (JSONB, FTS, stored functions, sharding/2PC, RLS, TDE) and the performance layer (vectorized/parallel execution, bitmap indexes, TPC benchmarks) are implemented and tested. Remaining work is concentrated on the remaining SQL-standard gaps (EXISTS/CASE/CAST parsing), additional data types and distributed-operations polish.

### ✅ Production-Implemented Subsystems

| Subsystem | Status | Test Coverage |
|---|---|---|
| **Page-based storage** (`diesel.storage.page`, 32 classes) | ✅ Implemented | PageTest, PageManagerTest, PageManagerCrashTest, PageManagerThroughputTest, BufferPoolTest, BufferPoolFlusherTest, BufferPoolHitRateTest, BufferPoolStressTest, DefragTest, EvictionUnderPinnedHeadTest, DirtyPageTrackingIsODTest, CatalogLookupIsO1Test |
| **WAL** (`diesel.wal`, 20 classes) | ✅ Implemented | 9+ test classes including throughput, backpressure, segment rotation, async writer, group commit, DML payload |
| **ARIES Recovery + PITR** (`diesel.recovery`, 20 classes) | ✅ Implemented | RecoveryIntegrationTest, RecoveryManagerTest, RecoveryWithLongTransactionTest, RecoveryPerformanceTest, AnalysisTest, RedoTest, UndoPhaseTest, IdempotencyTest, CheckpointIntegrationTest, WALCrashRecoveryTest, PointInTimeRecoveryTest, PitrManagerTest |
| **Concurrency** (`diesel.concurrency`, 22 classes) | ✅ Implemented | LockCompatibilityTest, LockManagerTest, LockReleaseTest, LockTimeoutTest, ChainDeadlockTest, DeadlockOverheadTest, WaitForGraphTest, SerializationConflictTest, SavepointManagerTest, WaitDieTest, WoundWaitTest, NoWaitTest |
| **Online ALTER** (`AlterTableCopyAlgorithm`, `DualWriteCoordinator`) | ✅ Implemented | AlterDualWriteTest, AlterLockTest, AlterProgressTest, AlterRollbackTest, OnlineAlterTest, CopyAlgorithmTest, InplaceTest |
| **Network protocol v2 + libpq** (`diesel.net`, 53 classes) | ✅ Implemented | TlsConnectionTest, MtlsTest, SniTest, SniSelectorTest, CipherAuditTest, SocketTimeoutTest, ServerConnectionLimitTest, GracefulShutdownTest, LibpqHandshakeTest, ScramSha256Test |
| **RBAC + Auth** (`diesel.security`, 57 classes incl. rls/column/tde) | ✅ Implemented | AuthTest, DefaultAdminTest, ResetAdminTest, UserStoreTest, RbacTest, RbacDdlTest, GrantTest, TenantDdlTest, PasswordHasherTest, AuthHandshakeTest, RlsPolicyTest, ColumnGrantTest, MaskingTest, TdeCipherTest |
| **Audit log** (`diesel.security.AuditLogger`) | ✅ Implemented | AuditTest, AuditAsyncTest, AuditRetentionTest, AvroAuditLoggerTest |
| **Schema versioning** (`diesel.schema`, 5 classes) | ✅ Implemented | SchemaVersionTest, SchemaEvolutionTest, SchemaConflictResolverTest |
| **Adaptive + Cost-based optimizer** (`diesel.optimizer`, 27 classes) | ✅ Implemented | 25+ test classes (CostEstimator, JoinCostModel, StatisticsCollector, PlanCache, PartitionPruner, AdaptiveJoinExecutorTest, RuntimeStatsTest, PlanFeedbackTest, ...) |
| **Vectorized execution** (`diesel.executor`) | ✅ Implemented | VectorizedSelectTest, VectorizedAggregateTest, VectorizedGroupByTest, RowBatchAdapterTest, ModeSwitchTest, SimdTest |
| **Parallel query execution** (`diesel.executor.parallel`) | ✅ Implemented | RangeSplitTest, GatherNodeTest, ParallelScanTest, ParallelSumTest, ParallelCountTest, ParallelAvgTest, ParallelGroupByTest, AdaptiveTest, PartitionAwareTest, CostModelTest |
| **Bitmap indexes** (`diesel.index.bitmap` + CBO) | ✅ Implemented | BitmapCreateTest, WahCompressionTest, NullBitmapTest, BitwiseAndTest, BitwiseOrTest, BitmapScanExecutorTest, CboBitmapChoiceTest, CboBtreeChoiceTest, CombinedIndexTest |
| **Full-text search** (`diesel.fts`, 13 classes) | ✅ Implemented (SQL integrated) | TokenizerTest, StemmerTest, StopWordsTest, TsVectorTest, FtsIndexTest (1M docs), FtsDdlTest, MatchQueryTest, Bm25Test, HighlightTest |
| **JSONB** (`diesel.jsonb` + `diesel.types`) | ✅ Implemented | JsonbOperatorsTest, JsonbGinTest, JsonbSetTest |
| **Extended types** (`diesel.types`, `diesel.array`) | ✅ Implemented | UuidV7Test, EnumTypeTest, IntervalTest, InetTest, BitTest, ArraySqlTest |
| **Stored functions** (`diesel.function`) | ✅ Implemented | CreateFunctionTest, DropFunctionTest, CallFunctionTest, IndexOnFunctionTest, FunctionPersistenceTest |
| **Sharding + 2PC** (`diesel.sharding` + `diesel.tx`) | ✅ Implemented | ShardCreateTest, ShardRoutingTest, DistributedSelectTest, DistributedTxTest, TwoPcCommitTest, TwoPcTimeoutTest, CoordinatorRecoveryTest |
| **Row-Level Security + column privileges** (`diesel.security.rls`, `diesel.security.column`) | ✅ Implemented | RlsBasicTest, RlsPerCommandTest, RlsPersistenceTest, BypassRlsTest, ColumnGrantTest, MaskingTest |
| **TDE at rest** (`diesel.security.tde`) | ✅ Implemented | TdeTest, TdePerformanceTest, KmsProviderTest, VaultProviderTest |
| **Bulk load + COPY** (`diesel.bulk`) | ✅ Implemented | BulkInsertTest, BulkFormatSupportTest, BulkLoadEquivalenceTest, CopyFromTest, CopyToTest, PsqlCopyTest |
| **Sequences** (`diesel.sequence`) | ✅ Implemented | CreateSequenceTest, DropSequenceTest, SequenceExpressionTest |
| **Result cache** (`diesel.cache`) | ✅ Implemented | CacheTest, CacheInvalidationTest, ExplainShowsCacheTest |
| **CTE** (`diesel.cte`) | ✅ Implemented | NonRecursiveCteTest, RecursiveCteTest, CteInSubqueryTest, NotMaterializedTest |
| **Window functions** (`diesel.window`) | ✅ Implemented | AggregateOverTest, navigation/frame tests |
| **Set operations** (`diesel.setop`) | ✅ Implemented | UnionTest, UnionAllTest, SetOperationOrderByTest |
| **Advanced joins** (`diesel.join`) | ✅ Implemented | LateralJoinTest, CrossApplyTest, OuterApplyTest, MultipleLateralTest |
| **Constraints** (`diesel.constraint`) | ✅ Implemented | FkBasicTest, CheckConstraintTest, CheckDdlTest, CompositeCheckTest |
| **Views** (`diesel.view`) | ✅ Implemented | ViewSelectTest, UpdatableViewTest, CheckOptionTest, DropViewTest |
| **Materialized views** (`diesel.materializedview`) | ✅ Implemented | CreateMvTest, ExplainShowsMvTest, MvWithIndexTest |
| **Triggers** (`diesel.trigger`) | ✅ Implemented | BeforeInsertTriggerTest, AfterDmlTriggerTest, StatementTriggerTest, MultipleTriggersTest |
| **Partitioning** (`diesel.partition`) | ✅ Implemented | 7 test classes (pruning, exchange, subpartition) |
| **10 index types** | ✅ Implemented | BTreeClusteredIndexBulkLoadTest, BTreeIndexBulkLoadTest, CompositeIndexTest, CoveringIndexTest, ParallelIndexScanTest, IncludeColumnsTest, VisibilityMapTest, BitmapCreateTest, WahCompressionTest |
| **MVCC** (`Transaction`, `TxStatusTracker`, `TupleVisibility`) | ✅ Implemented | MvccDeleteTest, MvccUpdateTest, TupleVisibilityTest, TxStatusTrackerTest, IsolationSemanticsTest, CopyOnWriteIsolationTest, SerializationConflictTest |
| **Avro storage subsystem** (58 classes) | ✅ Implemented | 33 Avro-specific test classes |
| **JSONL storage** (streaming + block + delta) | ✅ Implemented | 18 JSONL-specific test classes |
| **Replication & HA** (`diesel.replication`, 32 classes incl. Raft) | ✅ Implemented | WalSenderTest, WalReceiverTest, ReplicationSlotTest, ReplicationSlotRegistryTest, HotStandbyHandlerTest, SyncReplicationTest, LogicalDecoderTest, StreamingApplierTest, RaftQuorumTest, RaftElectionTest |
| **PITR** (`PitrManager`, `PointInTimeRecovery`) | ✅ Implemented | PointInTimeRecoveryTest, PitrManagerTest |
| **Incremental backup + scheduler** | ✅ Implemented | IncrementalBackupTest, BackupSchedulerTest |
| **Checksummed pages** (`diesel.checksum`) | ✅ Implemented | ChecksummedPageTest, Crc32cTest, PageValidatorTest |
| **Observability** (`diesel.observability`, 15 classes) | ✅ Implemented | MetricsRegistryTest, PrometheusExporterTest, MetricsHttpServerTest, HealthCheckTest, LivenessCheckTest, ReadinessCheckTest, DashboardTest, SqlEditorTest |
| **Full-text search foundation** (`diesel.fts`) | ✅ Implemented (SQL integrated — see FTS row above) | TokenizerTest, StemmerTest, StopWordsTest, TsVectorTest |
| **Drivers** (5 modules in `drivers/`) | ✅ Implemented | JdbcTest, HibernateTest, NodeTest, PythonTest, GoTest, RustTest, LibpqTestServer |
| **9 JMX MBeans** | ✅ Implemented | production-grade observability |

### 🚧 In Active Development (planned for v4.0.0)

| Area | Current State | Roadmap |
|---|---|---|
| **`LogicalDump` / `LogicalRestore`** | Currently stubs (write only header / read file) | [Phase 1](Roadmap) |
| **`TablespaceRegistry` multi-tablespace** | Currently stub | [Phase 1](Roadmap) |
| **`PhysicalBackup.triggerCheckpoint()`** | Currently simplified (placeholder LSN) | [Phase 1](Roadmap) |
| **`TupleVisibility` proper semantics** | RC/RR/S currently treated the same — polishing planned | [Phase 1](Roadmap) |
| **Default isolation level** | Currently `READ_UNCOMMITTED` — change to `READ_COMMITTED` planned | [Phase 1](Roadmap) |
| **`executeBatch` race condition** | Documented bug for parallel INSERTs to same table | [Phase 1](Roadmap) |
| **`LegacyProtocolAdapter` (port 5440)** | Deprecated, scheduled for removal | [Phase 1](Roadmap) |
| **`--password` in process list** | CLI password visible via `ps`; interactive prompt via `System.console().readPassword()` (no echo) is supported, but env/file/stdin inputs are not | [Phase 1](Roadmap) |
| **Logical replication auto-failover** | Physical streaming + sync standby + slots + logical decoder + Raft consensus + sharding/2PC implemented; Patroni-equivalent auto-failover tool not yet wired | [Phase 4](Roadmap) |
| **Connection pooling** | Not implemented (server-side PgBouncer-equivalent) | [Phase 6](Roadmap) |
| **Parallel single-query execution beyond scan/aggregation** | Parallel scan/aggregation + adaptive/partition-aware parallelism shipped; parallel joins and work-stealing not yet | [Phase 6](Roadmap) |
| **BLOB / CLOB / BINARY / TEXT / VARCHAR / DECIMAL(p,s) / NUMERIC / TIMESTAMP / TIME / MAP / geo column types** | Not in `resolveColumnJavaType` switch (AVRO storage maps UUID/ARRAY/ENUM at storage level; JSONB/ARRAY/ENUM/UUID/INTERVAL/INET/BIT are SQL-level implemented) | [Phase 3](Roadmap) |
| **`EXISTS` / `ANY` / `ALL` / `SOME` / `BETWEEN` / `CASE` / `CAST` / regex operators / `STDDEV` / `VARIANCE` / `GROUP_CONCAT` / `COUNT(DISTINCT x)`** | Not parsed (verified against the live server) | [Phase 2](Roadmap) |

For a comprehensive list with workarounds for current limitations, see [`KNOWN_LIMITATIONS.md`](https://github.com/Reider85/dieseldb/blob/main/KNOWN_LIMITATIONS.md).

### Documentation note

The `examples/avro-examples.sql` file demonstrates SQL features planned for future versions. Some statements (e.g., `VARCHAR(100)`, `DECIMAL(10,2)`, `TIMESTAMP`, `MAP(STRING, STRING)`, `STORED AS AVRO`) are not yet parsed by the current SQL parser and will be added in Phase 2 (SQL Standard) and Phase 3 (Data Types).
