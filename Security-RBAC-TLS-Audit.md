# Security: RBAC, TLS, Audit

### RBAC (`diesel.security`, 57 classes incl. RLS/column/TDE subpackages)

| Entity | Class | Description |
|---|---|---|
| Privilege | `Privilege` (immutable) | UUID id + roleName + `Action` enum + tableName (empty = database-wide) |
| Action enum | `Action` | 8 actions: `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `DROP`, `ALTER`, `ADMIN` |
| User | `User` | User entity |
| Role | `Role` | Role entity |
| User storage | `UserStore` + `UserStoreBackend` | User storage with pluggable backend |
| Tenant storage | `TenantStore` + `TenantStoreBackend` | Multi-tenant (SNI-based) |
| Privilege cache | `PrivilegeCache` | Per-session cache |
| Exceptions | `RoleExistsException`, `RoleNotFoundException`, `UserExistsException`, `UserNotFoundException`, `AccessDeniedException`, `AuthException` | RBAC exceptions |

### Auth

| Class | Role |
|---|---|
| `Authenticator` (public final) | Verifies credentials via `PasswordHasher` (constant-time), opens `Session` with `SessionToken` (UUID) |
| `PasswordHasher` | Constant-time password verification |
| `Session` (public final) | userId, userName, token, mustChangePassword flag, sourceIp (default `"embedded"`) |
| `SessionToken` | UUID-based token |

Sessions stored in `ConcurrentHashMap<UUID, Session>`. The bootstrap `admin` account is created on first start and demands a password change at first login (Prompt4 #31, `CliRepl --reset-admin` resets it locally).

Wire messages: `AuthMessage` (type 20), `AuthResponseMessage` (type 21).

### Audit log

| Class | Role |
|---|---|
| `AuditLogger` (public final, async) | Bounded queue + single daemon thread. Producers hand records via non-blocking `offer`; a full queue drops the record + increments `droppedCount` (main query never blocks). Retention: rows older than `audit.retention.days` (default 90) archived to a gzip cold archive, then deleted |
| `AuditRecord` (immutable) | id, eventTime, userName, sourceIp, query, status (OK/ERROR), durationMs |
| `AuditBackend` (interface) | Pluggable backend |
| `AvroAuditLogger` (in `diesel.storage.avro`) | Structured audit for AVRO storage operations (pipe-delimited, AuditLevel, AuditCategory) |

Config: `audit.enabled` (default **false** — dev workloads pay nothing), `audit.retention.days` (90), `audit.queue.capacity` (10000), `audit.retention.interval.ms` (86400000), `audit.archive.dir` (`data/audit-archive`).

> `DIESEL_AUDIT_LOG` is protected from DROP (guard in `Database.dropTable` — all `diesel_*` system tables are protected).

### TLS

See [Network Protocol](Network-Protocol). All production deployments should set:

```properties
tls.enabled = true
tls.keystore.path = /path/to/keystore.p12
tls.keystore.password = changeit
tls.keystore.type = PKCS12
tls.client.auth = require
tls.ca.path = /path/to/truststore.p12
```

Generate test keystore:
```bash
keytool -genkeypair -alias dieseldb -keyalg RSA -keysize 2048 \
  -storetype PKCS12 -keystore data/diesel-keystore.p12 -storepass changeit \
  -dname "CN=localhost" -ext "SAN=dns:localhost,ip:127.0.0.1"
```

### Row-Level Security (`diesel.security.rls`, 8 classes)

```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON orders USING (tenant_id = current_tenant());
CREATE POLICY readonly_archive ON orders FOR SELECT RESTRICTIVE USING (archived = FALSE);
DROP POLICY readonly_archive ON orders;
```

- Multiple policies per table: `PERMISSIVE` (OR-combined) + `RESTRICTIVE` (AND-combined), `FOR ALL` scope
- `RlsApplier` rewrites the query pipeline; `RlsRowValidator` re-checks visibility on DML
- `BYPASSRLS` role attribute, `current_tenant()` session function, `SET ROLE`

### Column-level privileges + masking (`diesel.security.column`, 8 classes)

```sql
GRANT SELECT (id, name) ON users TO analyst;
REVOKE SELECT (balance) ON users FROM analyst;
CREATE MASKING POLICY hide_salary ON employees COLUMN salary
  USING (case when current_user() = 'admin' then salary else '***' end);
```

`ColumnAccessChecker` enforces column grants in the query pipeline; `MaskingApplier` transparently masks values in result rows for non-privileged readers.

### TDE at rest (`diesel.security.tde`, 17 classes)

```properties
tde.enabled = true
tde.key.provider = file            # file | kms | vault
tde.key.file = data/master.key
tde.key.rotation.enabled = true    # background master-key rotation (90 days)
```

- AES-256-GCM page cipher with a sidecar IV/tag per page (`PageCipher`), buffer-pool cipher caching
- Master-key providers: `FileMasterKeyProvider` (passphrase-protected key file), `KmsMasterKeyProvider` (AWS-KMS-compatible endpoint), `VaultMasterKeyProvider` (HashiCorp Vault KV v2)
- `KeyRotationManager` + `RotatingTdeCipher` — background re-encryption with a `RotationJournal`
- Per-tablespace encryption policies (`tablespace.default.encryption`, `CREATE TABLESPACE ... ENCRYPTION`)
- `WalCipher` — AES-GCM-encrypted WAL segments (same master key)
