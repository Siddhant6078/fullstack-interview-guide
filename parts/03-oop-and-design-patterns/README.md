# Senior Python Interview Preparation: OOP & Design Patterns

**Level:** Senior Python Developer (5--8 years)\
**Coverage:** Questions 36--47\
**Focus:** Object-oriented principles, SOLID, design patterns,
dependency injection, and production system design.

------------------------------------------------------------------------

## 36. Explain the four pillars of OOP.

Object-oriented programming organizes software around objects that
combine state (data) and behavior (methods). Four commonly discussed
pillars are encapsulation, abstraction, inheritance, and polymorphism.

### 1. Encapsulation

Encapsulation groups data and the methods that operate on it, while
controlling how the object's internal state is accessed or changed.

``` python
class BankAccount:
    def __init__(self, balance: float = 0):
        if balance < 0:
            raise ValueError("Initial balance cannot be negative")
        self._balance = balance

    @property
    def balance(self):
        return self._balance

    def deposit(self, amount: float):
        if amount <= 0:
            raise ValueError("Deposit must be positive")
        self._balance += amount

    def withdraw(self, amount: float):
        if amount <= 0:
            raise ValueError("Withdrawal must be positive")
        if amount > self._balance:
            raise ValueError("Insufficient funds")
        self._balance -= amount


account = BankAccount(1000)
account.deposit(500)
print(account.balance)  # 1500
```

Python uses conventions rather than strict access modifiers: - `name`:
public by convention. - `_name`: internal/protected by convention. -
`__name`: name-mangled to reduce accidental subclass name collisions;
not truly private.

### 2. Abstraction

Abstraction exposes what a component does while hiding the details of
how it does it. Python's `abc` module can define abstract interfaces.

``` python
from abc import ABC, abstractmethod

class PaymentGateway(ABC):
    @abstractmethod
    def charge(self, amount: float) -> str:
        pass


class StripeGateway(PaymentGateway):
    def charge(self, amount: float) -> str:
        return f"Charged {amount} through Stripe"


class MockGateway(PaymentGateway):
    def charge(self, amount: float) -> str:
        return f"Mock charge: {amount}"


def checkout(gateway: PaymentGateway, amount: float):
    return gateway.charge(amount)
```

The caller depends on the `charge` capability, not the implementation
details of a particular payment provider.

### 3. Inheritance

Inheritance allows a class to reuse or specialize behavior from a base
class.

``` python
class Employee:
    def __init__(self, name):
        self.name = name

    def describe(self):
        return f"Employee: {self.name}"


class Manager(Employee):
    def approve_leave(self):
        return f"{self.name} approved leave"
```

Use inheritance when the subtype is genuinely substitutable for its base
type.

### 4. Polymorphism

Polymorphism lets different objects respond to the same operation in
their own way.

``` python
class EmailNotification:
    def send(self, message):
        return f"Email: {message}"


class SMSNotification:
    def send(self, message):
        return f"SMS: {message}"


def notify(channel, message):
    return channel.send(message)


print(notify(EmailNotification(), "Order shipped"))
print(notify(SMSNotification(), "Order shipped"))
```

Python commonly supports polymorphism through inheritance, abstract base
classes, and duck typing.

### Interview summary

"Encapsulation protects object invariants, abstraction exposes a stable
contract, inheritance reuses and specializes behavior, and polymorphism
lets callers work with different implementations through a common
operation. I use these principles to keep business logic modular and
testable, but avoid deep inheritance trees when composition is clearer."

------------------------------------------------------------------------

## 37. What is abstraction vs encapsulation?

They are related but solve different problems.

-   **Abstraction** focuses on what an object exposes and hides
    implementation complexity.
-   **Encapsulation** focuses on keeping state and behavior together and
    controlling how internal state is modified.

### Example

``` python
from abc import ABC, abstractmethod

class Storage(ABC):
    @abstractmethod
    def save(self, key: str, value: str) -> None:
        pass


class InMemoryStorage(Storage):
    def __init__(self):
        self.__data = {}

    def save(self, key, value):
        self.__data[key] = value

    def get(self, key):
        return self.__data.get(key)
```

-   `Storage.save()` is an abstraction: callers know the operation but
    not how storage works.
-   `InMemoryStorage.__data` is encapsulated state: callers interact
    through methods rather than directly changing the internal
    dictionary.

