# Senior Python Interview Preparation: Advanced Python Concepts

**Level:** Senior Python Developer (5--8 years)\
**Coverage:** Questions 21--35\
**Focus:** Internals, practical code, design trade-offs, and production
use cases.

------------------------------------------------------------------------

## 21. What are closures in Python?

A **closure** is a function that remembers and can access variables from
its enclosing lexical scope even after the outer function has finished
executing.

Closures are commonly used to: - Preserve state without defining a
class. - Build configurable functions. - Implement decorators. - Hide
implementation details behind a function interface. - Create callbacks
with captured context.

### Example: a function that remembers state

``` python
def make_counter():
    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    return increment


counter_a = make_counter()
counter_b = make_counter()

print(counter_a())  # 1
print(counter_a())  # 2
print(counter_b())  # 1: independent closure state
```

`increment` retains access to `count`, even after `make_counter()` has
returned. `nonlocal` tells Python that assignment should update the
binding in the nearest enclosing function scope rather than create a new
local variable.

### How can you inspect a closure?

``` python
counter = make_counter()

print(counter.__code__.co_freevars)
# ('count',)

print(counter.__closure__)
# Tuple of cell objects holding captured values
```

A function's free variables are stored in closure cells.

### Common interview trap: late binding

Closures capture variable bindings, not a frozen copy of the variable's
value at the moment the inner function is created.

``` python
functions = []

for i in range(3):
    functions.append(lambda: i)

print([fn() for fn in functions])
# [2, 2, 2]
```

All three lambdas look up the same `i` when called, after the loop has
finished.

Capture the current value through a default argument:

``` python
functions = []

for i in range(3):
    functions.append(lambda value=i: value)

print([fn() for fn in functions])
# [0, 1, 2]
```

### Production example: configurable validator

``` python
def minimum_length(minimum):
    def validate(value):
        return isinstance(value, str) and len(value) >= minimum
    return validate


validate_username = minimum_length(5)

print(validate_username("alice"))  # True
print(validate_username("bob"))    # False
```

### Senior-level considerations

Closures are lightweight and useful for small pieces of encapsulated
state. If state becomes complex, needs multiple operations, or requires
explicit lifecycle management, a class may be clearer. Be aware that
closures can retain references to large objects and thereby extend their
lifetime.

------------------------------------------------------------------------

## 22. What is a context manager?

A **context manager** is an object that defines setup and cleanup
behavior around a block of code. It is commonly used with the `with`
statement to ensure resources are released reliably.

Typical use cases: - Opening and closing files. - Managing database
transactions. - Acquiring and releasing locks. - Managing temporary
directories and files. - Starting and stopping timers or tracing
spans. - Setting and restoring temporary state.

### Example: file handling

``` python
with open("data.txt", "w", encoding="utf-8") as file:
    file.write("Hello Python")
```

When execution leaves the `with` block, the file is closed, including
when an exception occurs inside the block.

### Implementing a context manager as a class

A context manager generally implements: - `__enter__()`: called when
entering the `with` block; its return value is assigned to the `as`
target. - `__exit__(exc_type, exc_value, traceback)`: called when
leaving the block, including when an exception is raised inside it.

``` python
class ManagedResource:
    def __enter__(self):
        print("Acquire resource")
        return self

    def do_work(self):
        print("Working")

    def __exit__(self, exc_type, exc_value, traceback):
        print("Release resource")
        return False  # Do not suppress exceptions


with ManagedResource() as resource:
    resource.do_work()
```

Returning `False` (or another false value) means an exception is not
suppressed. Returning a truthy value from `__exit__` suppresses the
exception.

### Implementing one with `contextlib`

For simple setup/cleanup logic, `contextlib.contextmanager` can be more
concise.

``` python
from contextlib import contextmanager

@contextmanager
def managed_resource():
    print("Acquire resource")
    try:
        yield "resource handle"
    finally:
        print("Release resource")


with managed_resource() as resource:
    print("Using", resource)
```

The code before `yield` is setup; the code after it runs during cleanup.
The `finally` block ensures cleanup is attempted when the block exits.

### Production example: transaction boundary

