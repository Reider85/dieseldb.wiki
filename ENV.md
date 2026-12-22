# ENV — Environment & Configuration

Reference for the DieselDB runtime environment: JVM system properties (`-Dkey=value`), environment variables, and the default `config.properties` key reference.

## Environment variables

| Variable | Purpose |
|---|---|
| `DIESEL_AUDIT_LOG` | System table holding the SQL audit log; protected from `DROP` together with all `diesel_*` system tables. |
| `DIESEL_STATS_HISTORY` | System table holding runtime statistics history used by adaptive runtime feedback (`RuntimeStatisticsCollector`, auto-`ANALYZE` after >10x cardinality divergence). |
| `DIESEL_PLAN_FEEDBACK` | System table holding persistent per-operator cardinality feedback used to correct CBO estimates on later executions. |
| `DIESEL_TDE_PASSPHRASE` | Preferred passphrase for the TDE master-key file (alternative to the `tde.passphrase` system property or storing it in config). |
| `DIESEL_TENANTS` | System table holding SNI tenants (`CREATE TENANT ...`); read once at server startup (config keys win on hostname conflicts). |

## Configuration model

- Main configuration file: `config.properties` in the working directory ([config.properties](https://github.com/Reider85/dieseldb/blob/main/config.properties)).
- Every key can be overridden with a JVM system property: `-Dkey=value` (for example `-Ddiesel.storage.type=csv` or `-Dcache.enabled=false`).
- The active storage backend is a global setting via `diesel.storage.type` or `storage.type` in `config.properties`.

## Configuration reference

See also the [Configuration](Configuration) wiki page (the original README section).

Main config: `config.properties` in the working directory. All keys can be overridden via system properties (`-Dkey=value`).

### Storage

```properties
storage.type = in_memory              # in_memory | csv | tsv | jsonl | avro
csv.compression.codec = zstd         # none | zstd | lz4 | snappy
tsv.compression.codec = zstd
jsonl.compression.codec = zstd
jsonl.compression.level = 3         # 1-22 (ZSTD), ignored for lz4/snappy
jsonl.type.coercion = LENIENT        # STRICT | LENIENT
compression.threshold.bytes = 4096
```

### Memory limits

```properties
max.result.rows = 1000000            # max rows per query result (use /* MAX_ROWS=N */ hint to override)
max.inmemory.rows = 10000            # streaming/spill threshold
max.hash_table.size.mb = 512         # hash-join budget (exceeds → partition + spill)
```

### Query execution (vectorized, parallel, cache)

```properties
# SELECT result cache (default on)
cache.enabled = true
cache.size = 256                     # LRU entries
cache.ttl.seconds = 60

# Vectorized batch execution (opt-in)
executor.batch.size = 1024
executor.vectorized.enabled = false  # simple SELECT filter/project path
executor.mode = row                  # row | vectorized

# Parallel scan/aggregation (opt-in)
parallel_scan.enabled = false
parallel_aggregation.enabled = false
max_parallel_workers = 4             # SET max_parallel_workers = N at runtime
parallel.adaptive.cardinality.threshold = 100000  # never parallelize smaller tables
parallel_setup_cost = 1000.0         # CBO parallel cost model
parallel_tuple_cost = 0.001

# Adaptive runtime feedback
adaptive.join.hash.threshold = 10000 # hash join -> nested loop at runtime
runtime_stats.divergence.factor = 10 # actual/estimated >10x triggers auto-ANALYZE
runtime_stats.auto_analyze.enabled = true
plan_feedback.enabled = true         # persistent cardinality corrections (90-day decay)

# Bitmap scan CBO integration
bitmap.cardinality.threshold = 100
bitmap.decode.cost = 0.01
visibility.map.enabled = true        # MVCC fast path for index-only scans

# Deadlock prevention: detection (default) | wait_die | wound_wait | no_wait
lock.prevention.policy = detection
```

### Bulk loading

```properties
bulk.batch.size = 1000               # rows per autocommit commit batch
bulk.on.error = stop                 # stop | continue
bulk.disable.indexes = true          # one index rebuild after the load
bulk.progress.enabled = false        # BULK STATUS + GET /api/bulk/status
```

### Client handler concurrency

```properties
concurrency.mode = platform          # platform | virtual | hybrid (Java 21 virtual threads)
concurrency.max.virtual.threads = 100  # bounded cap for hybrid mode
```

### Sharding / 2PC

```properties
2pc.prepare.timeout.ms = 30000
2pc.commit.timeout.ms = 30000
2pc.max.retries = 3
2pc.heuristic.after.ms = 3600000     # DBA resolution of in-doubt transactions
```

### Web admin UI

```properties
admin-ui.enabled = false             # opt-in JSON API on the metrics port
backup.dir = data/backups            # backups started from the admin UI
```

### Transactions

```properties
transaction.isolation.level = SERIALIZABLE  # default isolation level
                                          # Note: defaultIsolationLevel = READ_UNCOMMITTED in Database.java
                                          # Override via config or BEGIN ... ISOLATION LEVEL ...
```

### Server

```properties
server.pool.size = 100               # thread pool size
server.queue.capacity = 100          # work queue capacity
server.backlog = 512                 # TCP backlog
server.socket.timeout = 30000       # idle client timeout (ms)
legacy.port = 5440                  # legacy v1 protocol port (0 = disabled in production)
libpq.port = 5432                   # libpq wire protocol (0 = disabled)
libpq.auth.method = scram-sha-256   # only secure method supported

# Replication (Prompt4 #58, R3-016)
replication.role = off              # off | master | standby
replication.port = 5433             # master: WalSender listens here
replication.upstream.host = localhost  # standby: upstream master host
replication.upstream.port = 5433    # standby: upstream master replication port

# Backup scheduler (Prompt4 #42)
backup.enabled = false              # set true to start the BackupScheduler
backup.schedule = 0 2 * * *         # 5-field cron (default daily 02:00)

# Metrics & health (Prompt4 #44 + #46)
metrics.enabled = true
metrics.port = 9090
metrics.host = 0.0.0.0

# String-literal case-insensitivity (R3-013)
compat.uppercase.string.literals = false
```

### WAL

```properties
wal.enabled = true                   # enable WAL (disables recovery too)
wal.fsync.policy = GROUP             # ALWAYS | GROUP | EVERYSEC | NONE
wal.group.commit.timeout.ms = 5
wal.group.commit.size = 64
```

### Security

```properties
security.auth.required = true        # require auth on all connections
security.auth.bootstrap-admin = true # bootstrap admin user on first start

audit.enabled = false                 # 🚧 enable for production (compliance)
audit.retention.days = 90
audit.queue.capacity = 10000
audit.retention.interval.ms = 86400000
audit.archive.dir = data/audit-archive

tls.enabled = false                   # 🚧 enable for production
tls.keystore.path = data/diesel-keystore.p12
tls.keystore.password = changeit
tls.keystore.type = PKCS12
tls.client.auth = none                # none | request | require
tls.ca.path =                        # server truststore for mTLS
tls.truststore.type = AUTO

# SNI multi-tenant (per-hostname keystore)
# tls.sni.<hostname>.keystore.path = ...
# tls.sni.<hostname>.keystore.password = ...
# tls.sni.<hostname>.keystore.type = PKCS12

# TDE at rest (AES-256-GCM pages + WAL segments)
tde.enabled = false
tde.key.provider = file              # file | kms | vault
tde.key.file = data/master.key
tde.key.rotation.enabled = false     # background master-key rotation
tde.key.rotation.interval.days = 90
# AWS-KMS-compatible endpoint
tde.kms.endpoint = https://kms.us-east-1.amazonaws.com
tde.kms.region = us-east-1
# HashiCorp Vault KV v2
tde.vault.addr = http://127.0.0.1:8200
tde.vault.path = secret/data/diesel/master-key
```

### Schema versioning

```properties
schema.old.version.timeout.min = 10  # old schema version lifetime (minutes)
```

### Online ALTER

```properties
alter.copy.batch.size = 2048         # batch size for background copy
alter.copy.batch.sleep.ms = 0        # sleep between batches (test pacing)
alter.copy.gate.timeout.ms = 10000   # barrier timeout (writers/readers block window)
alter.inplace.hold.ms = 0            # test hook: hold INPLACE gate
```

### Profiling

```properties
diesel.profile.slow.threshold.ms = 1000  # slow query threshold (0 = disable)
```
