# Senior MongoDB Interview Guide
## Part 14 — MongoDB & Document Database Engineering (Questions 173–187)

This guide targets senior backend and Full-Stack Engineer interviews. It focuses on data modeling, indexing, aggregation, replication, sharding, transactions, concurrency, Node.js integration, and production operations.

> Examples use MongoDB query syntax, the official Node.js driver, and Mongoose where noted. Validate exact APIs against the version used in your application.

---

## 173. What is MongoDB? Explain its architecture and document model.

**MongoDB is a document-oriented NoSQL database** that stores records as BSON documents inside collections. BSON is a binary-encoded representation related to JSON, with additional data types.

### Relational vs document model

| Relational database | MongoDB |
|---|---|
| Tables | Collections |
| Rows | Documents |
| Columns | Fields |
| Foreign keys and joins | Embedded documents, references, and `$lookup` |
| Fixed relational schema is common | Flexible schema with optional validation |
| Normalize relationships | Model around access patterns; embed or reference |

### Example document

~~~javascript
{
  _id: ObjectId("65f000000000000000000001"),
  customerId: ObjectId("65f000000000000000000002"),
  status: "PAID",
  items: [
    { productId: "P100", quantity: 2, unitPrice: 499 }
  ],
  total: 998,
  createdAt: ISODate("2026-01-10T10:00:00Z")
}
~~~

### Core concepts

- **Database:** Container for collections.
- **Collection:** Group of documents, similar conceptually to a table.
- **Document:** BSON object with fields and values.
- **`_id`:** Unique identifier automatically created if not supplied.
- **Index:** Data structure that speeds up supported queries at a storage/write cost.
- **Replica set:** Multiple members maintaining the same dataset.
- **Sharded cluster:** Partitions data across shards for scale.

### When MongoDB fits

Use it when data is naturally document-shaped, reads/writes commonly access related data together, schemas evolve, and horizontal data distribution is relevant.

A relational database may be better when the workload depends heavily on joins, relational constraints, and multi-entity transactions. MongoDB supports transactions and joins, but the data model and query patterns should still suit the document approach.

**Interview answer:** “MongoDB stores BSON documents in collections. I model documents around application access patterns, embed data that is read and updated together, reference independently managed entities, and use indexes and aggregation pipelines for query workloads.”

---

## 174. Explain BSON, CRUD operations, and atomic updates.

MongoDB stores BSON rather than plain JSON. BSON supports types such as ObjectId, date, binary data, and numeric types.

### CRUD examples

~~~javascript
// Insert
await db.collection("users").insertOne({
  name: "Anita",
  email: "anita@example.com",
  status: "ACTIVE",
  createdAt: new Date()
});

// Find
const user = await db.collection("users").findOne({
  email: "anita@example.com"
});

// Update
await db.collection("users").updateOne(
  { _id: user._id },
  { $set: { status: "INACTIVE" } }
);

// Delete
await db.collection("users").deleteOne({ _id: user._id });
~~~

### Common update operators

| Operator | Purpose |
|---|---|
| `$set` | Set or replace selected fields |
| `$unset` | Remove fields |
| `$inc` | Increment a numeric field |
| `$push` | Append to an array |
| `$addToSet` | Add to array only if not already present |
| `$pull` | Remove matching array entries |
| `$currentDate` | Set a field to current date/time |
| `$min` / `$max` | Update only when comparison condition is met |

### Atomic update example

A single-document update is atomic. Put the quantity condition in the filter so concurrent requests cannot both decrement stock below zero.

~~~javascript
const result = await db.collection("inventory").updateOne(
  { productId: "P100", available: { $gte: 2 } },
  {
    $inc: { available: -2 },
    $currentDate: { updatedAt: true }
  }
);

if (result.modifiedCount !== 1) {
  throw new Error("Insufficient stock");
}
~~~

This is safer than reading a value into application memory and later writing a calculated value, which can lose updates under concurrency.

### updateOne vs replaceOne

- `updateOne()` applies update operators to selected fields.
- `replaceOne()` replaces the entire document, preserving immutable `_id` behavior.
- Be careful not to erase fields unintentionally with replacement operations.

### Upsert

An upsert inserts when no document matches. Use a unique index to ensure concurrent upserts cannot create duplicate logical records.