``` python
from contextlib import contextmanager

@contextmanager
def transaction(connection):
    try:
        yield connection
        connection.commit()
    except Exception:
        connection.rollback()
        raise


# Example usage:
# with transaction(db_connection) as conn:
#     conn.execute(...)
```

Real database libraries often provide their own transaction context
managers. Follow the library's documented commit/rollback semantics.

------------------------------------------------------------------------

## 23. How does the `with` statement work internally?

The `with` statement uses the context manager protocol. Conceptually,
Python:

1.  Evaluates the context manager expression.
2.  Looks up and calls its `__enter__()` special method.
3.  Assigns the returned value to the optional `as` target.
4.  Executes the block.
5.  Calls `__exit__()` when the block exits, whether normally or because
    of an exception.
6.  If an exception occurred, passes its type, value, and traceback to
    `__exit__()`.
7.  Suppresses the exception only if `__exit__()` returns a truthy
    value.

### Conceptual equivalent

This is a simplified explanation of the protocol, not a literal
source-level expansion for every Python version:

``` python
manager = ManagedResource()
enter = type(manager).__enter__
exit_ = type(manager).__exit__

value = enter(manager)
try:
    resource = value
    resource.do_work()
except BaseException:
    exception_info = sys.exc_info()
    suppress = exit_(manager, *exception_info)
    if not suppress:
        raise
else:
    exit_(manager, None, None, None)
```

The language uses special-method lookup rules; it is not simply ordinary
instance attribute lookup. The actual bytecode and exact implementation
details can vary by Python version.

### Why does `__exit__` receive exception details?

It allows a context manager to: - Roll back a transaction. - Log an
exception. - Release a lock. - Close a resource. - Optionally suppress a
known exception.

### Example: exception handling

``` python
class IgnoreValueError:
    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        if exc_type is ValueError:
            print("Handled ValueError")
            return True
        return False


with IgnoreValueError():
    raise ValueError("Invalid input")

print("Execution continues")
```

### Multiple context managers

``` python
with open("input.txt") as source, open("output.txt", "w") as target:
    target.write(source.read())
```

The managers are entered from left to right and exited in reverse order,
similar to nested `with` statements.

### `async with`

Asynchronous context managers implement `__aenter__()` and `__aexit__()`
and are used with `async with`.

``` python
class AsyncResource:
    async def __aenter__(self):
        print("Async acquire")
        return self

    async def __aexit__(self, exc_type, exc_value, traceback):
        print("Async release")
        return False


async def main():
    async with AsyncResource() as resource:
        print("Using async resource")
```

Use `async with` when acquisition or release involves asynchronous
operations, such as an async lock or client session.

------------------------------------------------------------------------

## 24. What are metaclasses?

A **metaclass** is the class of a class. Just as a class defines how its
instances behave, a metaclass defines how classes are created and can
customize class creation.

In Python, the default metaclass is `type`.

``` python
class Employee:
    pass

employee = Employee()

print(type(employee))  # <class '__main__.Employee'>
print(type(Employee))  # <class 'type'>
```

`Employee` is an instance of the metaclass `type`.

### Creating a metaclass

A common customization point is `__new__`, which receives the class
name, base classes, and class namespace.

``` python
class UppercaseAttributes(type):
    def __new__(mcls, name, bases, namespace):
        updated_namespace = {}

        for key, value in namespace.items():
            if not key.startswith("__"):
                updated_namespace[key.upper()] = value
            else:
                updated_namespace[key] = value

        return super().__new__(
            mcls, name, bases, updated_namespace
        )


class Employee(metaclass=UppercaseAttributes):
    department = "Engineering"


print(Employee.DEPARTMENT)  # Engineering
```

This is an illustrative transformation; changing attribute names this
way can be surprising and is rarely desirable in ordinary application
code.

### Practical example: enforce a class-level convention

``` python
class RequireTableName(type):
    def __new__(mcls, name, bases, namespace):
        if name != "BaseModel" and "table_name" not in namespace:
            raise TypeError(f"{name} must define table_name")

        return super().__new__(mcls, name, bases, namespace)


class BaseModel(metaclass=RequireTableName):
    pass


class User(BaseModel):
    table_name = "users"
```

### Where are metaclasses used?

