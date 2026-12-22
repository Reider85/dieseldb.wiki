# Online Schema Changes

DieselDB implements fully online `ALTER TABLE` via a 3-step roadmap (Prompts #37–39):

### Algorithms

```sql
-- DEFAULT: metadata-only, instant (for ADD COLUMN)
ALTER TABLE users ADD COLUMN email STRING ALGORITHM=DEFAULT;

-- COPY: background rewrite + atomic swap (for any structural change)
ALTER TABLE users ADD COLUMN age INTEGER ALGORITHM=COPY;

-- INPLACE: metadata-only for ADD, tombstone for DROP
ALTER TABLE users DROP COLUMN age ALGORITHM=INPLACE;
```

### Lock modes

```sql
-- NONE: no extra blocking (default)
ALTER TABLE users ADD COLUMN x STRING LOCK=NONE;

-- SHARED: writers blocked during ALTER window
ALTER TABLE users ADD COLUMN x STRING LOCK=SHARED;

-- EXCLUSIVE: readers + writers blocked during ALTER window
ALTER TABLE users ADD COLUMN x STRING LOCK=EXCLUSIVE;
```

### Implementation classes

| Class | Role |
|---|---|
| `diesel.schema.AlterAlgorithm` enum | `DEFAULT`, `COPY`, `INPLACE` |
| `diesel.schema.AlterLockMode` enum | `NONE`, `SHARED`, `EXCLUSIVE` |
| `diesel.AlterTableCopyAlgorithm` (Runnable) | Background copy process: Start → Background copy → Finalize → Rollback |
| `diesel.DualWriteCoordinator` | Write journal for online ALTER COPY: `RECORDING → SEALED → RECORDING → SEALED → DONE/ROLLED_BACK` |
| `diesel.AlterTableAddColumnQuery`, `AlterTableDropColumnQuery`, `AlterStatusQuery` | Query objects |
| `diesel.schema.SchemaVersionRegistry` | Bounded history + pinned versions, timeout-based killing |
| `diesel.schema.SchemaVersion` | Immutable point-in-time snapshot (columns + types + description) |
| `diesel.schema.PinnedSchema` | `AutoCloseable` pin handle |
| `Database.cancelAlter(String tableName)` | Cancel running COPY (rollback if before finalize) |

### Monitoring

```sql
ALTER STATUS;
-- Returns: TABLE_NAME, STATE, PROGRESS_PERCENT, ROWS_COPIED/ROWS_TOTAL, BARRIER_WAIT_MS, MESSAGE
```

> 🚧 Known limitation: `ALGORITHM=INPLACE` for `DROP COLUMN` with an index falls back to COPY.