~~~javascript
await db.collection("preferences").updateOne(
  { userId: "user-10" },
  { $set: { theme: "dark" }, $setOnInsert: { createdAt: new Date() } },
  { upsert: true }
);
~~~

---

## 175. When should you embed documents and when should you use references?

This is one of the most important MongoDB data-modeling decisions.

### Embed

Store related data inside a parent document when it is usually read with the parent, has bounded size, shares a lifecycle with the parent, and benefits from single-document atomic updates.

Example: order snapshot with line items.

~~~javascript
{
  _id: ObjectId("..."),
  customerId: ObjectId("..."),
  items: [
    { productId: "P1", name: "Keyboard", unitPrice: 2500, quantity: 1 },
    { productId: "P2", name: "Mouse", unitPrice: 900, quantity: 2 }
  ],
  total: 4300
}
~~~

The order preserves the product name and price at purchase time even if the catalog changes later.

### Reference

Use references when related records are independently managed, large or unbounded, shared by many documents, or have separate lifecycle/access patterns.

~~~javascript
// orders
{
  _id: ObjectId("..."),
  customerId: ObjectId("..."),
  productIds: [ObjectId("...")]
}

// customers
{
  _id: ObjectId("..."),
  name: "Anita"
}
~~~

| Embed | Reference |
|---|---|
| Fewer round trips for common reads | Independent updates |
| Single-document atomic updates | Avoids duplicating large objects |
| Possible duplication | May require extra queries or `$lookup` |
| Document growth must be bounded | Referential integrity is generally application-managed |

### Important limits and design concerns

- MongoDB documents have a maximum BSON document size; do not use an ever-growing embedded array for unlimited events or comments.
- Unbounded one-to-many relationships should generally be in a separate collection.
- Referenced data does not automatically provide relational foreign-key enforcement.
- `$lookup` can join collections, but should be used deliberately and supported by indexes.

**Senior-level approach:** Start from access patterns and cardinality, not an abstract desire to normalize or denormalize everything.

---

## 176. What are MongoDB indexes? Explain common index types.

An index allows MongoDB to find matching documents without scanning every document in a collection. Without a suitable index, a query may use a collection scan (`COLLSCAN`); with a suitable index, it may use an index scan (`IXSCAN`).

### Common index types

**Single-field index**

~~~javascript
db.users.createIndex({ email: 1 }, { unique: true });
~~~

Useful for lookups by email. A unique index also enforces uniqueness subject to index options and data type behavior.

**Compound index**

~~~javascript
db.orders.createIndex({ status: 1, createdAt: -1 });
~~~

Supports queries using indexed field prefixes and compatible sort patterns.

**Multikey index**

An index on an array field. MongoDB indexes array elements.

~~~javascript
db.products.createIndex({ tags: 1 });
~~~

**Text index**

Supports text search on indexed text fields. For richer relevance and advanced search, evaluate dedicated search capabilities.

**TTL index**

Automatically removes documents after a configured time, useful for expiring sessions or temporary records.

~~~javascript
db.sessions.createIndex(
  { expiresAt: 1 },
  { expireAfterSeconds: 0 }
);
~~~

TTL deletion is asynchronous; it is not an exact real-time scheduler.

**Geospatial index**

Supports location-based queries such as `$near` and within-area searches.

**Partial index**

Indexes only documents matching a filter.

~~~javascript
db.users.createIndex(
  { email: 1 },
  { partialFilterExpression: { active: true } }
);
~~~

### Index trade-offs

- Faster reads and sorts for supported queries.
- More storage and memory usage.
- Inserts/updates/deletes require index maintenance.
- Too many indexes can slow writes and increase operational cost.
- Index design should reflect real query patterns.

**Interview answer:** “I build indexes from actual filter, sort, and projection patterns. I review explain plans and production query metrics, and balance read latency against write amplification and index memory.”

---

## 177. How do compound indexes work? Explain the ESR rule.

A compound index stores keys in a defined order. Field order matters.

~~~javascript
db.orders.createIndex({
  tenantId: 1,
  status: 1,
  createdAt: -1
});
~~~

This can support a query filtering by `tenantId` and `status`, then sorting by `createdAt` descending.

### Prefix property

