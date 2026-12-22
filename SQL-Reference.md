# SQL Reference

### Supported data types

Core types (14) plus the extended type system:

```sql
CREATE TABLE users (
  id           INTEGER PRIMARY KEY,
  name         STRING,
  email        STRING,
  age          INTEGER,
  score        BIGDECIMAL,
  balance      BIGDECIMAL,
  active       BOOLEAN,
  user_code    STRING,
  created      DATETIME,
  created_ms   DATETIME_MS,
  uuid         UUID,           -- UUID v4/v7 + gen_random_uuid()/uuidv7()
  level        SHORT,
  byte_val     BYTE,
  long_val     LONG,
  float_val    FLOAT,
  double_val   DOUBLE,
  char_val     CHAR,
  seq_val      INTEGER SEQUENCE(seq1 1 1),

  -- extended types
  doc          JSONB,          -- ->, ->>, @>, ? operators + GIN index
  tags         ARRAY,          -- &&, @>, <@, || operators + GIN index
  status       ENUM('new','active','archived'),  -- CREATE TYPE persistence
  span         INTERVAL,       -- interval literals + arithmetic
  ip           INET,           -- INET/CIDR subnet operators
  flags        BIT,            -- BIT/BIT VARYING bitwise operators
  by           BIGDECIMAL DEFAULT 0 CHECK (by >= 0)
);
```

> 🚧 **Still planned for v4.0.0**: `VARCHAR`, `NVARCHAR`, `DECIMAL(p,s)`, `NUMERIC`, `TEXT`, `BLOB`, `CLOB`, `TIMESTAMP`, `TIMESTAMPTZ`, `TIME`, `MAP`, `GEOMETRY`. See [Roadmap](Roadmap).

### DDL

```sql
CREATE TABLE users (id INTEGER PRIMARY KEY, name STRING, age INTEGER);
DROP TABLE users;

-- Partitioned table (RANGE / LIST / HASH)
CREATE TABLE orders (
  id LONG PRIMARY KEY, created STRING, total LONG
) PARTITION BY RANGE (total);

-- Online ALTER TABLE with algorithm + lock specification
ALTER TABLE users ADD COLUMN email STRING ALGORITHM=INPLACE LOCK=NONE;
ALTER TABLE users DROP COLUMN age ALGORITHM=COPY LOCK=SHARED;
ALTER STATUS;  -- show running/finished COPY operations

-- Constraints
ALTER TABLE orders ADD CONSTRAINT fk_user FOREIGN KEY (user_id) REFERENCES users (id);
ALTER TABLE users ADD CHECK (age >= 0) NOT VALID;   -- then VALIDATE CONSTRAINT
ALTER TABLE users DROP CONSTRAINT fk_user;

-- Indexes (6 types)
CREATE INDEX idx_name ON users (name);
CREATE UNIQUE INDEX idx_email ON users (email);
CREATE HASH INDEX h_code ON users (user_code);
CREATE UNIQUE CLUSTERED INDEX pk_id ON users (id);
CREATE COMPOSITE INDEX idx_age_name ON users (age, name);
CREATE COVERING INDEX idx_cover ON users (age) COVERING (name, email);

-- Views
CREATE VIEW v_active AS SELECT id, name FROM users WHERE active = TRUE;
CREATE OR REPLACE VIEW v_active AS SELECT id, name, age FROM users WHERE active = TRUE;
DROP VIEW v_active;

-- Materialized views
CREATE MATERIALIZED VIEW mv_sales AS
  SELECT dept, SUM(amount) AS total FROM ts_agg GROUP BY dept;
REFRESH MATERIALIZED VIEW mv_sales;
REFRESH MATERIALIZED VIEW mv_sales CONCURRENTLY;

-- Triggers
CREATE TRIGGER t_audit AFTER INSERT ON users
  FOR EACH ROW EXECUTE INSERT INTO audit_log (msg) VALUES ('new user');
DROP TRIGGER t_audit;

-- RBAC
CREATE USER alice PASSWORD 'secret' MUST CHANGE;
CREATE ROLE reader;
CREATE TENANT tenant1 SNI 'tenant1.example.com' KEYSTORE '/path/keystore.p12';
DROP TENANT tenant1;
GRANT SELECT, INSERT ON users TO reader;
GRANT ROLE reader TO alice;
REVOKE INSERT ON users FROM reader;
ALTER USER alice PASSWORD 'newsecret';

-- Sequences
CREATE SEQUENCE seq_order_id START 1000 CACHE 50;
SELECT NEXTVAL('seq_order_id'), CURRVAL('seq_order_id');
DROP SEQUENCE seq_order_id;

-- TRUNCATE / DROP INDEX
TRUNCATE TABLE orders;                 -- O(1) bulk clear, sequence reset, minimal WAL
DROP INDEX idx_name;                   -- transactional, dependency-checked

-- Stored functions (SQL-only bodies)
CREATE FUNCTION add_tax(amount BIGDECIMAL) RETURNS BIGDECIMAL
  LANGUAGE SQL IMMUTABLE AS 'amount * 1.2';
SELECT add_tax(price) FROM products;

-- Full-text search
CREATE FTS INDEX ON documents (body);
SELECT id, SNIPPET(body, 'diesel', 40) FROM documents
WHERE MATCH(body) AGAINST('diesel & recovery')
ORDER BY relevance DESC;

-- Row-Level Security
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON orders
  USING (tenant_id = current_tenant());
CREATE POLICY recent_orders ON orders
  FOR SELECT RESTRICTIVE USING (created > '2026-01-01');

-- Sharding + 2PC
CREATE SHARDED TABLE events (id LONG PRIMARY KEY, region STRING)
  WITH (sharding_key = region, shard_count = 4, nodes = 'localhost:3306');
-- the distributed planner pushes WHERE down, merges results and
-- distributes JOINs/aggregates; multi-shard writes go through 2PC

-- JSONB operators
SELECT doc->'address'->>'city' AS city FROM users WHERE doc @> '{"role": "admin"}';
UPDATE users SET doc = jsonb_set(doc, '{age}', '31') WHERE id = 1;
```

