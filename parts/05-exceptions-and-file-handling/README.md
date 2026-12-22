# Senior Python Interview Preparation: Exception Handling & File Handling

**Level:** Senior Python Developer (5--8 years)\
**Coverage:** Questions 63--70\
**Focus:** Exception hierarchy, reliable error handling, custom
exceptions, cleanup, streaming large files, serialization formats, and
binary I/O.

------------------------------------------------------------------------

## 63. Explain Python exception handling.

Exception handling is Python's mechanism for detecting and responding to
runtime errors without necessarily terminating the entire program. It
separates normal business logic from error-handling logic.

The main constructs are:

-   `try`: Contains code that may raise an exception.
-   `except`: Handles matching exception types.
-   `else`: Runs only when the `try` block completes without an
    exception.
-   `finally`: Runs during normal or exceptional exit, typically for
    cleanup.
-   `raise`: Raises an exception or re-raises the current exception.

### Basic example

``` python
def divide(a: float, b: float) -> float:
    try:
        result = a / b
    except ZeroDivisionError:
        print("Cannot divide by zero")
        raise
    else:
        print("Division succeeded")
        return result
    finally:
        print("Division operation finished")


print(divide(10, 2))
```

### How exception propagation works

If an exception is raised: 1. Python stops executing the remaining
statements in the current `try` suite. 2. It searches for a matching
`except` handler in the current function. 3. If no handler matches, the
exception propagates to the caller. 4. This continues up the call stack
until a handler is found. 5. If no handler is found, the program or task
reports an unhandled exception.

### Catch specific exceptions

Prefer catching the narrowest expected exception.

``` python
try:
    age = int(input("Enter age: "))
except ValueError:
    print("Age must be a valid integer")
```

Avoid this pattern in ordinary application code:

``` python
try:
    perform_operation()
except Exception:
    pass  # Dangerous: hides failures
```

Catching `Exception` can be appropriate at a process, request, or task
boundary for logging and converting an unexpected failure into a
controlled response. Do not silently swallow it.

### Preserve the original exception

``` python
def load_configuration(path):
    try:
        with open(path, encoding="utf-8") as file:
            return file.read()
    except OSError as error:
        raise RuntimeError(
            f"Unable to load configuration from {path}"
        ) from error
```

`raise ... from error` creates explicit exception chaining. The original
error remains available as the cause.

### When to use `else`

Use `else` for code that should run only if the `try` block succeeded.
It helps keep the exception-catching region small.

``` python
try:
    value = int("42")
except ValueError:
    print("Invalid number")
else:
    print("Parsed:", value)
```

### Production best practices

-   Catch expected exceptions at the layer that can meaningfully handle
    them.
-   Avoid broad `except` blocks that hide programming errors.
-   Add useful context while preserving the original cause.
-   Do not expose stack traces, database details, secrets, or internal
    paths in public API responses.
-   Log exceptions once at the appropriate boundary to avoid duplicate
    noisy logs.
-   Use `finally` or context managers for cleanup.
-   Define retry behavior only for transient failures and operations
    that are safe to retry.

------------------------------------------------------------------------

## 64. Difference between `Exception` and `BaseException`?

`BaseException` is the root of Python's built-in exception hierarchy.
`Exception` is a subclass of `BaseException` and is the base class for
most ordinary application errors.

Simplified hierarchy:

``` text
BaseException
├── SystemExit
├── KeyboardInterrupt
├── GeneratorExit
└── Exception
    ├── ValueError
    ├── TypeError
    ├── RuntimeError
    ├── OSError
    └── ...
```

### `Exception`

Use `Exception` as the base for most custom application exceptions. An
`except Exception` handler catches ordinary application errors and many
runtime errors, but does not catch direct `BaseException` subclasses
such as `KeyboardInterrupt` or `SystemExit`.

``` python
try:
    result = 10 / 0
except Exception as error:
    print(f"Application operation failed: {error}")
```

### `BaseException`

`BaseException` also includes control-flow exceptions that generally
should be allowed to propagate:

-   `KeyboardInterrupt`: User requests interruption, commonly Ctrl+C.
-   `SystemExit`: Program is exiting.
-   `GeneratorExit`: A generator is being closed.

Avoid catching `BaseException` in normal application code:

``` python
try:
    perform_operation()
except BaseException:
    # Usually wrong: may swallow Ctrl+C or process-exit signals.
    pass
```