A compound index on `{ a: 1, b: 1, c: 1 }` can efficiently support many queries using:
- `a`
- `a` and `b`
- `a`, `b`, and `c`

It generally does not provide the same efficient prefix access for a query only on `b`.

### ESR: Equality, Sort, Range

A common compound-index guideline:

1. **Equality:** Fields checked for exact equality.
2. **Sort:** Fields used to order results.
3. **Range:** Fields using operators such as `$gt`, `$lt`, or `$gte`.

Example query:

~~~javascript
db.orders.find({
  tenantId: "tenant-1",
  status: "PAID",
  total: { $gte: 1000 }
}).sort({ createdAt: -1 });
~~~

A starting candidate index:

~~~javascript
db.orders.createIndex({
  tenantId: 1,
  status: 1,
  createdAt: -1,
  total: 1
});
~~~

Exact order depends on selectivity, sort requirements, query shape, and data distribution. ESR is a heuristic, not a mechanical rule.

### Covered queries

A query may be covered when the index contains all fields needed for filtering and projection, allowing MongoDB to avoid fetching full documents. Confirm with explain output.

### Practical advice

- Include tenant/partition filters when most queries scope by them.
- Consider equality cardinality and selectivity.
- Avoid indexing fields rarely queried.
- Check whether a sort is satisfied by the index.
- Test representative production-like data volumes.

---

## 178. Explain MongoDB aggregation pipelines.

An aggregation pipeline processes documents through a sequence of stages. Each stage filters, groups, joins, or reshapes data.

| Stage | Purpose |
|---|---|
| `$match` | Filter documents |
| `$project` | Select or compute fields |
| `$group` | Aggregate by a key |
| `$sort` | Sort results |
| `$limit` / `$skip` | Restrict result set |
| `$unwind` | Expand array elements |
| `$lookup` | Join another collection |
| `$set` / `$addFields` | Add computed fields |
| `$count` | Count results |
| `$facet` | Run multiple sub-pipelines |
| `$replaceRoot` | Replace document root |

### Example: revenue by status

~~~javascript
const report = await db.collection("orders").aggregate([
  {
    $match: {
      tenantId: "tenant-1",
      createdAt: {
        $gte: new Date("2026-01-01T00:00:00Z"),
        $lt: new Date("2027-01-01T00:00:00Z")
      }
    }
  },
  {
    $group: {
      _id: "$status",
      orderCount: { $sum: 1 },
      totalRevenue: { $sum: "$total" },
      averageOrderValue: { $avg: "$total" }
    }
  },
  { $sort: { totalRevenue: -1 } },
  {
    $project: {
      status: "$_id",
      _id: 0,
      orderCount: 1,
      totalRevenue: 1,
      averageOrderValue: 1
    }
  }
]).toArray();
~~~

### Example: unwind line items

~~~javascript
db.orders.aggregate([
  { $unwind: "$items" },
  {
    $group: {
      _id: "$items.productId",
      quantitySold: { $sum: "$items.quantity" }
    }
  },
  { $sort: { quantitySold: -1 } }
]);
~~~

### Performance best practices

- Put selective `$match` stages early.
- Use indexes for initial filtering/sorting where possible.
- Project out fields no longer needed.
- Be cautious with `$unwind` on large arrays because it multiplies rows.
- Understand `$lookup` cardinality and index join keys.
- Avoid unbounded `$skip` for deep pagination.
- Review memory/disk behavior for large grouping/sorting operations.
- Inspect aggregation explain plans.

---

## 179. How do you investigate and optimize slow MongoDB queries?

Identify the query shape and inspect its execution plan.

### Explain example

~~~javascript
db.orders.find({
  tenantId: "tenant-1",
  status: "PENDING"
}).sort({
  createdAt: -1
}).limit(20).explain("executionStats");
~~~

### Important explain fields

- `winningPlan`: Selected execution plan.
- `stage`: Execution stages, such as `COLLSCAN` or `IXSCAN`.
- `nReturned`: Number of documents returned.
- `totalKeysExamined`: Number of index keys examined.
- `totalDocsExamined`: Number of documents examined.
- `executionTimeMillis`: Server execution time for that explain run.

A query examining many documents to return only a few may need a better index or more selective predicate. Interpret metrics with the query shape and workload context.

### Optimization workflow

