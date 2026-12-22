# Senior Python Interview Preparation: Core Concepts

**Level:** Senior Python Developer (5--8 years)\
**Coverage:** 20 core questions plus four deeper decorator questions\
**Focus:** Clear interview explanations, practical examples,
implementation details, and production considerations.

------------------------------------------------------------------------

## 1. What are the key features of Python?

Python is a high-level, general-purpose programming language designed
for readability and developer productivity.

### Key features

1.  **Readable syntax:** Indentation defines code blocks, and the syntax
    is concise.
2.  **Interpreted execution model:** Python source is compiled to
    bytecode and executed by a Python virtual machine in common
    implementations such as CPython. It is not simply executed
    line-by-line directly from source.
3.  **Dynamic typing:** Variable names are bound to objects at runtime;
    a name can later refer to an object of another type.
4.  **Strong typing:** Python generally does not silently combine
    unrelated types. For example, `"5" + 5` raises `TypeError`.
5.  **Multi-paradigm:** Supports procedural, object-oriented, and
    functional programming.
6.  **Automatic memory management:** CPython primarily uses reference
    counting, supplemented by cyclic garbage collection.
7.  **Large standard library and ecosystem:** Includes modules for
    networking, concurrency, serialization, testing, databases, and
    more.
8.  **Cross-platform:** Python programs can run on major operating
    systems, subject to platform-specific dependencies.
9.  **Extensibility:** Native extensions and integrations with C/C++ and
    other systems are possible.
10. **Useful for many domains:** Web services, automation, data
    engineering, scientific computing, machine learning, and scripting.

### Example

``` python
def calculate_total(prices: list[float], tax_rate: float = 0.0) -> float:
    subtotal = sum(prices)
    return subtotal * (1 + tax_rate)

print(calculate_total([100.0, 50.0], tax_rate=0.18))
# 177.0
```

### Senior-level discussion

Python's productivity comes with trade-offs. Dynamic dispatch and object
overhead can affect CPU- and memory-intensive workloads. In production,
address these with profiling, suitable algorithms, caching, batching,
asynchronous I/O where appropriate, multiprocessing or native extensions
for CPU-bound work, and careful dependency management.

------------------------------------------------------------------------

## 2. What is the difference between list, tuple, set, and dictionary?

These are built-in collection types with different semantics and use
cases.

  Type      Ordered?                         Mutable?         Duplicates?       Access pattern
  --------- -------------------------------- ---------------- ----------------- ----------------
  `list`    Yes                              Yes              Yes               Integer index
  `tuple`   Yes                              No (shallowly)   Yes               Integer index
  `set`     No guaranteed positional order   Yes              No                Membership
  `dict`    Yes (insertion order)            Yes              Keys are unique   Key lookup

### List

A list is an ordered, mutable sequence.

``` python
users = ["Asha", "Ravi", "Mina"]
users.append("John")
users[0] = "Anaya"

print(users)
# ['Anaya', 'Ravi', 'Mina', 'John']
```

Use a list when order matters and the collection needs to change.

### Tuple

A tuple is an ordered, immutable sequence. Its immutability is shallow:
it cannot be resized or have its element references reassigned, but an
object stored inside it may itself be mutable.

``` python
coordinates = (18.52, 73.85)
# coordinates[0] = 20  # TypeError

record = ("order-101", ["created"])
record[1].append("paid")
print(record)
# ('order-101', ['created', 'paid'])
```

Use tuples for fixed records, return values, and values that should not
be structurally changed.

### Set

A set stores unique, hashable elements and supports efficient
average-case membership checks.

``` python
roles = {"admin", "editor", "viewer", "admin"}
print(roles)  # Each value appears once

required = {"read", "write"}
granted = {"read", "delete"}

print(required & granted)  # {'read'}
print(required - granted)  # {'write'}
```

Use sets for deduplication, membership tests, and set operations. Set
iteration order should not be relied upon.

### Dictionary

A dictionary maps unique, hashable keys to values. It preserves
insertion order in modern Python.

``` python
employee = {
    "id": 101,
    "name": "Asha",
    "department": "Engineering",
}

employee["department"] = "Platform"
employee["location"] = "Pune"

print(employee["name"])
print(employee.get("salary", 0))
```

Use dictionaries for lookups, configuration, JSON-like data, and
indexing records by identifiers.

### Complexity and practical considerations

Average-case membership or lookup is typically O(1) for sets and
dictionaries, while searching a list is O(n). These are average-case
expectations, not guarantees for every pathological input. Lists are
often better when sequence order and indexed access are central.