### Comparison

  -----------------------------------------------------------------------
  Aspect                  Abstraction             Encapsulation
  ----------------------- ----------------------- -----------------------
  Main question           What can this component How is its internal
                          do?                     state protected?

  Goal                    Hide implementation     Control access and
                          complexity              preserve invariants

  Common Python tools     ABCs, Protocols, public Classes, properties,
                          APIs                    naming conventions

  Example                 `Storage.save()`        Private-by-convention
                          contract                storage dictionary
  -----------------------------------------------------------------------

### Practical design guidance

A good abstraction should be small and stable. Encapsulation should
protect meaningful invariants rather than merely hide every attribute.
In Python, convention and disciplined APIs matter because access control
is not enforced like it is in some languages.

------------------------------------------------------------------------

## 38. What is inheritance vs composition?

### Inheritance

Inheritance expresses an "is-a" relationship. A subclass receives
behavior and interface from a base class and may specialize it.

``` python
class Animal:
    def speak(self):
        raise NotImplementedError


class Dog(Animal):
    def speak(self):
        return "Woof"
```

### Composition

Composition expresses a "has-a" or "uses-a" relationship. An object
holds references to other objects and delegates work to them.

``` python
class Engine:
    def start(self):
        return "Engine started"


class Car:
    def __init__(self, engine: Engine):
        self.engine = engine

    def start(self):
        return self.engine.start()


car = Car(Engine())
print(car.start())
```

### Comparison

  -----------------------------------------------------------------------
  Aspect                  Inheritance             Composition
  ----------------------- ----------------------- -----------------------
  Relationship            Is-a                    Has-a / uses-a

  Reuse                   Inherit behavior        Delegate to
                                                  collaborators

  Flexibility             More coupled to base    Components can be
                          class                   replaced

  Runtime substitution    Usually fixed by class  Often easy through
                          hierarchy               injection

  Risk                    Fragile or deep         More objects and wiring
                          hierarchies             
  -----------------------------------------------------------------------

### When to use inheritance

-   The subtype genuinely satisfies the base type's contract.
-   Shared behavior is stable.
-   Polymorphic substitution is useful.
-   A framework requires a base class.

### When to use composition

-   Behavior should be interchangeable.
-   Components evolve independently.
-   The relationship is not truly "is-a".
-   You want to avoid multiple inheritance or a deep hierarchy.

### Senior-level principle

"Favor composition over inheritance" is a useful design heuristic, not
an absolute rule. Inheritance is appropriate when it models a genuine
substitutable type relationship. Composition is usually preferable for
assembling application services and infrastructure dependencies.

------------------------------------------------------------------------

## 39. What is polymorphism?

Polymorphism means that a common operation can be used with different
object types, with each type providing its own behavior.

### 1. Method overriding

``` python
class Shape:
    def area(self):
        raise NotImplementedError


class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height


class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14159 * self.radius ** 2


def total_area(shapes):
    return sum(shape.area() for shape in shapes)
```

The caller invokes `area()` without knowing the concrete shape.

### 2. Duck-typed polymorphism

``` python
class PdfReport:
    def render(self):
        return "PDF content"


class HtmlReport:
    def render(self):
        return "<html>content</html>"


def publish(report):
    return report.render()
```

Neither class needs to inherit from a common base class. They just need
to provide the expected operation.

### 3. Operator overloading

``` python
class Money:
    def __init__(self, amount):
        self.amount = amount

    def __add__(self, other):
        if not isinstance(other, Money):
            return NotImplemented
        return Money(self.amount + other.amount)


total = Money(100) + Money(50)
print(total.amount)  # 150
```

### Benefits

-   Reduces conditional logic based on concrete types.
-   Makes new implementations easier to add.
-   Supports testing with fakes and mocks.
-   Encourages stable interfaces.

### Design caution

Polymorphism works best when implementations honor the same behavioral
contract. A class that provides a method with incompatible semantics may
satisfy the syntax but still violate substitutability.

------------------------------------------------------------------------

## 40. What is SOLID?

SOLID is a set of five object-oriented design principles that help
create maintainable, extensible, and testable software.

  -----------------------------------------------------------------------
  Principle               Meaning                 Main goal
  ----------------------- ----------------------- -----------------------
  S                       Single Responsibility   One reason to change
                          Principle               

  O                       Open/Closed Principle   Open for extension,
                                                  closed for modification

  L                       Liskov Substitution     Subtypes must be
                          Principle               substitutable

  I                       Interface Segregation   Prefer small, focused
                          Principle               interfaces

  D                       Dependency Inversion    Depend on abstractions,
                          Principle               not concrete details
  -----------------------------------------------------------------------

### S --- Single Responsibility Principle

