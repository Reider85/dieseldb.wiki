# Acknowledgments

DieselDB is developed by:

- **Reider85 (Vasiliy Zhila)** — main developer
- **qwen-intl** — AI agent (Qwen International)
- **openhands-agent** — AI agent (OpenHands)

The project follows an **AI-driven development workflow** — each commit corresponds to a specific "prompt" given to an AI agent, visible in commit messages (e.g., `3.6.42 Prompt4 #159: record/record-pattern refactoring, pattern matching switch, code style guide`).

### Architectural inspiration

DieselDB implements patterns from:
- **PostgreSQL** — ARIES recovery, MVCC, SSI (Serializable Snapshot Isolation)
- **InnoDB (MySQL)** — Buffer pool LRU, page-based storage, slotted page layout
- **DB2 / Oracle** — ARIES (Algorithm for Recovery and Isolation Exploiting Semantics)
- **MySQL 8.0+** — Online `ALTER TABLE` algorithms (DEFAULT/COPY/INPLACE)
- **Raft (etcd/Consul)** — consensus and leader election

### Dependencies

| Library | Version | Purpose |
|---|---|---|
| `org.junit.jupiter:junit-jupiter` | 5.10.0 | Test framework |
| `org.slf4j:slf4j-api` | 2.0.12 | Logging facade |
| `ch.qos.logback:logback-classic` | 1.5.6 | Logging implementation |
| `org.awaitility:awaitility` | 4.2.0 | Async test conditions |
| `com.github.luben:zstd-jni` | 1.5.6-6 | ZSTD compression |
| `org.lz4:lz4-java` | 1.8.0 | LZ4 compression |
| `org.xerial.snappy:snappy-java` | 1.1.10.5 | Snappy compression |
| `com.fasterxml.jackson.core:jackson-core` | 2.17.2 | JSON (wrapped via streaming adapters) |
| `com.google.code.gson:gson` | 2.8.9 | JSON (alternative adapter) |
| `org.apache.avro:avro` | 1.12.0 | AVRO serialization |
| `com.google.code.findbugs:jsr305` | 3.0.2 | `@Nullable` / `@Nonnull` annotations |
