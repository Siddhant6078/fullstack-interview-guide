# Senior Node.js Interview Guide
## Part 13 — Node.js Backend Engineering (Questions 158–172)

This guide targets senior Node.js and Full-Stack Engineer interviews. It emphasizes runtime internals, asynchronous behavior, API design, performance, security, and production reliability.

> Examples use modern JavaScript and built-in Node.js APIs. Verify exact APIs against the Node.js and package versions used by your application.

---

## 158. What is Node.js? What are its advantages and disadvantages?

**Node.js is an open-source, cross-platform JavaScript runtime** that executes JavaScript outside the browser. It is built around the V8 engine and provides APIs for networking, filesystems, streams, cryptography, processes, and other system operations.

It is particularly useful for I/O-heavy workloads such as REST APIs, real-time applications, gateways, streaming services, and backend-for-frontend services.

### How it works

- V8 parses, compiles, and executes JavaScript.
- Node.js exposes runtime APIs such as `fs`, `http`, `crypto`, and `stream`.
- libuv provides the event loop and a worker pool for selected operations.
- The operating system handles many network operations asynchronously.
- Callbacks and Promise continuations are scheduled as operations complete.

### Advantages

1. **I/O scalability:** Many concurrent connections can be handled without a dedicated JavaScript thread per connection.
2. **JavaScript/TypeScript end to end:** Frontend and backend teams can share language, types, and validation contracts.
3. **Rich ecosystem:** npm provides a large package ecosystem.
4. **Streaming support:** Useful for files, HTTP bodies, and large datasets.
5. **Real-time support:** Event-driven patterns fit chat, collaboration, and notifications.
6. **Fast development feedback:** Suitable for APIs and microservices.

### Disadvantages and trade-offs

- CPU-intensive JavaScript can block the event loop.
- Large dependency trees increase supply-chain risk and maintenance overhead.
- Asynchronous error handling needs discipline.
- Memory leaks can accumulate in long-running processes.
- A non-blocking API does not mean every operation runs in parallel.
- Compute-heavy jobs may need worker threads or a separate service.

### Example: minimal HTTP server

~~~javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
  if (req.url === "/health" && req.method === "GET") {
    res.writeHead(200, { "content-type": "application/json" });
    res.end(JSON.stringify({ status: "ok" }));
    return;
  }

  res.writeHead(404);
  res.end("Not found");
});

server.listen(3000, () => {
  console.log("Server listening on port 3000");
});
~~~

**Senior-level point:** Node.js is not fast merely because it is single-threaded. Its scalability comes from the event-driven runtime, non-blocking I/O, efficient connection handling, and avoidance of event-loop blocking.

---

## 159. Explain the internal architecture of Node.js.

A useful mental model separates JavaScript execution, Node core APIs, libuv, and the operating system.

~~~text
Application JavaScript
        |
Node.js core APIs (http, fs, timers, crypto, streams...)
        |
V8 engine                 Node bindings
(JS execution)            (native bridge)
        |                       |
        +--------- libuv --------+
                  |
         Event loop + worker pool
                  |
         Operating-system facilities
~~~

### Main components

**V8**
- Executes JavaScript.
- Compiles frequently executed code using JIT techniques.
- Manages the JavaScript heap and garbage collection.

**Node.js core**
- Provides standard modules such as `http`, `fs`, `path`, `crypto`, `stream`, and `events`.
- Connects application-level operations to native/runtime work.

**libuv**
- Implements the event loop abstraction.
- Coordinates asynchronous I/O.
- Uses a worker pool for operations that cannot be handled through the platform's asynchronous I/O mechanism.

**Operating system**
- Handles sockets and many file/network operations.
- Signals readiness or completion so Node can schedule callbacks.

### Event loop vs worker pool

The event loop is not a general-purpose CPU worker. Some operations, such as many filesystem tasks and selected cryptographic or DNS operations, may use libuv's worker pool. Network sockets are commonly handled through operating-system readiness/completion mechanisms.