### When might `BaseException` be used?

Very low-level infrastructure may need to observe all exits to perform
essential cleanup, but it should normally re-raise the exception.
Context managers and `finally` blocks are usually better tools for
cleanup.

### Interview summary

"`BaseException` is the root of the hierarchy and includes
process/control-flow signals such as `KeyboardInterrupt` and
`SystemExit`. `Exception` is the base for ordinary application errors. I
derive custom business exceptions from `Exception` and generally catch
`Exception`, not `BaseException`, so shutdown and interruption signals
are not accidentally swallowed."

------------------------------------------------------------------------

## 65. How do you create custom exceptions?

Create a custom exception by defining a class that inherits from
`Exception` or a more specific built-in exception class.

Custom exceptions make error handling more expressive and allow callers
to respond to domain-specific failures.

### Basic custom exception

``` python
class InsufficientBalanceError(Exception):
    """Raised when an account has insufficient funds."""


def withdraw(balance: float, amount: float) -> float:
    if amount <= 0:
        raise ValueError("Withdrawal amount must be positive")

    if amount > balance:
        raise InsufficientBalanceError(
            f"Requested {amount}, available balance is {balance}"
        )

    return balance - amount


try:
    withdraw(500, 800)
except InsufficientBalanceError as error:
    print("Transaction rejected:", error)
```

### Build an exception hierarchy

For a larger application, define a common application exception and more
specific subclasses.

``` python
class ApplicationError(Exception):
    """Base class for application-level errors."""


class ResourceNotFoundError(ApplicationError):
    pass


class ValidationError(ApplicationError):
    pass


class ExternalServiceError(ApplicationError):
    pass


class PaymentProviderError(ExternalServiceError):
    pass
```

A caller can catch one category or a specific error:

``` python
try:
    process_payment()
except PaymentProviderError:
    # Provider-specific recovery
    raise
except ExternalServiceError:
    # Other external integration failure
    raise
except ApplicationError:
    # Other known application failure
    raise
```

### Add structured context

Custom exceptions can carry fields rather than forcing callers to parse
error-message strings.

``` python
class PaymentDeclinedError(ApplicationError):
    def __init__(self, payment_id: str, reason: str):
        self.payment_id = payment_id
        self.reason = reason
        super().__init__(
            f"Payment {payment_id} was declined: {reason}"
        )


try:
    raise PaymentDeclinedError("pay-101", "Insufficient funds")
except PaymentDeclinedError as error:
    print(error.payment_id)
    print(error.reason)
```

### Preserve the original cause

``` python
def call_payment_provider():
    try:
        # Provider SDK call
        raise TimeoutError("Provider timed out")
    except TimeoutError as error:
        raise ExternalServiceError(
            "Payment provider is temporarily unavailable"
        ) from error
```

Use `raise ... from error` when translating a low-level exception into a
domain-level exception. Use `raise ... from None` only when deliberately
suppressing display of the original context; do not discard diagnostic
information casually.

### When should you create a custom exception?

Create one when callers need to distinguish a meaningful business or
application failure, such as: - User or resource not found. - Invalid
domain state. - Payment declined. - External dependency unavailable. -
Authorization denied.

Do not create a new exception class for every minor error message. The
exception hierarchy should support useful handling decisions.

------------------------------------------------------------------------

## 66. What is the purpose of `finally`?

The `finally` block is used for cleanup code that should run when
control leaves a `try` statement, whether execution succeeds or an
exception occurs.

Typical use cases: - Releasing locks. - Closing resources. - Removing
temporary files. - Restoring temporary state. - Recording final timing
or audit information.

### Example

``` python
file = None

try:
    file = open("data.txt", encoding="utf-8")
    content = file.read()
    print(content)
except OSError as error:
    print("File operation failed:", error)
finally:
    if file is not None:
        file.close()
```

### Preferred approach: context manager

For files, use `with` because it provides more concise and reliable
cleanup:

``` python
with open("data.txt", encoding="utf-8") as file:
    content = file.read()
```

### `finally` runs even when an exception propagates

``` python
def example():
    try:
        print("Try block")
        raise ValueError("Invalid value")
    finally:
        print("Cleanup runs")


example()
```

The `ValueError` still propagates after the `finally` block completes.

### Avoid returning from `finally`