### DML

```sql
INSERT INTO users (id, name, age) VALUES (1, 'Alice', 30);
INSERT INTO users (id, name, age) VALUES (2, 'Bob', 25), (3, 'Carol', 28);
INSERT INTO archive SELECT * FROM users WHERE active = FALSE;

-- Upsert (ON CONFLICT)
INSERT INTO users (id, name, age) VALUES (1, 'Alice', 31)
  ON CONFLICT (id) DO UPDATE SET name = EXCLUDED.name, age = EXCLUDED.age;
INSERT INTO users (id, name) VALUES (4, 'Dave') ON CONFLICT DO NOTHING;

-- RETURNING
INSERT INTO users (id, name, age) VALUES (5, 'Eve', 40) RETURNING id, name;
UPDATE users SET age = 41 WHERE id = 5 RETURNING id, age;
DELETE FROM users WHERE id = 5 RETURNING id;

UPDATE users SET age = 31 WHERE name = 'Alice';
DELETE FROM users WHERE id = 2;

-- Bulk loading
TRUNCATE TABLE staging;
BULK INSERT INTO staging FROM 'data/import.csv'
  WITH (BATCH SIZE 5000, ON ERROR = continue, INDEXES = deferred);
BULK STATUS;   -- progress of running/last bulk load

-- PostgreSQL COPY (psql \copy works over libpq)
COPY users TO 'data/users.csv' WITH (FORMAT csv, HEADER true);
COPY staging FROM 'data/staging.tsv' WITH (FORMAT tsv);
```

### DQL

