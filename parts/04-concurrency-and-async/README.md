# Senior Python Interview Preparation: Multithreading, Multiprocessing & Async Python

**Level:** Senior Python Developer (5--8 years)\
**Coverage:** Questions 48--62\
**Focus:** CPython concurrency, I/O and CPU workloads, asyncio
internals, synchronization, race conditions, deadlocks, and production
design choices.

------------------------------------------------------------------------

## 48. What is the GIL?

The **Global Interpreter Lock (GIL)** is a lock used by traditional
GIL-enabled CPython builds to ensure that only one thread at a time
executes Python bytecode within an interpreter. It simplifies parts of
interpreter and object-memory management, but limits parallel execution
of CPU-bound Python code across threads.

### Why does CPython have a GIL?

CPython uses reference counting for memory management and has many
internal operations involving shared interpreter state. The traditional
GIL makes it simpler to protect that state. It is an implementation
choice, not a requirement of the Python language itself.

### Does the GIL mean Python cannot do concurrency?

No. Threads are still useful for I/O-bound work. When a thread waits for
network or disk I/O, the interpreter can schedule another thread. Some
native extensions also release the GIL while performing work.

### CPU-bound example

``` python
def calculate_sum(limit: int) -> int:
    return sum(i * i for i in range(limit))
```

Running several CPU-heavy pure-Python calls in threads usually does not
produce linear CPU parallelism in a traditional GIL-enabled CPython
build.

### I/O-bound example

``` python
from concurrent.futures import ThreadPoolExecutor
import requests

urls = [
    "https://example.com",
    "https://www.python.org",
]

def fetch(url: str) -> int:
    response = requests.get(url, timeout=10)
    return response.status_code

with ThreadPoolExecutor(max_workers=5) as pool:
    statuses = list(pool.map(fetch, urls))
```

Threads can overlap waiting time while requests are in progress. A real
service should additionally handle timeouts, retries, response-size
limits, and expected network errors.

### Modern Python nuance: free-threaded CPython

Newer CPython releases support an optional free-threaded build
configuration that can run Python threads without the traditional GIL.
It is not safe to assume every Python installation uses this
configuration. Extension compatibility and performance characteristics
must be checked for the exact runtime and dependencies.

### Interview answer

"In a traditional CPython build, the GIL allows only one thread at a
time to execute Python bytecode in an interpreter. It limits CPU-bound
pure-Python parallelism with threads, but threads remain useful for
I/O-bound workloads. For CPU parallelism I consider multiprocessing,
native libraries that release the GIL, or a compatible free-threaded
runtime."

------------------------------------------------------------------------

## 49. What is multithreading?

**Multithreading** means running multiple threads of execution within
one process. Threads share the process's memory and resources, but each
thread has its own execution stack and scheduling state.

In Python, the `threading` module provides a high-level API for creating
and coordinating threads.

### Basic example

``` python
import threading
import time

def worker(name: str) -> None:
    print(f"{name} started")
    time.sleep(1)
    print(f"{name} finished")

threads = [
    threading.Thread(target=worker, args=(f"worker-{i}",))
    for i in range(3)
]

for thread in threads:
    thread.start()

for thread in threads:
    thread.join()

print("All workers completed")
```

`start()` schedules a new thread. `join()` waits for that thread to
finish.

### Thread pool example

For many independent I/O tasks, a thread pool avoids manually managing
every thread.

``` python
from concurrent.futures import ThreadPoolExecutor
import time

def fetch_record(record_id: int) -> str:
    time.sleep(0.5)  # Simulates blocking I/O
    return f"record-{record_id}"

with ThreadPoolExecutor(max_workers=5) as executor:
    results = list(executor.map(fetch_record, range(10)))

print(results)
```

### Advantages

-   Useful for I/O-bound workloads.
-   Threads share memory, so sharing in-process objects is
    straightforward.
-   Lower process creation and memory overhead than many process-based
    designs.
-   Mature synchronization primitives are available.

### Disadvantages

-   Shared mutable state creates race-condition risks.
-   Locking can introduce contention and deadlocks.
-   Traditional CPython's GIL limits CPU-bound pure-Python parallelism.
-   Debugging and reproducing timing-related bugs can be difficult.

### Production use cases

