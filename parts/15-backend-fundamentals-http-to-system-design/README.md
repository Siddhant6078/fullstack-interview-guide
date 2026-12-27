# Senior Python Backend Engineering Interview Guide

## Part 15 — Backend Fundamentals: HTTP to System Design (Questions 188–250)

**Audience:** Senior Python / Backend Engineer (5–10 years)

This guide follows a request from DNS and network transport through HTTP, application execution, persistence, distributed systems, security, deployment, and system design. For each answer, explain the mechanism, give a production example, identify failure modes, and discuss trade-offs.

## 1. Networking and request lifecycle

### 188. What happens when a user enters a URL?
The browser parses the URL and checks applicable caches/service workers. DNS resolves the hostname. The client establishes a transport connection (TCP for HTTP/1.1 and HTTP/2; QUIC over UDP for HTTP/3). For HTTPS, TLS authenticates the server and negotiates encryption. The HTTP request may pass through a CDN, WAF, reverse proxy, and load balancer before reaching an ASGI server. Application middleware, routing, validation, business logic, database/cache/remote calls, serialization, and response middleware then execute. The browser receives and renders or caches the response.

**Senior angle:** Break latency into DNS, connection, TLS, edge queueing, application, pool wait, database, downstream calls, and response transfer. Use traces and metrics to locate the bottleneck.

### 189. Explain DNS, TTL, and common record types.
DNS maps names to records and resolvers cache answers for a TTL. A maps to IPv4, AAAA to IPv6, CNAME aliases a hostname, MX identifies mail servers, TXT carries text/verification/policy data, and NS identifies authoritative name servers. DNS changes are not instantaneous because resolvers cache records and existing connections may remain open.

### 190. Compare TCP, UDP, and QUIC.
TCP provides an ordered reliable byte stream, congestion control, and flow control. UDP provides datagrams without built-in reliability or ordering. QUIC implements reliable streams, congestion control, encryption, and connection migration over UDP. HTTP/3 uses QUIC to avoid TCP-level cross-stream head-of-line blocking. Protocol choice depends on client and infrastructure support.

### 191. Explain the TCP handshake and teardown.
The handshake is SYN → SYN-ACK → ACK. It establishes connection state and sequence numbers. Graceful teardown uses FIN/ACK exchanges; RST aborts a connection. TIME_WAIT helps prevent delayed packets from an old connection contaminating a new one. Be ready to discuss ephemeral ports, keep-alive, connection reuse, and socket exhaustion.

### 192. What does TLS provide?
TLS provides confidentiality, integrity, and server authentication; mutual TLS can authenticate clients too. The client validates the certificate chain and hostname, negotiates cryptographic parameters, and establishes session keys. HTTPS does not fix broken authorization, injection, insecure cookies, or secrets in logs. Use modern configurations and certificate/key rotation.

### 193. Reverse proxy vs load balancer vs API gateway vs CDN?
A reverse proxy accepts requests on behalf of upstream servers and can terminate TLS or route traffic. A load balancer distributes requests across healthy targets. An API gateway adds API-facing policies such as authentication integration, quotas, routing, and transformations. A CDN caches content close to users. Products can combine these roles; avoid redundant hops without a clear reason.

## 2. HTTP and API design

### 194. Explain HTTP request and response structure.
HTTP messages have a start line, headers, a blank line, and an optional body. HTTP/1.1 is textual; HTTP/2 and HTTP/3 use binary framing while preserving HTTP semantics. Important headers include Host, Authorization, Accept, Content-Type, Cache-Control, ETag, If-None-Match, Retry-After, and Location.

### 195. Compare HTTP/1.1, HTTP/2, and HTTP/3.
HTTP/1.1 uses TCP and persistent connections. HTTP/2 adds binary framing, multiplexed streams, and HPACK header compression, but packet loss can block all streams on a TCP connection. HTTP/3 uses QUIC over UDP, independent streams, QPACK, and connection migration. The edge infrastructure usually negotiates the protocol; verify observability and proxy support.

### 196. Compare GET, POST, PUT, PATCH, and DELETE.
GET retrieves a representation and is safe/idempotent. POST submits data for processing or creates subordinate resources and is not inherently idempotent. PUT creates or replaces the state at a known URI and is idempotent by intended semantics. PATCH partially modifies a resource; idempotency depends on the operation. DELETE is idempotent in intended effect, though repeated response codes may differ. Do not use GET for state changes.