When a request arrives, Node schedules the relevant callback. If the handler starts asynchronous I/O, Node delegates the operation to the OS or worker pool and continues processing other ready callbacks. When the operation completes, its callback or Promise continuation becomes eligible to run.

**Production implication:** A database query usually does not block JavaScript while waiting for the network. However, expensive synchronous JSON parsing, compression, encryption, or a long CPU loop can block the event loop.

---

## 160. Explain the Node.js event loop and its phases.

The event loop coordinates asynchronous callbacks while JavaScript runs on the main thread.

A simplified view of the major libuv phases:

1. **Timers:** Executes callbacks whose timer thresholds have elapsed, such as `setTimeout()` and `setInterval()`.
2. **Pending callbacks:** Executes certain I/O callbacks deferred to a later loop iteration.
3. **Idle/prepare:** Internal libuv work.
4. **Poll:** Retrieves and processes I/O events; it may wait for I/O depending on the loop state.
5. **Check:** Executes `setImmediate()` callbacks.
6. **Close callbacks:** Executes close events such as socket close handlers.

Promise microtasks and `process.nextTick()` have scheduling behavior around JavaScript callback execution; they are not simply another phase in this six-phase list.

### Example

~~~javascript
console.log("start");

setTimeout(() => console.log("timeout"), 0);
setImmediate(() => console.log("immediate"));
Promise.resolve().then(() => console.log("promise"));
process.nextTick(() => console.log("nextTick"));

console.log("end");
~~~

A typical order in a CommonJS script is:

~~~text
start
end
nextTick
promise
timeout / immediate
~~~

The relative order of `setTimeout(..., 0)` and `setImmediate()` can depend on context and runtime scheduling. Do not claim a universal order for them.

### process.nextTick vs Promise microtasks

- `process.nextTick()` callbacks are processed before the event loop continues to another phase.
- Promise `.then()` callbacks and `queueMicrotask()` are handled in the microtask queue.
- Excessive recursive `nextTick()` or microtask scheduling can starve I/O.

### setImmediate vs setTimeout

- `setImmediate()` runs in the check phase.
- `setTimeout(fn, 0)` runs in the timers phase after its threshold is eligible.
- Their order can vary depending on when they are scheduled.

**Interview tip:** Explain phases conceptually and mention that exact ordering depends on where work is scheduled, Node version, and execution context.

---

## 161. Is Node.js single-threaded or multi-threaded? How does it handle concurrency?

JavaScript application code normally executes on one main event-loop thread per Node.js isolate. However, a Node.js process can use other threads through the runtime, libuv worker pool, and `worker_threads`; multiple processes can also be created with `cluster` or process managers.

### Concurrency vs parallelism

- **Concurrency:** Several tasks make progress over overlapping time periods.
- **Parallelism:** Several tasks execute simultaneously on different CPU cores.

Node's non-blocking I/O gives high concurrency. CPU parallelism needs worker threads or multiple processes.

| Mechanism | Use case |
|---|---|
| Async I/O | Database, network, file, and supported I/O waits |
| libuv worker pool | Runtime operations that use the pool |
| `worker_threads` | CPU-intensive JavaScript split into independent tasks |
| `cluster` / multiple processes | Scale HTTP serving across CPU cores |
| External queue/worker service | Durable, long-running, retryable business jobs |

### Worker thread example

~~~javascript
// main.js
const { Worker } = require("node:worker_threads");

function runCpuTask(input) {
  return new Promise((resolve, reject) => {
    const worker = new Worker("./cpu-worker.js", { workerData: input });
    worker.once("message", resolve);
    worker.once("error", reject);
    worker.once("exit", code => {
      if (code !== 0) reject(new Error("Worker exited with code " + code));
    });
  });
}

runCpuTask(40).then(console.log).catch(console.error);
~~~

~~~javascript
// cpu-worker.js
const { workerData, parentPort } = require("node:worker_threads");