------------------------------------------------------------------------

## 3. What is the difference between mutable and immutable objects?

A mutable object can be changed after creation. An immutable object
cannot have its value changed after creation.

### Mutable examples

-   `list`
-   `dict`
-   `set`
-   Most user-defined class instances

### Immutable examples

-   `int`
-   `float`
-   `bool`
-   `str`
-   `tuple` (its element references cannot be reassigned)
-   `frozenset`
-   `bytes`

``` python
items = [1, 2]
items.append(3)
print(items)  # [1, 2, 3]

name = "Python"
name = name + " 3"
print(name)  # Python 3
```

The string was not modified in place. A new string was created and the
name `name` was rebound to it.

### Why does this matter?

1.  **Aliasing:** Two variables can refer to the same mutable object. A
    mutation through either name is visible through both.
2.  **Function arguments:** Mutating a passed list can affect the
    caller's object.
3.  **Dictionary keys:** Keys must be hashable. Immutable built-in
    values such as strings and integers are commonly used as keys.
4.  **Concurrency:** Immutable data is often easier to share safely
    because it cannot be changed unexpectedly.
5.  **Caching:** Hashable immutable values can be used as keys in caches
    such as `functools.lru_cache`.

``` python
def add_item(values: list[int]) -> None:
    values.append(99)

numbers = [1, 2]
add_item(numbers)
print(numbers)  # [1, 2, 99]
```

### Interview point

Python passes object references by assignment (sometimes described as
call-by-sharing). A function receives a new local name bound to the same
object. Rebinding that local name does not rebind the caller's variable,
but mutating the shared object can be visible to the caller.

------------------------------------------------------------------------

## 4. What is the difference between `is` and `==`?

-   `==` checks value equality by invoking equality comparison.
-   `is` checks object identity: whether two references point to the
    exact same object.

``` python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

print(a == b)  # True: equal values
print(a is b)  # False: distinct list objects
print(a is c)  # True: same object
```

### Correct use of `is`

Use identity checks for singletons, especially `None`.

``` python
result = None

if result is None:
    print("No result")
```

Do not use `is` to compare strings or integers by value. CPython may
reuse some immutable objects through implementation optimizations such
as interning, but code must not depend on that behavior.

------------------------------------------------------------------------

## 5. What are `*args` and `**kwargs`?

They allow a function to accept a variable number of positional and
keyword arguments.

-   `*args` collects extra positional arguments into a tuple.
-   `**kwargs` collects extra keyword arguments into a dictionary.

``` python
def log_event(event_name, *args, **kwargs):
    print("Event:", event_name)
    print("Positional:", args)
    print("Keyword:", kwargs)

log_event(
    "user_login",
    101,
    "web",
    ip="192.0.2.10",
    success=True,
)
```

Output:

``` text
Event: user_login
Positional: (101, 'web')
Keyword: {'ip': '192.0.2.10', 'success': True}
```

### Argument unpacking

``` python
def create_user(name, role, active=True):
    return {"name": name, "role": role, "active": active}

positional = ("Asha", "admin")
options = {"active": False}

user = create_user(*positional, **options)
```

### Production use cases

-   Decorators that must forward arbitrary arguments.
-   Wrapper functions and adapters.
-   APIs that support optional configuration.
-   Logging and instrumentation helpers.

Avoid using `**kwargs` as an excuse to accept unlimited undocumented
parameters. Explicit function signatures improve validation, IDE
support, and maintainability.

------------------------------------------------------------------------

## 6. What is list comprehension?

List comprehension is a concise way to create a list from an iterable,
optionally applying a transformation and filtering condition.

### Basic syntax

``` python
[expression for item in iterable if condition]
```

### Example

``` python
numbers = [1, 2, 3, 4, 5, 6]

squares = [number ** 2 for number in numbers]
even_squares = [number ** 2 for number in numbers if number % 2 == 0]

print(squares)       # [1, 4, 9, 16, 25, 36]
print(even_squares)  # [4, 16, 36]
```

Equivalent loop:

``` python
even_squares = []
for number in numbers:
    if number % 2 == 0:
        even_squares.append(number ** 2)
```

### Nested comprehension

``` python
matrix = [[1, 2], [3, 4]]
flattened = [value for row in matrix for value in row]
print(flattened)  # [1, 2, 3, 4]
```

### When not to use it

Avoid deeply nested or side-effect-heavy comprehensions. A normal loop
is clearer when the logic contains multiple branches, error handling,
logging, or complex operations.

For large data streams, consider a generator expression to avoid
building the entire list:

``` python
squares = (number ** 2 for number in range(1_000_000))
```

