# Network Protocol

### Binary protocol v2 (`diesel.net.WireProtocol`)

- Magic bytes: `"DSEL"` (ASCII)
- Version: 2
- `COMPRESSED_FLAG` for compressed frames
- Frame: `magic + header + payload + CRC32 footer`
- Unknown magic byte → `InvalidMessageException`
- Wrong version → reject

### 21 message types (`diesel/net/MessageType.java`)

```
QUERY(1), QUERY_RESULT(2),
PREPARE(3), EXECUTE_PREPARED(4), BATCH_QUERY(5), CLOSE_PREPARED(6),
OPEN_CURSOR(7), FETCH_CURSOR(8), CLOSE_CURSOR(9),
HEALTH_CHECK(10), HEALTH_CHECK_RESPONSE(11),
COMPRESSION_HANDSHAKE(12), COMPRESSION_HANDSHAKE_RESPONSE(13),
ERROR(14),
PREPARE_RESPONSE(15), CLOSE_PREPARED_RESPONSE(16),
OPEN_CURSOR_RESPONSE(17), FETCH_CURSOR_RESPONSE(18), CLOSE_CURSOR_RESPONSE(19),
AUTH(20), AUTH_RESPONSE(21)
```

37 message+codec classes in `diesel/net/messages/` (a Message+Codec pair per type).

### TLS hardening

| Class | Role |
|---|---|
| `diesel.net.TlsHandshakeHandler` | Per-connection TLS wrapping (lazy handshake — after accept, on first read in worker thread) |
| `diesel.net.SslContextFactory` | Keystore loading (PKCS12 / JKS) |
| `diesel.net.MutualTlsHandler` | Client-cert policy: `none` / `request` / `require` via `tls.client.auth` |
| `diesel.net.SniSelector` | SNI hostname → tenant keystore mapping (via `X509ExtendedKeyManager`) |
| `diesel.net.CipherSuiteWhitelist` | Allow-list: TLS 1.3 suites + ECDHE/DHE AES-GCM + CHACHA20-POLY1305. Disabled: SSLv3, TLS 1.0/1.1, static RSA/ECDH, CBC, RC4, 3DES, NULL/EXPORT |

### Wire compression

`diesel.net.CompressionHandshakeHandler` + messages `CompressionHandshakeMessage` / `CompressionHandshakeResponseMessage`:
- Algorithms: `ZSTD`, `GZIP` (client preference: ZSTD first, level 6, threshold 4096 bytes)

### Legacy protocol v1 (`diesel.LegacyProtocolAdapter`)

> 🚧 **DEPRECATED — scheduled for removal in Phase 2**

- Plain Java Object Serialization over socket
- Default port: **5440** (configurable via `legacy.port`, `0` = disabled)
- Frame format: `[marker: 0x00|0x01][length: i32][bytes]` (0x01 = GZIP-compressed Java-serialized objects)
- Disable in production: `legacy.port = 0`

### libpq protocol (`diesel.net.libpq` + `diesel.LibpqServer`)

Implemented at the v3 wire protocol level (PostgreSQL-compatible), allowing any standard PostgreSQL client to connect (`psql`, JDBC, psycopg2, pg, lib/pq, tokio-postgres). Prompt4 #54 + #55.

| Class | Role |
|---|---|
| `diesel.LibpqServer` | TCP listener (default port `5432`), `libpq.port = 0` disables it |
| `diesel.net.libpq.LibpqProtocol` | v3 wire framing: `Q` (SimpleQuery), `P`/`B` (Parse + Bind), `E` (Execute), `X` (Terminate), `S` (Sync), `T`/`D` (RowDescription + DataRow), `Z` (ReadyForQuery) |
| `diesel.net.libpq.LibpqMessage` + `LibpqMessageDecoder` | Message codecs (frontend + backend messages) |
| `diesel.net.libpq.ScramSha256` | SCRAM-SHA-256 authentication (RFC 7677): client-first → server-first (nonce + salt) → client-final → server-final |

```properties
# config.properties
libpq.port = 5432                 # 0 = disabled
libpq.auth.method = scram-sha-256 # only secure method supported
```

Supported psql meta-commands (Prompt4 #54): `\d`, `\dt`, `\l`, `\du`, `\dn`, `\di`, `\df`, `\dx`, `\conninfo`, `\q`. SELECT projection columns resolved server-side (Prompt4 #55 fix).
