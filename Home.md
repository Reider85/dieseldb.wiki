# DieselDB

> **Production-grade Java database engine with ARIES recovery, WAL, page-based storage, online schema changes, SSI concurrency control, a cost-based optimizer, JSONB/full-text search, RLS + TDE security, sharding with 2PC, and vectorized/parallel execution**

A modern, embeddable and client-server database engine written in Java 21 (LTS) featuring crash recovery with ARIES, write-ahead logging with group commit, page-based storage with MVCC, online schema changes, RBAC + Row-Level Security + TDE, sharding with two-phase commit, and full PostgreSQL wire protocol compatibility.

DieselDB focuses on modern DB-engineering practices: ARIES crash recovery, segmented WAL with group commit, page-based storage with BufferPool (LRU eviction), MVCC with SSI for SERIALIZABLE, online `ALTER TABLE` (DEFAULT/COPY/INPLACE + LOCK), RBAC + RLS + column masking + TDE at rest + TLS/mTLS/SNI multi-tenancy, async audit log — plus a full SQL layer: CTE (including recursive), window functions, set operations, views, materialized views, triggers, constraints, table partitioning, UPSERT/RETURNING, JSONB, full-text search with BM25, SQL stored functions, sequences, and sharding with a distributed query planner and 2PC.

[![CI](https://github.com/Reider85/dieseldb/actions/workflows/ci.yml/badge.svg)](https://github.com/Reider85/dieseldb/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Reider85/dieseldb)](https://github.com/Reider85/dieseldb/releases)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/Reider85/dieseldb/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/Reider85/dieseldb?style=social)](https://github.com/Reider85/dieseldb/stargazers)
[![Java](https://img.shields.io/badge/Java-21%20LTS-orange.svg)](https://openjdk.org/projects/jdk/21/)
[![codecov](https://codecov.io/gh/Reider85/dieseldb/branch/main/graph/badge.svg)](https://codecov.io/gh/Reider85/dieseldb)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Reider85/dieseldb/pulls)
[![Maven](https://img.shields.io/badge/Maven-3.9%2B-blue.svg)](https://maven.apache.org/)
[![Last commit](https://img.shields.io/github/last-commit/Reider85/dieseldb)](https://github.com/Reider85/dieseldb/commits/main)

> 🚀 **Status:** Production-like. Current version `3.6.54` — the full prompt4 roadmap (159 implementation prompts) is complete; see [§ Releases](Releases) and [§ Roadmap](Roadmap).

---

## Table of Contents

- [Overview](Overview)
- [Key Features](Key-Features)
- [Architecture](Architecture)
- [Quick Start](Quick-Start)
- [SQL Reference](SQL-Reference)
- [Storage Backends](Storage-Backends)
- [Transactions & MVCC](Transactions-and-MVCC)
- [Indexes](Indexes)
- [Online Schema Changes](Online-Schema-Changes)
- [WAL & ARIES Recovery](WAL-and-ARIES-Recovery)
- [Network Protocol](Network-Protocol)
- [Replication & HA](Replication-and-HA)
- [Security: RBAC, TLS, Audit](Security-RBAC-TLS-Audit)
- [Backup & Restore](Backup-and-Restore)
- [Observability & Health](Observability-and-Health)
- [Configuration](Configuration)
- [ENV — Environment & Configuration](ENV)
- [Build & Test](Build-and-Test)
- [Project Structure](Project-Structure)
- [Development Status](Development-Status)
- [Roadmap](Roadmap)
- [Contributing](Contributing)
- [Releases](Releases)
- [License](License)
- [Acknowledgments](Acknowledgments)
- [Contact](Contact)