A class should have one cohesive responsibility and one primary reason
to change.

``` python
class InvoiceCalculator:
    def calculate(self, items):
        return sum(item["price"] for item in items)


class InvoiceRepository:
    def save(self, invoice):
        # Persist invoice
        pass


class InvoiceEmailer:
    def send(self, invoice):
        # Send email
        pass
```

Calculation, persistence, and email delivery can change independently.

### O --- Open/Closed Principle

Software entities should be open to extension without repeatedly
modifying stable code.

``` python
class Discount:
    def apply(self, amount):
        raise NotImplementedError


class NoDiscount(Discount):
    def apply(self, amount):
        return amount


class PercentageDiscount(Discount):
    def __init__(self, percentage):
        self.percentage = percentage

    def apply(self, amount):
        return amount * (1 - self.percentage / 100)


def final_price(amount, discount: Discount):
    return discount.apply(amount)
```

Adding a new discount strategy does not require adding another `if`
branch to `final_price`.

### L --- Liskov Substitution Principle

An instance of a subtype should be usable wherever its base type is
expected without breaking the expected behavior or contract.

A subtype should not unexpectedly strengthen preconditions, weaken
postconditions, or violate invariants.

For example, if a `ReadableStorage` contract promises that `read()`
returns stored data, a subclass should not silently return unrelated
values or reject valid inputs accepted by the base contract.

### I --- Interface Segregation Principle

Clients should not be forced to depend on methods they do not use.

Instead of one large interface:

``` python
class Machine:
    def print_document(self): ...
    def scan_document(self): ...
    def fax_document(self): ...
```

Use focused capabilities:

``` python
from typing import Protocol


class Printer(Protocol):
    def print_document(self, content: str) -> None: ...


class Scanner(Protocol):
    def scan_document(self) -> bytes: ...


class BasicPrinter:
    def print_document(self, content: str) -> None:
        print(content)
```

A basic printer need not implement scanning or faxing.

### D --- Dependency Inversion Principle

High-level business logic should not depend directly on low-level
infrastructure details. Both should depend on abstractions.

``` python
from typing import Protocol


class UserRepository(Protocol):
    def get_user(self, user_id: int): ...


class UserService:
    def __init__(self, repository: UserRepository):
        self.repository = repository

    def get_user(self, user_id):
        return self.repository.get_user(user_id)
```

The service depends on the repository contract rather than a specific
database implementation.

### Important distinction

Dependency inversion is a design principle. Dependency injection is one
technique for supplying the implementations that satisfy the
abstractions.

------------------------------------------------------------------------

## 41. Explain Single Responsibility Principle (SRP).

The Single Responsibility Principle says that a module or class should
have one cohesive responsibility and one primary reason to change.

It does not mean that a class can have only one method. It means its
behavior should belong together and be driven by one cohesive concern.

### Violation example

``` python
class UserService:
    def create_user(self, data):
        # Validate user
        # Save to database
        # Send welcome email
        # Generate report
        pass
```

This class has several reasons to change: - Business validation rules
change. - Database technology changes. - Email provider changes. -
Reporting requirements change.

### Improved design

``` python
class UserValidator:
    def validate(self, data):
        if not data.get("email"):
            raise ValueError("Email is required")


class UserRepository:
    def save(self, data):
        # Database persistence
        return {"id": 101, **data}


class NotificationService:
    def send_welcome_email(self, user):
        # Email provider integration
        pass


class UserService:
    def __init__(self, validator, repository, notifier):
        self.validator = validator
        self.repository = repository
        self.notifier = notifier

    def create_user(self, data):
        self.validator.validate(data)
        user = self.repository.save(data)
        self.notifier.send_welcome_email(user)
        return user
```

### Benefits

-   Each component can be tested independently.
-   Infrastructure can change without rewriting business rules.
-   Smaller classes are easier to understand.
-   Changes are localized.
-   Dependencies are more explicit.

### Avoid overengineering

Do not create a class for every individual line of code. A
responsibility should be cohesive and meaningful. SRP is about reasons
to change, not class size or method count.

------------------------------------------------------------------------

## 42. What is the Factory Design Pattern?

The Factory pattern centralizes object creation so callers do not need
to know the concrete class or construction details.

It is useful when: - The concrete implementation depends on
configuration or runtime input. - Object creation involves validation or
multiple steps. - Callers should depend on a common interface. - You
want to isolate construction from business logic.

### Simple factory example