-   ORMs and model declarations.
-   Frameworks that register or validate classes.
-   API/schema generation.
-   Enforcing class-level conventions.
-   Plugin systems.

### `__init_subclass__` as a simpler alternative

Many class customization tasks do not require a metaclass.

``` python
class Plugin:
    registry = []

    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        Plugin.registry.append(cls)


class CsvPlugin(Plugin):
    pass


class JsonPlugin(Plugin):
    pass

print(Plugin.registry)
```

### Senior-level answer

"Metaclasses customize class creation, whereas decorators usually
customize an already-created class or function. I use metaclasses only
when class-creation behavior must be centralized across a hierarchy or
framework. For simpler subclass registration or validation,
`__init_subclass__` is usually easier to understand."

------------------------------------------------------------------------

## 25. What is monkey patching?

**Monkey patching** means changing or replacing a module, class, or
object's behavior at runtime without modifying its original source code.

### Example: patch an instance method

``` python
class PaymentService:
    def charge(self, amount):
        return f"Charged {amount}"


service = PaymentService()

def mock_charge(amount):
    return f"Mock charge {amount}"

service.charge = mock_charge

print(service.charge(100))
# Mock charge 100
```

Here, the replacement is attached to one instance. It is a plain
function stored on the instance, so it does not automatically receive
`self`.

### Patch a class method for all instances

``` python
class PaymentService:
    def charge(self, amount):
        return f"Charged {amount}"


def mock_charge(self, amount):
    return f"Mock charge {amount}"


PaymentService.charge = mock_charge

service = PaymentService()
print(service.charge(100))
```

Functions stored on a class participate in descriptor binding, so the
instance is supplied as `self`.

### Monkey patching in tests

A safer and more controlled use is replacing an external dependency
during a test.

``` python
from unittest.mock import patch

def fetch_exchange_rate():
    # Imagine this calls an external API.
    raise RuntimeError("Network should not be called in this test")


with patch(
    __name__ + ".fetch_exchange_rate",
    return_value=83.0,
):
    rate = fetch_exchange_rate()
    assert rate == 83.0
```

### Risks

-   Hidden global side effects.
-   Order-dependent tests.
-   Compatibility issues after library upgrades.
-   Hard-to-debug behavior.
-   Unexpected effects across threads or application components.

### Production guidance

Prefer dependency injection, adapters, and explicit extension points
over permanent monkey patches. If patching is necessary, scope it
tightly, restore the original behavior, document why it exists, and test
the affected integration.

------------------------------------------------------------------------

## 26. What are descriptors in Python?

A **descriptor** is an object that defines one or more of the methods
`__get__`, `__set__`, or `__delete__`. When stored as a class attribute,
it can customize attribute access on instances or classes.

Descriptors power important Python features, including: - Methods
(functions implement descriptor behavior). - `property`. -
`classmethod`. - `staticmethod`. - Many ORM fields and validation
frameworks.

### Basic descriptor

``` python
class PositiveNumber:
    def __set_name__(self, owner, name):
        self.name = name
        self.storage_name = f"_{name}"

    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        return getattr(instance, self.storage_name, 0)

    def __set__(self, instance, value):
        if value <= 0:
            raise ValueError(f"{self.name} must be positive")
        setattr(instance, self.storage_name, value)


class Product:
    price = PositiveNumber()


product = Product()
product.price = 100
print(product.price)  # 100

# product.price = -10  # ValueError
```

`__set_name__` is called during class creation and tells the descriptor
which attribute name it was assigned to.

### Data descriptors vs non-data descriptors

-   A **data descriptor** defines `__set__` and/or `__delete__` in
    addition to `__get__`.
-   A **non-data descriptor** defines `__get__` only.

In normal instance attribute lookup, data descriptors take precedence
over the instance dictionary. Instance attributes generally take
precedence over non-data descriptors. Class attributes and inherited
lookup are also involved.

### `property` is a descriptor

``` python
class Employee:
    def __init__(self, salary):
        self._salary = salary

    @property
    def salary(self):
        return self._salary

    @salary.setter
    def salary(self, value):
        if value < 0:
            raise ValueError("Salary cannot be negative")
        self._salary = value


employee = Employee(50000)
employee.salary = 60000
print(employee.salary)
```