```sql
-- WHERE with 11 operators
SELECT name, age FROM users
WHERE age >= 18
  AND name LIKE 'Al%'
  AND user_code IN ('A1', 'A2', 'A3')
  AND email IS NOT NULL
ORDER BY age DESC, name ASC
LIMIT 50 OFFSET 10;

-- JOIN types: INNER, LEFT/RIGHT/FULL OUTER, CROSS, plus LATERAL and APPLY
SELECT u.name, o.id
FROM users u
INNER JOIN orders o ON o.user_id = u.id
LEFT OUTER JOIN payments p ON p.order_id = o.id
WHERE u.age > 18;

-- LATERAL JOIN (correlated subquery in FROM)
SELECT u.name, top_o.total
FROM users u,
LATERAL (SELECT total FROM orders WHERE user_id = u.id ORDER BY total DESC LIMIT 1) top_o;

-- Aggregates
SELECT name, COUNT(*) AS order_count, SUM(o.total) AS total
FROM users u
INNER JOIN orders o ON o.user_id = u.id
GROUP BY u.name
HAVING COUNT(*) > 5
ORDER BY total DESC;

-- CTE (non-recursive)
WITH big AS (SELECT * FROM orders WHERE total > 1000)
SELECT u.name, b.total FROM users u INNER JOIN big b ON b.user_id = u.id;

-- Recursive CTE
WITH RECURSIVE tree AS (
  SELECT id, parent_id FROM nodes WHERE parent_id IS NULL
  UNION ALL
  SELECT n.id, n.parent_id FROM nodes n INNER JOIN tree t ON n.parent_id = t.id
)
SELECT * FROM tree;

-- Window functions
SELECT name, dept, amount,
       ROW_NUMBER() OVER (PARTITION BY dept ORDER BY amount DESC) AS rn,
       RANK() OVER (ORDER BY amount DESC) AS rnk,
       LAG(amount) OVER (ORDER BY id) AS prev_amount,
       SUM(amount) OVER (PARTITION BY dept
                         ORDER BY id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running
FROM orders;

-- Set operations
SELECT name FROM users WHERE age > 30
UNION
SELECT name FROM users WHERE active = TRUE
ORDER BY name;

-- Subqueries (scalar + IN-list)
SELECT name FROM users
WHERE id IN (SELECT user_id FROM orders WHERE total > 100);

-- Derived tables
SELECT t.name, t.cnt
FROM (
  SELECT name, COUNT(*) AS cnt
  FROM users
  GROUP BY name
) t
WHERE t.cnt > 1;
```

### Transactions

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
INSERT INTO accounts (id, balance) VALUES (1, 100);
UPDATE accounts SET balance = balance - 50 WHERE id = 1;

-- Savepoints
SAVEPOINT before_critical;
UPDATE accounts SET balance = balance + 50 WHERE id = 1;
ROLLBACK TO SAVEPOINT before_critical;
RELEASE SAVEPOINT before_critical;

COMMIT;

-- Auto-commit toggle
SET AUTOCOMMIT = OFF;

-- Batch mode
BEGIN BATCH;
INSERT INTO logs (msg) VALUES ('msg1');
INSERT INTO logs (msg) VALUES ('msg2');
INSERT INTO logs (msg) VALUES ('msg3');
END BATCH;
```

### Meta & Admin

```sql
SHOW TABLES;
SHOW CREATE TABLE users;
SHOW CREATE INDEXES FROM users;

EXPLAIN ANALYZE SELECT * FROM users WHERE age > 18;
ANALYZE TABLE users;   -- collect column statistics for the CBO
VACUUM TABLE users;

-- Hint to override max result rows (default 1M)
SELECT /* MAX_ROWS=5000000 */ * FROM huge_table;
```

### Prepared statements & cursors (via wire protocol)

```java
// Server-side prepared statement (?-placeholders + LRU plan cache)
String stmtId = client.prepareStatement(
  "SELECT name, age FROM users WHERE age > ? AND name LIKE ?"
);
Object rs = client.executePrepared(stmtId, 18, "Al%");
client.closePrepared(stmtId);

// Server-side cursor (fetch in batches)
String cursorId = client.openCursor("SELECT * FROM huge_table", 1000);
List<Map<String,Object>> batch = client.fetchCursor(cursorId);
client.closeCursor(cursorId);
```