### 197. What are safe and idempotent HTTP methods?
Safe means intended to be read-only from the client's perspective. Idempotent means repeating the operation has the same intended effect as performing it once. This matters when a client times out and cannot know whether a write committed. For order/payment POST requests, use an idempotency key persisted with a uniqueness constraint, scoped to principal and operation. Store request hash and outcome; return the prior result for matching retries and reject key reuse with a different payload.

### 198. Explain important HTTP status codes.
200 successful response; 201 resource created (often with Location); 202 accepted for asynchronous processing; 204 success without body; 304 cached representation unchanged; 400 malformed/invalid request; 401 missing or invalid authentication; 403 authenticated but forbidden; 404 absent or intentionally concealed resource; 409 state/uniqueness conflict; 412 failed request precondition; 413 content too large; 415 unsupported media type; 422 semantic/schema validation failure; 429 rate limited; 500 unexpected server error; 502 invalid upstream response; 503 unavailable; 504 upstream timeout. Keep error responses consistent and do not leak stack traces.

### 199. Explain content negotiation.
Accept indicates acceptable response media types; Accept-Language indicates language preferences. Content-Type describes the representation actually sent. The server can return 406 if it cannot provide an acceptable representation. Do not confuse Accept and Content-Type.

### 200. Explain HTTP caching, ETag, and Last-Modified.
Cache-Control defines policies such as max-age, no-store, private, and public. ETag is a representation validator; clients send If-None-Match and an unchanged representation can yield 304. Last-Modified and If-Modified-Since provide time-based validation. Consider authorization, tenant identity, Vary, invalidation, and stale-data risk; never publicly cache sensitive responses.

### 201. Compare cookies, sessions, and bearer tokens.
A cookie is a browser transport mechanism and may carry a session identifier or token. A server-side session stores state on the server and sends an opaque ID to the browser. A bearer token grants access to whoever possesses it, commonly through the Authorization header. For cookie-authenticated mutations, protect against CSRF. Protect tokens from XSS/leakage and use HTTPS, suitable storage, expiry, rotation, and revocation.

### 202. How do you design pagination, filtering, sorting, and versioning?
Use bounded page sizes and deterministic ordering. Offset pagination is simple but can become slow and unstable on deep pages. Cursor/keyset pagination uses stable ordered keys (for example timestamp plus unique ID). Allowlist filter/sort fields; never interpolate arbitrary client strings into SQL identifiers. Version APIs deliberately and prefer additive, backward-compatible changes with a deprecation window.

### 203. How do you design a robust file-upload API?
Authenticate and authorize; enforce size, type, extension, and actual file-signature checks. Do not trust client MIME type. For large files, issue short-lived pre-signed object-storage URLs and process uploads asynchronously. Add malware scanning, quarantine, generated object names, access controls, retention, and audit logs. Stream with limits instead of buffering huge files in application memory.

## 3. Python application and server execution

### 204. What happens inside a FastAPI request lifecycle?
The request reaches an ASGI server such as Uvicorn, then middleware, routing, dependency resolution, parsing and Pydantic validation, endpoint execution, response-model processing/serialization, and response middleware. Exceptions are mapped by handlers. Lifespan startup/shutdown manages process-local resources. Explain where authentication, authorization, transactions, and tracing belong.

### 205. WSGI vs ASGI?
WSGI is a synchronous Python web-server interface used by traditional Flask/Django deployments. ASGI supports asynchronous applications, long-lived connections, HTTP, and WebSockets. ASGI does not make blocking code asynchronous: synchronous database calls inside async endpoints can still block the event loop.

### 206. Explain process, thread, coroutine, and event loop.
A process has an independent memory space. A thread shares process memory and can integrate blocking I/O. A coroutine cooperatively yields at await points. The event loop schedules coroutines and I/O callbacks. Asyncio improves I/O concurrency with non-blocking libraries; it does not make CPU-heavy Python execute in parallel on one event-loop thread.

### 207. When do you use def vs async def in FastAPI?
Use async def when the call path uses awaitable non-blocking I/O. Use def for synchronous libraries; FastAPI runs sync endpoints in a threadpool. Never call blocking operations directly inside async def. Keep the stack coherent: sync SQLAlchemy with sync endpoints, or async SQLAlchemy/driver with async endpoints.

