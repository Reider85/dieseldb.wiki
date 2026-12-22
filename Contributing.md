# Contributing

> 📄 Full contribution guide: [`CONTRIBUTING.md`](https://github.com/Reider85/dieseldb/blob/main/CONTRIBUTING.md) — dev setup, test gates, commit format, PR process.

### How to contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Make changes, add tests in `src/test/java/diesel/`
4. Run tests: `make test` (see [Test gates](https://github.com/Reider85/dieseldb/blob/main/CONTRIBUTING.md) by change type)
5. Run SonarQube analysis: `mvn sonar:sonar`
6. Commit changes following the existing commit message format (e.g., `3.x.y Prompt N: description`)
7. Open a Pull Request

### Code style

- Java 21 (LTS) — uses modern features (records, sealed classes, pattern matching where applicable)
- SLF4J + Logback for logging
- JUnit Jupiter 5.10.0 for tests
- Awaitility 4.2.0 for async test conditions
- JSR-305 annotations for null-safety
- SonarQube analysis via `sonar-maven-plugin`

### Priority areas for contribution

- **Critical**: complete stub implementations (LogicalDump, LogicalRestore, TablespaceRegistry, PhysicalBackup.triggerCheckpoint)
- **High**: `EXISTS`/`ANY`/`ALL`/`BETWEEN`/`CASE`/`CAST` parsing, remaining data types (BLOB/TEXT/VARCHAR/DECIMAL/TIMESTAMP), polish `TupleVisibility` semantics
- **Medium**: geo/spatial types, stored-function improvements, RENAME TABLE / MODIFY COLUMN, regex operators
- **Performance**: parallel joins + work-stealing, connection pooling, columnar storage
- **Ecosystem**: jOOQ support, Docker image, K8s operator (probes + admin UI already shipped), GUI client, auto-failover tooling on top of Raft

### Sponsors

If DieselDB helps your production workloads, consider sponsoring:
- [GitHub Sponsors](https://github.com/sponsors/Reider85) — main developer (Vasiliy Zhila)
