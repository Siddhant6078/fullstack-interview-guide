# Senior Python Developer Interview Guide

## Part 9 --- Database, SQL & ORM (Questions 118--129)

Database knowledge is essential for senior backend interviews. This
guide covers relational fundamentals, SQL joins, normalization,
indexing, transactions, isolation, connection pooling, SQL vs NoSQL, ORM
performance, and transaction handling in Python.

> **Examples:** SQL examples use PostgreSQL-style syntax where useful.
> ORM examples use SQLAlchemy 2.x and Django ORM conventions. Some
> behavior---especially isolation levels, index types, and
> locking---varies by database engine.

------------------------------------------------------------------------

## 118. What are primary keys and foreign keys?

A **primary key (PK)** uniquely identifies each row in a table. A
**foreign key (FK)** references a candidate/primary key in another table
(or sometimes the same table) to enforce referential integrity.

### Primary key

Properties: - Values must be unique. - A primary key cannot be `NULL`. -
A table has one primary-key constraint, which may consist of multiple
columns (composite primary key). - It is commonly backed by a unique
index, depending on the database.

### Foreign key

A foreign key ensures that a referenced row exists, subject to the
configured delete/update action.

### SQL example

``` sql
CREATE TABLE departments (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE employees (
    id BIGINT PRIMARY KEY,
    name VARCHAR(120) NOT NULL,
    department_id BIGINT,
    CONSTRAINT fk_employee_department
        FOREIGN KEY (department_id)
        REFERENCES departments(id)
        ON DELETE SET NULL
);
```

The `department_id` column can be `NULL` because the relationship is
optional. If a department is deleted, its employees remain and their
department reference is set to `NULL`.

Common FK actions include: - `RESTRICT` / `NO ACTION`: prevent
deletion/update while references exist (exact timing semantics vary). -
`CASCADE`: propagate delete/update to referencing rows. - `SET NULL`:
set the FK to `NULL` (column must permit nulls). - `SET DEFAULT`: set
the FK to its default where supported and valid.

### Composite primary key

``` sql
CREATE TABLE course_enrollments (
    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,
    enrolled_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (student_id, course_id)
);
```

This guarantees a student can enroll in a given course only once.

### SQLAlchemy example

``` python
from sqlalchemy import ForeignKey, String
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship

class Base(DeclarativeBase):
    pass

class Department(Base):
    __tablename__ = "departments"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100), unique=True)
    employees: Mapped[list["Employee"]] = relationship(back_populates="department")

class Employee(Base):
    __tablename__ = "employees"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(120))
    department_id: Mapped[int | None] = mapped_column(
        ForeignKey("departments.id", ondelete="SET NULL"),
        nullable=True,
        index=True,
    )
    department: Mapped[Department | None] = relationship(back_populates="employees")
```

### Interview discussion

-   Use a primary key to identify rows independently of mutable business
    attributes such as email or username.
-   A foreign key protects data integrity even when writes come from
    multiple application services.
-   Index foreign-key columns when joins/deletes/updates need them; some
    databases do not automatically create an index on the referencing
    column.
-   Choose `CASCADE` carefully: it can delete more data than expected.
-   A UUID can be useful for distributed ID generation or avoiding
    sequential IDs in public URLs, but has storage/index trade-offs
    compared with integer keys.

------------------------------------------------------------------------

## 119. Explain SQL joins.

A join combines rows from two or more tables based on a related column
or join condition.

Assume:

``` sql
CREATE TABLE customers (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT,
    total NUMERIC(10, 2),
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);
```

### INNER JOIN

Returns only rows with a match on both sides.

``` sql
SELECT c.name, o.id, o.total
FROM customers c
INNER JOIN orders o ON o.customer_id = c.id;
```

A customer with no orders does not appear.

### LEFT JOIN

Returns every row from the left table and matching rows from the right.
If no match exists, right-side columns are `NULL`.

``` sql
SELECT c.name, o.id, o.total
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id;
```

Useful for finding customers with no orders:

``` sql
SELECT c.id, c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.id IS NULL;
```

### RIGHT JOIN

Returns every row from the right table and matching rows from the left.

``` sql
SELECT c.name, o.id
FROM customers c
RIGHT JOIN orders o ON o.customer_id = c.id;
```

Many teams rewrite this as a LEFT JOIN by swapping table order for
readability.

### FULL OUTER JOIN

Returns matched rows plus unmatched rows from both sides, filling
missing columns with `NULL`.