### 208. How would you handle 10,000 concurrent requests?
Clarify whether this means open connections, active requests, or requests/second. Keep API workers stateless, use async I/O where supported, reuse pooled clients, set deadlines, bound concurrency, scale replicas, and respect database/downstream capacity. Cache measured hot reads, move durable slow work to workers, and apply rate limits, backpressure, and load shedding. Ten thousand clients do not imply ten thousand DB connections. Load-test realistic traffic and monitor p95/p99, errors, saturation, and queue depth.

### 209. Explain dependency injection and middleware.
FastAPI dependencies compose reusable request behavior such as database sessions, authentication, and permissions. Middleware wraps request/response processing globally and is useful for correlation IDs, timing, and cross-cutting concerns. Ordering matters. Do not hide resource-specific authorization only in generic middleware; use explicit dependencies and service/data-layer checks.

### 210. How should configuration and secrets be managed?
Keep configuration outside code and validate typed settings at startup. Store secrets in a secret manager or protected deployment environment, rotate them, and restrict access. Never commit or log secrets. Separate development, test, staging, and production configuration without scattering environment checks throughout business logic.

## 4. Database and persistence

### 211. Explain ACID.
Atomicity means all transaction operations commit or none do. Consistency means constraints/invariants remain valid. Isolation controls interference between concurrent transactions. Durability means committed data survives failures according to database guarantees. A bank transfer should debit and credit in one transaction. External payment calls are not made atomic merely by placing them inside a SQL transaction.

### 212. Explain indexes and how to investigate slow SQL.
Indexes accelerate selected lookups and ordering at the cost of storage and write maintenance. Composite index column order matters. Use EXPLAIN/EXPLAIN ANALYZE; inspect actual vs estimated rows, scan and join types, sorting, buffers, and waits. Add indexes based on real query patterns and selectivity, not blindly.

### 213. What is the N+1 query problem?
The application loads N parent rows, then performs another query for each parent to load related data. Detect it with query logs/traces. Fix with joins, eager/select-in loading, batching, or tailored queries. Check row multiplication and memory cost when joining.

### 214. Compare transaction isolation levels.
Read Uncommitted may permit dirty reads (engine-dependent). Read Committed sees committed data per statement. Repeatable Read stabilizes repeated reads within a transaction; exact semantics vary. Serializable aims for an outcome equivalent to serial execution and may abort transactions that must be retried. Understand dirty/non-repeatable/phantom reads, write skew, locks, and serialization failures. PostgreSQL MVCC details are database-specific.

### 215. Optimistic vs pessimistic locking?
Pessimistic locking acquires locks such as SELECT FOR UPDATE to prevent conflicting changes during a transaction. Optimistic concurrency uses a version column or ETag and checks that the record has not changed before update. Optimistic works well when conflicts are rare; pessimistic locking can suit short critical sections. Keep locks short and define deadlock/conflict retry behavior.

### 216. Explain connection pooling and pool exhaustion.
A pool reuses database connections and limits concurrency. Exhaustion occurs when requests wait because connections are all checked out, leaked, or held by slow transactions. Measure pool wait, active/idle connections, transaction duration, and DB capacity. Calculate total connections across all processes and replicas. Close sessions reliably and never share a mutable session across concurrent requests.

### 217. When choose PostgreSQL, MongoDB, or Redis?
PostgreSQL suits relational integrity, joins, transactions, and complex queries. MongoDB suits document-oriented data and access patterns centered on nested documents. Redis suits low-latency in-memory structures, caching, ephemeral state, and coordination primitives. Choose by data model, query patterns, consistency, operations, and failure behavior—not fashion.

### 218. How do you perform zero-downtime schema migrations?
Use expand-and-contract: add backward-compatible schema; deploy code that supports old/new forms; backfill in bounded batches; validate; switch reads; stop old writes; remove old schema in a later release. Review locks, table rewrites, index build strategy, rollback, and compatibility across mixed application versions.

## 5. Caching and distributed systems

### 219. Explain cache-aside and cache failure modes.
Read cache first; on miss, load the source and populate cache. Define TTL and invalidation. Failure modes include stale data, stampedes, hot keys, eviction, cache outage, inconsistent replicas, and tenant-key collisions. Use single-flight, jittered TTLs, safe fallback, and tenant-aware keys. A cache outage must not trigger uncontrolled DB traffic.

### 220. What is a cache stampede?
A popular key expires and many requests simultaneously query the database to rebuild it. Mitigate with single-flight locks, probabilistic early refresh, stale-while-revalidate, TTL jitter, and prewarming. Locks require expiry and failure handling.

