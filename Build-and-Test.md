# Build & Test

### Build requirements

- JDK 21+ (LTS)
- Maven 3.9+

### Build commands

```bash
mvn clean                # clean target/
mvn compile              # compile main code
mvn -Pfast test          # run the fast test group (smoke, query, index)
mvn -Pall test           # run the aggregated test suite (all tag groups)
mvn package              # build JAR
mvn install              # install to local Maven repository
```

### Test profiles (14 Surefire profiles)

| Profile | Memory | Threads | Groups |
|---|---|---|---|
| `fast` (default) | 1g | 4 | smoke, query, index |
| `core` | 2g | 4 | query-full, storage |
| `concurrency` | 1g | 1 | concurrency |
| `network` | 1g | 1 | network |
| `perf` | 2g | 1 | perf |
| `large` | 4g | 1 | large |
| `all` | 1g | 2 | smoke, query, index, query-full, storage, concurrency, network |
| `flaky` | — | — | flaky |
| `flaky-jsonl` | — | — | flaky-jsonl |
| `timing-quick` | — | — | timing-quick |
| `storage-csv` | 1g | 2 | storage-csv |
| `storage-tsv` | 1g | 2 | storage-tsv |
| `storage-jsonl` | 1g | 2 | storage-jsonl |
| `storage-avro` | 1g | 2 | storage-avro |

Default `excludedGroups = large,flaky`.

Examples:

```bash
mvn -Pcore test                  # core tests only
mvn -Pconcurrency test          # concurrency tests
mvn -Plarge -Dtest=RecoveryIntegrationTest test  # single large test
mvn -Pstorage-jsonl test        # JSONL storage tests
```

### Test coverage