------------------------------------------------------------------------

## 7. What is the difference between shallow copy and deep copy?

A shallow copy creates a new outer container but keeps references to the
original nested objects. A deep copy recursively copies nested objects,
subject to the object's copying behavior.

### Shallow copy

``` python
import copy

original = {
    "name": "Asha",
    "skills": ["Python", "React"],
}

shallow = copy.copy(original)

shallow["name"] = "Ravi"
shallow["skills"].append("Docker")

print(original)
# {'name': 'Asha', 'skills': ['Python', 'React', 'Docker']}
```

The outer dictionaries are different, but both dictionaries refer to the
same nested `skills` list.

### Deep copy

``` python
deep = copy.deepcopy(original)
deep["skills"].append("Kubernetes")

print(original["skills"])  # No Kubernetes
print(deep["skills"])
```

### Comparison

  -----------------------------------------------------------------------
  Aspect                  Shallow copy            Deep copy
  ----------------------- ----------------------- -----------------------
  Outer object            New                     New

  Nested objects          Shared references       Recursively copied
                                                  where supported

  Cost                    Usually lower           Usually higher

  Typical use             Flat structures or      Independent nested
                          intentional sharing     structures
  -----------------------------------------------------------------------

### Production considerations

-   Deep copying a large object graph can be expensive in time and
    memory.
-   Some objects, such as open file handles, sockets, locks, and
    external resources, cannot be meaningfully deep-copied.
-   `deepcopy` uses a memo dictionary to handle recursive references and
    avoid repeatedly copying the same object.
-   Prefer explicit construction or immutable data structures when that
    is clearer than copying an entire graph.

------------------------------------------------------------------------

## 8. What is Python's memory management mechanism?

Python manages object memory automatically. In CPython, the main
mechanisms include:

1.  **Private heap:** Python objects and data structures are allocated
    in a private heap managed by the Python memory manager.
2.  **Reference counting:** Each object tracks references to it. When
    its reference count reaches zero, CPython can usually reclaim it
    immediately.
3.  **Cyclic garbage collector:** Detects unreachable reference cycles
    that reference counting alone cannot reclaim.
4.  **Allocator and memory pools:** CPython uses allocation strategies
    optimized for many small objects. Freed memory may be retained by
    the process allocator rather than immediately returned to the
    operating system.
5.  **Object lifetime:** Names are references to objects; deleting a
    name removes that binding, not necessarily the object if other
    references remain.

### Example

``` python
class Report:
    def __init__(self, name):
        self.name = name

report = Report("monthly")
alias = report

del report
# The object remains alive because alias still refers to it.

del alias
# In CPython, its reference count can now reach zero.
```

### Memory management in production

-   Avoid retaining unbounded references in global collections and
    caches.
-   Close files, sockets, and database connections deterministically
    with context managers.
-   Use generators or streaming for large datasets.
-   Profile memory with tools such as `tracemalloc`, `memory_profiler`,
    or process-level metrics.
-   Investigate object retention and reference cycles when memory grows
    unexpectedly.

### Important distinction

The details above primarily describe CPython. Other Python
implementations may use different memory-management strategies.

------------------------------------------------------------------------

## 9. What is garbage collection in Python?

Garbage collection is the process of reclaiming memory occupied by
objects that are no longer reachable or useful.

In CPython, reference counting reclaims most objects. The cyclic garbage
collector handles groups of objects that refer to each other but are no
longer reachable from the program.

### Reference cycle example

``` python
import gc

class Node:
    def __init__(self):
        self.other = None

a = Node()
b = Node()

a.other = b
b.other = a

del a
del b

# The two objects refer to each other, so reference counting alone
# cannot reduce both counts to zero. The cyclic GC can collect them.
gc.collect()
```

### Useful `gc` APIs

``` python
import gc

print(gc.isenabled())
gc.collect()
print(gc.get_count())
```

### Generational collection

CPython's cyclic collector uses generations to prioritize objects that
have survived previous collections. The exact implementation and
thresholds can vary by Python version.

### Senior-level point

Do not routinely call `gc.collect()` in application request paths. First
establish that cyclic garbage collection is relevant through profiling.
Deterministic cleanup of external resources should use `with`,
`try/finally`, or explicit `close()` methods rather than relying on
garbage collection.

------------------------------------------------------------------------

## 10. What is reference counting?

Reference counting tracks how many references point to an object. In
CPython, when an object's reference count reaches zero, the object can
generally be deallocated immediately.