``` sql
SELECT c.id AS customer_id, o.id AS order_id
FROM customers c
FULL OUTER JOIN orders o ON o.customer_id = c.id;
```

Support differs by database; for example, MySQL does not provide native
`FULL OUTER JOIN` syntax.

### CROSS JOIN

Returns the Cartesian product: every row from the first table paired
with every row from the second.

``` sql
SELECT c.name, p.product_name
FROM customers c
CROSS JOIN products p;
```

If there are 10 customers and 20 products, the result has 200
combinations.

### SELF JOIN

A table joins to itself, for example an employee-to-manager
relationship.

``` sql
SELECT employee.name AS employee,
       manager.name AS manager
FROM employees employee
LEFT JOIN employees manager
    ON employee.manager_id = manager.id;
```

### Join comparison

  Join         Result
  ------------ --------------------------------------------------
  INNER        Only matching rows
  LEFT         All left rows plus matching right rows
  RIGHT        All right rows plus matching left rows
  FULL OUTER   All rows from both sides, matched where possible
  CROSS        Every possible pair
  SELF         A table joined to itself

**Important interview trap: filter placement matters.**

This query can effectively turn a LEFT JOIN into an INNER JOIN:

``` sql
SELECT c.name, o.id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.status = 'paid';
```

Rows with no order have `o.status = NULL`, so the `WHERE` condition
removes them. If you want all customers and only matching paid orders,
move the condition into the join:

``` sql
SELECT c.name, o.id
FROM customers c
LEFT JOIN orders o
    ON o.customer_id = c.id
   AND o.status = 'paid';
```

------------------------------------------------------------------------

## 120. What is database normalization?

Normalization is the process of structuring relational data to reduce
duplication and prevent insert, update, and delete anomalies. It
decomposes data into related tables and uses keys/constraints to
preserve relationships.

### Example of an unnormalized design

    order_id customer_name   customer_email     product_1   product_2
  ---------- --------------- ------------------ ----------- -----------
         101 Asha            asha@example.com   Keyboard    Mouse
         102 Asha            asha@example.com   Monitor     NULL

Problems: - Customer information is repeated. - Adding more products
requires more columns. - Updating an email requires updating multiple
rows. - It is difficult to represent an order with a variable number of
items.

### A normalized design

``` sql
CREATE TABLE customers (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customers(id),
    created_at TIMESTAMP NOT NULL
);

CREATE TABLE products (
    id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    price NUMERIC(10, 2) NOT NULL
);

CREATE TABLE order_items (
    order_id BIGINT NOT NULL REFERENCES orders(id),
    product_id BIGINT NOT NULL REFERENCES products(id),
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(10, 2) NOT NULL,
    PRIMARY KEY (order_id, product_id)
);
```

The order item stores `unit_price` as the price agreed at purchase time.
This is a deliberate historical snapshot: it should not change when the
current product price changes.

### Normal forms

**First Normal Form (1NF)** - Each column contains an atomic value for
the chosen data model. - No repeating groups such as `product_1`,
`product_2`, etc. - Each row can be identified.

**Second Normal Form (2NF)** - Must satisfy 1NF. - Every non-key
attribute depends on the whole candidate key, not just part of a
composite key. - Relevant when a table has a composite candidate key.

**Third Normal Form (3NF)** - Must satisfy 2NF. - Non-key attributes
should not depend transitively on a candidate key through another
non-key attribute. - Informally: non-key facts should describe the key,
the whole key, and nothing but the key.

**BCNF (Boyce--Codd Normal Form)** - A stronger form of 3NF: every
determinant must be a candidate key.

### When would you denormalize?

Denormalization intentionally duplicates or precomputes data to improve
read performance or simplify read paths. Examples include: -
Materialized summary tables. - Cached counters. - Search/read models. -
Reporting tables.

Denormalization adds consistency work: every write path must update or
rebuild the duplicated representation reliably.

**Senior-level answer:** "I normalize transactional data to preserve
integrity and avoid anomalies. I denormalize selectively when profiling
shows a read bottleneck, and I define how the duplicated data is
refreshed and reconciled."

------------------------------------------------------------------------

## 121. What are database indexes?

An index is a data structure that helps the database locate rows without
scanning the entire table. Common relational database indexes use
B-trees, though other types exist.

### Without an index

``` sql
SELECT *
FROM users
WHERE email = 'asha@example.com';
```

Without a suitable index, the database may scan many or all rows.

### Create an index

``` sql
CREATE INDEX idx_users_email ON users(email);
```

For uniqueness:

``` sql
CREATE UNIQUE INDEX uq_users_email ON users(email);
```

A unique constraint is the clearest way to express a uniqueness rule in
schema design; the database typically implements it using a unique
index.

### Common index types

-   **B-tree:** General-purpose equality, range, and ordering
    operations; default in many relational databases.
-   **Hash:** Equality lookups in systems that support it; fewer query
    patterns than B-tree.
-   **GIN (PostgreSQL):** Useful for composite/inverted data such as
    arrays, JSONB, and full-text search.
-   **GiST (PostgreSQL):** Extensible index family used for geometric,
    range, and other specialized operators.
-   **BRIN (PostgreSQL):** Compact block-range summaries, useful for
    very large tables with naturally correlated data such as time-series
    records.
-   **Partial index:** Indexes only rows satisfying a predicate.
-   **Expression/function index:** Indexes a computed expression, such
    as `lower(email)`.

Example PostgreSQL partial index:

``` sql
CREATE INDEX idx_active_users_created
ON users(created_at DESC)
WHERE is_active = TRUE;
```

### Benefits

-   Faster filtering and joins.
-   Faster ordering and some grouping operations.
-   Unique constraints.
-   Potentially covering/index-only reads.

### Costs

-   Extra disk storage.
-   Slower inserts, updates, and deletes because indexes must be
    maintained.
-   More maintenance and potential bloat.
-   Poorly chosen indexes can increase write cost without helping
    queries.

### Inspect a query plan

``` sql
EXPLAIN
SELECT id, email
FROM users
WHERE email = 'asha@example.com';
```

In PostgreSQL, `EXPLAIN (ANALYZE, BUFFERS)` executes the query and
reports actual timing and buffer behavior. Use care on expensive queries
and production systems.

**Important:** An index is not guaranteed to be used. The optimizer
chooses a plan based on statistics, selectivity, table size, available
indexes, and estimated costs. A sequential scan can be correct and
faster for a query returning a large fraction of the table.

------------------------------------------------------------------------

## 122. What is a composite index?

A composite index contains more than one column. It is useful when
queries commonly filter or sort using a combination of those columns.

### Example

``` sql
CREATE INDEX idx_orders_customer_status_created
ON orders(customer_id, status, created_at DESC);
```

This can help queries such as:

``` sql
SELECT id, created_at, total
FROM orders
WHERE customer_id = 42
  AND status = 'paid'
ORDER BY created_at DESC;
```

### Column order matters

Many B-tree composite indexes follow the **leftmost-prefix** principle.
An index on `(customer_id, status, created_at)` is generally useful for
predicates beginning with: - `customer_id` - `customer_id, status` -
`customer_id, status, created_at`

It may not be as useful for a query filtering only on `status`, because
the leading `customer_id` column is unconstrained. Exact optimizer
behavior depends on the database engine and query.

### Equality and range predicates

A common design heuristic is: 1. Put columns frequently used in equality
predicates early. 2. Then consider range/order columns. 3. Match the
index to real query patterns and sort direction.

Do not apply this mechanically: selectivity, workload, index-only
opportunities, and other predicates matter.

### SQLAlchemy composite index

``` python
from sqlalchemy import Index, Integer, String
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase):
    pass

class Order(Base):
    __tablename__ = "orders"

    id: Mapped[int] = mapped_column(primary_key=True)
    customer_id: Mapped[int] = mapped_column(Integer)
    status: Mapped[str] = mapped_column(String(20))
    created_at: Mapped[str] = mapped_column(String(30))

    __table_args__ = (
        Index(
            "ix_orders_customer_status_created",
            "customer_id",
            "status",
            "created_at",
        ),
    )
```

In a real model, use a proper timezone-aware datetime column for
`created_at`, not a string; the string type above keeps the index
example compact.

### Composite vs multiple single-column indexes

A composite index can satisfy a multi-column access pattern and ordering
more efficiently. Multiple single-column indexes may be combined by some
database optimizers, but this is not always as efficient and can have
different write/storage costs.

**Interview tip:** Ask for the actual query patterns and inspect the
query plan before choosing column order. Avoid creating a composite
index just because a table has several columns.

------------------------------------------------------------------------

## 123. What are ACID properties?

ACID describes four properties expected from reliable database
transactions.

### Atomicity

All operations in a transaction succeed together, or the transaction is
rolled back.

Example: a bank transfer must debit one account and credit another; it
must not commit only one side.

### Consistency

