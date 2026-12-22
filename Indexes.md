# Indexes

10 index types (core classes in the root package `diesel`, bitmap/FTS/GIN executors in `diesel.index`, `diesel.fts`, `diesel.jsonb`):

| Type | Class | Usage |
|---|---|---|
| **BTree** | `BTreeIndex` (820 LoC) | Secondary B-tree index, parallel scan via `ForkJoinPool` |
| **BTreeClustered** | `BTreeClusteredIndex` | Unique clustered B-tree over PK, physical row order follows key order |
| **CompositeBTree** | `CompositeBTreeIndex` | Multi-column B-tree, exact lookup + prefix lookup for leading columns |
| **CoveringBTree** | `CoveringBTreeIndex` | Index-only scans (if SELECT-columns ⊂ covering set); `COVERING (...)` and SQL-standard `INCLUDE (...)` are equivalent syntaxes |
| **Hash** | `HashIndex` | `ConcurrentHashMap<Object, Set<Integer>>`, O(1) exact lookup, no range |
| **Unique** | `UniqueIndex` | `Map<Object, Integer>`, 1:1 mapping, duplicates throw `IllegalStateException` |
| **Bitmap** | `diesel.index.BitmapIndex` | In-house WAH (Word-Aligned Hybrid) compression, per-value bitsets + dedicated NULL bitmap, `CREATE BITMAP INDEX`; `BitmapScanExecutor` combines predicates with bitwise AND/OR/NOT; the CBO (`BitmapScanCostModel` + cardinality gate) selects bitmap vs B-tree and builds combined plans |
| **GIN** | `diesel.jsonb.JsonbGinIndex`, `diesel.array.ArrayGinIndex` | Inverted index over JSONB documents and ARRAY columns |
| **FTS** | `diesel.fts.FullTextIndex` | Inverted full-text index (`CREATE FTS INDEX`), boolean/phrase `MATCH`/`AGAINST`, BM25 scoring, `snippet()` |
| **BloomFilter** | `BloomFilter` | Bloom filter optimization (used by `AvroBloomFilter` for storage) |

For AVRO storage: `AvroPrimaryKeyIndex` (860 LoC) + `AvroSecondaryIndexManager`.

The CBO chooses between `SeqScanPath`, `IndexScanPath` and `BitmapScanPath` using collected statistics; `IndexOnlyScanExecutor` materializes covered values with zero heap reads, backed by a per-table MVCC `VisibilityMap` fast path (`visibility.map.enabled`).