743 test classes covering:
- SQL layer: CTE (NonRecursiveCteTest, RecursiveCteTest, CteInSubqueryTest, NotMaterializedTest), window functions (AggregateOverTest and friends), set operations (UnionTest, UnionAllTest, SetOperationOrderByTest), joins (LateralJoinTest, CrossApplyTest, OuterApplyTest, MultipleLateralTest), upsert/returning (UpsertBasicTest, InsertReturningTest, UpdateReturningTest, DeleteReturningTest, ReturningWireTest), constraints (FkBasicTest, CheckConstraintTest, CheckDdlTest, CompositeCheckTest), views (ViewSelectTest, UpdatableViewTest, DropViewTest), materialized views (CreateMvTest, ExplainShowsMvTest, MvWithIndexTest), triggers (BeforeInsertTriggerTest, AfterDmlTriggerTest, StatementTriggerTest, MultipleTriggersTest), savepoints (SavepointManagerTest)
- Extended types + functions: JSONB (JsonbContainmentTest, JsonbExtractTest, JsonbIndexTest, JsonbSetTest), ARRAY/ENUM/UUID/INTERVAL (UuidV7Test, EnumTest, IntervalArithmeticTest, ...), INET/BIT (InetTest, BitTest), stored functions (CreateFunctionTest, DropFunctionTest, CallFunctionTest, IndexOnFunctionTest)
- Full-text search: TokenizerTest, StemmerTest, FtsIndexTest (1M documents), FtsDdlTest, MatchQueryTest, Bm25Test, HighlightTest
- Sharding + 2PC: ShardCreateTest, ShardRoutingTest, DistributedSelectTest, DistributedSelectLargeTest, DistributedTxTest, TwoPcCommitTest, TwoPcAbortTest, TwoPcTimeoutTest, CoordinatorRecoveryTest
- Security: RLS (RlsBasicTest, RlsPerCommandTest, RlsPersistenceTest, BypassRlsTest, CombinedWithRlsTest), column privileges + masking (ColumnGrantTest, MaskingTest), TDE (TdeTest, TdePerformanceTest, KmsProviderTest, VaultProviderTest)
- Vectorized + parallel execution: VectorizedSelectTest, VectorizedAggregateTest, VectorizedGroupByTest, SimdTest, RangeSplitTest, ParallelScanTest, ParallelSumTest/CountTest/AvgTest/GroupByTest, AdaptiveTest, PartitionAwareTest, CostModelTest
- Bitmap indexes + visibility map: BitmapCreateTest, WahCompressionTest, NullBitmapTest, BitwiseAndTest/OrTest, BitmapScanExecutorTest, CboBitmapChoiceTest, CombinedIndexTest, IncludeColumnsTest, VisibilityMapTest, VisibilityMapUpdateTest
- Bulk load + COPY: BulkInsertTest, BulkInsertSqlTest, BulkFormatSupportTest, BulkLoadEquivalenceTest, CopyFromTest, CopyToTest, PsqlCopyTest
- DDL: TruncateTableTest, DropIndexTest, CreateSequenceTest, DropSequenceTest, SequenceExpressionTest, AddColumnDefaultBackfillTest, DropColumnCascadeTest, CacheTest, CacheInvalidationTest
- Deadlock prevention: WaitDieTest, WoundWaitTest, NoWaitTest, PolicyBenchmarkTest
- Optimizer & partitioning: 25+ optimizer test classes (incl. AdaptiveJoinExecutorTest, RuntimeStatsTest, PlanFeedbackTest) + 7 partition test classes
- Replication + Raft: 16 test classes (WalSender, WalReceiver, ReplicationSlot, StreamingReplTest, RaftQuorumTest, RaftElectionTest, ...)
- Recovery (ARIES + PITR): 13 classes (RecoveryIntegration, RecoveryManager, RecoveryPerformance, Analysis, Redo, UndoPhase, Idempotency, PointInTimeRecovery, ...)
- AVRO storage: 33 classes (AvroBackupManager, AvroBatchOperator, AvroBlockManager, AvroBloomFilter, AvroCompression, AvroIntegrityChecker, AvroPrimaryKeyIndex, AvroQueryExecutor, ...)
- JSONL storage: 18 classes (JsonlAppendMode, JsonlBlock, JsonlCompression, JsonlIndex, JsonlLazyLoad, JsonlNested, JsonlNullSemantics, JsonlParallelLoad, ...)
- WAL: 9 classes (WALManager, WALWriter, WALWriterThroughput, WALBackpressure, WALEntry, WALFindSegmentIsLogN, ...)
- Lock/Deadlock: LockCompatibility, LockManager, LockRelease, LockTimeout, ChainDeadlock, DeadlockOverhead, WaitForGraph
- MVCC: MvccDelete, MvccUpdate, CompactWithLargeRowVersions, TupleVisibility, TxStatusTracker, IsolationSemantics, CopyOnWriteIsolation, SerializationConflict, ConcurrentConflict, ConflictDetectorCartesianBenchmark
- Online ALTER: AlterDualWrite, AlterLock, AlterProgress, AlterRollback, OnlineAlter, CopyAlgorithm, InplaceTest
- Audit: 4 classes (Audit, AuditAsync, AuditRetention, AvroAuditLogger)
- Page/Buffer: Page, PageManager, PageManagerCrash, PageManagerThroughput, EvictionUnderPinnedHead, BufferPool, BufferPoolFlusher, BufferPoolHitRate, BufferPoolStress, DirtyPageTrackingIsOD, CatalogLookupIsO1
- Observability: 11 classes (MetricsRegistry, PrometheusExporter, MetricsHttpServer, HealthCheck, LivenessCheck, ReadinessCheck, AdminApi/Dashboard/SchemaViewer, SqlEditor, ExplainVisualizer)
- Network/security: TlsConnection, Mtls, Sni, SniSelector, CipherAudit, SocketTimeout, ServerConnectionLimit, GracefulShutdown, LibpqHandshake, ScramSha256, Auth, Rbac, Grant, TenantDdl, VirtualThreadConcurrencyTest, VirtualThreadMemoryTest
- Benchmarks: TpcCTest, AcidIsolationTest, DurabilityTest, TpcHCorrectnessTest, TpcHLatencyTest, DataGenTest (+ opt-in TpcExternalComparisonTest)
- Checksum: 6 classes; Logging: 8 classes; Backup: 4 classes (PhysicalBackupRestore, IncrementalBackup, BackupScheduler, PitrManager)
- Drivers: cross-driver integration tests (JdbcTest, HibernateTest, NodeTest, PythonTest, GoTest, RustTest, LibpqTestServer)