-   Concurrent calls to blocking APIs.
-   Background I/O tasks in a process.
-   File operations.
-   Integrating with libraries that expose blocking interfaces.
-   Maintaining a bounded pool of workers.

Prefer `ThreadPoolExecutor` for straightforward task pools. Avoid
creating an unbounded number of threads in response to untrusted or
high-volume requests.

------------------------------------------------------------------------

## 50. What is multiprocessing?

**Multiprocessing** runs work in multiple operating-system processes.
Each process has its own Python interpreter and memory space. In a
traditional CPython build, separate processes can execute Python code in
parallel on multiple CPU cores because each process has its own GIL.

Python provides the `multiprocessing` module and the higher-level
`concurrent.futures.ProcessPoolExecutor`.

### Example with ProcessPoolExecutor

``` python
from concurrent.futures import ProcessPoolExecutor

def calculate_square(number: int) -> int:
    return number * number

if __name__ == "__main__":
    numbers = [1, 2, 3, 4, 5]

    with ProcessPoolExecutor(max_workers=4) as executor:
        results = list(executor.map(calculate_square, numbers))

    print(results)
```

The `if __name__ == "__main__":` guard is important for portable
process-pool programs, especially on platforms that use the `spawn`
start method.

### Example with multiprocessing.Process

``` python
from multiprocessing import Process

def worker(name: str) -> None:
    print(f"Processing {name}")

if __name__ == "__main__":
    processes = [
        Process(target=worker, args=(f"job-{i}",))
        for i in range(3)
    ]

    for process in processes:
        process.start()

    for process in processes:
        process.join()

    for process in processes:
        if process.exitcode != 0:
            raise RuntimeError(
                f"Worker failed with exit code {process.exitcode}"
            )
```

### How do processes communicate?

Processes do not normally share ordinary Python objects directly. Common
communication mechanisms include: - Queues and pipes. -
`multiprocessing.Manager` proxies. - Shared memory for suitable data. -
Files or databases. - Sockets or external message brokers.

### Advantages

-   Can achieve CPU parallelism for pure-Python work in traditional
    CPython.
-   Process isolation can limit the impact of some failures.
-   Separate memory spaces reduce accidental sharing of ordinary mutable
    objects.

### Disadvantages

-   More memory and startup overhead than threads.
-   Data often needs to be serialized and transferred between processes.
-   Shared state and synchronization still require careful design.
-   Process lifecycle, shutdown, and failure handling add complexity.

### Production use cases

-   CPU-intensive image or video processing.
-   Large numerical or data transformations that do not already use
    optimized native parallel libraries.
-   CPU-heavy document parsing.
-   Independent batch jobs.

------------------------------------------------------------------------

## 51. Difference between threading and multiprocessing?

  -----------------------------------------------------------------------
  Aspect                  Multithreading          Multiprocessing
  ----------------------- ----------------------- -----------------------
  Execution unit          Thread                  Process

  Memory                  Shared within process   Separate address spaces
                                                  by default

  CPU parallelism in      Limited for pure-Python Can run on multiple
  traditional CPython     bytecode by GIL         cores

  Startup cost            Usually lower           Usually higher

  Communication           Shared objects,         IPC, queues, pipes,
                          protected by            shared memory
                          synchronization         

  Failure isolation       Threads share process   Processes are more
                          fate                    isolated

  Best fit                Blocking I/O and mixed  CPU-bound Python
                          workloads               workloads

  Synchronization         Locks, events,          Process locks, queues,
                          conditions, queues      pipes, shared memory
  -----------------------------------------------------------------------

### Same task with a thread pool

``` python
from concurrent.futures import ThreadPoolExecutor

def transform(value):
    return value * value

with ThreadPoolExecutor(max_workers=4) as executor:
    results = list(executor.map(transform, range(10)))
```

### Same task with a process pool

``` python
from concurrent.futures import ProcessPoolExecutor

def transform(value):
    return value * value

if __name__ == "__main__":
    with ProcessPoolExecutor(max_workers=4) as executor:
        results = list(executor.map(transform, range(10)))
```

For a tiny operation such as squaring an integer, process startup and
serialization costs may exceed the work itself. Parallel execution is
not automatically faster.

### How to choose