A `return` or new exception inside `finally` can override an earlier
return value or exception.

``` python
def risky():
    try:
        return "success"
    finally:
        return "overridden"


print(risky())  # overridden
```

This is usually a bug. Keep `finally` focused on cleanup and avoid
control-flow statements that mask the original outcome.

### Important limitation

No Python cleanup construct can guarantee execution after every possible
process termination, such as a forced kill, power loss, or abrupt
interpreter termination. For critical durability, use transactions,
external recovery mechanisms, and persistent state rather than relying
solely on `finally`.

------------------------------------------------------------------------

## 67. How do you handle multiple exceptions?

Python supports several ways to handle multiple exception types.

### 1. One handler for multiple exception types

Use a tuple when the handling behavior is the same.

``` python
try:
    value = int("not-a-number")
except (ValueError, TypeError) as error:
    print("Invalid input:", error)
```

### 2. Separate handlers

Use separate `except` blocks when recovery differs.

``` python
try:
    with open("config.json", encoding="utf-8") as file:
        content = file.read()
except FileNotFoundError:
    print("Configuration file is missing")
except PermissionError:
    print("No permission to read the file")
except OSError as error:
    print("Other file-system error:", error)
```

Order handlers from specific to general. A broad parent exception placed
first can make later subclass handlers unreachable.

### 3. `else` and `finally`

``` python
try:
    value = int("100")
except ValueError:
    print("Invalid integer")
else:
    print("Successfully parsed:", value)
finally:
    print("Parsing attempt finished")
```

### 4. Re-raise an exception

Use bare `raise` inside an exception handler to re-raise the currently
handled exception while preserving its traceback.

``` python
try:
    perform_operation()
except OSError:
    log_operation_failure()
    raise
```

### 5. Exception chaining

Translate an implementation-specific exception into a meaningful
application exception:

``` python
try:
    raw_data = read_from_storage()
except OSError as error:
    raise ApplicationError("Could not load application data") from error
```

### 6. Exception groups in concurrent code

Modern Python supports `ExceptionGroup` and `except*`, which are useful
when multiple concurrent operations can fail independently and their
failures are grouped.

``` python
def run_batch():
    raise ExceptionGroup(
        "Several operations failed",
        [
            ValueError("Invalid record"),
            TypeError("Unexpected data type"),
        ],
    )


try:
    run_batch()
except* ValueError as group:
    print("Value errors:", group.exceptions)
except* TypeError as group:
    print("Type errors:", group.exceptions)
```

`except*` handles matching portions of an exception group. It is
different from ordinary `except`, which handles an exception as a whole.
Task groups in `asyncio` can surface multiple child-task failures as an
exception group.

### Best practices

-   Catch only exceptions you can handle or meaningfully translate.
-   Keep `try` blocks small so the source of an error is clear.
-   Do not use exceptions for ordinary expected branching when a simple
    condition is clearer.
-   Log enough context to diagnose failures without leaking sensitive
    data.
-   Avoid `except:`, which catches `BaseException` and can swallow
    interruption signals.

------------------------------------------------------------------------

## 68. How do you read large files efficiently?

For large files, avoid loading the entire file into memory with `read()`
or `readlines()` unless the file is known to fit comfortably in memory.

Prefer streaming: read and process one line or a bounded chunk at a
time.

### 1. Read line by line

``` python
def process_log_file(path: str) -> None:
    with open(path, "r", encoding="utf-8") as file:
        for line in file:
            process_line(line.rstrip("\n"))


def process_line(line: str) -> None:
    # Parse or process one line
    pass
```

Memory usage is approximately bounded by the current line and the
processing state, rather than the entire file.

### 2. Read in fixed-size chunks

Useful for large binary files or when line boundaries are not relevant.

``` python
def copy_large_file(source_path, destination_path):
    chunk_size = 1024 * 1024  # 1 MiB

    with open(source_path, "rb") as source:
        with open(destination_path, "wb") as destination:
            while chunk := source.read(chunk_size):
                destination.write(chunk)
```

The walrus operator `:=` assigns the chunk while testing whether it is
non-empty.

### 3. Stream a large CSV

Use the `csv` module rather than loading all rows at once.

``` python
import csv

def process_csv(path):
    with open(path, "r", newline="", encoding="utf-8") as file:
        reader = csv.DictReader(file)

        for row in reader:
            process_record(row)


def process_record(row):
    print(row)
```