function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

parentPort.postMessage(fibonacci(workerData));
~~~

For repeated work, use a worker pool instead of creating a new worker for every request. Include queue limits, cancellation, timeouts, and graceful shutdown.

**Interview answer:** “Node runs JavaScript callbacks on the event loop, which is excellent for I/O concurrency. I offload expensive CPU tasks to worker threads or separate processes, and use multiple Node processes or containers to use multiple cores for HTTP traffic.”

---

## 162. Explain callbacks, Promises, async/await, and asynchronous error handling.

Node.js supports several asynchronous programming styles.

### Callback

A callback is a function supplied to another function to be invoked later. Node commonly uses the error-first convention: the first callback argument is an error or `null`.

~~~javascript
const fs = require("node:fs");

fs.readFile("notes.txt", "utf8", (error, content) => {
  if (error) {
    console.error(error);
    return;
  }
  console.log(content);
});
~~~

### Promise

A Promise represents an eventual success or failure.

~~~javascript
const fs = require("node:fs/promises");

fs.readFile("notes.txt", "utf8")
  .then(content => console.log(content))
  .catch(error => console.error("Read failed", error));
~~~

### async/await

`async` functions return Promises. `await` makes Promise-based code easier to read.

~~~javascript
async function readNotes() {
  try {
    return await require("node:fs/promises").readFile("notes.txt", "utf8");
  } catch (error) {
    throw new Error("Unable to read notes", { cause: error });
  }
}
~~~

### Sequential vs parallel execution

Use sequential awaits when the second operation depends on the first. Use `Promise.all()` for independent operations.

~~~javascript
const [profile, preferences] = await Promise.all([
  getProfile(userId),
  getPreferences(userId)
]);
~~~

`Promise.all()` rejects as soon as one input rejects, but it does not automatically cancel all other operations. Use `Promise.allSettled()` when every result must be inspected.

### Express async error handling

~~~javascript
app.get("/users/:id", async (req, res, next) => {
  try {
    const user = await userService.getById(req.params.id);
    if (!user) return res.status(404).json({ error: "Not found" });
    res.json(user);
  } catch (error) {
    next(error);
  }
});

app.use((error, req, res, next) => {
  req.log?.error({ err: error }, "Request failed");
  if (res.headersSent) return next(error);
  res.status(error.statusCode || 500).json({
    error: error.publicMessage || "Internal server error"
  });
});
~~~

Some Express versions handle rejected async route handlers automatically; explicit wrappers or `try/catch` can keep behavior clear and compatible. Do not expose stack traces or database/provider error details to clients.

### Senior-level practices

- Use a consistent error taxonomy: validation, not-found, conflict, unauthorized, forbidden, dependency failure, and internal error.
- Preserve root causes with error chaining.
- Catch errors at meaningful boundaries, not everywhere.
- Avoid unhandled Promise rejections.
- Add timeouts and cancellation for downstream calls.
- Do not swallow errors and return fake success.

---

## 163. What are Node.js streams? Explain types and backpressure.

A **stream** processes data incrementally rather than loading the entire payload into memory. Streams are essential for large files, HTTP bodies, compression, encryption, media, and data pipelines.

### Four stream types

1. **Readable:** Source of data, e.g. a file read stream.
2. **Writable:** Destination for data, e.g. a file write stream.
3. **Duplex:** Readable and writable, e.g. a TCP socket.
4. **Transform:** Duplex stream that transforms data, e.g. gzip compression.

### Why streams matter

Reading a 4 GB file into one Buffer may exhaust memory. Streaming processes manageable chunks and keeps memory bounded.

### Stream a file to an HTTP response

~~~javascript
const fs = require("node:fs");

app.get("/download", (req, res, next) => {
  const source = fs.createReadStream("./large-report.csv");
  source.on("error", next);
  source.pipe(res);
});
~~~

For production, handle client disconnects and response lifecycle; `pipeline()` is generally preferable when piping between streams under your control.