1. Capture slow query shape and parameter distribution.
2. Run explain with execution statistics.
3. Check index usage and sort behavior.
4. Compare keys/docs examined to rows returned.
5. Inspect document size and projection.
6. Check server resource pressure and storage latency.
7. Add or adjust an index only when supported by evidence.
8. Benchmark reads and write overhead after the change.

Candidate index for tenant/status filter and creation-time sort:

~~~javascript
db.orders.createIndex({
  tenantId: 1,
  status: 1,
  createdAt: -1
});
~~~

Other causes include large documents, unbounded arrays, inefficient `$lookup`, deep offset pagination, low-selectivity filters, working set larger than memory, replication lag, disk I/O, and application-side N+1 queries.

**Senior-level point:** Indexes are not a universal solution. A write-heavy service with too many indexes can become slower overall.

---

## 180. What is a MongoDB replica set? How does failover work?

A **replica set** is a group of MongoDB nodes that maintain the same dataset for high availability and redundancy.

~~~text
              Application
                   |
             Primary node
              /       \
       Secondary     Secondary
~~~

- **Primary:** Receives writes.
- **Secondary:** Replicates and applies the primary's oplog; can serve reads if configured.
- **Arbiter:** Participates in elections without holding a copy of data; use only when the topology requires it and understand its limitations.

### How replication works

1. The primary applies writes and records operations in its oplog.
2. Secondaries replicate and apply operations.
3. Members maintain replication progress.
4. If the primary becomes unavailable, eligible members participate in an election.
5. A new primary is selected, and the driver discovers the topology change.

### During failover

- Writes may temporarily fail while a new primary is elected.
- Applications should use a MongoDB driver that supports replica-set discovery and retryable operations.
- Requests should handle transient network/topology errors.
- Business-level idempotency remains important.

### Connection string example

~~~text
mongodb://host1:27017,host2:27017,host3:27017/appdb?replicaSet=rs0
~~~

### Important concepts

- **Oplog:** Capped collection recording operations for replication.
- **Replication lag:** Delay between primary writes and secondary application.
- **Election:** Process to select a new primary.
- **Write concern:** Acknowledgment requirements for writes.

**Interview answer:** “Replica sets provide redundancy and automatic primary election. I configure the driver with the replica-set connection string, choose write concern based on durability needs, monitor replication lag, and make application retries safe.”

---

## 181. What is sharding in MongoDB? How do you choose a shard key?

**Sharding** distributes a collection's data across multiple shards. It is used to scale storage and workload horizontally.

~~~text
Application
    |
mongos query router
    |
Config servers (cluster metadata)
    |
+---------+---------+---------+
| Shard A | Shard B | Shard C |
+---------+---------+---------+
~~~

### Main components

- **Shard:** Holds a subset of sharded data; commonly deployed as a replica set.
- **mongos:** Routes queries to the relevant shard(s).
- **Config servers:** Store cluster metadata and configuration.

### Shard key characteristics

A good shard key should have high cardinality, balanced distribution, query alignment, low hotspot risk, and stable values where possible.

### Strategies

- **Ranged shard key:** Partitions by ordered key ranges. Good for range queries, but sequential keys can create hotspots for write-heavy workloads.
- **Hashed shard key:** Distributes values more evenly, but range queries may scatter across shards.
- **Compound shard key:** Combines fields to improve distribution and query targeting.

### Poor shard-key examples

- A low-cardinality status field such as `ACTIVE/INACTIVE`.
- A monotonically increasing timestamp for a write-heavy workload if it creates a hot range.
- A key unrelated to query patterns, causing scatter-gather operations.

### Targeted vs scatter-gather query

- A targeted query includes enough shard-key information to route to a subset of shards.
- A scatter-gather query must consult multiple/all shards and merge results.

Monitor chunk distribution, balancing, hotspots, per-shard load, and resharding/migration costs. Sharding does not automatically improve every workload; a single replica set may be simpler and sufficient.

---

## 182. Explain transactions and ACID in MongoDB.

MongoDB guarantees atomicity for single-document writes. Multi-document transactions allow operations across documents or collections to commit or abort together, subject to deployment and configuration requirements.

### ACID

- **Atomicity:** All transaction operations commit or none do.
- **Consistency:** Application invariants remain valid when enforced by schema, indexes, and transaction logic.
- **Isolation:** Concurrent transactions follow defined visibility semantics.
- **Durability:** Committed data durability depends on write concern and deployment configuration.

