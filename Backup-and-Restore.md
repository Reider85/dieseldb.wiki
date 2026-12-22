# Backup & Restore

### `diesel.backup` (14 classes)

| Class | Status | Description |
|---|---|---|
| `DieselBackup` + `DieselRestore` | ✅ | CLI tools (`main(String[] args)`), commands: `backup`, `restore`, `--help`, `--version` |
| `PhysicalBackup` | ✅ Implemented | Triggers checkpoint, copies data pages (`.table`, `.csv`, `.tsv`, `.jsonl`, `.avro`), copies WAL segments (`.log`, `.wal`), creates `backup_manifest.json` with checksums. 🚧 `triggerCheckpoint()` is currently simplified (placeholder LSN) — full integration planned |
| `PhysicalRestore` | ✅ Implemented | Copies backup files to target dir, replays WAL segments, validates. Methods: `restore()`, `displayBackupInfo()`, `isTargetSafe()`, `static validateBackupDirectory(Path)` |
| `IncrementalBackup` | ✅ Implemented (Prompt4 #42) | Page-level CRC delta of `pages.db` + changed-file delta with parent-linked manifest + cumulative `backup_state.idx` chain |
| `BackupScheduler` | ✅ Implemented | 5-field cron parser (`backup.schedule`, default `0 2 * * *` = daily 02:00), `backup.enabled = true` to enable. Run-via-operator pattern — scheduler does not start by itself |
| `BackupManifest` | ✅ Implemented | JSON-serialized via Jackson `ObjectMapper`. `BackupInfo` + `List<FileEntry>` + `Map<String,String> metadata`. Has checksums for integrity verification |
| `DumpFormat` enum | ✅ | `SQL`, `CSV`, `JSONL`, `AVRO` |
| `DumpTool` + `RestoreTool` | 🚧 In development | CLI tools using `LogicalDump`/`LogicalRestore` (currently stubs) |
| `LogicalDump` | 🚧 In development | Currently writes only a placeholder header — full implementation planned |
| `LogicalRestore` | 🚧 In development | Currently does basic file reading — full implementation planned |

### PITR (Point-in-Time Recovery)

`PitrManager` (in `diesel.recovery`, Prompt4 #43) — commit-timestamped WAL replay to `RECOVERY_TARGET_TIME`. See [§ Replication & HA → PITR](Replication-and-HA#point-in-time-recovery-pitr).

### Avro-specific backup

For AVRO storage there is a separate full-featured backup infrastructure (`diesel.storage.avro`):

- `AvroBackupManager` (public final, 647 LoC):
  - `backupFull(File)` — full backup
  - `backupIncremental(File)` — incremental backup
  - `pruneOldBackups()` — retention policy
  - `readLatestManifest()` — metadata
- `AvroRestoreManager` — restore from backup

### CLI usage

```bash
# Physical backup
java -jar diesel-backup.jar backup --type physical --output /backup/path

# Physical restore
java -jar diesel-backup.jar restore --input /backup/path --target /data/dir

# Or via CliRepl
diesel> BACKUP /path/to/backup
diesel> PHYSICAL-RESTORE /path/to/backup
diesel> DUMP /path/to/dump.sql    # 🚧 in development (currently writes only header)
```