### When would you create a custom descriptor?

Use one when the same attribute behavior must be reused across many
classes or fields, such as validation, lazy loading, access control, or
ORM mapping. For one property on one class, `property` is usually
simpler.

------------------------------------------------------------------------

## 27. What is the difference between `__new__` and `__init__`?

-   `__new__` creates and returns a new instance.
-   `__init__` initializes an instance that has already been created.

`__new__` is a static method in behavior, though it is normally written
without an explicit `@staticmethod`. It receives the class as its first
argument, conventionally named `cls`.

### Example

``` python
class Employee:
    def __new__(cls, name):
        print("Creating instance")
        instance = super().__new__(cls)
        return instance

    def __init__(self, name):
        print("Initializing instance")
        self.name = name


employee = Employee("Asha")
```

Output:

``` text
Creating instance
Initializing instance
```

### Important behavior

If `__new__` returns an instance of the class (or a suitable subclass),
Python normally calls `__init__` on it. If `__new__` returns an object
that is not an instance of the requested class, that class's `__init__`
is not called for the returned object.

### Example: immutable subclass

`__new__` is useful when customizing immutable types because the value
must be established during object creation.

``` python
class UppercaseString(str):
    def __new__(cls, value):
        normalized = value.upper()
        return super().__new__(cls, normalized)


name = UppercaseString("python")
print(name)  # PYTHON
```

### Typical use cases for `__new__`

-   Subclassing immutable built-in types.
-   Controlling instance creation.
-   Implementing carefully designed singleton-like behavior.
-   Metaclass and advanced object construction.

### Senior-level caution

Do not override `__new__` without a specific need. For normal mutable
application objects, `__init__` is the right place for initialization.

------------------------------------------------------------------------

## 28. What are magic or dunder methods?

Dunder methods are special methods whose names begin and end with double
underscores, such as `__init__` and `__len__`. They let user-defined
objects participate in Python language protocols and operators.

Examples:

  Method                      Purpose
  --------------------------- -----------------------------------
  `__init__`                  Initialize an instance
  `__new__`                   Create an instance
  `__str__`                   Human-readable string
  `__repr__`                  Developer-oriented representation
  `__len__`                   Length
  `__iter__`                  Obtain an iterator
  `__next__`                  Produce the next iterator value
  `__getitem__`               Indexing or key lookup
  `__setitem__`               Item assignment
  `__contains__`              Membership test
  `__eq__`                    Equality comparison
  `__lt__`                    Less-than comparison
  `__add__`                   Addition
  `__enter__`, `__exit__`     Synchronous context management
  `__aenter__`, `__aexit__`   Asynchronous context management
  `__call__`                  Make an instance callable
  `__hash__`                  Hashing

### Example: custom object with operator support

``` python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, other):
        if not isinstance(other, Vector):
            return NotImplemented
        return Vector(self.x + other.x, self.y + other.y)

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"


first = Vector(2, 3)
second = Vector(4, 5)

print(first + second)  # Vector(6, 8)
```

Returning `NotImplemented` for an unsupported operand type gives Python
the opportunity to try the reflected operation or produce the
appropriate error.

### Example: callable object

``` python
class Multiplier:
    def __init__(self, factor):
        self.factor = factor

    def __call__(self, value):
        return value * self.factor


double = Multiplier(2)
print(double(10))  # 20
```

### Important guidance

Do not call special methods directly unless there is a specific reason.
Prefer the corresponding built-in operation (`len(obj)`, `str(obj)`,
`iter(obj)`) because it follows Python's protocol and special lookup
rules.

------------------------------------------------------------------------

## 29. Explain `__str__` vs `__repr__`.

Both methods return string representations of an object, but they serve
different audiences.

-   `__str__`: readable, user-facing representation.
-   `__repr__`: unambiguous, developer-facing representation, ideally
    one that could recreate the object when practical.

### Example