``` python
class EmailSender:
    def send(self, message):
        return f"Email sent: {message}"


class SmsSender:
    def send(self, message):
        return f"SMS sent: {message}"


class NotificationFactory:
    @staticmethod
    def create(channel):
        if channel == "email":
            return EmailSender()
        if channel == "sms":
            return SmsSender()
        raise ValueError(f"Unsupported channel: {channel}")


sender = NotificationFactory.create("email")
print(sender.send("Welcome"))
```

### Factory with a registry

A registry avoids repeatedly expanding a long conditional statement.

``` python
class NotificationFactory:
    _registry = {}

    @classmethod
    def register(cls, channel, creator):
        cls._registry[channel] = creator

    @classmethod
    def create(cls, channel, **kwargs):
        try:
            creator = cls._registry[channel]
        except KeyError:
            raise ValueError(f"Unsupported channel: {channel}")
        return creator(**kwargs)


class EmailSender:
    def __init__(self, api_key):
        self.api_key = api_key

    def send(self, message):
        return f"Email: {message}"


NotificationFactory.register(
    "email",
    lambda **kwargs: EmailSender(**kwargs),
)

email_sender = NotificationFactory.create(
    "email",
    api_key="configured-secret",
)
```

In production, obtain secrets from a secret manager or
environment-backed configuration, not source code.

### Factory Method vs Abstract Factory

-   **Simple Factory:** A helper chooses and constructs an
    implementation. It is a common idiom, not one of the original GoF
    patterns.
-   **Factory Method:** A creator defines a method for creating a
    product; subclasses or implementations determine which concrete
    product is created.
-   **Abstract Factory:** Provides an interface for creating families of
    related objects without specifying their concrete classes.

### When not to use it

If a constructor is simple and there is only one implementation, a
factory may add unnecessary indirection. Use it when creation complexity
or implementation selection justifies it.

------------------------------------------------------------------------

## 43. What is the Singleton Pattern?

The Singleton pattern aims to ensure that a class has one shared
instance and provides a common access point to it.

### Simple implementation using `__new__`

``` python
class Singleton:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance


first = Singleton()
second = Singleton()

print(first is second)  # True
```

This simple version is not thread-safe. It also needs care if
initialization has side effects because `__init__` is called on each
construction.

### Thread-safe initialization example

``` python
from threading import Lock


class Singleton:
    _instance = None
    _lock = Lock()

    def __new__(cls):
        with cls._lock:
            if cls._instance is None:
                cls._instance = super().__new__(cls)
        return cls._instance
```

This protects instance creation, but does not automatically make the
singleton's mutable state thread-safe. Subclassing and test isolation
also need consideration.

### Alternative: module-level instance

Python modules are normally imported once per interpreter and cached in
`sys.modules`. A module can provide a shared service instance without a
custom Singleton class.

``` python
# settings.py
class Settings:
    def __init__(self):
        self.environment = "production"


settings = Settings()
```

Other modules import `settings` from that module.

### Advantages

-   One shared instance within the relevant process/interpreter.
-   Can be useful for immutable configuration or carefully managed
    shared resources.

### Disadvantages

-   Hidden global dependency.
-   Harder unit testing and replacement.
-   Mutable shared state can create concurrency bugs.
-   Does not create one instance across multiple processes or machines.
-   Lifecycle and initialization become implicit.

### Senior-level recommendation

Do not default to Singleton for database clients, caches, or application
services. Prefer explicit dependency injection and application-scoped
lifecycle management. A singleton is process-local, not a distributed
singleton.

------------------------------------------------------------------------

## 44. What is the Strategy Pattern?

The Strategy pattern defines a family of interchangeable algorithms
behind a common interface. The caller delegates to the selected strategy
instead of containing all algorithm-specific conditional logic.

### Example: payment strategy

``` python
from typing import Protocol


class PaymentStrategy(Protocol):
    def pay(self, amount: float) -> str: ...


class CardPayment:
    def pay(self, amount):
        return f"Paid {amount} by card"


class UpiPayment:
    def pay(self, amount):
        return f"Paid {amount} by UPI"


class CheckoutService:
    def __init__(self, payment_strategy: PaymentStrategy):
        self.payment_strategy = payment_strategy

    def checkout(self, amount):
        return self.payment_strategy.pay(amount)


checkout = CheckoutService(UpiPayment())
print(checkout.checkout(1500))
```

### Runtime strategy selection

``` python
strategies = {
    "card": CardPayment,
    "upi": UpiPayment,
}

def create_checkout(method):
    try:
        strategy = strategies[method]()
    except KeyError:
        raise ValueError("Unsupported payment method")
    return CheckoutService(strategy)
```