A transaction moves the database from one valid state to another,
preserving defined constraints and invariants. Consistency depends on
application logic and database constraints, not just the transaction
mechanism.

### Isolation

Concurrent transactions should not interfere in ways prohibited by the
selected isolation level. The exact guarantees vary by database and
isolation implementation.

### Durability

Once a transaction commits successfully, its changes survive failures
according to the database's durability configuration and guarantees.

### Example: transfer funds

``` sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1 AND balance >= 100;

-- Application must verify exactly one row was updated.
UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

If validation fails or an operation errors, issue `ROLLBACK`. In real
code, validate affected-row counts and use a transaction-safe
implementation.

### Python SQLAlchemy example

``` python
from sqlalchemy import select
from sqlalchemy.orm import Session

def transfer_money(
    session: Session,
    from_account_id: int,
    to_account_id: int,
    amount: int,
) -> None:
    if amount <= 0:
        raise ValueError("Amount must be positive")

    with session.begin():
        source = session.execute(
            select(Account)
            .where(Account.id == from_account_id)
            .with_for_update()
        ).scalar_one()

        destination = session.execute(
            select(Account)
            .where(Account.id == to_account_id)
            .with_for_update()
        ).scalar_one()

        if source.balance < amount:
            raise ValueError("Insufficient funds")

        source.balance -= amount
        destination.balance += amount
```

The context manager commits if the block succeeds and rolls back if an
exception escapes. The database schema should also enforce suitable
constraints, and the lock strategy should be designed consistently to
reduce deadlocks (for example, lock rows in a deterministic ID order).

------------------------------------------------------------------------

## 124. What is transaction isolation?

Transaction isolation controls how concurrent transactions observe each
other's changes. It balances correctness and concurrency.

### Common anomalies

**Dirty read:** A transaction reads another transaction's uncommitted
changes. If the other transaction rolls back, the reader observed data
that never committed.

**Non-repeatable read:** A transaction reads the same row twice and sees
different committed values because another transaction updated it.

**Phantom read:** Repeating a range query returns a different set of
rows because another transaction inserted or deleted matching rows.

**Lost update:** Two transactions read the same value and both write
changes based on that old value, causing one update to overwrite the
other. Whether this is prevented depends on isolation and locking
strategy.

### Standard isolation levels

  -----------------------------------------------------------------------
  Isolation level   Dirty reads       Non-repeatable    Phantoms
                                      reads             
  ----------------- ----------------- ----------------- -----------------
  Read Uncommitted  Possible in       Possible          Possible
                    standard model                      

  Read Committed    Prevented         Possible          Possible

  Repeatable Read   Prevented         Prevented         Standard model
                                                        permits; engine
                                                        behavior varies

  Serializable      Prevented         Prevented         Prevented through
                                                        serializable
                                                        behavior
  -----------------------------------------------------------------------

Actual database implementations differ. For example, PostgreSQL treats
`READ UNCOMMITTED` as `READ COMMITTED`, and its `REPEATABLE READ` uses
snapshot isolation with behavior that differs from the minimum SQL
standard table.

### Set isolation in PostgreSQL

``` sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT balance FROM accounts WHERE id = 1;
-- Other statements in the same transaction

COMMIT;
```

### Pessimistic locking

``` sql
SELECT *
FROM accounts
WHERE id = 1
FOR UPDATE;
```

This locks selected rows for update until the transaction ends (subject
to database-specific behavior).

### Optimistic concurrency control

Use a version column:

``` sql
UPDATE documents
SET content = 'new content',
    version = version + 1
WHERE id = 10
  AND version = 4;
```

If zero rows are updated, another transaction changed the record first.
The application can return a conflict and ask the client to
retry/reload.

### How to choose?

-   Use the default isolation level when it satisfies the business
    invariant.
-   Use row locks for critical read-modify-write operations.
-   Use optimistic version checks when conflicts are relatively rare.
-   Use serializable transactions for invariants that require stronger
    guarantees, and implement retry handling for serialization failures.
-   Keep transactions short and avoid network calls while holding locks.

**Senior-level point:** Isolation level alone does not solve every
business race. Constraints, unique indexes, conditional updates, row
locks, idempotency, and retry logic often work together.

------------------------------------------------------------------------

## 125. What is database connection pooling?

A connection pool maintains a reusable set of database connections.
Instead of establishing a new TCP/database connection for every request,
an application checks out an existing connection and returns it to the
pool when finished.

### Why pooling matters

Creating a database connection can involve: - Network setup and
authentication. - TLS negotiation. - Database backend/session
initialization. - Resource allocation on the database server.

Pooling reduces connection setup overhead and controls how many
concurrent connections the application opens.

### SQLAlchemy example

``` python
from sqlalchemy import create_engine