### 221. Compare RabbitMQ and Kafka.
RabbitMQ is commonly used for task/work distribution and flexible routing with acknowledgements and dead-letter patterns. Kafka is a distributed append-only event log with partitions, retention, consumer offsets, and replay, suited to event streaming and high-throughput pipelines. Select based on replay, ordering scope, routing, throughput, latency, retention, and operational expertise.

### 222. Explain at-most-once, at-least-once, and exactly-once delivery.
At-most-once can lose messages but does not redeliver. At-least-once retries until acknowledgement, so duplicates are possible. Exactly-once is a scoped guarantee, not a blanket end-to-end property across arbitrary databases and external APIs. Practical systems often use at-least-once plus idempotent consumers, deduplication, transactional writes, and outbox/inbox patterns.

### 223. Explain retries, exponential backoff, jitter, and circuit breakers.
Retry only transient failures with bounded attempts, an overall deadline, and exponential backoff plus jitter. Do not retry permanent validation/business failures. Retrying non-idempotent operations can duplicate side effects. A circuit breaker stops calls to an unhealthy dependency, then permits controlled probes. Combine with timeouts, bulkheads, and metrics; retries without deadlines amplify outages.

### 224. What is backpressure?
Backpressure prevents producers overwhelming consumers. Use bounded queues, concurrency/rate limits, admission control, load shedding, and demand-aware streaming. Monitor queue depth and age, not only throughput. An unbounded queue turns overload into memory exhaustion and extreme latency.

### 225. Explain the transactional outbox pattern.
Write business state and an outbox event in one database transaction. A publisher reads unsent events, publishes them, and marks them delivered. Publication may repeat, so consumers must be idempotent. Use CDC or polling based on scale. Monitor outbox age, retries, poison events, and cleanup. A DB transaction and broker publish are not automatically atomic.

### 226. What is the Saga pattern?
A saga coordinates a distributed business transaction as local transactions with compensating actions. It can be orchestrated by a coordinator or choreographed through events. Compensation is a new business action, not a true rollback; it can fail and need retry/manual intervention. Define state transitions, idempotency, timeouts, and recovery. Prefer one DB transaction when the workflow fits one DB boundary.

### 227. Explain CAP and consistency models.
During a network partition, a distributed system trades consistency against availability for affected operations. CAP is not a simple permanent choice of two properties. Consistency models include linearizable/strong, sequential, causal, and eventual. Define what clients may observe and what the business tolerates. Discuss read-after-write, stale reads, conflict resolution, and quorum behavior.

### 228. Horizontal vs vertical scaling?
Vertical scaling adds resources to one node; it is simpler but bounded and can create a larger failure unit. Horizontal scaling adds nodes and requires statelessness or externalized state, load balancing, partitioning, coordination, and data-consistency decisions. Scale the measured bottleneck, not every component uniformly.

## 6. Security and production operations

### 229. Authentication vs authorization; RBAC vs ABAC?
Authentication establishes identity. Authorization decides whether the identity can perform an action on a resource. RBAC assigns permissions through roles. ABAC evaluates attributes such as tenant, ownership, classification, and context. Enforce least privilege at resource/data-access boundaries, not only in the UI.

### 230. How do you prevent SQL injection, XSS, CSRF, SSRF, and IDOR?
SQL injection: parameterized queries and safe ORM expressions. XSS: context-aware output encoding, safe templates, CSP, and avoiding unsafe HTML insertion. CSRF: SameSite cookies plus anti-CSRF/origin controls for cookie-authenticated mutations. SSRF: destination allowlists, block private/link-local/metadata ranges, validate redirects and resolved IPs, restrict egress. IDOR/BOLA: verify ownership and permissions for every object and scope queries to authorized tenant/resource boundaries.

### 231. How should passwords, API keys, and secrets be stored?
Hash passwords with a modern password-hashing scheme such as Argon2id and appropriate work factors. Store secrets in a vault/secret manager, scope and rotate them, transmit over TLS, and never log them. Store only a hash of API keys when verification requirements allow. Use KMS/HSM-backed key management for cryptographic keys.

### 232. Explain rate-limiting algorithms.
Fixed window is simple but permits boundary bursts. Sliding window smooths the boundary. Token bucket permits controlled bursts while enforcing an average refill rate. Leaky bucket smooths output. Apply limits by identity/API key, tenant, route, and IP. Account for proxies and replicas. Return 429 and Retry-After where possible.