### 4. Stream JSON Lines (NDJSON)

If each line is a separate JSON document, process records independently.

``` python
import json

def process_jsonl(path):
    with open(path, "r", encoding="utf-8") as file:
        for line_number, line in enumerate(file, start=1):
            if not line.strip():
                continue

            try:
                record = json.loads(line)
            except json.JSONDecodeError as error:
                raise ValueError(
                    f"Invalid JSON on line {line_number}"
                ) from error

            process_record(record)
```

A single large JSON array is different: the standard `json.load()` API
loads the complete document. For very large JSON documents, consider a
streaming parser, a line-delimited format, or a format designed for
chunked processing.

### 5. Memory mapping

For some large, seekable files, `mmap` allows access to file contents
through a memory-mapped region.

``` python
import mmap

with open("large.bin", "rb") as file:
    with mmap.mmap(file.fileno(), length=0, access=mmap.ACCESS_READ) as mapped:
        prefix = mapped[:100]
        print(prefix)
```

Memory mapping can be useful for random access, but it is not
automatically faster. It has platform, file-size, and access-pattern
considerations.

### Production best practices

-   Stream instead of reading the whole file.
-   Use a bounded chunk size for binary data.
-   Choose an explicit text encoding, usually UTF-8 for interoperable
    text.
-   Use `newline=""` when working with the `csv` module.
-   Handle malformed records deliberately.
-   Apply backpressure if processing feeds a slower downstream service.
-   Avoid retaining every processed record in a list.
-   Monitor throughput, memory, and file-system latency.
-   For file uploads, enforce size limits and validate content rather
    than trusting the filename or extension.

------------------------------------------------------------------------

## 69. What is the difference between JSON and Pickle?

JSON and Pickle are serialization formats, but they have different
compatibility, type-support, and security characteristics.

### JSON

JSON is a text-based, language-independent data interchange format.
Python's `json` module supports common JSON values: - Objects (Python
dictionaries with JSON-compatible keys). - Arrays (lists). - Strings. -
Numbers. - Booleans. - `null` (`None` in Python).

Example:

``` python
import json

user = {
    "id": 101,
    "name": "Asha",
    "active": True,
    "skills": ["Python", "FastAPI"],
}

serialized = json.dumps(user, indent=2)
print(serialized)

restored = json.loads(serialized)
print(restored["name"])
```

File operations:

``` python
import json

with open("user.json", "w", encoding="utf-8") as file:
    json.dump(user, file, indent=2)

with open("user.json", "r", encoding="utf-8") as file:
    restored = json.load(file)
```

### Pickle

Pickle is a Python-specific binary serialization format. It can
serialize many Python objects, including types that JSON does not
natively represent, subject to pickling support and object constraints.

``` python
import pickle

data = {
    "name": "Asha",
    "numbers": {1, 2, 3},
    "created_at": None,
}

serialized = pickle.dumps(data)
restored = pickle.loads(serialized)

print(restored)
```

File operations:

``` python
with open("data.pkl", "wb") as file:
    pickle.dump(data, file)

with open("data.pkl", "rb") as file:
    restored = pickle.load(file)
```

### Comparison

  -----------------------------------------------------------------------
  Aspect                  JSON                    Pickle
  ----------------------- ----------------------- -----------------------
  Format                  Text                    Binary

  Language                Broad                   Python-specific
  interoperability                                

  Human-readable          Yes                     Generally no

  Built-in type coverage  JSON data model         Many Python objects

  Custom Python objects   Require explicit        Often supported if
                          conversion/encoding     picklable

  Typical use             APIs, configuration,    Trusted Python-specific
                          interchange             persistence or IPC

  Security                Parsing does not        Unpickling untrusted
                          execute arbitrary       data can execute
                          object constructors in  arbitrary code
                          the way pickle can      
  -----------------------------------------------------------------------

### Critical security warning

**Never unpickle data from an untrusted or unauthenticated source.**
Pickle deserialization can execute arbitrary code. A file extension,
checksum, or claim that a file is harmless is not sufficient to make
untrusted pickle safe.

JSON is generally a better choice for external data exchange, but it
still needs validation. Valid JSON can contain malicious or unexpected
values that exploit application logic, oversized payloads, or resource
limits.

### What about dates and custom types in JSON?

Convert them explicitly or use a well-defined schema.