engine = create_engine(
    "postgresql+psycopg://user:password@localhost:5432/appdb",
    pool_size=10,
    max_overflow=20,
    pool_timeout=30,
    pool_recycle=1800,
    pool_pre_ping=True,
)
```

Key options: - `pool_size`: number of persistent pooled connections. -
`max_overflow`: temporary connections allowed above pool size. -
`pool_timeout`: wait time for a connection before raising an error. -
`pool_recycle`: recycle old connections after a configured age. -
`pool_pre_ping`: test a connection before using it to detect stale
connections.

Use a secret manager or environment variable for credentials; do not
hardcode them.

### FastAPI session lifecycle

``` python
from collections.abc import Generator
from sqlalchemy.orm import Session, sessionmaker

SessionLocal = sessionmaker(bind=engine, autoflush=False)

def get_db() -> Generator[Session, None, None]:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

Closing the SQLAlchemy session returns its checked-out connection to the
pool (unless it is invalidated).

### Pool sizing

Suppose an application runs 4 worker processes, each with a pool size of
10 and overflow of 5. The application could potentially open up to 60
connections (depending on usage and pool behavior). Add connections from
background workers, migrations, admin jobs, and other services when
estimating total database connections.

### Common problems

-   Pool exhaustion due to sessions/connections not being released.
-   Too many workers each creating large pools.
-   Database connection limit exceeded.
-   Stale connections after network/database restarts.
-   Long-running transactions holding connections.
-   Using one synchronous connection/session concurrently from multiple
    tasks.

**Senior-level answer:** "I size pools based on total replicas/workers
and the database's connection budget, monitor checkout wait time and
pool utilization, release sessions reliably, and avoid increasing pool
sizes without checking database saturation."

------------------------------------------------------------------------

## 126. SQL vs NoSQL?

SQL databases are typically relational and use tables, schemas,
relationships, constraints, and SQL. NoSQL is a broad category that
includes document, key-value, wide-column, and graph databases.

### Comparison

  -----------------------------------------------------------------------
  Area                    SQL / relational        NoSQL
  ----------------------- ----------------------- -----------------------
  Data model              Tables and              Document, key-value,
                          relationships           wide-column, graph,
                                                  etc.

  Schema                  Usually explicit schema Often flexible or
                                                  application-managed

  Relationships           Joins and foreign keys  Often embedded,
                                                  denormalized, or
                                                  represented through
                                                  references

  Transactions            Strong transaction      Varies by product; many
                          support is common       support transactions
                                                  with different
                                                  scope/semantics

  Query language          SQL standard with       Product-specific
                          dialect differences     query/API models

  Scaling                 Vertical and horizontal Often designed around
                          options; sharding       distributed
                          possible                partitioning, but
                                                  varies

  Best fit                Structured              Workloads suited to the
                          transactional data and  specific NoSQL data
                          relational integrity    model
  -----------------------------------------------------------------------

### Types of NoSQL databases

-   **Document:** MongoDB; stores JSON-like documents.
-   **Key-value:** Redis; maps keys to values and supports data
    structures.
-   **Wide-column:** Cassandra; designed for partitioned, high-volume
    workloads.
-   **Graph:** Neo4j; models nodes and relationships.

### Example relational schema

``` sql
CREATE TABLE customers (
    id BIGINT PRIMARY KEY,
    name TEXT NOT NULL
);

CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customers(id),
    total NUMERIC(10, 2) NOT NULL
);
```

### Example MongoDB document

``` javascript
{
  "_id": "order-101",
  "customer": {
    "id": "customer-42",
    "name": "Asha"
  },
  "items": [
    {"product_id": "p-1", "quantity": 2, "unit_price": 25.00},
    {"product_id": "p-2", "quantity": 1, "unit_price": 50.00}
  ],
  "total": 100.00
}
```

### When to choose SQL

-   Strong relationships and referential integrity.
-   Complex joins and reporting.
-   Financial/transactional workflows.
-   Constraints and multi-row transactions.

### When to choose NoSQL

Choose based on the particular database: - Document data with evolving
nested structures. - Very high-throughput key-value access or caching. -
Wide-column workloads with known partition/query patterns. -
Relationship traversal suited to graph queries.

### Can an application use both?