### 233. What should be logged, measured, and traced?
Logs: structured events, request ID, route template, outcome, safe actor/tenant identifiers, and redacted error context. Metrics: request rate, errors, latency histograms, saturation, pool wait, queue depth/age, cache hit rate, dependency health. Traces: spans across gateway, app, DB, and downstream services. Use p50/p95/p99 and SLO-based alerts. Avoid high-cardinality labels such as raw user IDs.

### 234. Liveness vs readiness vs startup probes?
Liveness asks whether the process should restart. Readiness asks whether it should receive traffic. Startup probes allow slow initialization before liveness checks begin. Do not make liveness depend on every downstream service; a DB outage should not restart all API containers in a loop.

### 235. How do you deploy FastAPI safely?
Build immutable images, pin and scan dependencies, test, run migrations as controlled release steps, configure secrets/probes/resource limits/graceful shutdown, and deploy gradually using rolling, canary, or blue-green strategies. Observe errors and latency during rollout and define rollback criteria. Keep schema compatible with old and new app versions.

## 7. System-design interview scenarios

### 236. Design a multi-tenant SaaS backend for 100,000 organizations.
Clarify active tenants, request rate, data volume, isolation/compliance, and SLOs. A baseline architecture:

~~~text
Clients -> CDN/WAF/API Gateway -> Load Balancer -> Stateless FastAPI replicas
                                         |             | 
                                      Identity       Redis
                                         |
                                  PostgreSQL
                                         |
                                   Outbox/Broker
                                         |
                               Worker replicas -> Object storage / providers
~~~

Derive tenant identity from verified claims, never a client-supplied tenant ID alone. Enforce tenant scope in repository queries and constraints; consider row-level security as defense in depth. Choose shared tables, schema-per-tenant, or database-per-tenant based on isolation and operations. Use tenant-aware indexes, cache keys, quotas, object paths, audit, encryption, and restore tests. Deep dive: prevent unscoped queries and cache collisions from leaking tenant data.

### 237. Design a document upload and processing platform.
Clarify file sizes, formats, volume, latency, retention, and access. Authorize upload and issue a short-lived pre-signed object-storage URL. Client uploads directly; a completion event creates a job. Workers validate metadata, scan malware, extract content, and store status/results. Use multipart upload, checksums, idempotent job IDs, bounded retries, dead-letter handling, and lifecycle policies. Keep metadata/ownership in PostgreSQL and binaries in object storage. Stream/chunk processing to control memory and enforce tenant authorization on retrieval.

### 238. Design a notification service for email, SMS, and in-app.
Accept a notification command, validate tenant/user preferences, and write a durable notification plus outbox event. Workers route by channel/provider, render templates, and track provider states. Use provider idempotency where possible; otherwise deduplicate internally and understand duplicate risk. Add retry/backoff, dead-letter queues, quotas, suppression/unsubscribe rules, failover, and audit. Accepted, sent, delivered, and read are distinct states.

### 239. Design a rate-limited public API platform.
Define per-key/tenant quotas, burst limits, and endpoint costs. Authenticate keys, store only verifiable key material, and enforce shared limits at gateway or distributed store. Token bucket is common. Return 429/Retry-After and expose usage. Decide fail-open versus fail-closed during limiter outage per endpoint risk. Add separate concurrency limits for expensive operations.

### 240. Design a reliable report-generation service.
Validate and persist the request, return 202 with a job ID, and write an outbox event in the same transaction. Workers claim jobs, generate files in object storage, and update status. Support polling or webhook. Add idempotent creation, bounded retries, dead-letter handling, cancellation semantics, progress, tenant quotas, and file expiry. Read DB data in batches; track queue age, job duration, and failure reasons.

### 241. Design a real-time chat backend.
Clarify ordering, delivery, offline behavior, presence, and retention. Use WebSockets, authenticate connections, and authorize each room subscription. Persist durable messages before acknowledging; publish through a broker for fan-out across gateway replicas. Use message IDs, ordering strategy, deduplication, reconnect cursors, and offline delivery. Presence can be ephemeral in Redis with TTL. Scale connection count separately from message throughput and apply backpressure.

### 242. Design e-commerce checkout and payment.
Model explicit states such as created, inventory-reserved, payment-pending, paid, failed, cancelled, and refund-pending. Use idempotency keys for client and provider calls. Reserve inventory atomically. Process signed payment webhooks asynchronously. Do not hold a DB transaction open while calling a payment provider. Use outbox/saga compensation; handle duplicate/out-of-order webhooks, unknown timeout outcomes, reconciliation, refunds, and audit. A timeout does not prove payment failed.