1.  Identify whether the workload is CPU-bound or I/O-bound.
2.  Measure the serial baseline.
3.  Estimate the cost of scheduling, serialization, and coordination.
4.  Choose a bounded worker count.
5.  Profile throughput, latency, memory, and failure behavior.

Threads are often a good fit for many blocking I/O calls. Processes are
often a good fit for CPU-heavy Python computations. Async I/O is another
option for high-concurrency I/O workloads.

------------------------------------------------------------------------

## 52. What is asynchronous programming?

Asynchronous programming allows a program to make progress on other work
while an operation is waiting, without blocking the execution thread for
the entire wait.

In Python, `asyncio` provides an event-loop-based concurrency model
using coroutines, tasks, and awaitable objects.

### Synchronous I/O

``` python
import time

def task(name):
    time.sleep(2)
    return f"{name} complete"

def main():
    print(task("A"))
    print(task("B"))

main()
```

The calls run sequentially and take roughly four seconds.

### Asynchronous I/O

``` python
import asyncio

async def task(name):
    await asyncio.sleep(2)
    return f"{name} complete"

async def main():
    results = await asyncio.gather(
        task("A"),
        task("B"),
    )
    print(results)

asyncio.run(main())
```

The two waits overlap, so the total duration is roughly two seconds,
excluding overhead.

### Important point

`async` does not automatically make CPU-heavy code faster. An async
function that performs a long CPU calculation without awaiting blocks
the event loop and delays other tasks.

### Common use cases

-   High-concurrency HTTP clients and servers.
-   WebSocket connections.
-   Database and cache clients with async APIs.
-   Concurrent calls to multiple external services.
-   Streaming network data.

Use async libraries end-to-end where possible. Calling a blocking
library directly inside an async function can stall the event loop.

------------------------------------------------------------------------

## 53. What is an event loop?

An **event loop** is the scheduler that runs asynchronous tasks and
coordinates their progress. It executes ready callbacks and tasks,
monitors I/O readiness and timers, and resumes coroutines when awaited
operations become ready.

### Conceptual lifecycle

1.  An event loop is started.
2.  Coroutines are scheduled as tasks.
3.  A task runs until it completes or reaches an `await` that suspends
    it.
4.  The loop runs other ready tasks while the first task is waiting.
5.  When the awaited operation is ready, the loop schedules the
    suspended task to resume.
6.  The loop continues until the requested work is complete and it is
    shut down.

### Example

``` python
import asyncio

async def worker(name, delay):
    print(f"{name}: started")
    await asyncio.sleep(delay)
    print(f"{name}: completed")

async def main():
    await asyncio.gather(
        worker("A", 2),
        worker("B", 1),
    )

asyncio.run(main())
```

The event loop can run `B` while `A` is waiting.

### Does the event loop create a thread for every coroutine?

No. In the usual single-threaded asyncio model, many tasks are
cooperatively scheduled on one event-loop thread. Tasks switch when they
suspend at awaitable operations. The event loop itself does not make
blocking synchronous code non-blocking.

### What blocks an event loop?

``` python
import time

async def bad_task():
    time.sleep(5)  # Blocks the event-loop thread!
```

Use an async API instead:

``` python
async def good_task():
    await asyncio.sleep(5)
```

For unavoidable blocking I/O, use `asyncio.to_thread()` or an executor.
For CPU-bound Python work, consider a process pool or an external worker
service.

------------------------------------------------------------------------

## 54. What are coroutines?

A **coroutine** is a computation that can be suspended and resumed. In
modern Python, `async def` defines a coroutine function. Calling it
creates a coroutine object; it does not execute the function body to
completion immediately.

### Example

``` python
import asyncio

async def get_user():
    print("Fetching user")
    await asyncio.sleep(1)
    return {"id": 101, "name": "Asha"}

async def main():
    coroutine = get_user()
    user = await coroutine
    print(user)

asyncio.run(main())
```

### Coroutine vs task vs future

-   **Coroutine object:** The awaitable computation created by calling
    an `async def` function.
-   **Task:** An asyncio object that schedules a coroutine to run on an
    event loop.
-   **Future:** A low-level awaitable representing a result that may
    become available later.

### Scheduling a coroutine as a task