``` python
import json
from datetime import datetime, timezone

record = {
    "created_at": datetime.now(timezone.utc).isoformat(),
}

encoded = json.dumps(record)
decoded = json.loads(encoded)

created_at = datetime.fromisoformat(decoded["created_at"])
```

For production APIs, consider schema validation and explicit
serialization rules rather than relying on implicit object conversion.

### Which should you choose?

-   Use JSON for APIs, configuration, logs, and cross-language
    interchange.
-   Use Pickle only for trusted Python-to-Python use cases where its
    object support is genuinely useful.
-   For durable long-term storage, consider schema evolution and
    compatibility before selecting any serialization format.
-   For large analytical datasets, consider formats such as Parquet or
    Arrow when their columnar model is appropriate.

------------------------------------------------------------------------

## 70. How do you handle file streams and binary files?

A file stream is an interface for reading from or writing to a file.
Python's built-in `open()` supports text and binary modes.

### Text mode

Text mode reads and writes `str` values. Python decodes bytes using an
encoding when reading and encodes strings when writing.

``` python
with open("notes.txt", "w", encoding="utf-8") as file:
    file.write("Hello Python\n")

with open("notes.txt", "r", encoding="utf-8") as file:
    content = file.read()

print(content)
```

Always specify an encoding when the file format defines one or
interoperability matters. The platform default encoding can vary.

### Binary mode

Binary mode reads and writes `bytes`. No text encoding or decoding is
performed.

Common modes:

  Mode    Meaning
  ------- ----------------------------------------------------
  `rb`    Read binary
  `wb`    Write binary, truncating an existing file
  `ab`    Append binary
  `xb`    Create binary file; fail if it already exists
  `r+b`   Read and write binary without initially truncating

### Binary file example

``` python
with open("image.png", "rb") as file:
    image_bytes = file.read()

print(type(image_bytes))  # <class 'bytes'>
```

Write bytes:

``` python
with open("copy.png", "wb") as file:
    file.write(image_bytes)
```

### Text stream vs binary stream

  -----------------------------------------------------------------------
  Aspect                  Text stream             Binary stream
  ----------------------- ----------------------- -----------------------
  Data type               `str`                   `bytes`

  Encoding                Decodes/encodes text    No automatic text
                                                  encoding

  Newline handling        May translate newlines  Preserves byte values
                          depending on            
                          mode/platform           

  Typical use             CSV, JSON, logs, source Images, PDFs, audio,
                          files                   compressed files
  -----------------------------------------------------------------------

### Buffered I/O

Python file objects are generally buffered by default. Buffering reduces
the number of low-level I/O operations by accumulating reads or writes.

``` python
with open("output.bin", "wb", buffering=1024 * 64) as file:
    file.write(b"some bytes")
```

The `buffering` argument controls buffering behavior. A value of `0`
requests unbuffered binary I/O where supported; unbuffered text I/O is
not supported.

### File position and seeking

``` python
with open("data.bin", "rb") as file:
    first_bytes = file.read(10)
    print(file.tell())  # Current position

    file.seek(0)
    beginning = file.read(5)
```

-   `tell()` reports the current stream position.
-   `seek()` changes the position, subject to the stream's capabilities
    and mode.

Text stream positions can be opaque cookies rather than simple byte
offsets, so do not assume that arbitrary numeric offsets correspond to
character positions in encoded text.

### Copying streams efficiently

``` python
import shutil

with open("source.bin", "rb") as source:
    with open("destination.bin", "wb") as destination:
        shutil.copyfileobj(source, destination, length=1024 * 1024)
```

`shutil.copyfileobj()` copies data between file-like objects using a
bounded buffer.

### Working with in-memory streams

The `io` module provides file-like objects backed by memory.

``` python
from io import BytesIO, StringIO

binary_stream = BytesIO()
binary_stream.write(b"hello")
binary_stream.seek(0)
print(binary_stream.read())

text_stream = StringIO()
text_stream.write("hello")
text_stream.seek(0)
print(text_stream.read())
```

-   `BytesIO` stores binary data.
-   `StringIO` stores text.

These are useful for tests, generated content, and APIs that accept
file-like objects.

### Atomic file replacement pattern

For configuration or other files that must not be left partially
written, write a temporary file and then replace the destination.