### 243. Design a high-read URL shortener.
Separate creation and redirect lookup. Store code, destination, owner, expiry, and status with a unique code constraint. Cache hot mappings and protect against stampede. Generate collision-resistant codes or encode unique IDs, enforcing uniqueness. Send analytics asynchronously so redirect latency is not dominated by analytics writes. Consider abuse, deletion/expiry invalidation, aliases, and privacy.

### 244. Design an API that survives a downstream outage.
Use per-dependency timeouts and an overall deadline, circuit breakers, and bulkheads. Retry only transient idempotent operations with jitter and a strict budget. Use stale cache or degraded responses only when semantics allow. Queue work only if it can be accepted durably and return 202. Monitor dependency health, timeout rate, circuit state, and fallback use. Avoid retry storms and unbounded queues.

## 8. Practical scenario questions

### 245. p99 latency rises from 250 ms to 4 seconds after a release. What do you do?
Compare traffic, errors, latency by route and version. Inspect traces to isolate proxy, application, DB, and downstream time. Check pool wait, query plans, locks, N+1 regressions, event-loop lag, CPU, memory, and dependency latency. Reproduce with representative load, mitigate safely, and add regression coverage.

### 246. Client times out after creating an order. How prevent duplicates?
Require an idempotency key. In one transaction, insert a unique tenant/key record and create the order. Store request hash and response. Matching retry returns stored result; different payload returns conflict. Use an outbox for downstream events. Test simultaneous duplicate requests.

### 247. API health is green but requests time out. What do you inspect?
Check load-balancer routing, worker saturation, event-loop lag, threadpool limits, DB pool wait, slow queries, DNS/TLS/connect latency, socket exhaustion, queue depth, and timeout budgets across hops. A green process health check does not prove the request path is healthy.

### 248. Queue depth grows continuously. What actions do you take?
Measure producer rate, consumer throughput, oldest-message age, retry rate, poison messages, and partition skew. Find the bottleneck before adding consumers; verify downstream capacity and ordering constraints. Apply admission control, bounded retries, dead-letter routing, and load shedding.

### 249. Database CPU spikes after deployment. How investigate?
Compare query fingerprints/plans, inspect new ORM patterns, N+1 queries, scans, missing/unused indexes, cardinality changes, lock contention, connection count, and transaction duration. Roll back or disable the offending path if needed. Add query metrics and realistic data-volume tests.

### 250. How do you review another engineer's backend design?
Review requirements, assumptions, API contracts, data ownership, authorization, transaction consistency, idempotency, failure modes, capacity estimates, operability, migration/rollback, and cost. Ask what happens on partial failure, duplicate delivery, unknown timeout outcome, dependency outage, and tenant-boundary violation. Prefer the simplest design that meets measurable requirements.

## 9. Rapid revision checklist

- [ ] URL → DNS → TCP/QUIC → TLS → HTTP → proxy → ASGI → application → database → response.
- [ ] HTTP methods, safe/idempotent semantics, status codes, caching, and pagination.
- [ ] WSGI vs ASGI; process/thread/coroutine; blocking vs async I/O.
- [ ] FastAPI lifecycle, dependency injection, middleware, lifespan, and workers.
- [ ] ACID, MVCC, isolation, indexes, query plans, N+1, pooling, and migrations.
- [ ] Cache-aside, stampede, invalidation, queues, delivery semantics, outbox, and saga.
- [ ] Timeouts, retries, jitter, circuit breakers, bulkheads, backpressure, and load shedding.
- [ ] Authentication, authorization, tenant isolation, OWASP risks, and secret management.
- [ ] Logs, metrics, traces, SLOs, health probes, safe deployment, and rollback.
- [ ] Requirements clarification, capacity estimation, architecture diagrams, failure analysis, and trade-offs.

## 10. Practice plan

1. Answer each question aloud in 2–3 minutes.
2. Build a FastAPI service with PostgreSQL, Redis, a broker, and object storage integration.
3. Inject database timeouts, duplicate messages, cache outages, and downstream failures.
4. Draw an architecture for each design scenario and annotate trust boundaries, data ownership, and failure paths.
5. Add load-test results, traces, query plans, and lessons from your own projects.
6. Run mock interviews where the interviewer challenges assumptions with “what happens if this component fails?”

**Interview integrity:** Clearly distinguish what you implemented and operated from what you would propose. Be precise about guarantees and state the boundary of every reliability claim.
