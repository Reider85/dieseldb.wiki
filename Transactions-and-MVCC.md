# Transactions & MVCC

### Isolation levels

| Level | DieselDB semantics | Notes |
|---|---|---|
| `READ_UNCOMMITTED` | Dirty reads allowed | **Default** in `Database.java` |
| `READ_COMMITTED` | Snapshot isolation | 🚧 In `TupleVisibility`: semantics polishing planned (currently treated same as REPEATABLE_READ) |
| `REPEATABLE_READ` | Snapshot isolation | Implemented via `MvccReadContext` |
| `SERIALIZABLE` | Snapshot + SSI | SSI via `ConflictDetector`, semantics polishing planned |

### MVCC implementation

- `Transaction` — UUID + `snapshotTxid` + `snapshotCsn` + `modifiedTables` (CoW on first DML) + `UndoLog` (with spill-to-disk)
- `TxStatusTracker` — `ACTIVE`/`COMMITTED`/`ABORTED` + commit CSN (monotonic)
- `RowVersionMeta` — `xmin` (creator txid), `xmax` (deleter txid), `commandId`, `committedValues` (pre-image)
- `TupleVisibility` — MVCC visibility logic per isolation level
- `MvccReadContext` — ThreadLocal reader context (auto-commit reader / explicit tx / batch tx)
- `VacuumManager` — dead-row GC (auto-vacuum background run, JMX MBean)

### Concurrency primitives

- `LockManager` — 5 modes (`IS`, `IX`, `S`, `X`, `SIX`), `LockCompatibility` bit-mask checking, resources as strings (`"table:USERS"`, `"row:USERS#42"`)
- `DeadlockDetector` — daemon thread `"diesel-deadlock-detector"`, periodic wait-for graph scan, cycle detection, victim selection (least work loses)
- `WaitForGraph` — `Map<Long, Set<Long>>` adjacency, DFS cycle detection
- `LockTimeoutManager` — timeout-based abort (`lock.timeout.ms`)
- `ConflictDetector` — SSI for SERIALIZABLE: read/write sets per tx, victim = writer committing last, throws `SerializationFailureException`
- `SavepointManager` + `NestedSavepointStack` — partial rollback (`SAVEPOINT` / `ROLLBACK TO SAVEPOINT` / `RELEASE SAVEPOINT`, prompt4 #26)
- `UndoLog` with spill-to-disk — `InsertUndo`, `UpdateUndo`, `DeleteUndo`