``` python
import sys

data = []
print(sys.getrefcount(data))  # Includes a temporary reference from the call.

another_name = data
print(sys.getrefcount(data))  # Typically one higher.

del another_name
print(sys.getrefcount(data))
```

`sys.getrefcount()` itself creates a temporary reference for the
argument, so its displayed value is typically one higher than a naive
count.

### Limitation: cyclic references

``` python
a = []
b = []

a.append(b)
b.append(a)

del a
del b
```

The lists still reference each other. Their reference counts do not
reach zero even though the cycle may be unreachable from the rest of the
program. CPython's cyclic garbage collector can detect and reclaim such
cycles.

### Interview comparison

-   Reference counting is immediate and local: decrementing references
    can free an object as soon as its count reaches zero.
-   Cyclic garbage collection analyzes groups of objects to identify
    unreachable cycles.
-   Reference counting alone cannot reclaim unreachable reference
    cycles.

------------------------------------------------------------------------

## 11. What is the Global Interpreter Lock (GIL)?

In traditional GIL-enabled CPython builds, the Global Interpreter Lock
is a mechanism that allows only one thread at a time to execute Python
bytecode within an interpreter. It simplifies aspects of interpreter and
object-memory safety, but limits parallel execution of Python bytecode
across threads in CPU-bound workloads.

### I/O-bound example

Threads can be useful when tasks spend time waiting for network, disk,
or other I/O. The interpreter can switch threads while one is blocked.

``` python
from concurrent.futures import ThreadPoolExecutor
import requests

urls = [
    "https://example.com",
    "https://www.python.org",
]

def fetch(url):
    response = requests.get(url, timeout=10)
    return response.status_code

with ThreadPoolExecutor(max_workers=5) as executor:
    statuses = list(executor.map(fetch, urls))
```

This example is illustrative; production code should also handle
retries, response limits, and expected errors.

### CPU-bound work

For CPU-heavy pure-Python work, multiprocessing can use multiple
processes and cores.

``` python
from concurrent.futures import ProcessPoolExecutor

def calculate_sum(limit):
    return sum(i * i for i in range(limit))

if __name__ == "__main__":
    inputs = [1_000_000, 1_000_000, 1_000_000]

    with ProcessPoolExecutor() as executor:
        results = list(executor.map(calculate_sum, inputs))
```

### Practical choices

  -----------------------------------------------------------------------
  Workload                            Common approach
  ----------------------------------- -----------------------------------
  Many blocking I/O operations        Threads or `asyncio`

  CPU-bound pure Python               Multiprocessing

  Native library that releases the    Threads may scale, depending on the
  GIL                                 library

  High-concurrency network service    Async I/O or a suitable worker
                                      model
  -----------------------------------------------------------------------

### Modern Python nuance

Free-threaded CPython builds are available as an optional build
configuration in newer Python releases. They can run Python threads
without the traditional GIL, but extension compatibility, performance
characteristics, and deployment support must be evaluated. Do not assume
every Python installation is free-threaded.

------------------------------------------------------------------------

## 12. What are Python namespaces?

A namespace is a mapping from names to objects. It determines where a
name is stored and how it can be resolved.

Common namespaces include:

-   **Built-in namespace:** Names such as `len`, `print`, and
    `Exception`.
-   **Global/module namespace:** Names defined at module level.
-   **Local namespace:** Names local to a function call.
-   **Enclosing namespace:** Names in enclosing function scopes, used by
    nested functions.

### Example

``` python
company = "Example Corp"  # Module/global namespace

def employee_details():
    employee = "Asha"     # Local namespace

    def show():
        role = "Engineer" # Nested local namespace
        print(company, employee, role)

    show()

employee_details()
```

### Inspecting namespaces

``` python
print(globals())  # Current module's global namespace
print(locals())   # Current local namespace
```

`locals()` behavior and whether changes to the returned mapping affect
local variables depend on the execution context; do not use it as a
general way to mutate function locals.

------------------------------------------------------------------------

## 13. Explain LEGB scope resolution.

LEGB describes the order Python uses when resolving an unqualified name:

1.  **L --- Local:** Current function scope.
2.  **E --- Enclosing:** Any enclosing function scopes.
3.  **G --- Global:** Current module's global scope.
4.  **B --- Built-in:** Python's built-in namespace.

### Example

``` python
name = "global"

def outer():
    name = "enclosing"

    def inner():
        name = "local"
        print(name)

    inner()

outer()  # local
```

Remove the local assignment and `inner()` resolves the enclosing value.
Remove that too and Python checks the module global, then built-ins.

### `nonlocal` and `global`