``` python
class Employee:
    def __init__(self, employee_id, name):
        self.employee_id = employee_id
        self.name = name

    def __str__(self):
        return f"{self.name} (Employee)"

    def __repr__(self):
        return (
            f"Employee(employee_id={self.employee_id!r}, "
            f"name={self.name!r})"
        )


employee = Employee(101, "Asha")

print(str(employee))
# Asha (Employee)

print(repr(employee))
# Employee(employee_id=101, name='Asha')
```

### Where are they used?

``` python
print(employee)        # Uses str() / __str__ when available
print(repr(employee))  # Uses repr() / __repr__

employees = [employee]
print(employees)       # Container representations use repr() for elements
```

If `__str__` is not defined, Python generally falls back to `__repr__`.
If neither is defined, the default object representation is used.

### Senior-level guidance

-   Include enough identifying information in `__repr__` to debug the
    object.
-   Avoid exposing passwords, tokens, personal data, or secrets in
    representations.
-   Use `!r` in f-strings when embedding values in a representation.
-   Do not rely on `repr` as a serialization format unless you have
    explicitly designed and validated that contract.

------------------------------------------------------------------------

## 30. What is method resolution order (MRO)?

The **method resolution order** defines the order in which Python
searches classes for an attribute or method, especially in inheritance
hierarchies.

Python uses the C3 linearization algorithm to produce a consistent MRO
that respects local base-class ordering and monotonicity.

### Example: diamond inheritance

``` python
class A:
    def show(self):
        print("A")


class B(A):
    def show(self):
        print("B")
        super().show()


class C(A):
    def show(self):
        print("C")
        super().show()


class D(B, C):
    def show(self):
        print("D")
        super().show()


obj = D()
obj.show()

print([cls.__name__ for cls in D.__mro__])
```

The MRO is:

``` text
D -> B -> C -> A -> object
```

The method call prints:

``` text
D
B
C
A
```

### Inspecting MRO

``` python
print(D.mro())
print(D.__mro__)
```

### Why does `super()` matter?

`super()` does not simply mean "call my parent class." It delegates to
the next class in the MRO. This supports cooperative multiple
inheritance when each class follows a compatible method signature and
calls `super()` appropriately.

### Production guidance

-   Inspect `ClassName.__mro__` when inheritance behavior is surprising.
-   Use cooperative `super()` calls in multiple-inheritance designs.
-   Keep mixins focused and document their expected methods and
    initialization contract.
-   Avoid complicated inheritance graphs when composition is clearer.

------------------------------------------------------------------------

## 31. What is multiple inheritance?

Multiple inheritance means a class inherits from more than one base
class.

### Example

``` python
class LoggerMixin:
    def log(self, message):
        print(f"LOG: {message}")


class JsonMixin:
    def to_json_dict(self):
        return self.__dict__.copy()


class User(LoggerMixin, JsonMixin):
    def __init__(self, name):
        self.name = name


user = User("Asha")
user.log("User created")
print(user.to_json_dict())
```

### Diamond problem

A diamond occurs when two parent classes inherit from the same base
class and a child inherits from both parents.

Python's C3 MRO determines a consistent method lookup order. Use
`super()` cooperatively rather than directly invoking a named parent,
when the design is intended to support multiple inheritance.

``` python
class Base:
    def __init__(self, **kwargs):
        super().__init__(**kwargs)


class TimestampMixin(Base):
    def __init__(self, **kwargs):
        self.created_at = "timestamp"
        super().__init__(**kwargs)


class AuditMixin(Base):
    def __init__(self, **kwargs):
        self.audit_enabled = True
        super().__init__(**kwargs)


class Record(TimestampMixin, AuditMixin):
    def __init__(self, record_id, **kwargs):
        self.record_id = record_id
        super().__init__(**kwargs)


record = Record(101)
```

The example demonstrates cooperative initialization through the MRO. In
real designs, agree on keyword arguments and ensure every class in the
chain cooperates.

### Benefits

-   Reuse behavior through mixins.
-   Compose independent capabilities.
-   Share a common interface or implementation.

### Risks

-   Complex MRO and initialization order.
-   Name collisions.
-   Tight coupling between base classes.
-   Difficult debugging if classes do not cooperate.

### Composition vs inheritance

Prefer composition when an object needs to use another component's
behavior without being a subtype. Use inheritance when the "is-a"
relationship and substitutability are genuine.

------------------------------------------------------------------------

