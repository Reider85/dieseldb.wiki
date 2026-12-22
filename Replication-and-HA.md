# Replication & HA

DieselDB implements a PostgreSQL-style replication stack (`diesel.replication`, 32 classes including Raft). Prompt4 #58, #61, #62, #43; R3-016.

### Roles

```properties
# Master (primary)
replication.role = master
replication.port = 5433           # PostgreSQL standby convention

# Standby (replica)
replication.role = standby
replication.upstream.host = primary.example.com
replication.upstream.port = 5433
```

### Physical streaming replication

- `WalSender` (master) — streams WAL records to subscribed standbys over `replication.port` (5433)
- `WalReceiver` (standby) — bootstraps from upstream master, applies WAL in read-only mode
- `WalSource` + `WalApplier` — WAL plumbing on the standby side
- `HotStandbyHandler` — read-only query dispatch on standby during catch-up

### Replication slots

- `ReplicationSlot` + `ReplicationSlotRegistry` — durable, named WAL retention per consumer (master does not drop WAL until standby ACKs)
- `ReplicationWire` — wire framing for slot create/drop/advance
- Survives master restart: slots persisted to disk

```sql
-- Logical replication (CDC) via Publication/Subscription
CREATE PUBLICATION my_pub FOR TABLE users, orders;
CREATE SUBSCRIPTION my_sub TO PUBLICATION my_pub
  CONNECTION 'localhost:5432' WITH (conflict_resolution = replace);
```

### Synchronous replication

- `replication.role = standby` + `WITH (sync = true)` — master waits for sync standby ACK before COMMIT returns
- 3 ACK modes: `off` (async), `request` (no wait), `require` (block on ack)
- `StreamingApplier` + `ReplicationApplyPipeline` — ordered apply on standby

### Logical replication (CDC)

- `Publication` (collection of tables + filter + ConflictResolutionStrategy)
- `Subscription` + `LogicalDecoder` — emit `LogicalChangeRecord` per row change
- `ReplicationRegistry` — top-level coordinator

### Raft consensus

`diesel.replication.raft` (16 classes, Prompt4 #62) provides the consensus layer for multi-node deployments and future failover automation:

- `RaftNode` — per-node state machine driver
- `RaftLog` — replicated log with term/index bookkeeping
- `RaftState` — follower / candidate / leader transitions
- `RaftNetwork` — node-to-node message transport
- `election/` — leader election with randomized timeouts; `messages/` — `RequestVote` / `AppendEntries` message types
- Quorum verified by tests: `RaftQuorumTest`, `RaftElectionTest`

> 🚧 Auto-failover wired on top of Raft (Patroni-equivalent) is on the roadmap.

### Sharding & distributed transactions

`diesel.sharding` (14 classes) + `diesel.tx` (10 classes):

- `CREATE SHARDED TABLE ... SHARD BY HASH (col) INTO N SHARDS` + `ShardMap`/`ShardRouter`/`ShardPlacement` — deterministic routing to remote nodes
- `DistributedQueryPlanner` — WHERE push-down to shards, fan-out merge (`ResultMerger`), distributed aggregates (`SUM`/`COUNT`/`MIN`/`MAX`/`AVG`/`GROUP BY`), distributed/broadcast joins with co-location checks
- `TwoPhaseCommitCoordinator` — `PREPARE`/`COMMIT PREPARED`/`ROLLBACK PREPARED` across shards with atomic all-or-nothing resolution, a persistent coordinator log (`CoordinatorLog`), startup recovery of in-doubt transactions, per-phase timeouts (`2pc.prepare.timeout.ms`/`2pc.commit.timeout.ms`), exponential-backoff retries and DBA heuristic resolution after `2pc.heuristic.after.ms`

### Point-in-time recovery (PITR)

- `PointInTimeRecovery` + `PitrManager` + `PitrSink` + `PitrResult` (in `diesel.recovery`)
- Recovery by `RECOVERY_TARGET_TIME` — replays commit-timestamped WAL until target timestamp
- Prompt4 #43