### Real-world use cases

-   Payment providers.
-   Pricing and discount calculations.
-   Authentication mechanisms.
-   File export formats.
-   Retry and load-balancing policies.
-   Ranking and recommendation algorithms.

### Strategy vs Factory

  -----------------------------------------------------------------------
  Strategy                            Factory
  ----------------------------------- -----------------------------------
  Encapsulates interchangeable        Encapsulates object creation
  behavior                            

  Selects or delegates an algorithm   Selects or constructs an object

  Focuses on how work is performed    Focuses on which object is created
  -----------------------------------------------------------------------

They can be used together: a factory creates the strategy, and a service
executes it.

------------------------------------------------------------------------

## 45. What is the Repository Pattern?

The Repository pattern provides an abstraction over data access. It
presents domain-oriented operations while hiding database-specific
queries and persistence details.

It helps separate: - Business logic. - Data access logic. - Database
implementation. - Testing and persistence concerns.

### Without a repository

A service directly runs SQL or ORM queries. This tightly couples
business logic to the database layer.

### Repository interface and implementation

``` python
from typing import Protocol


class UserRepository(Protocol):
    def get_by_id(self, user_id: int): ...
    def save(self, user: dict): ...


class InMemoryUserRepository:
    def __init__(self):
        self._users = {}

    def get_by_id(self, user_id):
        return self._users.get(user_id)

    def save(self, user):
        self._users[user["id"]] = user
        return user


class UserService:
    def __init__(self, repository: UserRepository):
        self.repository = repository

    def register(self, user):
        if not user.get("email"):
            raise ValueError("Email is required")
        return self.repository.save(user)

    def get_user(self, user_id):
        return self.repository.get_by_id(user_id)
```

### SQLAlchemy-style implementation sketch

``` python
class SqlAlchemyUserRepository:
    def __init__(self, session):
        self.session = session

    def get_by_id(self, user_id):
        return self.session.get(UserModel, user_id)

    def save(self, user):
        model = UserModel(**user)
        self.session.add(model)
        self.session.flush()
        return model
```

This is illustrative; actual model construction, transaction ownership,
and session lifecycle depend on the application.

### Benefits

-   Business logic is not tied to SQL or an ORM.
-   Repositories can be replaced with fakes in tests.
-   Query logic can be centralized.
-   Persistence concerns have a clear boundary.

### Potential disadvantages

-   An overly generic repository can hide useful database capabilities.
-   Wrapping every ORM method may create unnecessary boilerplate.
-   Complex query requirements can become awkward if the abstraction is
    too narrow.

### Senior-level guidance

Use repositories when they establish a meaningful domain boundary or
improve testability. Do not add a repository layer automatically to
every small CRUD application. Keep transaction boundaries explicit,
often in an application service or unit-of-work abstraction.

------------------------------------------------------------------------

## 46. How do you implement dependency injection in Python?

Dependency injection means providing an object with the dependencies it
needs from outside, rather than having it construct concrete
dependencies internally.

### 1. Constructor injection

``` python
class EmailClient:
    def send(self, to, message):
        print(f"Sending email to {to}: {message}")


class UserService:
    def __init__(self, email_client):
        self.email_client = email_client

    def welcome(self, email):
        self.email_client.send(email, "Welcome!")


email_client = EmailClient()
user_service = UserService(email_client)
user_service.welcome("asha@example.com")
```
### 2. Function/parameter injection

``` python
def generate_report(data, storage):
    return storage.save(data)
```

The caller supplies the storage implementation.

### 3. Protocol-based injection

``` python
from typing import Protocol


class EmailSender(Protocol):
    def send(self, to: str, message: str) -> None: ...


class WelcomeService:
    def __init__(self, sender: EmailSender):
        self.sender = sender

    def welcome(self, email):
        self.sender.send(email, "Welcome")
```

Any object satisfying the protocol can be injected, whether or not it
inherits from it.

### 4. FastAPI dependency injection

``` python
from fastapi import Depends, FastAPI

app = FastAPI()


class UserRepository:
    def get_user(self, user_id: int):
        return {"id": user_id, "name": "Asha"}


def get_user_repository():
    return UserRepository()


@app.get("/users/{user_id}")
def get_user(
    user_id: int,
    repository: UserRepository = Depends(get_user_repository),
):
    return repository.get_user(user_id)
```

FastAPI resolves the dependency and supplies it to the endpoint. Its
dependency system also supports dependency graphs, request-scoped
resources, and test overrides.