### pipeline example

~~~javascript
const fs = require("node:fs");
const { pipeline } = require("node:stream/promises");
const { createGzip } = require("node:zlib");

async function compressFile() {
  await pipeline(
    fs.createReadStream("./input.log"),
    createGzip(),
    fs.createWriteStream("./input.log.gz")
  );
}

compressFile().catch(console.error);
~~~

### Backpressure

Backpressure occurs when a destination cannot consume data as quickly as the source produces it. Without flow control, buffers can grow and memory usage can spike.

When `writable.write(chunk)` returns `false`, the producer should wait for the `drain` event before writing more. `pipe()` and `pipeline()` help manage this flow automatically.

~~~javascript
async function copyWithBackpressure(readable, writable) {
  for await (const chunk of readable) {
    if (!writable.write(chunk)) {
      await new Promise(resolve => writable.once("drain", resolve));
    }
  }
  writable.end();
}
~~~

For production use `pipeline()` where possible because it coordinates errors and teardown more safely.

**Interview answer:** “Streams process large or continuous data in chunks. Backpressure prevents a fast producer from overwhelming a slow consumer. I prefer `pipeline()` for reliable piping and avoid buffering entire files or large response bodies.”

---

## 164. What is the difference between Buffer and Stream?

A **Buffer** represents a fixed-length sequence of bytes in memory. A **Stream** is an interface for consuming or producing data incrementally.

| Buffer | Stream |
|---|---|
| Holds bytes in memory | Processes data in chunks over time |
| Useful for small binary payloads | Useful for large or continuous data |
| May require full payload allocation | Can keep memory bounded |
| Direct random access to bytes | Sequential/event-driven flow is common |
| Example: image bytes already loaded | Example: file upload or download |

### Buffer example

~~~javascript
const buffer = Buffer.from("hello", "utf8");
console.log(buffer.length);
console.log(buffer.toString("utf8"));
console.log(buffer.subarray(0, 2).toString("utf8"));
~~~

### Stream example

~~~javascript
const fs = require("node:fs");
const readStream = fs.createReadStream("./large-file.bin");

readStream.on("data", chunk => {
  console.log("Received bytes:", chunk.length);
});
readStream.on("end", () => console.log("Finished"));
readStream.on("error", console.error);
~~~

### Production guidance

- Do not convert a large stream into one Buffer unless the size is bounded.
- Be careful with `Buffer.concat()` on unbounded data.
- Validate upload size and content type.
- Use streaming parsers for large CSV/JSONL files.
- Buffer memory may be allocated outside the V8 heap; monitor process RSS, not only `heapUsed`.

---

## 165. What is EventEmitter? Explain practical use cases and pitfalls.

`EventEmitter` is a Node.js event-based abstraction. Objects emit named events, and registered listeners are invoked when those events occur.

~~~javascript
const EventEmitter = require("node:events");

class OrderService extends EventEmitter {
  async createOrder(input) {
    const order = await saveOrder(input);
    this.emit("order:created", { orderId: order.id });
    return order;
  }
}

const orderService = new OrderService();
orderService.on("order:created", event => {
  console.log("Order created:", event.orderId);
});
~~~

### Important methods

- `on(event, listener)`: Register a listener.
- `once(event, listener)`: Register a one-time listener.
- `off(event, listener)`: Remove a listener.
- `emit(event, ...args)`: Invoke listeners for an event.
- `removeAllListeners(event)`: Remove listeners; use cautiously.

### Use cases

In-process module decoupling, lifecycle notifications, cache invalidation, and internal domain events.

### Pitfalls

1. **In-process only:** EventEmitter does not provide durable delivery across restarts or multiple instances.
2. **Synchronous listeners:** `emit()` invokes listeners synchronously; slow listeners can block the caller.
3. **Async listener errors:** A rejected Promise from an async listener needs explicit error handling.
4. **Memory leaks:** Repeated listener registration without removal can retain objects.
5. **Hidden coupling:** Listener order and side effects can make behavior difficult to reason about.
6. **Error event:** An emitted `error` event without a listener can throw.