``` python
counter = 0

def increment_global():
    global counter
    counter += 1

def make_counter():
    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    return increment

counter_fn = make_counter()
print(counter_fn())  # 1
print(counter_fn())  # 2
```

-   `global` says assignments should bind to the module-level name.
-   `nonlocal` says assignments should bind to an existing name in an
    enclosing function scope.

------------------------------------------------------------------------

## 14. What is the difference between local and global variables?

A local variable is bound in a function's local scope. A global variable
is bound at module level.

``` python
tax_rate = 0.18

def calculate_tax(amount):
    local_total = amount * tax_rate
    return local_total

print(calculate_tax(100))
```

The function reads the global `tax_rate` but creates `local_total`
locally.

### Assignment behavior

``` python
status = "pending"

def update_status():
    global status
    status = "completed"

update_status()
print(status)  # completed
```

Without `global`, an assignment to `status` inside the function creates
a local binding. If the function tries to read that local name before
assigning it, Python may raise `UnboundLocalError`.

### Production guidance

Avoid mutable global state for application data because it makes
behavior harder to test, reason about, and safely share across threads
or processes. Prefer explicit dependencies, configuration objects,
function arguments, or carefully scoped service objects.

------------------------------------------------------------------------

## 15. What are decorators?

A decorator is a callable that takes another callable (or, more
generally, a class or function) and returns a replacement or wrapper.
Decorators are commonly used to add behavior without changing the
decorated function's body.

### Basic decorator

``` python
from functools import wraps

def log_call(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        result = func(*args, **kwargs)
        print(f"Finished {func.__name__}")
        return result

    return wrapper

@log_call
def add(a, b):
    return a + b

print(add(2, 3))
```

This:

``` python
@log_call
def add(a, b):
    return a + b
```

is equivalent to:

``` python
def add(a, b):
    return a + b

add = log_call(add)
```

### Decorator with arguments

A decorator with configuration adds an outer function that receives the
decorator's arguments and returns the actual decorator.

``` python
from functools import wraps

def repeat(times):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            result = None
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(3)
def greet(name):
    print(f"Hello, {name}")

greet("Asha")
```

### Async decorator

An async function needs an async-aware wrapper if the wrapper must await
its result.

``` python
from functools import wraps

def log_async_call(func):
    @wraps(func)
    async def wrapper(*args, **kwargs):
        print(f"Starting {func.__name__}")
        result = await func(*args, **kwargs)
        print(f"Finished {func.__name__}")
        return result
    return wrapper

@log_async_call
async def load_user(user_id):
    # Perform asynchronous I/O here.
    return {"id": user_id}
```

### Production use cases

-   Authentication and authorization checks.
-   Request timing and performance metrics.
-   Structured logging and tracing.
-   Retry and timeout policies.
-   Caching and memoization.
-   Input validation and feature flags.
-   Framework registration, such as route and task declarations.

Be careful with decorator ordering, exception handling,
sync-versus-async behavior, and hidden side effects. A retry decorator,
for example, should retry only operations that are safe to repeat or
protected by idempotency.

------------------------------------------------------------------------

## 16. What are generators?

A generator is an iterator produced by a generator function or generator
expression. It yields values lazily, retaining its execution state
between yields.

``` python
def read_ids():
    yield 101
    yield 102
    yield 103

ids = read_ids()

print(next(ids))  # 101
print(next(ids))  # 102

for item in ids:
    print(item)   # 103
```

### Generator expression

``` python
squares = (number * number for number in range(1_000_000))

for square in squares:
    if square > 100:
        break
```

### Benefits

-   Avoids materializing an entire sequence in memory.
-   Supports streaming and pipeline-style processing.
-   Can represent very large or even unbounded sequences.
-   Suspends and resumes execution.

### Production example: streaming a file

``` python
def read_nonempty_lines(path):
    with open(path, encoding="utf-8") as file:
        for line in file:
            line = line.strip()
            if line:
                yield line

for line in read_nonempty_lines("events.log"):
    process(line)
```

The file remains open while iteration is in progress and is closed when
the generator exits its `with` block. Ensure consumers exhaust or
explicitly close generators when early termination could otherwise delay
cleanup.

------------------------------------------------------------------------

## 17. What is the difference between `yield` and `return`?

-   `return` exits a function and provides its final result.
-   `yield` produces a value from a generator and suspends the
    generator's state so it can resume later.
``` python
def normal_function():
    return 10

def generator_function():
    yield 10
    yield 20

print(normal_function())            # 10
print(list(generator_function()))   # [10, 20]
```

### Important details

-   Calling a generator function does not execute its body immediately;
    it returns a generator object.