``` python
import json
import os
import tempfile
from pathlib import Path

def write_json_atomically(destination: str, data: dict) -> None:
    path = Path(destination)
    path.parent.mkdir(parents=True, exist_ok=True)

    temporary_path = None

    try:
        with tempfile.NamedTemporaryFile(
            mode="w",
            encoding="utf-8",
            dir=path.parent,
            delete=False,
        ) as temporary_file:
            temporary_path = Path(temporary_file.name)
            json.dump(data, temporary_file)
            temporary_file.flush()
            os.fsync(temporary_file.fileno())

        os.replace(temporary_path, path)
    finally:
        if temporary_path is not None:
            temporary_path.unlink(missing_ok=True)
```

This demonstrates same-filesystem atomic replacement on supported
platforms. Full crash durability can require syncing the containing
directory as well, and semantics vary by operating system and file
system. For critical data, use a storage system with documented
durability guarantees.

### Production best practices

-   Use `with` to manage file lifetimes.
-   Select text or binary mode intentionally.
-   Specify text encodings.
-   Stream large data rather than loading everything into memory.
-   Validate file size, type, and content for uploads.
-   Avoid trusting user-supplied paths; prevent path traversal.
-   Use temporary files and atomic replacement where appropriate.
-   Handle `OSError` and its subclasses.
-   Do not assume a successful `write()` alone guarantees data is
    durably stored on physical media.

------------------------------------------------------------------------

# Quick Revision Cheat Sheet

  -----------------------------------------------------------------------
  Concept                             Key point
  ----------------------------------- -----------------------------------
  `try`                               Contains operations that may fail

  `except`                            Handles matching exceptions

  `else`                              Runs only if no exception occurred
                                      in `try`

  `finally`                           Runs during normal or exceptional
                                      exit for cleanup
  `raise`                             Raises or re-raises an exception

  `Exception`                         Base class for ordinary application
                                      exceptions

  `BaseException`                     Root of the exception hierarchy

  Custom exception                    Domain-specific class derived from
                                      `Exception`

  `raise ... from ...`                Explicit exception chaining

  Multiple exception types            Catch a tuple of types or use
                                      separate handlers

  `ExceptionGroup`                    Represents multiple exceptions

  `except*`                           Handles matching portions of an
                                      exception group

  Large text file                     Iterate line by line

  Large binary file                   Read bounded chunks

  JSON                                Text, interoperable, data-oriented

  Pickle                              Python-specific binary
                                      serialization; unsafe for untrusted
                                      input

  Text mode                           Reads/writes `str` with encoding

  Binary mode                         Reads/writes `bytes`

  `BytesIO`                           In-memory binary stream

  `StringIO`                          In-memory text stream

  `seek()`                            Move stream position

  `tell()`                            Inspect stream position

  Context manager                     Deterministic resource management
  -----------------------------------------------------------------------

# Common Senior Interview Follow-ups

1.  Why should application code generally catch `Exception` rather than
    `BaseException`?
2.  How do you translate a database exception into a domain exception
    without losing the original traceback?
3.  What is the difference between `raise` and `raise error` inside an
    exception handler?
4.  Why should a `try` block be kept small?
5.  Can `finally` override a return value or exception?
6.  How do `except*` and `ExceptionGroup` help with concurrent tasks?
7.  How would you process a multi-gigabyte CSV without exhausting
    memory?
8.  Why is reading a file in chunks useful even when the operating
    system has a page cache?
9.  Why is Pickle unsafe for untrusted input?
10. How would you safely write a configuration file without exposing a
    partially written version?
11. What is the difference between text and binary stream positions?
12. How do you handle malformed records in a large data pipeline without
    losing observability?

# How to Answer at Senior Level

For exception-handling questions:

1.  Explain the relevant part of the exception hierarchy.
2.  Identify which layer owns the recovery decision.
3.  Distinguish expected business failures from unexpected programming
    errors.
4.  Preserve causal context and traceback information.
5.  Explain cleanup, logging, retries, and safe API error responses.

For file-handling questions:

1.  Identify whether the data is text or binary.
2.  Explain memory and streaming requirements.
3.  Choose a suitable encoding and chunking strategy.
4.  Discuss malformed data, resource cleanup, and file-system errors.
5.  Cover security, atomicity, and durability when files are uploaded or
    persisted.

A senior-level answer should show how to keep failures diagnosable,
resources bounded, and data safe---not just how to write a `try/except`
block.