# Observability & Health

DieselDB ships a full observability stack based on `diesel.observability` (11 classes). Prompt4 #44 + #46.

### MetricsRegistry (`diesel.observability.MetricsRegistry`)

- `Counter` (lock-free `LongAdder`)
- `Gauge` (supplier-backed)
- `Histogram` — bucketed latency (1µs–100s), `p50`/`p95`/`p99` percentiles
- Wired into the `Database` query path (parse/plan/execute/sort/total), BufferPool, WAL writer, recovery

### Prometheus exporter (`diesel.observability.PrometheusExporter` + `MetricsHttpServer`)

```properties
metrics.enabled = true
metrics.port = 9090
metrics.host = 0.0.0.0
```

- JDK `httpserver`, non-fatal bind (does not crash the JVM if port busy)
- Endpoint: `/metrics` (text exposition: `# HELP`/`# TYPE`, cumulative histogram buckets `+Inf`, label escaping)
- Optional Avro-specific metrics: `avro.metrics.enabled`, `avro.metrics.prometheus.enabled`, `avro.metrics.prometheus.path = /metrics`

### Health endpoint (`diesel.observability.HealthCheck`)

- `GET /health` — combined JSON (`HealthJson`) of liveness + readiness
- `GET /health/live` — `LivenessCheck`: dead WAL writer, OOM-imminent
- `GET /health/ready` — `ReadinessCheck`: recovery in progress, cold buffer pool

Returns `200 OK` if healthy, `503 Service Unavailable` if not. Designed for K8s liveness/readiness probes — see `k8s/dieseldb-probes.yaml`.

### Web admin UI (`admin-ui/` Next.js + `diesel.observability.AdminApi`)

Opt-in JSON API on the metrics port (`admin-ui.enabled = true`; requires `metrics.enabled`):

- `/api/metrics` (public: qps, p50/p99, active connections), `/api/login`/`/api/logout` (Bearer token), `/api/tables`, `/api/schema?table=...`, `/api/query`, `/api/explain`, `/api/history`, `/api/users`, `/api/backups`, `/api/replication`, `/api/bulk/status`
- Next.js frontend: dashboard, schema viewer, SQL editor with keyword highlighting + autocomplete, EXPLAIN visualizer (`PlanNode` JSON tree), query history, user/backup/replication management, lightweight trace viewer (`TraceStore`)
- Authenticated routes require a Bearer token and SELECT/ADMIN privileges, enforced by the engine (`AdminUiSupport`)

### JMX MBeans

9 MBeans are available: `diesel:type=BufferPool`, `BufferPoolFlusher`, `CheckpointManager`, `RecoveryManager`, `QueryProfiler`, `WALWriter`, `AsyncWALWriter`, `GroupCommitCoordinator`, `VacuumManager` (plus Avro storage metrics).

A Grafana dashboard template is provided in `dashboards/dieseldb.json`.

### Benchmarks & performance tracking (`diesel.benchmarks`, 16 classes)

- **TPC-C** (`diesel.benchmarks.tpcc`): 10 warehouses, the 5 standard transaction types, ACID anomaly checks + kill-9 durability test, tpmC metric
- **TPC-H** (`diesel.benchmarks.tpch`): 22 canonical queries at SF=1 (streaming generator), results verified against an engine-independent Java oracle
- **Weekly CI benchmark** (`.github/workflows/perf.yml`): persistent `analytics/perf_history.csv` metrics, a >10% regression gate (`scripts/check-perf-regression.sh`) with a deduplicated GitHub issue alert, and opt-in cross-engine comparison against PostgreSQL 16 / MySQL 8.0 / ClickHouse 24.3 (`-Ddiesel.runExternalBenchmarks=true`) writing `analytics/tpch-comparison.json` + public reports in `docs/benchmarks/`