### 5. Replacing dependencies in tests

``` python
from fastapi.testclient import TestClient

class FakeUserRepository:
    def get_user(self, user_id):
        return {"id": user_id, "name": "Test User"}


app.dependency_overrides[get_user_repository] = (
    lambda: FakeUserRepository()
)

client = TestClient(app)
response = client.get("/users/101")

assert response.json()["name"] == "Test User"

app.dependency_overrides.clear()
```

### DI best practices

-   Inject required dependencies through constructors where practical.
-   Depend on small abstractions or protocols.
-   Keep object construction at application boundaries (composition
    root).
-   Make resource lifecycle and scope explicit.
-   Avoid a global service locator that hides dependencies.
-   Use fakes or mocks for isolated tests and integration tests for real
    infrastructure.

------------------------------------------------------------------------

## 47. How would you design a scalable notification system?

A scalable notification system should accept notification requests,
validate and persist them, process delivery asynchronously, support
multiple channels, and provide reliable retries, status tracking, and
observability.

### Functional requirements

1.  Send email, SMS, push, and in-app notifications.
2.  Support immediate and scheduled notifications.
3.  Support templates and personalization.
4.  Track delivery lifecycle and provider responses.
5.  Retry transient failures.
6.  Respect user preferences, consent, and opt-outs.
7.  Support bulk campaigns and rate limits.
8.  Provide idempotency to prevent duplicate sends.

### Non-functional requirements

-   High availability and horizontal scalability.
-   Durable acceptance of requests.
-   At-least-once processing with idempotent effects.
-   Low latency for urgent notifications.
-   Isolation between channels and providers.
-   Auditing, monitoring, and operational recovery.
-   Security for personal data and provider credentials.

### High-level architecture

``` text
                +----------------------+
                | Client / Internal API|
                +----------+-----------+
                           |
                           v
                +----------------------+
                | Notification API     |
                | Auth, validation,    |
                | idempotency          |
                +----------+-----------+
                           |
                           v
                +----------------------+
                | Notification DB      |
                | request + status     |
                +----------+-----------+
                           |
                  Outbox / Event Relay
                           |
                           v
                +----------------------+
                | Message Broker       |
                | Kafka / RabbitMQ /   |
                | Cloud Queue          |
                +----------+-----------+
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
       +-----------+ +-----------+ +-----------+
       | Email     | | SMS       | | Push      |
       | Workers   | | Workers   | | Workers   |
       +-----+-----+ +-----+-----+ +-----+-----+
             |             |             |
             v             v             v
       Email Provider  SMS Provider  Push Provider
             |             |             |
             +-------------+-------------+
                           |
                           v
                +----------------------+
                | Status / Webhook     |
                | Consumer             |
                +----------+-----------+
                           |
                           v
                +----------------------+
                | Status, Metrics,     |
                | Audit and Analytics  |
                +----------------------+
```

### Main components

#### 1. Notification API

Responsibilities: - Authenticate and authorize callers. - Validate
recipient, channel, template, and payload. - Check user preferences and
consent. - Accept an idempotency key. - Persist the request. - Return a
notification ID and acceptance status.

Do not synchronously wait for every external provider. Persist and
enqueue work, then process asynchronously.

#### 2. Notification database

A relational database such as PostgreSQL can store notification metadata
and lifecycle status.

Example conceptual schema:

``` sql
CREATE TABLE notifications (
    id UUID PRIMARY KEY,
    idempotency_key VARCHAR(200) UNIQUE,
    recipient_id VARCHAR(200) NOT NULL,
    channel VARCHAR(30) NOT NULL,
    template_id VARCHAR(100),
    payload JSONB NOT NULL,
    status VARCHAR(30) NOT NULL,
    attempt_count INTEGER NOT NULL DEFAULT 0,
    scheduled_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

In a real system, decide whether idempotency keys are unique globally or
scoped by tenant/caller, and retain them for an appropriate period.

#### 3. Message broker

Kafka, RabbitMQ, or a managed queue decouples API traffic from provider
delivery.

-   Kafka is useful for durable event streams, replay, and
    high-throughput partitioned processing.
-   RabbitMQ supports routing patterns and work queues.
-   Managed cloud queues reduce operational overhead.

Choose based on ordering, replay, throughput, routing, latency, and
operational requirements rather than popularity alone.

#### 4. Channel workers

Each channel has dedicated workers: - Email worker. - SMS worker. - Push
worker. - In-app worker.

Workers can scale independently according to queue depth and provider
rate limits.

#### 5. Provider adapters

Hide provider-specific SDKs behind a common interface.

``` python
from typing import Protocol