### Node.js transaction example

~~~javascript
const { MongoClient } = require("mongodb");

const client = new MongoClient(process.env.MONGODB_URI);
await client.connect();

const session = client.startSession();

try {
  await session.withTransaction(async () => {
    const debit = await client.db("shop").collection("accounts").updateOne(
      { accountId: "A", balance: { $gte: 100 } },
      { $inc: { balance: -100 } },
      { session }
    );

    if (debit.modifiedCount !== 1) {
      throw new Error("Insufficient funds");
    }

    await client.db("shop").collection("accounts").updateOne(
      { accountId: "B" },
      { $inc: { balance: 100 } },
      { session }
    );

    await client.db("shop").collection("transfers").insertOne(
      { from: "A", to: "B", amount: 100, createdAt: new Date() },
      { session }
    );
  });
} finally {
  await session.endSession();
  await client.close();
}
~~~

In a real service, manage the client at application lifecycle scope rather than creating/closing it for every request.

### When to use transactions

- Money transfers between accounts.
- Order and inventory updates that must succeed together.
- Multi-document invariants that cannot be modeled as one atomic document update.

Avoid transactions when a single-document atomic update solves the requirement or when a long-running workflow spans external services.

### Transaction considerations

- Transactions have additional coordination and resource cost.
- Keep them short.
- Avoid external network calls while a transaction is open.
- Handle transient transaction errors and commit-result uncertainty according to driver guidance.
- Use appropriate write concern and retry semantics.

---

## 183. Explain read concern, write concern, and read preference.

These settings control acknowledgment, consistency, and where reads are routed in a replica set or sharded deployment.

### Write concern

Write concern specifies the acknowledgment level expected from a write.

- `w: 1`: Acknowledged by the primary.
- `w: "majority"`: Acknowledged by a calculated majority of voting data-bearing members, subject to deployment configuration.
- `j: true`: Requests journal acknowledgment where supported/configured.

Higher durability requirements can increase latency.

~~~javascript
await db.collection("payments").insertOne(
  payment,
  { writeConcern: { w: "majority", j: true } }
);
~~~

### Read concern

Read concern controls consistency/isolation guarantees for returned data. Common levels include `local`, `available`, `majority`, `linearizable`, and `snapshot` in supported transaction/snapshot contexts. Exact guarantees depend on topology and operation context.

### Read preference

Read preference determines which replica-set members are eligible to serve reads:

- `primary`
- `primaryPreferred`
- `secondary`
- `secondaryPreferred`
- `nearest`

Secondary reads can reduce primary read load but may return stale data due to replication lag.

~~~javascript
const collection = db.collection("products")
  .withReadPreference("secondaryPreferred");

const products = await collection.find({
  category: "books"
}).toArray();
~~~

### How to choose

- Read-after-write flows often need primary reads or an appropriate causal-consistency strategy.
- Analytics may tolerate some replication lag.
- Critical payment state should not casually use a potentially stale secondary read.
- Higher durability and consistency requirements may increase latency.

**Interview answer:** “Write concern determines when the database acknowledges writes, read concern controls read consistency guarantees, and read preference routes reads to eligible replica-set members. I choose them based on the business consistency requirement, not only performance.”

---

## 184. How do you handle concurrent updates and avoid lost updates in MongoDB?

A single-document update is atomic. Conditional updates are a powerful way to enforce invariants without a multi-document transaction.

### Unsafe read-modify-write pattern

1. Request A reads balance = 100.
2. Request B reads balance = 100.
3. A writes 80.
4. B writes 70 based on its stale read.

One update can overwrite the other's result.

### Atomic operator approach

~~~javascript
const result = await accounts.updateOne(
  { accountId: "A", balance: { $gte: 20 } },
  {
    $inc: { balance: -20 },
    $currentDate: { updatedAt: true }
  }
);

if (result.modifiedCount !== 1) {
  throw new Error("Insufficient funds or account not found");
}
~~~

The condition and decrement are evaluated atomically for the matched document.

### Optimistic concurrency with version field

~~~javascript
const result = await db.collection("profiles").updateOne(
  { _id: profileId, version: expectedVersion },
  {
    $set: { displayName: "Anita" },
    $inc: { version: 1 }
  }
);