``` python
import asyncio

async def fetch_data():
    await asyncio.sleep(1)
    return "data"

async def main():
    task = asyncio.create_task(fetch_data())
    result = await task
    print(result)

asyncio.run(main())
```

### Important distinction

A coroutine that is merely created but never awaited or scheduled may
never run. Python can emit a warning for a coroutine that was never
awaited.

------------------------------------------------------------------------

## 55. What is `async` and `await`?

-   `async def` defines a coroutine function.
-   `await` suspends the current coroutine until an awaitable produces a
    result, allowing the event loop to run other ready work.

### Basic example

``` python
import asyncio

async def fetch_user(user_id):
    await asyncio.sleep(1)  # Simulates asynchronous I/O
    return {"id": user_id}

async def main():
    user = await fetch_user(101)
    print(user)

asyncio.run(main())
```

### `await` can be used with awaitables

An awaitable can be: - A native coroutine. - An asyncio Task. - An
asyncio Future. - An object implementing the awaitable protocol.

### Parallelizing independent operations

Sequential:

``` python
async def main():
    first = await fetch_user(101)
    second = await fetch_user(102)
    return first, second
```

Concurrent:

``` python
async def main():
    first, second = await asyncio.gather(
        fetch_user(101),
        fetch_user(102),
    )
    return first, second
```

The concurrent form allows the independent waits to overlap.

### Common mistake: blocking inside async code

``` python
import time

async def wrong():
    time.sleep(2)  # Blocks the loop
```

Use:

``` python
async def correct():
    await asyncio.sleep(2)
```

### Another common mistake

Calling an async function without awaiting or scheduling it:

``` python
async def work():
    return 10

coroutine = work()  # Creates coroutine; does not run it to completion.
```

Use `await work()` inside async code or schedule it with
`asyncio.create_task()` when appropriate.

------------------------------------------------------------------------

## 56. What is the difference between synchronous and asynchronous code?

  -----------------------------------------------------------------------
  Aspect                  Synchronous             Asynchronous
  ----------------------- ----------------------- -----------------------
  Execution flow          Caller waits for the    Coroutine can suspend
                          operation to return     while waiting

  I/O overlap             Usually requires        Event loop can
                          threads/processes for   interleave many I/O
                          concurrency             tasks

  Programming model       Direct sequential calls `async` / `await` and
                                                  awaitables

  Complexity              Often simpler           Requires
                                                  async-compatible
                                                  libraries and lifecycle
                                                  management

  CPU-heavy work          Executes normally,      Also blocks event loop
                          potentially blocking    unless offloaded
                          caller                  

  Typical use             Scripts, simple         High-concurrency I/O
                          workflows, CPU          services
                          calculations            
  -----------------------------------------------------------------------

### Synchronous example

``` python
import time

def fetch_one(name):
    time.sleep(1)
    return name

def main():
    first = fetch_one("A")
    second = fetch_one("B")
    return [first, second]
```

### Asynchronous example

``` python
import asyncio

async def fetch_one(name):
    await asyncio.sleep(1)
    return name

async def main():
    return await asyncio.gather(
        fetch_one("A"),
        fetch_one("B"),
    )

asyncio.run(main())
```

### Is asynchronous always faster?

No. Async is useful when there are many operations that spend
substantial time waiting on supported non-blocking I/O. For a small
number of operations, synchronous code can be simpler and fast enough.
CPU-bound work needs parallel execution or optimized native code, not
merely `async def`.

------------------------------------------------------------------------

## 57. What is `asyncio.gather()`?

`asyncio.gather()` schedules multiple awaitables to run concurrently and
waits for their results. By default, it returns results in the same
order as the awaitables were passed, not completion order.

### Example

``` python
import asyncio

async def fetch_user(user_id):
    await asyncio.sleep(1)
    return {"id": user_id}

async def main():
    results = await asyncio.gather(
        fetch_user(101),
        fetch_user(102),
        fetch_user(103),
    )

    print(results)

asyncio.run(main())
```

### Handling exceptions

By default, when an awaitable raises an exception, `gather()` propagates
the first exception to its caller. Other submitted awaitables are not
automatically cancelled just because one raises in the default mode;
they may continue running.

With `return_exceptions=True`, exceptions are returned as result items:

``` python
import asyncio

async def operation(value):
    if value == 2:
        raise ValueError("Invalid value")
    await asyncio.sleep(0.1)
    return value * 10

async def main():
    results = await asyncio.gather(
        operation(1),
        operation(2),
        operation(3),
        return_exceptions=True,
    )

    for result in results:
        if isinstance(result, BaseException):
            print("Failed:", result)
        else:
            print("Succeeded:", result)

asyncio.run(main())
```

### When to use it

-   Several independent HTTP requests.
-   Calling multiple async services.
-   Fetching independent database or cache data.
-   Running a known group of concurrent operations and collecting all
    results.

### `gather()` vs `TaskGroup`

For structured concurrency in modern Python, `asyncio.TaskGroup` is
often preferable when tasks form one logical unit. It waits for child
tasks and provides stronger lifecycle and cancellation guarantees. If a
child fails, the task group cancels the remaining tasks and reports
failures using an exception group.

``` python
import asyncio

async def fetch(item_id):
    await asyncio.sleep(0.1)
    return item_id

async def main():
    async with asyncio.TaskGroup() as group:
        task_a = group.create_task(fetch(1))
        task_b = group.create_task(fetch(2))

    print(task_a.result(), task_b.result())

asyncio.run(main())
```

Choose based on the desired failure and cancellation semantics.

------------------------------------------------------------------------

## 58. What is `asyncio.create_task()`?

`asyncio.create_task()` schedules a coroutine to run as an asyncio Task
on the currently running event loop. It allows the caller to start work
and continue before awaiting its result.

### Example

``` python
import asyncio

async def send_email():
    await asyncio.sleep(2)
    return "Email sent"

async def main():
    task = asyncio.create_task(send_email())

    print("Other work can happen here")

    result = await task
    print(result)

asyncio.run(main())
```

### Starting multiple tasks

``` python
async def main():
    tasks = [
        asyncio.create_task(send_email())
        for _ in range(3)
    ]

    results = await asyncio.gather(*tasks)
    print(results)
```

### Important considerations

1.  **Keep a reference:** Retain task references when you need to await,
    inspect, cancel, or manage them. Do not casually fire-and-forget
    work.
2.  **Handle exceptions:** An unobserved task exception can produce
    warnings and hide failures.
3.  **Cancellation:** Tasks can be cancelled; coroutines should
    generally clean up in `finally` blocks and propagate
    `CancelledError` after cleanup.
4.  **Task lifetime:** Ensure background work is completed or
    deliberately cancelled before the event loop closes.
5.  **Use structured concurrency:** Prefer `TaskGroup` when child tasks
    belong to a parent operation and should share its lifecycle.

### Cancellation example

``` python
import asyncio

async def worker():
    try:
        while True:
            print("Working")
            await asyncio.sleep(1)
    finally:
        print("Cleanup completed")

async def main():
    task = asyncio.create_task(worker())
    await asyncio.sleep(2)
    task.cancel()

    try:
        await task
    except asyncio.CancelledError:
        print("Task cancelled")

asyncio.run(main())
```

------------------------------------------------------------------------

## 59. What is a race condition?

A **race condition** occurs when the result or correctness of a program
depends on the timing or interleaving of concurrent operations.

It commonly occurs when multiple threads or processes access shared
mutable state without suitable synchronization.

### Example: unsafe shared counter

``` python
import threading

counter = 0

def increment_many():
    global counter
    for _ in range(100_000):
        counter += 1

threads = [
    threading.Thread(target=increment_many)
    for _ in range(4)
]

for thread in threads:
    thread.start()

for thread in threads:
    thread.join()

print(counter)
```

Do not rely on this operation being atomic. The result may be incorrect
depending on execution and interpreter details. The GIL does not make
arbitrary multi-step business operations thread-safe.

### Fix using a lock

``` python
import threading

counter = 0
lock = threading.Lock()

def increment_many():
    global counter
    for _ in range(100_000):
        with lock:
            counter += 1

threads = [
    threading.Thread(target=increment_many)
    for _ in range(4)
]

for thread in threads:
    thread.start()

for thread in threads:
    thread.join()

print(counter)  # 400000
```

### Race conditions beyond counters