class NotificationProvider(Protocol):
    def send(self, recipient: str, message: str) -> str:
        """Return a provider message identifier."""
        ...


class EmailProvider:
    def send(self, recipient, message):
        # Call the selected email provider SDK.
        return "email-provider-message-id"


class SmsProvider:
    def send(self, recipient, message):
        # Call the selected SMS provider SDK.
        return "sms-provider-message-id"


class NotificationService:
    def __init__(self, providers):
        self.providers = providers

    def send(self, channel, recipient, message):
        provider = self.providers[channel]
        return provider.send(recipient, message)


service = NotificationService({
    "email": EmailProvider(),
    "sms": SmsProvider(),
})
```

A production adapter should normalize provider errors and results,
enforce timeouts, avoid logging secrets or message contents
unnecessarily, and expose useful metrics.

#### 6. Retry and dead-letter handling

Classify failures:

-   **Transient:** Timeout, temporary provider outage, throttling. Retry
    with exponential backoff and jitter.
-   **Permanent:** Invalid address, unsupported destination, rejected
    request. Mark failed without pointless retries.
-   **Unknown:** Apply a bounded retry policy and alert on repeated
    failures.

After the retry limit, route the message to a dead-letter queue (DLQ)
for inspection and controlled replay.

``` python
import random
import time


def retry_delay(attempt, base=1.0, maximum=60.0):
    exponential = min(maximum, base * (2 ** (attempt - 1)))
    return random.uniform(0, exponential)  # Full jitter


def deliver_with_retry(send, max_attempts=5):
    for attempt in range(1, max_attempts + 1):
        try:
            return send()
        except (TimeoutError, ConnectionError):
            if attempt == max_attempts:
                raise
            time.sleep(retry_delay(attempt))