if (result.modifiedCount !== 1) {
  throw new Error("Concurrent modification; reload and retry");
}
~~~

This is useful when an update depends on previously read document state.

### Idempotency

For API operations that might be retried, store a unique idempotency key and result. Create a unique index to avoid duplicate effects.

### Key distinction

- Single-document atomicity does not make a multi-document workflow atomic.
- Use a transaction for multi-document invariants.
- Use an outbox or durable workflow for database + message-broker consistency.
- A network timeout does not prove a write failed; reconcile using operation IDs/idempotency keys.

---

## 185. How do you connect Node.js to MongoDB? Explain connection pooling and Mongoose.

The official MongoDB Node.js driver uses a connection pool for each server in the topology. Reuse a long-lived `MongoClient` rather than creating a new client for each HTTP request.

### Native driver connection pattern

~~~javascript
const { MongoClient } = require("mongodb");

const client = new MongoClient(process.env.MONGODB_URI, {
  maxPoolSize: 50,
  minPoolSize: 5,
  serverSelectionTimeoutMS: 5000
});

async function connectDatabase() {
  await client.connect();
  const db = client.db("application");
  await db.command({ ping: 1 });
  return db;
}
~~~

In an Express service, connect during application startup, inject database/collection dependencies into services, and close the client during graceful shutdown.

### Connection-pool considerations

- Size the pool based on concurrency, request patterns, and database capacity.
- More connections are not always faster; too many can overload the database.
- Monitor wait queues, pool checkout time, connection churn, and server latency.
- Reuse the client across requests.
- Avoid connecting/disconnecting per repository operation.

### Mongoose

Mongoose is an ODM (Object Document Mapper) for Node.js. It adds schemas, models, validation, middleware/hooks, and convenient document APIs.

~~~javascript
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true
  },
  name: { type: String, required: true },
  createdAt: { type: Date, default: Date.now }
}, {
  timestamps: true,
  versionKey: "version"
});

const User = mongoose.model("User", userSchema);

async function createUser(input) {
  return User.create(input);
}
~~~

### Native driver vs Mongoose

| Native driver | Mongoose |
|---|---|
| Lower-level database access | ODM abstractions |
| Direct control over MongoDB features | Schemas, model validation, middleware |
| Less abstraction overhead | Convenient modeling for many teams |
| Application manages conventions | ODM adds behavior and defaults |

Mongoose schema validation does not replace database-level authorization, unique indexes, or MongoDB collection validation. Some update methods have different validation defaults from document `.save()`.

### Production guidance

- Keep connection setup in one infrastructure module.
- Use dependency injection for testability.
- Handle startup failure explicitly.
- Reuse the connection pool.
- Configure timeouts and TLS/authentication.
- Do not log the full URI or credentials.
- Test transaction and index behavior against a replica-set-capable environment when needed.

---

## 186. What are MongoDB Change Streams?

Change Streams let applications subscribe to changes in collections, databases, or deployments. They are useful for event-driven integrations and real-time updates.

### How it works

MongoDB exposes a stream of change events derived from the replication oplog. The application can watch insert, update, replace, delete, and other supported change types.

### Node.js example

~~~javascript
const changeStream = db.collection("orders").watch([
  {
    $match: {
      operationType: { $in: ["insert", "update", "replace"] }
    }
  }
]);

try {
  for await (const event of changeStream) {
    console.log("Change received:", {
      operation: event.operationType,
      documentKey: event.documentKey
    });

    // Trigger an idempotent downstream action.
  }
} finally {
  await changeStream.close();
}
~~~

### Resume tokens

Change events include a resume token. Persisting it allows an application to resume from a prior position when supported by oplog history and deployment state.

### Use cases

- Update a search index.
- Refresh a cache.
- Push real-time updates to clients.
- Trigger downstream processing.
- Synchronize selected data to another system.

### Reliability considerations

- Change stream consumers should be idempotent.
- Persist resume tokens only after processing is safely completed.
- Handle invalid/expired resume tokens and resynchronization.
- Monitor consumer lag and oplog window.
- Use bounded concurrency and ordering-aware processing.
- Change Streams require a replica set or sharded cluster; a standalone server does not provide the same capability.
- For an event that must be emitted exactly with a database change, consider the transactional outbox pattern rather than assuming an arbitrary external side effect is atomic with stream processing.