-   Each `next()` resumes execution until the next `yield`.
-   When the generator finishes, iteration ends with `StopIteration`.
-   A `return value` inside a generator ends it; the value is available
    as `StopIteration.value` to low-level consumers.

``` python
def sample():
    yield "first"
    return "done"

gen = sample()
print(next(gen))  # first

try:
    next(gen)
except StopIteration as error:
    print(error.value)  # done
```

------------------------------------------------------------------------

## 18. What are iterators and iterables?

An **iterable** is an object from which an iterator can be obtained,
usually by calling `iter(obj)`. An **iterator** is an object that
produces values one at a time using `__next__()` and returns itself from
`__iter__()`.

### Examples of iterables

-   Lists
-   Tuples
-   Strings
-   Dictionaries
-   Sets
-   Files
-   Generators

### Custom iterator

``` python
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration

        value = self.current
        self.current -= 1
        return value

for number in Countdown(3):
    print(number)
# 3
# 2
# 1
```

### Key difference

A list is reusable: calling `iter(my_list)` multiple times creates
separate iterators. A typical iterator is stateful and consumed as
values are requested.

``` python
values = [10, 20]
iterator = iter(values)

print(next(iterator))  # 10
print(next(iterator))  # 20
# next(iterator)       # StopIteration
```

### Protocol summary

-   Iterable: provides `__iter__()`.
-   Iterator: provides `__iter__()` and `__next__()`.
-   Exhausted iterators continue raising `StopIteration`.

------------------------------------------------------------------------

## 19. What is the difference between `map()`, `filter()` and `reduce()`?

These functions process iterables in a functional style.

### `map()`

Applies a function to each item and returns an iterator in Python 3.

``` python
numbers = [1, 2, 3, 4]

squares = map(lambda number: number ** 2, numbers)
print(list(squares))  # [1, 4, 9, 16]
```

### `filter()`

Keeps items for which a predicate returns a truthy value.

``` python
numbers = [1, 2, 3, 4, 5, 6]

evens = filter(lambda number: number % 2 == 0, numbers)
print(list(evens))  # [2, 4, 6]
```

### `reduce()`

Combines items cumulatively into a single result. It is in `functools`.

``` python
from functools import reduce

numbers = [1, 2, 3, 4]

total = reduce(lambda accumulator, value: accumulator + value, numbers, 0)
print(total)  # 10
```

### Comparison

  Function   Purpose                      Result
  ---------- ---------------------------- --------------------------
  `map`      Transform every item         Iterator
  `filter`   Select matching items        Iterator
  `reduce`   Accumulate into one result   Single accumulated value

### Which should you use?

For straightforward transformations and filtering, comprehensions are
often more readable:

``` python
squares = [n * n for n in numbers]
evens = [n for n in numbers if n % 2 == 0]
```

Use `sum()` for addition, `any()` or `all()` for boolean aggregation,
and `functools.reduce()` when a genuine general accumulation is clearer
than a loop.

------------------------------------------------------------------------

## 20. What are lambda functions?

A lambda is a small anonymous function containing a single expression.
The expression's result is returned automatically.

``` python
square = lambda number: number * number
print(square(5))  # 25
```

Equivalent named function:

``` python
def square(number):
    return number * number
```

### Common use: sorting

``` python
employees = [
    {"name": "Asha", "salary": 90000},
    {"name": "Ravi", "salary": 75000},
    {"name": "Mina", "salary": 110000},
]

employees_sorted = sorted(
    employees,
    key=lambda employee: employee["salary"],
    reverse=True,
)
```

### Limitations

-   A lambda contains one expression, not a block of statements.
-   It cannot contain ordinary assignment statements or a multi-line
    control-flow body.
-   Its name is generally `<lambda>`, which can make debugging and
    tracebacks less descriptive.

Use `def` when logic is non-trivial, reused, needs documentation, or
benefits from a meaningful name.

------------------------------------------------------------------------

# Advanced Decorator Interview Questions

## 21. How does a decorator work internally?

A decorator works through Python's first-class callable model and
function binding.

A function is an object. It can be passed to another function, stored in
a variable, and returned from a function. A decorator receives the
original function and returns another callable, often a closure that
retains a reference to the original function.

### Step-by-step

Consider:

``` python
def decorator(func):
    def wrapper(*args, **kwargs):
        print("Before")
        result = func(*args, **kwargs)
        print("After")
        return result
    return wrapper

@decorator
def greet(name):
    return f"Hello {name}"
```

Python effectively performs these operations when it executes the
function definition:

1.  Creates the function object for `greet`.
2.  Passes that function object to `decorator`.
3.  `decorator` creates and returns `wrapper`.
4.  Binds the name `greet` to the returned wrapper.

Therefore, `greet` now refers to the wrapper, not directly to the
original function.

### Closure and `__closure__`

The wrapper can access `func` even after `decorator()` has returned
because `func` is captured in the wrapper's closure.

``` python
print(greet.__closure__)
```

A closure is not unique to decorators, but it is a common implementation
technique for them.

### Preserve the original behavior

A good wrapper should normally: - Forward `*args` and `**kwargs`. -
Return the wrapped function's result. - Preserve exceptions unless
intentionally transforming them. - Preserve metadata using
`functools.wraps`.

------------------------------------------------------------------------

## 22. What is `functools.wraps`?

`functools.wraps` is a helper decorator used on wrapper functions. It
copies important metadata from the wrapped function and sets the
wrapper's `__wrapped__` attribute.

Without it, the decorated function's visible name and documentation may
appear to belong to the wrapper.

### Without `wraps`

``` python
def log_call(func):
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper

def get_user(user_id: int):
    """Fetch a user by ID."""
    return {"id": user_id}

get_user = log_call(get_user)

print(get_user.__name__)  # wrapper
print(get_user.__doc__)   # None
```

### With `wraps`

``` python
from functools import wraps

def log_call(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper

@log_call
def get_user(user_id: int):
    """Fetch a user by ID."""
    return {"id": user_id}

print(get_user.__name__)  # get_user
print(get_user.__doc__)   # Fetch a user by ID.
```

### Why it matters in production

Metadata is used by: - Debuggers and tracebacks. - Logging and
monitoring systems. - Documentation generators. - Frameworks that
inspect function signatures or annotations. - Tools that unwrap
decorated callables through `__wrapped__`.

`wraps` does not magically make every wrapper behavior identical to the
original function. It preserves useful metadata; the wrapper still
controls argument handling and execution.

------------------------------------------------------------------------

## 23. How do you create decorators with arguments?

Use three levels of functions:

1.  The outer function accepts decorator configuration.
2.  The middle function accepts the function being decorated.
3.  The inner wrapper accepts the decorated function's runtime
    arguments.

### Example: configurable retry decorator

``` python
from functools import wraps
import time

def retry(max_attempts=3, delay_seconds=0.5):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except (TimeoutError, ConnectionError):
                    if attempt == max_attempts:
                        raise
                    time.sleep(delay_seconds)
        return wrapper
    return decorator

@retry(max_attempts=3, delay_seconds=1)
def call_external_service():
    # Replace with a real network call.
    raise TimeoutError("Service temporarily unavailable")
```

### Important production improvements

A real retry policy should consider: - **Exponential backoff:** Increase
the delay between attempts. - **Jitter:** Add randomness to reduce
synchronized retry spikes. - **Retryable exceptions/status codes:** Do
not retry every failure. - **Timeouts:** Bound each attempt and the
overall operation. - **Idempotency:** Retrying a payment or write
operation can duplicate side effects unless the operation is
protected. - **Observability:** Record attempts and final failures.

A simple exponential backoff calculation:

``` python
delay = min(max_delay, base_delay * (2 ** (attempt - 1)))
```

For production systems, prefer a well-tested retry library or the retry
facilities of your HTTP client where they meet the requirements.

------------------------------------------------------------------------

## 24. Where would you use decorators in production?

Decorators are useful for cross-cutting concerns: behavior shared across
many functions but not central to each function's business logic.

### 1. Logging

``` python
from functools import wraps
import logging

logger = logging.getLogger(__name__)

def log_execution(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        logger.info("Starting %s", func.__qualname__)
        try:
            return func(*args, **kwargs)
        except Exception:
            logger.exception("Failed %s", func.__qualname__)
            raise
    return wrapper
```

### 2. Execution timing

``` python
from functools import wraps
from time import perf_counter
import logging

logger = logging.getLogger(__name__)

def measure_time(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            elapsed = perf_counter() - start
            logger.info("%s took %.4f seconds", func.__qualname__, elapsed)
    return wrapper
```

This synchronous version is intended for regular functions. An async
function needs an async wrapper that awaits the original coroutine
before measuring completion.

### 3. Caching

``` python
from functools import lru_cache

@lru_cache(maxsize=256)
def get_tax_rate(country_code):
    # Illustrative lookup; real systems need cache invalidation.
    return {"IN": 0.18, "US": 0.0}.get(country_code, 0.0)
```