```

This synchronous example demonstrates the policy only. In a worker
system, schedule delayed retries in the queue or retry store rather than
sleeping and occupying a worker. Also distinguish retryable provider
errors from permanent errors.

#### 7. Idempotency and delivery semantics

Most message brokers and distributed workers provide at-least-once
delivery, not universal exactly-once external side effects. A worker may
send successfully and crash before recording success, causing
redelivery.

Mitigations: - Give every notification a stable ID. - Use a unique
idempotency key for API acceptance. - Track processing attempts and
state transitions. - Use provider idempotency support where available. -
Make status updates conditional and transactional. - Deduplicate
provider webhooks. - Use an outbox pattern to atomically persist the
notification and an event to be published.

Exactly-once delivery to a recipient cannot generally be guaranteed
across arbitrary external providers. Design for duplicate resistance and
transparent status.

#### 8. Transactional outbox

A common failure occurs when the API commits a notification row but
crashes before publishing the broker message, or publishes the message
before the database transaction commits.

The transactional outbox solves this by writing both the notification
and an outbox event in one database transaction. A separate relay
publishes pending outbox events and marks them published. The relay may
publish more than once, so consumers still need idempotency.

#### 9. Scheduling

For scheduled notifications: - Store `scheduled_at` in UTC. - Use a
scheduler to identify due notifications. - Publish due work to the
broker. - Make scheduling claims safe across multiple scheduler
instances. - Define how user time zones and daylight-saving transitions
are handled.

A database polling scheduler may be sufficient initially; a dedicated
workflow or scheduling system may be appropriate at higher scale.

#### 10. Observability

Track: - Accepted notifications per channel. - Queue depth and
oldest-message age. - Delivery success and failure rates. - Provider
latency and throttling. - Retry and DLQ counts. - End-to-end delivery
latency. - Duplicate suppression counts.

Use correlation IDs and structured logs. Avoid exposing recipient PII,
access tokens, or sensitive message payloads in logs.

### Suggested service boundaries

  Service/component           Responsibility
  --------------------------- ---------------------------------------------
  Notification API            Validate, authorize, accept requests
  Preference service          Consent, opt-outs, user channel preferences
  Template service            Render localized templates
  Notification orchestrator   Routing and delivery policy
  Queue/broker                Durable asynchronous work
  Channel workers             Execute channel-specific delivery
  Provider adapters           Integrate external providers
  Status service              Delivery state and callbacks
  Scheduler                   Release scheduled notifications
  Observability               Metrics, logs, traces, alerts

These can begin as modules in a well-structured application and be split
into independently deployed services when scale or team ownership
justifies it. Microservices are not a prerequisite for scalability.

### Example end-to-end flow

1.  An order service requests an order-shipped notification with an
    idempotency key.
2.  The API authenticates the caller and validates the request.
3.  The API checks notification preferences and consent.
4.  The API persists the notification and outbox event in one
    transaction.
5.  The outbox relay publishes a notification event.
6.  A router selects the email channel and enqueues the work.
7.  An email worker loads the template and recipient data.
8.  The provider adapter sends the email with a bounded timeout.
9.  The worker records the provider ID and accepted/sent status.
10. A provider webhook later reports delivery or bounce.
11. The status consumer validates and deduplicates the webhook.
12. Metrics and audit records are updated.

### Important design decisions to discuss in an interview

-   **Ordering:** Is ordering required per recipient, per campaign, or
    not at all?
-   **Priority:** Do security alerts need a separate high-priority
    queue?
-   **Rate limits:** How will provider quotas and tenant-level limits be
    enforced?
-   **Backpressure:** What happens when a provider slows down?
-   **Fallback:** Should a failed provider trigger another provider or
    channel? Avoid duplicate sends and respect consent.
-   **Privacy:** How are PII, message payloads, and provider credentials
    protected?
-   **Retention:** How long are content, delivery metadata, and audit
    events retained?
-   **Multi-tenancy:** How are tenant quotas, isolation, and fair
    scheduling handled?
-   **Cost:** How are SMS and provider costs measured and controlled?

### Strong senior-level interview answer

"I would design the notification platform as an asynchronous,
event-driven system. The API would validate and persist requests with
idempotency, and use a transactional outbox to reliably publish events.
Channel-specific workers would consume from a broker and use provider
adapters behind a common interface. I would implement bounded retries
with exponential backoff and jitter, dead-letter handling, provider rate
limiting, delivery-status webhooks, and preference/consent checks. I
would track queue lag, provider latency, success rates, and end-to-end
delivery time. I would start with clear modular boundaries and split
components into independent services only when scaling or ownership
requirements justify it."

------------------------------------------------------------------------

# Quick Revision Cheat Sheet

  -----------------------------------------------------------------------
  Topic                               Key point
  ----------------------------------- -----------------------------------
  Encapsulation                       Group state and behavior; protect
                                      invariants

  Abstraction                         Expose a stable contract and hide
                                      implementation detail

  Inheritance                         Reuse/specialize through an is-a
                                      relationship

  Composition                         Assemble behavior through
                                      has-a/uses-a relationships

  Polymorphism                        Same operation, different
                                      implementations

  SOLID                               SRP, OCP, LSP, ISP, DIP

  SRP                                 One cohesive responsibility /
                                      primary reason to change

  OCP                                 Extend behavior without repeatedly
                                      changing stable code

  LSP                                 Subtypes honor the base contract

  ISP                                 Small, focused interfaces

  DIP                                 High-level policy depends on
                                      abstractions

  Factory                             Encapsulates object creation

  Singleton                           One shared instance within a
                                      defined scope

  Strategy                            Interchangeable algorithms behind a
                                      common contract

  Repository                          Domain-oriented abstraction over
                                      persistence

  Dependency injection                Supply dependencies from outside

  Notification architecture           API + persistence/outbox + broker +
                                      workers + adapters + status
  -----------------------------------------------------------------------

# Senior-Level Practice Questions

1.  How would you refactor a large service class that violates SRP?
2.  When would composition be better than inheritance in a FastAPI
    application?
3.  How do you enforce Liskov substitutability in a plugin architecture?
4.  When does a Factory become unnecessary abstraction?
5.  Why can a Singleton create testing and concurrency problems?
6.  How would you combine Strategy and Factory patterns for payment
    processing?
7.  What should a repository expose, and what should remain in the
    domain/service layer?
8.  How would you replace a production database repository with a fake
    in unit tests?
9.  How would you make a notification API idempotent?
10. How would you prevent lost events between PostgreSQL and
    Kafka/RabbitMQ?
11. How do you handle provider throttling and poison messages?
12. How would you scale notification workers independently by channel?

# How to Answer at Senior Level

For design-pattern questions, use this structure:

1.  Define the principle or pattern.
2.  Explain the problem it solves.
3.  Show a small Python implementation.
4.  Give a realistic production use case.
5.  Discuss trade-offs and failure modes.
6.  Explain how you would test the design.

For system-design questions, clarify requirements first, describe the
high-level architecture, define data and service boundaries, then
discuss reliability, scaling, security, observability, and operational
trade-offs.