### EventEmitter vs message broker

| EventEmitter | Kafka / RabbitMQ / SQS-like broker |
|---|---|
| In-process | Distributed |
| No persistence by default | Durable messaging options |
| Low overhead | Network and broker overhead |
| No built-in retry/DLQ workflow | Often supports delivery/retry mechanisms |
| Good for local decoupling | Good for service boundaries and background work |

Use EventEmitter for local notifications, not as a replacement for a durable message queue when delivery matters.

---

## 166. CommonJS vs ES Modules in Node.js.

Node.js supports two module systems.

### CommonJS (CJS)

~~~javascript
// math.cjs
function add(a, b) {
  return a + b;
}
module.exports = { add };

// app.cjs
const { add } = require("./math.cjs");
console.log(add(2, 3));
~~~

CommonJS uses `require()` and `module.exports`.

### ECMAScript Modules (ESM)

~~~javascript
// math.mjs
export function add(a, b) {
  return a + b;
}

// app.mjs
import { add } from "./math.mjs";
console.log(add(2, 3));
~~~

ESM uses `import` and `export`. In Node, the package `type` field and file extensions influence how `.js` files are interpreted.

~~~json
{
  "type": "module"
}
~~~

### Key differences

| CommonJS | ESM |
|---|---|
| `require()` | `import` |
| `module.exports` | `export` |
| Historically synchronous loading | Static structure supports analysis |
| `__dirname` / `__filename` available in CJS | Derive paths from `import.meta.url` |
| Dynamic loading with `require()` | Dynamic `import()` returns a Promise |

### ESM equivalent of __dirname

~~~javascript
import { fileURLToPath } from "node:url";
import path from "node:path";

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
~~~

### Interoperability

- CJS and ESM can interoperate, but default/named export behavior needs care.
- Some packages are ESM-only or expose conditional exports.
- Avoid mixing module systems without a reason.
- Make package type and entry points explicit.
- Test the production build/runtime, not only a development transpiler.

---

## 167. Explain Express.js middleware and the request lifecycle.

Express is a minimalist web framework for Node.js. Middleware functions participate in the HTTP request-response lifecycle.

Middleware may read or modify request/response objects, authenticate a user, validate input, add logging/tracing, end the response, pass control with `next()`, or pass an error using `next(error)`.

### Request pipeline

~~~text
Incoming request -> Request ID / logging -> Body parser
                 -> Authentication -> Authorization
                 -> Validation -> Route / service
                 -> Error middleware -> HTTP response
~~~

### Example

~~~javascript
const express = require("express");
const app = express();

app.use(express.json());

function requestLogger(req, res, next) {
  const started = Date.now();
  res.on("finish", () => {
    console.log({
      method: req.method,
      path: req.path,
      status: res.statusCode,
      durationMs: Date.now() - started
    });
  });
  next();
}

function requireAuth(req, res, next) {
  const token = req.headers.authorization;
  if (!token) {
    return res.status(401).json({ error: "Authentication required" });
  }
  // Verify token and attach trusted user identity here.
  next();
}

app.use(requestLogger);
app.get("/profile", requireAuth, async (req, res, next) => {
  try {
    const profile = await loadProfile();
    res.json(profile);
  } catch (error) {
    next(error);
  }
});

app.use((error, req, res, next) => {
  if (res.headersSent) return next(error);
  res.status(500).json({ error: "Internal server error" });
});
~~~

### Middleware ordering matters

- Register parsers before routes that need parsed bodies.
- Authentication must run before protected handlers.
- Authorization must check access to the specific resource.
- Error middleware has four arguments and is usually registered after routes.
- Avoid middleware that neither calls `next()` nor sends a response.

Keep route handlers thin. Put business rules in services and persistence in repositories. Validate request payloads with a schema library, centralize error mapping, and test middleware independently.

