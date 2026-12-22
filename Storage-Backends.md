# Storage Backends

DieselDB supports 5 storage backends. The backend is a **global setting** via the `diesel.storage.type` system property or `storage.type` in `config.properties`:

| Backend | Description | Compression codecs |
|---|---|---|
| `in_memory` (default) | In-memory, List&lt;Map&gt;. Lost on JVM exit. | — |
| `csv` | CSV files + `.table` metadata. Per-table `.csv` + index files. | `none`, `zstd`, `lz4`, `snappy` |
| `tsv` | Tab-Separated Values, same structure as CSV. | Same as CSV |
| `jsonl` | Streaming JSONL with block manager + delta compaction + parallel loader (1310 LoC `JsonlRowStorage` + 1161 LoC `JsonlRowReader` + 1011 LoC `JsonlIndexManager` + 721 LoC `JsonlSchemaManager`). | Same + library-neutral JSON (Jackson/Gson adapters) |
| `avro` | AVRO storage with a full ecosystem: 58 classes including `AvroPrimaryKeyIndex`, `AvroBackupManager`, `AvroBloomFilter`, `AvroIntegrityChecker`, `SchemaEvolutionManager`, `SchemaConflictResolver`, `SchemaCompatibilityChecker`, `AvroTypeMapper`/`AvroArrayHandler`/`AvroEnumHandler` (UUID/ARRAY/ENUM at storage level). | `BZip2`, `Deflate`, `Snappy optimized`, `ZStandard` |

```properties
# config.properties
storage.type = jsonl
jsonl.compression.codec = zstd
jsonl.compression.level = 3
compression.threshold.bytes = 4096
```

### Page-based storage layer

For all backends, page-based storage is available via `diesel.storage.page`:

- `Page` (8K / 16K / 64K configurable)
- `PageHeader` (24/32-byte header + slot directory + free-slot stack for tombstone reuse)
- `SlottedPageLayout` (insert/delete/defrag)
- `BufferPool` (fixed-capacity, LRU eviction, pin/unpin)
- `LruEvictionPolicy` (O(1) eviction — stores only unpinned frames)
- `O_DIRECT_BufferPool` + `O_DIRECT_IO` (kernel-bypass I/O via `src/main/native`)
- `PageManager` (manages pages, owns BufferPool)
- `BufferPoolFlusher` (background flushing)
- `CheckpointManager` (background checkpoints)
- `CatalogTable` + `CatalogSchema` (multi-page production catalog, JSON-serialized)