Caching is appropriate when inputs are hashable and results can safely
be reused. Consider staleness, invalidation, memory limits, and whether
the function has side effects.

### 4. Authorization

A web application may use a decorator to enforce a permission check
before executing a view or service function.

``` python
from functools import wraps

def requires_role(required_role):
    def decorator(func):
        @wraps(func)
        def wrapper(user, *args, **kwargs):
            if required_role not in user.get("roles", []):
                raise PermissionError("Insufficient permissions")
            return func(user, *args, **kwargs)
        return wrapper
    return decorator

@requires_role("admin")
def delete_account(user, account_id):
    return {"deleted": account_id}
```

This is a simplified illustration. In a real application, use the
framework's authentication system, trusted identity context, and
centralized authorization policy. Do not trust a user object supplied
directly by an untrusted caller.

### 5. Async instrumentation

``` python
from functools import wraps
from time import perf_counter
import logging

logger = logging.getLogger(__name__)

def async_measure_time(func):
    @wraps(func)
    async def wrapper(*args, **kwargs):
        start = perf_counter()
        try:
            return await func(*args, **kwargs)
        finally:
            logger.info(
                "%s took %.4f seconds",
                func.__qualname__,
                perf_counter() - start,
            )
    return wrapper
```

### Interview answer

"In production, I use decorators for cross-cutting behavior such as
logging, metrics, tracing, caching, authorization, validation, and retry
policies. They keep business logic focused and make shared behavior
reusable. I ensure wrappers preserve metadata with `functools.wraps`,
forward arguments correctly, handle exceptions intentionally, and
distinguish synchronous from asynchronous functions. I also avoid hiding
important control flow or adding retries to non-idempotent operations."

------------------------------------------------------------------------

# Quick Revision Cheat Sheet

  -----------------------------------------------------------------------
  Concept                             Remember
  ----------------------------------- -----------------------------------
  List                                Ordered, mutable, duplicates
                                      allowed

  Tuple                               Ordered, immutable structure,
                                      duplicates allowed

  Set                                 Unique hashable values,
                                      membership-oriented

  Dictionary                          Insertion-ordered key-value
                                      mapping, unique hashable keys

  Mutable                             Can change after creation

  Immutable                           Cannot change its value after
                                      creation

  `==`                                Value equality

  `is`                                Object identity

  `*args`                             Extra positional arguments as a
                                      tuple

  `**kwargs`                          Extra keyword arguments as a
                                      dictionary

  Shallow copy                        New outer object, nested references
                                      shared

  Deep copy                           Recursively copies nested objects
                                      where supported

  Reference counting                  Reclaims objects when reference
                                      count reaches zero

  Cyclic GC                           Finds unreachable reference cycles

  GIL                                 Traditional CPython build: one
                                      thread executes Python bytecode at
                                      a time per interpreter

  LEGB                                Local, Enclosing, Global, Built-in

  Decorator                           Callable that takes and returns a
                                      callable (commonly a wrapper)

  `functools.wraps`                   Preserves wrapper metadata and sets
                                      `__wrapped__`

  Generator                           Lazy iterator that yields values

  `yield`                             Produces a value and suspends
                                      generator execution

  `return`                            Exits a function

  Iterable                            Can provide an iterator

  Iterator                            Implements `__iter__` and
                                      `__next__`

  `map`                               Transform items

  `filter`                            Select items

  `reduce`                            Accumulate items into one result

  Lambda                              Small anonymous, single-expression
                                      function
  -----------------------------------------------------------------------

# Senior Interview Tips

1.  Explain the concept in one or two precise sentences before showing
    code.
2.  Mention time and space complexity where relevant, especially for
    collections and copying.
3.  Distinguish Python language guarantees from CPython implementation
    details.
4.  For concurrency, first classify the workload as I/O-bound or
    CPU-bound.
5.  For production examples, discuss error handling, observability,
    resource cleanup, idempotency, and testing.
6.  State trade-offs rather than claiming one construct is always faster
    or better.
7.  Be ready to explain what happens internally: name binding, object
    references, iterator protocol, closures, and wrapper call flow.

## Suggested practice questions

-   Why can a tuple contain a list even though tuples are immutable?
-   Why is `is None` preferred over `== None`?
-   Why can reference counting fail to reclaim a cycle?
-   Why might threads improve an I/O-bound workload but not a CPU-bound
    pure-Python workload in traditional CPython?
-   What can go wrong if a decorator does not preserve metadata?
-   How would you implement an async-aware timing decorator?
-   When is a generator preferable to returning a list?
-   Why can a shallow copy still expose mutations from the original
    object?