## 32. What is duck typing?

Duck typing is a programming style in which an object's suitability is
determined by the operations it supports rather than its explicit class
or inheritance relationship.

The idea is often summarized as: if an object supports the required
behavior, it can be used.

### Example

``` python
class FileExporter:
    def export(self, data):
        return f"Exported {data} to file"

class CloudExporter:
    def export(self, data):
        return f"Exported {data} to cloud"


def publish(exporter, data):
    return exporter.export(data)


print(publish(FileExporter(), {"id": 1}))
print(publish(CloudExporter(), {"id": 1}))
```

`publish` does not need to know the concrete class. It relies on the
`export` operation.

### Duck typing vs explicit type checking

Less flexible:

``` python
def publish(exporter, data):
    if isinstance(exporter, FileExporter):
        return exporter.export(data)
```

More flexible:

``` python
def publish(exporter, data):
    return exporter.export(data)
```

### EAFP vs LBYL

Python often favors EAFP ("Easier to Ask Forgiveness than Permission"):
attempt the operation and handle the expected failure.

``` python
def read_first_line(source):
    try:
        return source.readline()
    except AttributeError as error:
        raise TypeError("source must provide readline()") from error
```

Use this deliberately. Catch the narrow exception you expect; do not
mask unrelated bugs.

### Static typing and protocols

Duck typing can be documented for type checkers using `typing.Protocol`.

``` python
from typing import Protocol


class Exporter(Protocol):
    def export(self, data: dict) -> str:
        ...


def publish(exporter: Exporter, data: dict) -> str:
    return exporter.export(data)
```

A class does not need to inherit from `Exporter`; it only needs to
satisfy the protocol's structure for static type checking.

------------------------------------------------------------------------

## 33. What is dependency injection?

**Dependency injection (DI)** is a design technique in which an object
or function receives the dependencies it needs from an external caller
rather than creating those dependencies internally.

It improves: - Testability. - Separation of concerns. - Flexibility and
configurability. - Reuse. - Control over infrastructure dependencies.

### Without dependency injection

``` python
class OrderService:
    def __init__(self):
        self.repository = PostgresOrderRepository()
```

The service is tightly coupled to a concrete repository implementation.

### With constructor injection

``` python
class OrderService:
    def __init__(self, repository):
        self.repository = repository

    def get_order(self, order_id):
        return self.repository.get_by_id(order_id)
```

Production wiring:

``` python
repository = PostgresOrderRepository()
service = OrderService(repository)
```

Test wiring:

``` python
class FakeOrderRepository:
    def get_by_id(self, order_id):
        return {"id": order_id, "status": "test"}


service = OrderService(FakeOrderRepository())
assert service.get_order(101)["status"] == "test"
```

### Common forms of DI

1.  **Constructor injection:** Dependencies are passed to `__init__`.
2.  **Setter/property injection:** Dependencies are supplied after
    object creation.
3.  **Method/parameter injection:** A dependency is passed to the method
    that needs it.
4.  **Framework-managed injection:** A framework resolves dependencies
    from a container or provider system.

Constructor injection is often easiest to reason about because required
dependencies are explicit.

### FastAPI example

FastAPI provides a dependency system using `Depends`.

``` python
from fastapi import Depends, FastAPI

app = FastAPI()


class UserService:
    def get_user(self, user_id: int):
        return {"id": user_id, "name": "Asha"}


def get_user_service():
    return UserService()


@app.get("/users/{user_id}")
def read_user(
    user_id: int,
    service: UserService = Depends(get_user_service),
):
    return service.get_user(user_id)
```

This is a simplified example. In a real service, dependency providers
may manage database sessions, configuration, authentication context, and
resource lifetimes.

### DI vs dependency injection container

Dependency injection is the design principle. A DI container is an
optional tool that automates constructing objects and resolving their
dependencies. Small applications often need no container at all.

------------------------------------------------------------------------

## 34. What are Python dataclasses?

`dataclasses` is a standard-library module that reduces boilerplate for
classes primarily used to store data.

The `@dataclass` decorator can generate methods such as: - `__init__` -
`__repr__` - `__eq__` - Optionally ordering methods - Optionally a hash
method, depending on configuration