Yes. A polyglot persistence architecture may use PostgreSQL for
transactional records, Redis for caching/session/rate-limit data, and a
document store for a specialized document workload. Each additional
database adds operational, consistency, backup, and observability
complexity.

**Interview trap:** "NoSQL is always faster and scales better" is
inaccurate. The right database depends on access patterns, consistency
needs, data model, operational capability, and measured workload.

------------------------------------------------------------------------

## 127. What is the N+1 query problem?

The N+1 problem occurs when an application executes one query to fetch a
collection of records and then an additional query for each record to
fetch related data.

If there are N parent records, the total can be 1 + N queries.

### Example with SQLAlchemy

Problematic pattern:

``` python
orders = session.scalars(select(Order)).all()

for order in orders:
    print(order.customer.name)
```

If `customer` is lazily loaded, this can issue one query for orders and
one customer query per order.

### Fix with `joinedload`

``` python
from sqlalchemy import select
from sqlalchemy.orm import joinedload

statement = select(Order).options(joinedload(Order.customer))
orders = session.scalars(statement).all()

for order in orders:
    print(order.customer.name)
```

For collection relationships, joined eager loading can multiply result
rows. SQLAlchemy 2.x commonly requires `unique()` when consuming results
with joined eager-loaded collections:

``` python
statement = select(Order).options(joinedload(Order.items))
orders = session.scalars(statement).unique().all()
```

### Fix with `selectinload`

``` python
from sqlalchemy.orm import selectinload

statement = select(Order).options(
    selectinload(Order.items).selectinload(OrderItem.product)
)
orders = session.scalars(statement).all()
```

`selectinload` fetches related collections using one or more additional
`IN (...)` queries and is often a good choice for collection
relationships.

### Django equivalent

Bad:

``` python
orders = Order.objects.all()
for order in orders:
    print(order.customer.email)
```

Better:

``` python
orders = Order.objects.select_related("customer")
```

For many-valued relations:

``` pythonorders = Order.objects.prefetch_related("items__product")
```

### How to detect it

-   Count SQL queries per request.
-   Inspect logs/traces and identify repeated similar queries.
-   Use Django Debug Toolbar or SQLAlchemy query instrumentation.
-   Add query-count tests for critical endpoints.

**Important:** Eager loading everything can create huge joins and large
memory usage. Choose the relationship-loading strategy based on
cardinality and what the endpoint actually returns.

------------------------------------------------------------------------

## 128. How do you optimize slow database queries?

Use a systematic process rather than adding indexes randomly.

### Step 1: Measure and reproduce

Collect: - Endpoint p50/p95/p99 latency. - Query count and duration. -
Rows returned and rows scanned. - Lock waits and connection pool
waits. - CPU, memory, I/O, and cache hit ratio.

### Step 2: Inspect the execution plan

PostgreSQL:

``` sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, total
FROM orders
WHERE customer_id = 42
  AND status = 'paid'
ORDER BY created_at DESC
LIMIT 50;
```

Look for: - Sequential scans over large tables where selective indexed
access is expected. - Expensive nested loops or joins. - Sorts spilling
to disk. - Large estimated vs actual row-count differences. - High
buffer reads. - Filters applied after reading too many rows.

`EXPLAIN ANALYZE` runs the query. Use care with expensive statements and
production systems.

### Step 3: Add/adjust indexes

For the example query:

``` sql
CREATE INDEX idx_orders_customer_status_created
ON orders(customer_id, status, created_at DESC);
```

Validate that the index helps the real query and does not create
unacceptable write overhead.

### Step 4: Avoid selecting unnecessary data

Bad:

``` sql
SELECT * FROM orders WHERE customer_id = 42;
```

Better when only a few columns are needed:

``` sql
SELECT id, total, created_at
FROM orders
WHERE customer_id = 42;
```

Smaller rows reduce I/O, network transfer, and object hydration.

### Step 5: Fix N+1 and inefficient joins

Use eager loading or rewrite queries to fetch related data in batches.
Verify the result with query counts and plans.

### Step 6: Paginate and bound work

``` sql
SELECT id, total
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC, id DESC
LIMIT 50;
```

For large datasets, use keyset pagination:

``` sql
SELECT id, total, created_at
FROM orders
WHERE customer_id = 42
  AND (created_at, id) < (:last_created_at, :last_id)
ORDER BY created_at DESC, id DESC
LIMIT 50;
```

The ordering columns should be indexed appropriately. Handle null
ordering and cursor encoding carefully.

### Step 7: Reduce round trips

