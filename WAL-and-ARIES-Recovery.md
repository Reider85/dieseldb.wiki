# WAL & ARIES Recovery

### WAL subsystem (`diesel.wal`, 20 classes)

- `WALManager` (899 LoC) — segment files `wal-NNNN.log` (4-digit zero-padded, 1-based), monotonic LSN allocator + checkpoint persistence
- `WALSegment` (741 LoC) — single segment, header 24 bytes (v1) / 32 bytes (v2) + entries, CRC32C checksums
- `WALWriter` — single-writer thread with bounded queue + backpressure
- `AsyncWALWriter` — policy-aware with `FsyncPolicy` enum: `ALWAYS`, `GROUP`, `EVERYSEC`, `NONE`
- `GroupCommitCoordinator` — group commits up to 5 ms timeout or 64 group size (default)
- `WALArchiver` — local archive of old segments (gzip)
- `WALSegmentRotator`, `WALQueue`, `WALWriteRequest`, `WALEntry`, `WALFormat`, `WALConfig`

### WAL opcodes (`WALOpcode` enum)

```
BEGIN(0), INSERT(1), UPDATE(2), DELETE(3), COMMIT(4), ABORT(5),
TRUNCATE(6), CHECKPOINT(7), PAGE_IMAGE(8), SAVEPOINT(9), RELEASE_SAVEPOINT(10)
```

> 🚧 The `TRUNCATE` WAL opcode exists, but the SQL `TRUNCATE TABLE` statement is planned for addition (see [Roadmap](Roadmap)).

### ARIES Recovery (`diesel.recovery`, 20 classes)

Full ARIES implementation with three phases in canonical order:

1. **AnalysisPhase** — scans WAL from last checkpoint to end-of-log, rebuilds committed + active transaction sets
2. **RedoPhase** — replays each WAL record with `checkpoint.lastLSN < lsn <= lastLSN`. PAGE_IMAGE records (WALOpcode=8) restore after-image on page. COMMIT records are delivered to `MvccRedoSink`.
3. **UndoPhase** — reverses logical DML records of each still-active transaction (no COMMIT seen). Scans WAL segments in **reverse LSN order** (newest first).

| Class | Role |
|---|---|
| `diesel.recovery.ARIESAlgorithm` (public final) | Orchestrator: `static RecoveryResult recover(WALManager, PageManager, MvccRedoSink, MvccUndoSink)` |
| `diesel.recovery.AnalysisPhase` | Phase 1 |
| `diesel.recovery.RedoPhase` | Phase 2 |
| `diesel.recovery.UndoPhase` | Phase 3 (reverse LSN order) |
| `diesel.recovery.MvccRedoSink` + `MvccUndoSink` (interfaces) | MVCC integration (impl: `diesel.DatabaseRecoverySink`) |
| `diesel.recovery.CheckpointRecord` + `CheckpointPointerFile` | Checkpoint persistence (separate pointer file) |
| `diesel.recovery.SharpCheckpoint` + `FuzzyCheckpoint` + `CheckpointStrategy` + `CheckpointMode` | Checkpoint modes — quiescent (sharp) vs. concurrent (fuzzy), R3-014 |
| `diesel.recovery.PointInTimeRecovery` + `PitrManager` + `PitrResult` + `PitrSink` | PITR — commit-timestamped WAL replay to RECOVERY_TARGET_TIME (Prompt4 #43) |
| `diesel.recovery.RecoveryResult`, `AnalysisResult`, `RedoResult`, `UndoResult` | Immutable result objects |

Entry point: `diesel.RecoveryManager` (public final, JMX MBean `diesel:type=RecoveryManager`). Runs from `DatabaseServer.start()` strictly before accepting client connections. `Database.runRecovery()` is a public wrapper.

### Test coverage (25+ test classes)

`RecoveryIntegrationTest`, `RecoveryManagerTest`, `RecoveryWithLongTransactionTest`, `RecoveryPerformanceTest`, `RecoverySinglePassIOTest`, `AnalysisTest`, `AnalysisPerformanceTest`, `AnalysisCheckpointIsLinearTest`, `RedoTest`, `RedoPerformanceTest`, `UndoPhaseTest`, `UndoPhaseDescendingIterationTest`, `IdempotencyTest`, `CheckpointIntegrationTest`, `CheckpointPointerFileTest`, `CheckpointRecordTest`, `WALCrashRecoveryTest`, `WALManagerTest`, `WALWriterTest`, `WALWriterThroughputTest`, `WALBackpressureTest`, `WALEntryTest`, `WALFindSegmentIsLogNTest`, `WALReadByLsnIsOLogNTest`, `WALReadAllIsAlreadySortedTest`, `WALReadRangeOnlyRelevantSegmentsTest`, `WALReadRangeSkipNonOverlappingTest`, `WALReopenIndexAndLastLsnTest`, `SegmentRotationTest`, `AsyncWALWriterTest`, `GroupCommitCoordinatorTest`, `GroupCommitThroughputTest`, `DmlPayloadTest`, `RecoveryCacheLRUEvictionTest`.