---

## 168. How do you design a scalable REST API in Node.js?

A maintainable REST API has clear resource boundaries, stable contracts, input validation, authorization, consistent errors, pagination, observability, and backward-compatible evolution.

### Example resource design

~~~text
POST   /v1/orders
GET    /v1/orders/{orderId}
GET    /v1/orders?status=pending&limit=20&cursor=...
PATCH  /v1/orders/{orderId}
DELETE /v1/orders/{orderId}
~~~

### Layered architecture

~~~text
Router / Controller -> Validation + Authentication
                     -> Service (business rules)
                     -> Repository (database access)
                     -> Database
~~~

### Validation example with Zod

~~~javascript
const { z } = require("zod");

const createOrderSchema = z.object({
  customerId: z.string().uuid(),
  items: z.array(z.object({
    productId: z.string().min(1),
    quantity: z.number().int().positive()
  })).min(1)
});

app.post("/v1/orders", async (req, res, next) => {
  try {
    const input = createOrderSchema.parse(req.body);
    const order = await orderService.create({
      input,
      user: req.user
    });
    res.status(201).json({ data: order });
  } catch (error) {
    next(error);
  }
});
~~~

### Pagination

Offset pagination is easy but can become expensive for deep pages and can skip/duplicate records during concurrent inserts. Cursor/keyset pagination is often better for large or changing datasets.

~~~sql
SELECT id, created_at, status
FROM orders
WHERE (created_at, id) < (:cursor_created_at, :cursor_id)
ORDER BY created_at DESC, id DESC
LIMIT 20;
~~~

The cursor should be opaque and validated; include deterministic tie-breaking.

### Other API practices

- Use authentication and resource-level authorization.
- Validate path params, query params, and bodies.
- Add request size limits and timeouts.
- Use idempotency keys for retryable create/payment-like requests.
- Return consistent status codes and error structures.
- Add rate limiting and quotas.
- Use transactions for related database changes.
- Avoid N+1 database calls.
- Version contracts when changes are breaking.
- Define OpenAPI documentation.
- Use correlation IDs and structured logs.

Describe trade-offs and show how to measure p95 latency, error rate, throughput, and database query performance before optimizing.

---

## 169. Worker Threads vs Cluster vs Child Processes.

These mechanisms use multiple execution contexts, but they solve different problems.

### Worker Threads

- Run JavaScript in separate threads and isolates within one process.
- Share memory only through explicit mechanisms such as `SharedArrayBuffer`; otherwise use message passing.
- Good for CPU-intensive JavaScript and parallel computation.
- Use a pool to amortize startup cost.

### Cluster

- Starts multiple Node.js processes that can share a server port.
- Each process has its own memory and event loop.
- Provides process isolation and multi-core HTTP serving.
- A process manager or container orchestrator may be simpler.

### Child Processes

- Start another process and communicate through IPC or stdio.
- Good for invoking system commands, separate runtimes, or isolating heavy work.
- Higher process/memory overhead than threads.

| Choice | Best suited for |
|---|---|
| Async I/O | Concurrent I/O requests |
| Worker Threads | CPU-heavy JavaScript |
| Cluster / process replicas | HTTP service across cores |
| Child Process | External executable or isolated process |

Bound work queues, propagate request IDs, handle worker crashes, add deadlines/cancellation, avoid huge copied payloads, and plan graceful shutdown.

---

## 170. How do you identify and fix Node.js performance and memory problems?

Start by measuring the symptom rather than guessing. Common symptoms include high event-loop delay, CPU saturation, rising RSS, long garbage-collection pauses, slow database queries, and high p95/p99 latency.

### Investigation workflow

1. Reproduce with representative traffic or a load test.
2. Capture CPU and heap profiles.
3. Measure event-loop delay and utilization.
4. Inspect downstream latency: database, cache, and external APIs.
5. Identify allocation hot spots and retained objects.
6. Make one change at a time.
7. Compare throughput, p95/p99 latency, memory, and error rates.