-   Batch inserts/updates.
-   Use database aggregation instead of loading rows into Python.
-   Avoid querying the same data repeatedly.
-   Use prepared/parameterized queries and reuse connections.

### Step 8: Cache carefully

Cache hot, relatively stable reads in Redis or another cache. Define
TTL, invalidation, versioning, and stampede protection. Do not cache
authorization-sensitive results without including the relevant
identity/tenant context.

### Step 9: Review schema and data distribution

-   Correct data types.
-   Appropriate constraints.
-   Up-to-date statistics.
-   Avoid unnecessary indexes.
-   Consider partitioning for very large tables when it matches the
    workload.
-   Archive or separate old data where appropriate.

### Step 10: Validate under realistic load

Measure before/after query latency, p95/p99 endpoint latency, database
CPU/I/O, cache behavior, and write performance. A query improvement that
overloads the database with more connections is not a system
improvement.

### ORM-specific optimization examples

SQLAlchemy:

``` python
from sqlalchemy import select
from sqlalchemy.orm import selectinload, joinedload

statement = (
    select(Order)
    .options(
        joinedload(Order.customer),
        selectinload(Order.items),
    )
    .where(Order.status == "paid")
    .order_by(Order.created_at.desc())
    .limit(50)
)

orders = session.scalars(statement).all()
```

Django:

``` python
orders = (
    Order.objects
    .filter(status="paid")
    .select_related("customer")
    .prefetch_related("items__product")
    .only(
        "id",
        "status",
        "created_at",
        "customer__id",
        "customer__email",
    )
    .order_by("-created_at", "-id")[:50]
)
```

Check every field the serializer/template accesses when using `only()`.
Accessing deferred fields can issue extra queries.

**Senior-level answer:** "I identify the slow endpoint, inspect query
count and execution plans, then address the actual bottleneck: indexing,
query shape, eager loading, pagination, aggregation, caching, or lock
contention. I validate improvements with representative load tests and
watch both read and write costs."

------------------------------------------------------------------------

## 129. How do you handle database transactions in Python?

A transaction groups operations into a unit of work. The application
commits when all required operations succeed and rolls back if an error
occurs.

The key practices are: - Keep transaction boundaries explicit. - Keep
transactions short. - Validate affected-row counts and business
invariants. - Use database constraints for correctness. - Roll back
after failures. - Avoid network calls while holding database locks. -
Make retryable operations idempotent.

### SQLAlchemy 2.x transaction context

``` python
from sqlalchemy.orm import Session

def create_order(session: Session, customer_id: int, items: list[dict]):
    with session.begin():
        order = Order(customer_id=customer_id, status="pending")
        session.add(order)
        session.flush()  # Assigns order.id without committing.

        for item in items:
            session.add(
                OrderItem(
                    order_id=order.id,
                    product_id=item["product_id"],
                    quantity=item["quantity"],
                )
            )

    # Commit occurs when the block exits successfully.
    # Any exception escaping the block causes rollback.
    return order
```

`flush()` sends pending changes to the database within the current
transaction but does not commit them. It is useful when later inserts
need generated primary keys.

### Explicit commit/rollback

``` python
def update_product(session: Session, product_id: int, new_price):
    try:
        product = session.get(Product, product_id)
        if product is None:
            raise ValueError("Product not found")

        product.price = new_price
        session.commit()
    except Exception:
        session.rollback()
        raise
```

Prefer a context manager such as `session.begin()` where possible
because it makes the transaction boundary clear and reduces missed
rollback paths.

### Django transaction example

``` python
from django.db import transaction

@transaction.atomic
def place_order(customer, items):
    order = Order.objects.create(
        customer=customer,
        status="pending",
    )

    OrderItem.objects.bulk_create([
        OrderItem(
            order=order,
            product_id=item["product_id"],
            quantity=item["quantity"],
        )
        for item in items
    ])

    return order
```

Nested `atomic()` blocks use savepoints in the usual configuration.
Catch database exceptions outside the relevant atomic block where
possible; catching an integrity error inside a broken transaction and
continuing to query can lead to `TransactionManagementError`.

### Transaction isolation and row locking

``` python
from django.db import transaction

@transaction.atomic
def reserve_inventory(product_id: int, quantity: int):
    product = (
        Product.objects
        .select_for_update()
        .get(pk=product_id)
    )

    if quantity <= 0:
        raise ValueError("Quantity must be positive")

    if product.stock < quantity:
        raise ValueError("Insufficient stock")

    product.stock -= quantity
    product.save(update_fields=["stock"])
```

