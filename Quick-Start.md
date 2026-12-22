# Quick Start

### Requirements

- JDK 21+ (verified with JDK 21 LTS)
- Maven 3.9+ (or use Maven bundled with IntelliJ IDEA)

### Build from source

```bash
git clone https://github.com/Reider85/dieseldb.git
cd dieseldb

# Quick test (fast profile: smoke, query, index)
mvn -Pfast test

# Aggregated test suite (all tag groups)
mvn -Pall test

# Build JAR
mvn package

# Install to local Maven repository
mvn install
```

### Start server

```bash
# Linux/macOS
./start-server.sh

# Windows
start-server.bat
```

Default port: **3306** (binary protocol v2), legacy port: **5440** (deprecated Java Object Serialization — disable in production). The libpq endpoint starts on **5432**, metrics on **9090**.

### Connect via CLI client

```bash
# Linux/macOS
./start-client.sh

# Windows
start-client.bat
```

Interactive REPL prompt: `diesel> `

### Demo

A short terminal demo — connect with the CLI client, create a table, run DML, a window-function query and `EXPLAIN` (all output below is from a real session):

![DieselDB CLI demo](https://raw.githubusercontent.com/Reider85/dieseldb/main/assets/demo.gif)

### Embedded mode (in-process)

```java
import diesel.Database;
import diesel.DieselDatabase;

// Create in-memory database (default)
Database db = new Database();

// Or with persistent storage
Database db = new Database("/path/to/data/dir");

// Execute SQL
Object result = db.executeQuery("SELECT * FROM users WHERE age > 18", null);

// With explicit transaction
UUID txId = db.beginTransaction(IsolationLevel.READ_COMMITTED);
db.executeQuery("INSERT INTO users (name, age) VALUES ('Alice', 30)", txId);
db.executeQuery("UPDATE users SET age = 31 WHERE name = 'Alice'", txId);
db.executeQuery("COMMIT", txId);

db.close();
```

### Network mode (client-server)

```java
import diesel.DatabaseClient;

DatabaseClient client = new DatabaseClient("localhost", 3306, "admin", "password");
client.connect();

Object result = client.executeQuery("SELECT name, age FROM users WHERE active = TRUE");

// Prepared statement
String stmtId = client.prepareStatement("SELECT * FROM users WHERE age > ? AND name LIKE ?");
Object rs = client.executePrepared(stmtId, 18, "Al%");

// Server-side cursor
String cursorId = client.openCursor("SELECT * FROM large_table", 1000);
List<Map<String,Object>> batch = client.fetchCursor(cursorId);
client.closeCursor(cursorId);

client.disconnect();
```