Consider a bank account: 1. Two requests read the same balance. 2. Each
checks that a withdrawal is allowed. 3. Both subtract an amount. 4. Both
write a new balance.

Without an atomic operation or transaction, one update may overwrite the
other.

For database state, use appropriate transaction isolation, row locks,
optimistic concurrency/version checks, or atomic update statements.

### Prevention techniques

-   Use locks around shared mutable state.
-   Prefer immutable data where practical.
-   Use thread-safe queues to transfer work.
-   Minimize shared state.
-   Use database transactions and atomic operations.
-   Design idempotent operations.
-   Test concurrency behavior under realistic load.

------------------------------------------------------------------------

## 60. What is a deadlock?

A **deadlock** occurs when two or more threads or processes wait
indefinitely for resources held by one another, so none can make
progress.

### Four Coffman conditions

Deadlock requires these four conditions to hold simultaneously:

1.  **Mutual exclusion:** A resource can be held by only one participant
    at a time.
2.  **Hold and wait:** A participant holds one resource while waiting
    for another.
3.  **No preemption:** A resource cannot simply be taken away.
4.  **Circular wait:** A cycle exists in which each participant waits
    for a resource held by the next.

### Example: lock-order deadlock

``` python
import threading
import time

lock_a = threading.Lock()
lock_b = threading.Lock()

def worker_one():
    with lock_a:
        time.sleep(0.1)
        with lock_b:
            print("Worker one completed")

def worker_two():
    with lock_b:
        time.sleep(0.1)
        with lock_a:
            print("Worker two completed")

t1 = threading.Thread(target=worker_one)
t2 = threading.Thread(target=worker_two)

t1.start()
t2.start()

t1.join()t2.join()
```

This code can deadlock if each worker acquires its first lock before the
other tries to acquire the second. It is an intentionally unsafe
example; do not run it in a process that must remain responsive.

### Prevention

-   Acquire locks in a consistent global order.
-   Avoid holding locks while performing network or disk I/O.
-   Keep critical sections short.
-   Use timeouts where appropriate and handle timeout failures.
-   Reduce the number of locks and shared resources.
-   Consider higher-level concurrency primitives or message passing.

### Safe lock ordering example

``` python
def safe_worker():
    with lock_a:
        with lock_b:
            print("Locks acquired in consistent order")
```

Every code path that needs both locks must acquire them in the same
order.

### Deadlock vs race condition

-   Race condition: execution timing can cause an incorrect or
    unexpected result.
-   Deadlock: participants become stuck waiting and cannot progress.

------------------------------------------------------------------------

## 61. What is a thread lock?

A **thread lock** is a synchronization primitive that ensures only one
thread at a time enters a protected critical section.

Python's `threading.Lock` is a basic mutex.

### Example

``` python
import threading

balance = 1000
balance_lock = threading.Lock()

def withdraw(amount):
    global balance

    with balance_lock:
        if amount > balance:
            return False

        balance -= amount
        return True
```

The `with` block acquires the lock and releases it even if an exception
occurs.

### Lock vs RLock

-   `Lock`: A basic lock. A thread that already holds it cannot acquire
    it again without blocking.
-   `RLock`: A reentrant lock. The same thread can acquire it multiple
    times and must release it the same number of times.

``` python
import threading

lock = threading.RLock()

def outer():
    with lock:
        inner()

def inner():
    with lock:
        print("Reentrant acquisition")
```

An `RLock` is useful when nested calls may acquire the same lock. It
should not be used automatically as a substitute for understanding lock
ownership.

### Other synchronization primitives

  Primitive       Purpose
  --------------- ----------------------------------------------------
  `Lock`          Mutual exclusion
  `RLock`         Reentrant mutual exclusion
  `Semaphore`     Limit concurrent access to a resource
  `Event`         Signal that a condition or event has occurred
  `Condition`     Wait for and notify about a shared-state condition
  `Barrier`       Coordinate a fixed number of participants
  `queue.Queue`   Thread-safe producer-consumer communication

### Semaphore example

Limit the number of concurrent operations to three:

``` python
import threading
import time

semaphore = threading.Semaphore(3)

def call_service(task_id):
    with semaphore:
        print(f"Task {task_id} started")
        time.sleep(1)
        print(f"Task {task_id} finished")

threads = [
    threading.Thread(target=call_service, args=(i,))
    for i in range(10)
]

for thread in threads:
    thread.start()

for thread in threads:
    thread.join()
```