The lock prevents competing transactions from simultaneously making the
same read-modify-write decision on that row, on databases that support
the requested locking semantics. Always use a consistent lock order when
multiple rows are involved to reduce deadlocks.

### Optimistic update without a read lock

A conditional update can atomically enforce a stock invariant:

``` python
from django.db.models import F

updated = (
    Product.objects
    .filter(pk=product_id, stock__gte=quantity)
    .update(stock=F("stock") - quantity)
)

if updated == 0:
    raise ValueError("Product missing or insufficient stock")
```

This avoids a separate read-then-write race. If more business data must
be updated atomically, wrap the related operations in a transaction.

### External side effects and the outbox pattern

Do not call an email provider or publish a message to a broker while
holding a database transaction open. A common approach is: 1. Commit
business data and an outbox event in the same database transaction. 2. A
background publisher reads pending outbox records. 3. It publishes
messages and marks them delivered. 4. Consumers process messages
idempotently.

A simpler Django example schedules work only after commit:

``` python
from django.db import transaction

with transaction.atomic():
    order = Order.objects.create(status="created")

    transaction.on_commit(
        lambda: send_order_confirmation.delay(order.pk)
    )
```

`on_commit` prevents dispatch for a transaction that rolls back, but it
does not guarantee delivery if the process crashes after commit and
before the callback publishes. Use an outbox when that delivery
guarantee is required.

### Handling deadlocks and transient failures

-   Keep transactions short.
-   Access rows in a consistent order.
-   Add appropriate indexes so statements lock fewer rows where
    relevant.
-   Catch specific database errors.
-   Retry the entire transaction for retryable serialization/deadlock
    errors with bounded exponential backoff and jitter.
-   Make the business operation idempotent so retries do not duplicate
    effects.

**Interview answer:** "I define a clear unit of work and use SQLAlchemy
`session.begin()` or Django `transaction.atomic()`. I rely on database
constraints for invariants, use row locks or conditional updates for
concurrent modifications, and keep external side effects outside the
transaction using `on_commit` or an outbox pattern."

------------------------------------------------------------------------

# Quick SQL reference

``` sql
-- Filter
SELECT * FROM users WHERE is_active = TRUE;

-- Sort and paginate
SELECT id, email
FROM users
ORDER BY created_at DESC, id DESC
LIMIT 50 OFFSET 100;

-- Join
SELECT o.id, c.name
FROM orders o
JOIN customers c ON c.id = o.customer_id;

-- Aggregate
SELECT customer_id, COUNT(*) AS order_count, SUM(total) AS revenue
FROM orders
GROUP BY customer_id;

-- Having
SELECT customer_id, COUNT(*) AS order_count
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 5;

-- Index
CREATE INDEX idx_orders_customer ON orders(customer_id);

-- Transaction
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

# Senior-level interview checklist

Be prepared to explain and implement:

1.  Primary/foreign keys, composite keys, unique constraints, and
    referential actions.
2.  INNER, LEFT, RIGHT, FULL, CROSS, and SELF joins.
3.  1NF, 2NF, 3NF, BCNF, and deliberate denormalization.
4.  B-tree and specialized indexes, partial/expression indexes, and
    index trade-offs.
5.  Composite index ordering and leftmost-prefix behavior.
6.  ACID and transaction boundaries.
7.  Isolation anomalies, row locks, optimistic concurrency, and retry
    behavior.
8.  Connection pool sizing across all application workers and services.
9.  Relational vs document/key-value/wide-column/graph database
    trade-offs.
10. N+1 detection and eager loading in Django and SQLAlchemy.
11. Execution plans, indexing, pagination, aggregation, and caching.
12. SQLAlchemy/Django transaction handling, `flush`, commit/rollback,
    `on_commit`, and transactional outbox.

## Suggested hands-on practice

Build a small order-processing backend with PostgreSQL:

-   Customers, products, orders, and order items with PK/FK constraints.
-   A normalized transactional schema.
-   Composite indexes for common customer/order queries.
-   SQL joins and aggregate reports.
-   SQLAlchemy or Django ORM models.
-   Pagination and eager loading to avoid N+1 queries.
-   An inventory reservation transaction with row locking or conditional
    updates.
-   A connection pool with sensible limits.
-   A Redis cache for selected reads.
-   An outbox table for reliable event publishing.
-   Query-plan inspection and load tests.

This project gives you concrete senior-level discussion points around
data integrity, concurrency, performance, and operational reliability.