---

## 187. How do you secure, back up, and operate MongoDB in production?

Database security and operations should be designed before production data is loaded.

### Security checklist

**Authentication**
- Enable authentication.
- Use strong credential management or supported identity-based authentication.
- Rotate credentials.
- Avoid shared administrator accounts.

**Authorization**
- Use role-based access control.
- Give each service only the collection/database permissions it needs.
- Separate read-only, migration, and application roles.
- Do not use root/admin credentials in application services.

**Network security**
- Use TLS.
- Restrict network access to trusted application networks.
- Avoid exposing database ports publicly.
- Apply private networking or allowlists for managed deployments.

**Data protection**
- Encrypt data at rest and in transit.
- Protect backups and snapshots.
- Limit production data access.
- Mask or anonymize sensitive data in non-production environments.
- Define retention and deletion requirements.

**Application safety**
- Validate inputs and construct query objects safely.
- Avoid building raw filters from untrusted user objects.
- Do not allow arbitrary operators or database commands from client input.
- Keep driver and server versions patched.

### Backup and recovery

A backup strategy should define:

- **RPO (Recovery Point Objective):** acceptable data-loss window.
- **RTO (Recovery Time Objective):** acceptable recovery duration.
- Backup frequency and retention.
- Point-in-time recovery requirements.
- Encryption and access controls.
- Restore testing schedule.

A backup is not proven until restore testing succeeds. Test recovery into an isolated environment and verify indexes, users/roles, application behavior, and data consistency.

### Operational monitoring

Monitor CPU, memory, disk utilization/IOPS, connections and pool pressure, query latency and slow query logs, index usage, cache/working-set behavior, replication lag, oplog window, chunk distribution, shard imbalance, backup completion, restore tests, and storage growth.

### Production change management

- Review schema/index changes before deployment.
- Plan expensive index builds for the environment.
- Test migrations on representative data volumes.
- Roll out application changes compatibly.
- Use feature flags for risky query changes.
- Maintain an incident and failover runbook.

**Interview answer:** “I secure MongoDB with authentication, least-privilege roles, network restrictions, TLS, and encrypted backups. Operationally I monitor query plans, replication lag, connection pressure, storage, and index usage. I define RPO/RTO and regularly test restores rather than assuming successful backups are sufficient.”

---

# MongoDB senior interview revision checklist

- [ ] Explain BSON, documents, collections, and `_id`.
- [ ] Choose embedding vs referencing based on access patterns and cardinality.
- [ ] Implement atomic updates using `$inc` and conditional filters.
- [ ] Design single-field, compound, multikey, TTL, and partial indexes.
- [ ] Apply ESR as a guideline and validate with explain plans.
- [ ] Build aggregation pipelines with `$match`, `$group`, `$lookup`, and `$unwind`.
- [ ] Explain replica sets, oplog, elections, and replication lag.
- [ ] Choose a shard key based on distribution and query targeting.
- [ ] Explain multi-document transactions and their costs.
- [ ] Choose read/write concerns and read preferences based on consistency needs.
- [ ] Reuse Node.js driver connection pools.
- [ ] Explain Change Streams, resume tokens, and idempotent consumers.
- [ ] Secure database access and test backup restoration.

# Suggested hands-on project

Build a **multi-tenant order and inventory service using Node.js + MongoDB**:

1. Model customers, products, orders, inventory, and audit events.
2. Decide which order data should be embedded and which data should be referenced.
3. Add unique, compound, TTL, and multikey indexes based on query patterns.
4. Implement order creation with conditional inventory updates.
5. Use transactions for multi-document invariants where required.
6. Build aggregation endpoints for sales and product analytics.
7. Add cursor pagination and explain-plan checks.
8. Connect through a singleton MongoDB client with a bounded connection pool.
9. Use Change Streams for an idempotent read-model/cache update.
10. Add tenant-level authorization, schema validation, and audit logging.11. Add replica-set integration tests, load tests, and backup/restore practice.
12. Document sharding considerations and operational dashboards.

This project provides interview stories covering MongoDB data modeling, indexing, aggregation, concurrency, replication, transactions, Node.js integration, and production operations.