### Basic example

``` python
from dataclasses import dataclass


@dataclass
class Employee:
    employee_id: int
    name: str
    department: str = "Engineering"


employee = Employee(101, "Asha")
print(employee)
# Employee(employee_id=101, name='Asha', department='Engineering')
```

### Mutable defaults: use `default_factory`

Do not use a shared mutable list or dictionary as a direct default
value.

``` python
from dataclasses import dataclass, field


@dataclass
class Team:
    name: str
    members: list[str] = field(default_factory=list)


team_a = Team("Platform")
team_b = Team("Frontend")

team_a.members.append("Asha")

print(team_a.members)  # ['Asha']
print(team_b.members)  # []
```

`default_factory` calls the supplied function to create a separate
default value for each instance.

### Frozen dataclasses

``` python
from dataclasses import dataclass


@dataclass(frozen=True)
class Point:
    x: int
    y: int


point = Point(10, 20)
# point.x = 30  # FrozenInstanceError
```

`frozen=True` prevents ordinary field assignment after initialization,
but it does not recursively make nested mutable values immutable.

### Post-initialization

``` python
from dataclasses import dataclass


@dataclass
class Product:
    name: str
    price: float

    def __post_init__(self):
        if self.price < 0:
            raise ValueError("Price cannot be negative")


product = Product("Keyboard", 1500)
```

### Other useful options

``` python
from dataclasses import dataclass, field


@dataclass(
    slots=True,
    kw_only=True,
)
class User:
    user_id: int
    name: str
    internal_token: str = field(repr=False)
```

-   `slots=True` creates slots for fields, which can reduce per-instance
    memory overhead and prevent arbitrary attributes.
-   `kw_only=True` makes fields keyword-only in the generated
    initializer.
-   `field(repr=False)` excludes a field from the generated
    representation.

### Dataclass vs Pydantic

  -----------------------------------------------------------------------
  Dataclass                           Pydantic model
  ----------------------------------- -----------------------------------
  Standard library                    Third-party package

  Primarily data container and        Data parsing and validation
  generated methods                   

  Type annotations do not             Validates/parses according to model
  automatically validate runtime      configuration
  input                               

  Lightweight                         Rich serialization and validation
                                      features
  -----------------------------------------------------------------------

Use dataclasses for internal domain objects and simple data structures.
Use a validation library when parsing untrusted external input or
enforcing complex schemas.

------------------------------------------------------------------------

## 35. What is the difference between `@staticmethod`, `@classmethod`, and instance methods?

These are three ways to define methods on a class, with different
binding behavior.

### Instance method

-   Receives the instance as its first argument, conventionally `self`.
-   Can access or modify instance state.
-   Can access class attributes through the instance or class.

``` python
class Employee:
    def __init__(self, name):
        self.name = name

    def introduce(self):
        return f"My name is {self.name}"


employee = Employee("Asha")
print(employee.introduce())
```

### Class method

-   Decorated with `@classmethod`.
-   Receives the class as its first argument, conventionally `cls`.
-   Can access or modify class-level state.
-   Often used for alternative constructors and class-wide operations.

``` python
class Employee:
    company = "Example Corp"

    def __init__(self, name):
        self.name = name

    @classmethod
    def from_record(cls, record):
        return cls(record["name"])


employee = Employee.from_record({"name": "Ravi"})
print(employee.name)
```

Using `cls(...)` rather than hardcoding `Employee(...)` means the class
method works correctly when inherited by a subclass, assuming the
subclass has a compatible constructor.

### Static method

-   Decorated with `@staticmethod`.
-   Receives neither `self` nor `cls` automatically.
-   Behaves like a regular function placed in the class namespace.
-   Useful when a function is conceptually related to the class but does
    not need instance or class state.

``` python
class Employee:
    @staticmethod
    def is_valid_employee_id(employee_id):
        return isinstance(employee_id, int) and employee_id > 0


print(Employee.is_valid_employee_id(101))
```