### Event-loop delay example

~~~javascript
const { monitorEventLoopDelay } = require("node:perf_hooks");

const histogram = monitorEventLoopDelay({ resolution: 20 });
histogram.enable();

setInterval(() => {
  console.log({
    meanMs: histogram.mean / 1e6,
    p95Ms: histogram.percentile(95) / 1e6,
    maxMs: histogram.max / 1e6
  });
  histogram.reset();
}, 10000).unref();
~~~

### Memory leak causes

- Global arrays/maps that grow indefinitely.
- Event listeners never removed.
- Timers retaining object references.
- Caches with no TTL or size limit.
- Closures holding large request objects.
- Unconsumed streams or response bodies.
- Pending Promises and queues that never drain.

### Memory metrics

- `heapUsed`: JavaScript heap currently used.
- `heapTotal`: V8 heap allocated.
- `external`: memory used by native objects associated with JS objects.
- `rss`: total resident process memory.

Buffers and native allocations can increase RSS without corresponding growth in `heapUsed`.

### Bounded cache example

~~~javascript
class BoundedCache {
  constructor(maxEntries = 1000) {
    this.maxEntries = maxEntries;
    this.map = new Map();
  }

  get(key) {
    if (!this.map.has(key)) return undefined;
    const value = this.map.get(key);
    this.map.delete(key);
    this.map.set(key, value);
    return value;
  }

  set(key, value) {
    if (this.map.has(key)) this.map.delete(key);
    this.map.set(key, value);
    if (this.map.size > this.maxEntries) {
      const oldestKey = this.map.keys().next().value;
      this.map.delete(oldestKey);
    }
  }
}
~~~

A distributed cache may be more appropriate for multi-instance services. Include TTL, invalidation, size limits, and memory monitoring.

Other techniques: remove synchronous work from request handlers, stream large payloads, use DB indexes and connection pools, bound downstream concurrency, cache stable data, avoid repeated serialization, offload CPU tasks, and load-test realistic traffic.

---

## 171. How do you secure a Node.js API?

Security is a system-wide concern, not just an authentication middleware.

### Authentication and authorization

- Use a trusted identity provider or secure session/JWT design.
- Verify signature, issuer, audience, expiry, and allowed algorithms.
- Keep access tokens short-lived and refresh tokens protected.
- Enforce resource-level and tenant-level authorization in the service/data layer.
- Do not trust user IDs or roles supplied in request bodies.

### Input and output protection

- Validate all inputs using schemas.
- Use parameterized database queries.
- Escape output in the relevant rendering context.
- Limit request body size and upload size.
- Validate content types and file signatures.
- Avoid unsafe deserialization of untrusted data.

### HTTP and application controls

- Use TLS.
- Configure CORS for known origins; CORS is not authentication.
- Set security headers.
- Use rate limiting and abuse detection.
- Protect cookies with `HttpOnly`, `Secure`, and appropriate `SameSite` settings.
- Prevent CSRF where cookie-based authentication is used.
- Avoid leaking stack traces and internal details.
- Use safe redirects and prevent SSRF when fetching remote URLs.

### Dependencies and secrets

- Keep dependencies patched.
- Review lockfile changes and package provenance.
- Run vulnerability and license scanning.
- Store secrets in a secret manager or protected deployment environment.
- Rotate credentials and use least privilege.
- Never commit `.env` files or API keys.

### Rate limiting example

~~~javascript
const rateLimit = require("express-rate-limit");

app.use("/api", rateLimit({
  windowMs: 60 * 1000,
  limit: 100,
  standardHeaders: "draft-7",
  legacyHeaders: false
}));
~~~

For multiple replicas, use a shared store so limits are coordinated. This is a basic starting point, not a complete abuse-prevention strategy.