At most three threads can be inside the protected section at once.

### Best practices

-   Protect the smallest logical critical section.
-   Always release locks using `with` or `try/finally`.
-   Do not assume the GIL protects application-level invariants.
-   Avoid acquiring multiple locks in inconsistent orders.
-   Prefer thread-safe queues for producer-consumer workflows.
-   Measure lock contention before adding more complex synchronization.

------------------------------------------------------------------------

## 62. When would you use async vs multiprocessing?

The key distinction is the type of workload.

-   **Asyncio:** Best suited to high-concurrency I/O-bound work when the
    libraries involved support non-blocking operations.
-   **Multiprocessing:** Best suited to CPU-bound Python work that needs
    parallel execution across cores in traditional GIL-enabled CPython.

### Comparison

  ------------------------------------------------------------------------
  Factor                  Asyncio                  Multiprocessing
  ----------------------- ------------------------ -----------------------
  Main goal               Efficiently coordinate   Parallel CPU execution
                          many waiting I/O tasks   

  Execution model         Cooperative tasks on an  Separate
                          event loop               operating-system
                                                   processes

  Memory                  Usually shared within    Separate process memory
                          one process              by default

  CPU parallelism         Does not make CPU work   Yes, across cores
                          parallel by itself       

  Overhead                Usually low per task     Higher process and IPC
                                                   overhead

  Best for                HTTP calls, sockets,     Image processing,
                          async DB access          CPU-heavy calculations

  Main risks              Blocking the event loop, Serialization cost,
                          cancellation/lifecycle   process lifecycle,
                          bugs                     memory use
  ------------------------------------------------------------------------

### Use case 1: async for concurrent API calls

``` python
import asyncio
import aiohttp

async def fetch(session, url):
    async with session.get(url) as response:
        response.raise_for_status()
        return await response.text()

async def main():
    urls = [
        "https://example.com",
        "https://www.python.org",
    ]

    timeout = aiohttp.ClientTimeout(total=10)

    async with aiohttp.ClientSession(timeout=timeout) as session:
        results = await asyncio.gather(
            *(fetch(session, url) for url in urls)
        )

    print([len(result) for result in results])

asyncio.run(main())
```

This example uses an async HTTP client so the event loop can coordinate
network waits. A production client should also consider connection
limits, retries, response-size limits, and cancellation.

### Use case 2: multiprocessing for CPU-heavy work

``` python
from concurrent.futures import ProcessPoolExecutor

def process_chunk(numbers):
    return sum(number * number for number in numbers)

if __name__ == "__main__":
    chunks = [
        range(0, 100_000),
        range(100_000, 200_000),
        range(200_000, 300_000),
    ]

    with ProcessPoolExecutor(max_workers=3) as executor:
        results = list(executor.map(process_chunk, chunks))

    print(sum(results))
```

For real workloads, benchmark chunk sizes and serialization overhead.
Large data may be better handled using shared memory, memory-mapped
files, or libraries that perform vectorized work in native code.

### Can async and multiprocessing be used together?

Yes. An async service can offload CPU-heavy work to a process pool so
the event loop remains responsive.

``` python
import asyncio
from concurrent.futures import ProcessPoolExecutor

def cpu_heavy(number):
    return sum(i * i for i in range(number))

async def main():
    loop = asyncio.get_running_loop()

    with ProcessPoolExecutor() as pool:
        result = await loop.run_in_executor(
            pool,
            cpu_heavy,
            1_000_000,
        )

    print(result)

if __name__ == "__main__":
    asyncio.run(main())
```

For long-running production services, create and manage the process pool
at the application lifecycle boundary rather than creating a new pool
for every request.

### What about threads?

Threads are a strong option for blocking I/O libraries that do not
provide async APIs. `asyncio.to_thread()` can run a blocking function in
a thread without blocking the event-loop thread:

``` python
import asyncio
import time

def blocking_io():
    time.sleep(2)
    return "completed"

async def main():
    result = await asyncio.to_thread(blocking_io)
    print(result)

asyncio.run(main())
```