### Comparison

  -----------------------------------------------------------------------
  Feature           Instance method   Class method      Static method
  ----------------- ----------------- ----------------- -----------------
  Decorator         None              `@classmethod`    `@staticmethod`

  First parameter   `self`            `cls`             None
                                                        automatically

  Access instance   Yes               No, unless passed No, unless passed
  state                               separately        separately

  Access class      Yes               Yes               Only through
  state                                                 explicit class
                                                        reference

  Common use        Instance behavior Alternative       Related utility
                                      constructors,     function
                                      class behavior    
  -----------------------------------------------------------------------

### How do they bind internally?

Functions stored on classes are descriptors. Accessing a regular
function through an instance produces a bound method that supplies the
instance as `self`. `classmethod` produces a method bound to the class.
`staticmethod` prevents automatic method binding and returns the
underlying callable.

### Interview answer

"I use instance methods when behavior depends on an object's state,
class methods for behavior that operates on the class or provides
alternative constructors, and static methods for related utilities that
need neither instance nor class state. If a helper has no meaningful
relationship to the class, I keep it as a module-level function."

------------------------------------------------------------------------

# Quick Revision Cheat Sheet

  -----------------------------------------------------------------------
  Concept                             Key point
  ----------------------------------- -----------------------------------
  Closure                             Function retains access to
                                      variables in an enclosing scope

  `nonlocal`                          Rebind a name in an enclosing
                                      function scope

  Context manager                     Defines setup and cleanup around a
                                      block

  `__enter__`                         Enter context and return the `as`
                                      value

  `__exit__`                          Cleanup; truthy return suppresses
                                      an exception

  `async with`                        Uses `__aenter__` and `__aexit__`

  Metaclass                           Class of a class; customizes class
                                      creation

  `type`                              Default metaclass

  `__init_subclass__`                 Often a simpler class customization
                                      hook

  Monkey patching                     Change behavior at runtime

  Descriptor                          Implements `__get__`, `__set__`,
                                      and/or `__delete__`

  Data descriptor                     Defines `__set__` or `__delete__`
                                      as well as `__get__`

  `__new__`                           Creates and returns an instance

  `__init__`                          Initializes an already-created
                                      instance

  Dunder methods                      Implement Python object protocols

  `__str__`                           User-friendly representation

  `__repr__`                          Developer-oriented representation

  MRO                                 Order in which Python resolves
                                      attributes in inheritance

  C3                                  MRO linearization algorithm

  Multiple inheritance                Inherit from more than one base
                                      class

  `super()`                           Delegates to the next class in the
                                      MRO

  Duck typing                         Depend on supported behavior, not
                                      concrete type

  Protocol                            Describes structural interfaces for
                                      static typing

  Dependency injection                Supply dependencies from outside

  Dataclass                           Generates common data-container
                                      methods

  `default_factory`                   Creates a fresh default value per
                                      instance

  Instance method                     Receives `self`

  Class method                        Receives `cls`

  Static method                       No automatic first argument
  -----------------------------------------------------------------------

# Senior-Level Interview Discussion Prompts

Be ready to explain these follow-up scenarios:

1.  How would you avoid late-binding bugs when creating callbacks in a
    loop?
2.  How would you guarantee a database transaction rolls back after an
    exception?
3.  When would you choose `__init_subclass__` instead of a metaclass?
4.  Why is monkey patching risky in a multi-threaded application?
5.  How do data descriptors take precedence over instance attributes?
6.  Why must `__new__` be used when subclassing immutable types?
7.  How does `super()` work in a diamond inheritance hierarchy?
8.  When is composition preferable to multiple inheritance?
9.  How can `typing.Protocol` document a duck-typed interface?
10. How would you inject a database repository into a FastAPI service
    and replace it in tests?
11. Why is `default_factory` necessary for mutable dataclass defaults?
12. When would you use a class method rather than a static method?

# How to Answer at Senior Level

For each question, structure the answer as follows:

1.  **Definition:** Give a precise explanation.
2.  **Mechanism:** Explain what Python does internally.
3.  **Example:** Show a short, correct code sample.
4.  **Use case:** Connect it to a realistic service or application.
5.  **Trade-off:** Explain when the technique is inappropriate or risky.

Prefer simple designs over clever language features. Senior-level
answers should demonstrate that you understand not only how a feature
works, but also when it improves maintainability, testability,
performance, and reliability.