**Interview answer:** “I use layered controls: validated input, strong authentication, resource-level authorization, safe database access, rate limits, secure headers/cookies, secret management, dependency scanning, and audit logs. Authorization is enforced by backend logic, never delegated to the frontend.”

---

## 172. How do you design a reliable production Node.js service?

A production service must handle dependency failures, traffic spikes, deployment changes, and partial failures without losing important work.

### Suggested architecture

~~~text
Load Balancer / API Gateway
          |
Node.js API replicas
    |       |        |
 Redis   Database  External APIs
    |
Message Broker
    |
Worker replicas
    |
Retry / Dead-letter workflow
~~~

### Reliability principles

- **Timeouts:** Every network call should have a deadline.
- **Retries:** Retry only transient failures, with bounded exponential backoff and jitter. Respect idempotency for side effects.
- **Circuit breakers:** Fail fast when a dependency is unhealthy and allow controlled recovery probes.
- **Bulkheads:** Limit concurrent work per dependency so one slow service does not exhaust the process.
- **Backpressure:** Bound queues and stop accepting work faster than it can be processed.
- **Graceful shutdown:** Stop accepting new requests, drain in-flight requests, close consumers and DB clients, then exit within the termination deadline.

### Graceful shutdown example

~~~javascript
const server = app.listen(process.env.PORT || 3000);
let shuttingDown = false;

async function shutdown(signal) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log("Shutting down:", signal);

  server.close(async error => {
    try {
      await messageConsumer?.close();
      await databaseClient?.close();
    } catch (closeError) {
      console.error("Cleanup failed", closeError);
      process.exitCode = 1;
    }
    if (error) process.exitCode = 1;
  });
}

process.on("SIGTERM", () => shutdown("SIGTERM"));
process.on("SIGINT", () => shutdown("SIGINT"));
~~~

Production code should add a hard shutdown deadline, readiness state, and handling for connections that do not drain. Avoid calling `process.exit()` too early because it can truncate logs and pending I/O.

### Observability and testing

- Structured logs with request/correlation IDs.
- Metrics: request rate, errors, p50/p95/p99 latency, event-loop delay, CPU, memory, queue depth.
- Distributed traces across services and database calls.
- Distinct liveness and readiness health checks.
- Unit, integration, contract, end-to-end, load, soak, and failure-injection tests.

**Interview answer:** “I design for failure from the start: request deadlines, bounded concurrency, retries with jitter, idempotent handlers, durable queues, graceful shutdown, health checks, and observability. I validate the design with integration, load, and failure tests.”

---

# Node.js senior interview revision checklist

- [ ] Explain V8, Node core, libuv, and OS I/O responsibilities.
- [ ] Draw event-loop phases and explain microtasks.
- [ ] Distinguish I/O concurrency from CPU parallelism.
- [ ] Implement a worker-thread pool use case.
- [ ] Explain streams, backpressure, and pipeline error handling.
- [ ] Handle async errors consistently in Express.
- [ ] Explain CommonJS/ESM interoperability.
- [ ] Design validated, paginated, authorized REST endpoints.
- [ ] Diagnose event-loop delay, CPU hotspots, and memory leaks.
- [ ] Secure APIs and manage dependencies/secrets.
- [ ] Design retries, queues, graceful shutdown, and observability.

# Suggested hands-on project

Build a **multi-tenant order management API**:

1. Node.js + TypeScript + Express or NestJS.
2. PostgreSQL or MongoDB persistence with proper indexes.
3. Authentication, RBAC, tenant isolation, and schema validation.
4. Cursor pagination, idempotent order creation, and transactions.
5. Redis caching and distributed rate limiting.
6. A message broker for order events and background email jobs.
7. Worker pool for CPU-heavy report generation.
8. Jest/Vitest integration tests and API contract tests.
9. Docker, CI pipeline, health checks, and graceful shutdown.
10. Structured logs, traces, metrics, load tests, and failure tests.

Use the project to explain architecture decisions, trade-offs, production incidents, and performance tuning during senior interviews.