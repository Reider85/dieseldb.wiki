# Project Structure

```
dieseldb/
├── diesel/                          # Main source root (842 classes)
│   ├── Database.java                # 3545 LoC — engine entry point
│   ├── DieselDatabase.java          # public facade
│   ├── DatabaseServer.java          # TCP server (port 3306)
│   ├── DatabaseClient.java          # binary v2 client
│   ├── CliRepl.java                 # interactive REPL
│   ├── QueryParser.java             # SQL parser (30+ strategies, incl. CTE/windows/setops/ON CONFLICT/RETURNING/MATCH/JSONB)
│   ├── SqlLexer.java                # tokenizer
│   ├── SqlKeywords.java             # keyword set
│   ├── SelectQuery.java             # SELECT executor
│   ├── SubqueryParser.java          # subquery parser
│   ├── QueryOptimizer.java          # adaptive optimizer
│   ├── QueryCache.java              # AST cache
│   ├── QueryProfiler.java           # JMX MBean, slow log
│   ├── AggregateFunctions.java      # SIMD-vectorized
│   ├── Transaction.java             # MVCC + UndoLog
│   ├── TupleVisibility.java         # MVCC visibility per isolation
│   ├── RowVersionMeta.java          # xmin/xmax/commandId
│   ├── BTreeIndex.java              # 820 LoC
│   ├── BTreeClusteredIndex.java
│   ├── CompositeBTreeIndex.java
│   ├── CoveringBTreeIndex.java
│   ├── HashIndex.java
│   ├── UniqueIndex.java
│   ├── BloomFilter.java
│   ├── BitmapIndexAdapter.java      # bitmap index bridge
│   ├── CreateBitmapIndexQuery.java  # CREATE BITMAP INDEX
│   ├── CreateFtsIndexQuery.java     # CREATE FTS INDEX
│   ├── CreateGinIndexQuery.java     # GIN (JSONB/ARRAY)
│   ├── TruncateTableQuery.java      # TRUNCATE TABLE
│   ├── BulkInsertQuery.java / BulkLoader.java  # BULK INSERT FROM
│   ├── CopyQuery.java               # COPY FROM/TO
│   ├── CreateSequenceQuery.java / SequenceManager.java  # sequences
│   ├── AlterTableCopyAlgorithm.java # online ALTER
│   ├── DualWriteCoordinator.java    # write journal
│   ├── LegacyProtocolAdapter.java   # deprecated port 5440
│   ├── LibpqServer.java             # libpq v3 wire protocol (port 5432)
│   ├── CreateSubscriptionQuery.java # CREATE SUBSCRIPTION (logical CDC)
│   ├── RecoveryManager.java         # ARIES entry point
│   ├── VacuumManager.java           # dead-row GC (JMX)
│   ├── optimizer/                   # 27 files — cost-based optimizer + adaptive feedback
│   ├── executor/                    # 23 files — vectorized Batch/SIMD + parallel scan/aggregation
│   ├── cte/                         # 5 files — CTE engine
│   ├── window/                      # 15 files — window functions
│   ├── setop/                       # 10 files — UNION/INTERSECT/EXCEPT
│   ├── join/                        # 4 files — FULL OUTER / LATERAL / APPLY executors
│   ├── constraint/                  # 22 files — FK / CHECK / NOT NULL / DEFAULT
│   ├── view/                        # 14 files — views
│   ├── materializedview/            # 10 files — materialized views
│   ├── trigger/                     # 8 files — triggers
│   ├── partition/                   # 8 files — partitioning
│   ├── fts/                         # 13 files — full-text search (inverted index, BM25, snippet)
│   ├── jsonb/                       # 5 files — JSONB operators + GIN
│   ├── types/                       # 11 files — JSONB/ARRAY/ENUM/UUID/INTERVAL/INET/BIT
│   ├── function/                    # 15 files — SQL stored functions
│   ├── expression/                  # 15 files — expression engine
│   ├── index/                       # 7 files — index contracts, bitmap executors, IndexOnlyScanExecutor
│   ├── mvcc/                        # 1 file — VisibilityMap
│   ├── sequence/                    # 3 files — sequences
│   ├── sharding/                    # 14 files — ShardMap, distributed planner, distributed joins
│   ├── tx/                          # 10 files — two-phase commit coordinator + recovery
│   ├── bulk/                        # 13 files — BULK INSERT / COPY readers and executors
│   ├── cache/                       # 4 files — SELECT result cache
│   ├── array/                       # 2 files — SQL ARRAY operators + GIN
│   ├── benchmarks/                  # 16 files — TPC-C + TPC-H + metrics/reports
│   ├── storage/                     # 143 files
│   │   ├── RowStorage.java          # interface
│   │   ├── StorageFactory.java      # switch by type
│   │   ├── avro/                    # 58 files (AvroPrimaryKeyIndex 860 LoC, AvroBackupManager 647 LoC, ...)
│   │   ├── page/                    # 32 files (Page, BufferPool, PageManager, SlottedPageLayout, CatalogTable, PageScrubber, O_DIRECT_*, JMX MBeans)
│   │   ├── json/                    # 15 files (library-neutral streaming + Jackson/Gson adapters)
│   │   └── tablespace/              # 3 files (TablespaceRegistry in development)
│   ├── net/                         # 12 + messages/ 37 + libpq/ 4
│   ├── security/                    # 57 files (RBAC, Auth, Audit, Tenant; rls/ 8, column/ 8, tde/ 17)
│   ├── wal/                         # 20 files
│   ├── recovery/                    # 20 files (ARIES + checkpoints + PITR)
│   ├── concurrency/                 # 22 files (incl. deadlock-prevention policies)
│   ├── replication/                 # 32 files (incl. raft/ 16 files — Raft consensus)
│   ├── backup/                      # 14 files
│   ├── observability/               # 15 files (incl. AdminApi/AdminApiHandler/PlanNode/TraceStore)
│   ├── checksum/                    # 3 files (CRC32C, ChecksummedPage, PageValidator)
│   ├── schema/                      # 5 files
│   └── logging/                     # 5 files
├── admin-ui/                        # Next.js web admin UI (dashboard, SQL editor, EXPLAIN visualizer)
├── drivers/                         # external driver modules (separate Maven/Cargo/npm/PyPI packages)
│   ├── jdbc/diesel-jdbc/            # JDBC driver (Hibernate-compatible DatabaseMetaData, libpq wire client)
│   ├── python/diesel-python/        # psycopg2-compatible (asyncio + sync)
│   ├── nodejs/diesel-node/          # pg-compatible (Promise/async)
│   ├── go/diesel-go/                # database/sql, lib/pq-style
│   └── rust/diesel-rs/              # tokio-postgres-style
├── k8s/
│   └── dieseldb-probes.yaml         # K8s liveness/readiness probes (/health/live, /health/ready)
├── dashboards/
│   └── dieseldb.json                # Grafana dashboard template
├── assets/
│   └── demo.gif                     # terminal demo (CLI client + SQL session)
├── src/
│   ├── main/
│   │   ├── avro/                    # AVRO schema source dir (output → diesel/storage/avro/generated)
│   │   ├── native/                  # native sources for O_DIRECT I/O
│   │   ├── resources/               # logback.xml, stopwords_en.txt, stopwords_ru.txt
│   └── test/java/diesel/            # 743 test-classes
├── pom.xml                          # Maven build config (Java 21)
├── config.properties                # default config
├── Makefile                         # make wrappers
├── start-server.sh / .bat           # server launch scripts
├── start-client.sh / .bat           # client launch scripts
├── KNOWN_LIMITATIONS.md             # known limitations and workarounds
├── Changelog.md                     # changelog
├── AGENTS.md / AGENTS2.md           # AI-agent process docs
├── PERSISTENCE_README.md            # persistence layer docs
├── PROMPT_STATUS.md                 # AI prompt status
├── analytics/                       # project analytics, roadmap docs and this README
├── doc/                             # design docs (mvcc, storage, wal)
└── examples/
    └── avro-examples.sql            # examples (some planned SQL features not yet parsed)
```