`asyncio.to_thread()` is primarily intended for I/O-bound functions. It
generally does not provide CPU parallelism for pure-Python code in a
traditional GIL-enabled build, though native extensions that release the
GIL can behave differently.

### Senior-level decision framework

1.  **Many network or database waits with async-compatible libraries:**
    Use asyncio.
2.  **Blocking I/O APIs:** Use threads or `asyncio.to_thread()`.
3.  **CPU-heavy pure-Python work:** Use multiprocessing or a separate
    worker service.
4.  **Numerical operations:** Consider optimized native libraries that
    may release the GIL and use their own parallelism.
5.  **Mixed workload:** Keep the I/O orchestration async and offload
    CPU-heavy work to a bounded process pool.
6.  **Always measure:** Compare throughput, tail latency, memory,
    queueing, and operational complexity.

------------------------------------------------------------------------

# Quick Revision Cheat Sheet

  -----------------------------------------------------------------------
  Concept                             Key point
  ----------------------------------- -----------------------------------
  GIL                                 Traditional CPython: one thread
                                      executes Python bytecode at a time
                                      per interpreter

  Threading                           Multiple threads share one
                                      process's memory

  Multiprocessing                     Multiple processes with separate
                                      memory spaces by default

  I/O-bound                           Time is dominated by waiting for
                                      I/O

  CPU-bound                           Time is dominated by computation

  Async programming                   Suspend while waiting and let other
                                      tasks progress

  Event loop                          Schedules and resumes asynchronous
                                      tasks

  Coroutine                           Suspendable computation created by
                                      calling an `async def` function

  Task                                Schedules a coroutine on an event
                                      loop

  Future                              Awaitable placeholder for a result
                                      that may become available

  `async def`                         Defines a coroutine function

  `await`                             Suspends the current coroutine
                                      until an awaitable completes

  `asyncio.gather`                    Runs multiple awaitables
                                      concurrently and collects results

  `asyncio.create_task`               Schedules a coroutine as a Task

  `TaskGroup`                         Structured concurrency and
                                      child-task lifecycle management

  Race condition                      Correctness depends on
                                      timing/interleaving

  Deadlock                            Participants wait indefinitely for
                                      each other

  Lock                                Protects a critical section

  RLock                               Reentrant lock

  Semaphore                           Limits concurrent access

  Queue                               Thread-safe work exchange between
                                      threads

  `asyncio.to_thread`                 Runs blocking work in a thread
                                      without blocking the event loop

  Process pool                        Runs CPU work in separate processes
  -----------------------------------------------------------------------

# Common Senior Interview Follow-ups

1.  Why does the GIL not make `counter += 1` a safe application-level
    operation?
2.  Why can threads improve I/O throughput even with the GIL?
3.  What data must be picklable when using a process pool?
4.  Why is the `if __name__ == "__main__":` guard important for
    multiprocessing?
5.  What happens if you call `time.sleep()` inside an async function?
6.  What is the difference between a coroutine object, Task, and Future?
7.  What happens to other tasks when one `asyncio.gather()` awaitable
    raises?
8.  Why should background tasks be retained and their exceptions
    observed?
9.  How should cancellation be handled in an async worker?
10. How can lock ordering prevent deadlocks?
11. When would you choose a semaphore instead of a lock?
12. How can an async API safely offload CPU-heavy work?
13. What are the trade-offs of free-threaded CPython?
14. How would you apply backpressure to a high-volume async service?
15. How would you size thread and process pools in production?

# How to Answer at Senior Level

Use this structure for concurrency questions:

1.  **Classify the workload:** CPU-bound, blocking I/O-bound, or async
    I/O-bound.
2.  **Explain the execution model:** Threads, processes, or event-loop
    tasks.
3.  **Show a small example:** Demonstrate the relevant API.
4.  **Discuss correctness:** Shared state, race conditions,
    cancellation, exception propagation, and cleanup.
5.  **Discuss performance:** Scheduling overhead, serialization,
    contention, throughput, and tail latency.
6.  **Describe production controls:** Bounded concurrency, timeouts,
    retries, backpressure, metrics, and graceful shutdown.

The strongest senior answer is not "async is faster" or "multiprocessing
is faster." It is a reasoned choice based on workload, libraries,
runtime configuration, correctness requirements, and measurements.