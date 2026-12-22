# Senior Python Developer Interview Guide

## Part 10 --- Testing & Code Quality (Questions 130--137)

Testing and code quality are core senior-engineering responsibilities. A
senior developer should be able to choose the right test level, design
reliable test data, isolate external dependencies, test HTTP APIs,
interpret coverage, and build observability that helps diagnose
production failures.

> **Examples:** Python 3.10+, pytest, FastAPI, and common Python testing
> tools. Pin compatible versions in your project. Examples are
> illustrative; adapt database, authentication, and dependency setup to
> your application.

------------------------------------------------------------------------

## 130. What is unit testing?

Unit testing verifies a small, isolated unit of code---typically a
function, method, or class---against expected behavior. A unit test
should be fast, deterministic, and focused on one behavior.

### Example

Suppose an application calculates an order total:

``` python
from decimal import Decimal

def calculate_total(unit_price: Decimal, quantity: int) -> Decimal:
    if unit_price < 0:
        raise ValueError("Price cannot be negative")
    if quantity < 0:
        raise ValueError("Quantity cannot be negative")

    return unit_price * quantity
```

Tests using pytest:

``` python
from decimal import Decimal
import pytest

from app.pricing import calculate_total


def test_calculate_total():
    result = calculate_total(Decimal("12.50"), 4)

    assert result == Decimal("50.00")


def test_zero_quantity_returns_zero():
    assert calculate_total(Decimal("12.50"), 0) == Decimal("0.00")


@pytest.mark.parametrize(
    ("price", "quantity"),
    [
        (Decimal("-1.00"), 2),
        (Decimal("10.00"), -1),
    ],
)
def test_negative_values_are_rejected(price, quantity):
    with pytest.raises(ValueError):
        calculate_total(price, quantity)
```

### Characteristics of a good unit test

-   **Focused:** Tests one behavior or rule.
-   **Independent:** Does not rely on another test's execution order or
    shared mutable state.
-   **Deterministic:** Same input and controlled environment produce the
    same result.
-   **Fast:** Does not require real networks or external services unless
    the test is intentionally an integration test.
-   **Readable:** The scenario and expected outcome are clear.
-   **Repeatable:** Can run locally and in CI.

### Arrange--Act--Assert (AAA)

1.  **Arrange:** Prepare input and dependencies.
2.  **Act:** Execute the behavior.
3.  **Assert:** Verify the outcome.

``` python
def test_discount_is_applied():
    # Arrange
    price = Decimal("100.00")
    discount = Decimal("0.10")

    # Act
    final_price = price * (Decimal("1") - discount)

    # Assert
    assert final_price == Decimal("90.00")
```

### What should be unit tested?

-   Business rules and calculations.
-   Validation and boundary conditions.
-   State transitions.
-   Error paths and exception behavior.
-   Data transformations.
-   Permission decisions.
-   Pure service functions.

**Interview answer:** "A unit test checks one small unit of behavior in
isolation. I use clear arrange--act--assert tests, cover normal and
boundary cases, and replace slow external dependencies with fakes or
mocks when the purpose is to test the unit itself."

------------------------------------------------------------------------

## 131. Unit testing vs integration testing?

Both are important, but they verify different boundaries.

### Unit testing

Tests a component in isolation. Dependencies such as repositories,
message brokers, and HTTP clients may be replaced with fakes or mocks.

Example: test that a pricing service applies a discount correctly
without connecting to a database.

### Integration testing

Tests whether multiple components work together across a real boundary.
Examples include: - API + database. - ORM + database constraints. -
Service + Redis. - API + authentication middleware. - Application +
message broker.

### Comparison

  -----------------------------------------------------------------------
  Area                    Unit test               Integration test
  ----------------------- ----------------------- -----------------------
  Scope                   Small function/class    Multiple components

  Dependencies            Often faked or mocked   Real dependency or
                                                  realistic test instance

  Speed                   Usually very fast       Usually slower

  Failure localization    Usually straightforward May involve several
                                                  layers

  Main goal               Verify local logic      Verify component
                                                  interactions and
                                                  contracts

  Example                 Validate a price        Create an order and
                          calculation             verify it persisted in
                                                  PostgreSQL
  -----------------------------------------------------------------------

### Unit test example

``` python
def calculate_tax(amount: float, rate: float) -> float:
    return amount * rate


def test_calculate_tax():
    assert calculate_tax(100, 0.18) == 18
```

### Integration test example with a database

The exact fixture depends on your test database setup. A simplified test
using a configured SQLAlchemy test session:

``` python
def test_create_user_persists_to_database(db_session):
    user = User(email="asha@example.com", name="Asha")
    db_session.add(user)
    db_session.commit()

    saved = db_session.query(User).filter_by(
        email="asha@example.com"
    ).one()

    assert saved.name == "Asha"
```

Here `db_session` should be a fixture connected to an isolated test
database or transaction that is rolled back/cleaned after the test.

### What about end-to-end tests?

End-to-end (E2E) tests exercise a complete user workflow through the
system boundary, often including browser/UI, API, and database. They
provide high confidence in critical flows but are slower and more
operationally complex.

### The testing pyramid

A practical strategy has: - Many fast unit tests. - A smaller number of
integration tests. - A focused set of E2E tests for critical user
journeys.

Do not use the pyramid as a rigid rule. The right balance depends on
system architecture and risk.

**Senior-level point:** Avoid mocking every internal collaborator in an
integration test. If the purpose is to verify a real interaction, use
the real database or service in a controlled test environment.

------------------------------------------------------------------------

## 132. What is Pytest?

pytest is a Python testing framework. It provides simple `assert`
statements, automatic test discovery, fixtures, parametrization,
markers, plugins, and useful failure reports.

### Install and run

``` bash
pip install pytest
pytest
pytest -v
pytest tests/test_pricing.py
pytest -k "discount"
pytest -x
pytest --maxfail=2
```

-   `-v`: verbose test names.
-   `-k`: select tests by expression.
-   `-x`: stop after first failure.
-   `--maxfail`: stop after a configured number of failures.

### Test discovery conventions

By default, pytest commonly discovers: - Files named `test_*.py` or
`*_test.py`. - Functions named `test_*`. - Classes named `Test*`
(without a custom `__init__`).

### Assertions

``` python
def divide(a: float, b: float) -> float:
    return a / b


def test_divide():
    assert divide(10, 2) == 5
```

pytest rewrites assertions to show useful intermediate values when a
test fails.

### Exception testing

``` python
import pytest

def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(10, 0)
```

You can inspect the exception:

``` python
def test_invalid_email_message():
    with pytest.raises(ValueError, match="invalid email"):
        validate_email("not-an-email")
```

### Parametrization

Run one test function with multiple input/output combinations:

``` python
import pytest

@pytest.mark.parametrize(
    ("input_value", "expected"),
    [
        ("hello", "HELLO"),
        ("Python", "PYTHON"),
        ("", ""),
    ],
)
def test_uppercase(input_value, expected):
    assert input_value.upper() == expected
```

### Markers

``` python
import pytest

@pytest.mark.integration
def test_database_connection():
    ...

@pytest.mark.slow
def test_large_import():
    ...
```

Register custom markers in `pytest.ini` to avoid unknown-marker
warnings:

``` ini
[pytest]
testpaths = tests
python_files = test_*.py
addopts = -ra
markers =
    integration: tests requiring external services
    slow: long-running tests
```

Run only integration tests:

``` bash
pytest -m integration
```

### Useful plugins

-   `pytest-cov`: coverage reporting.
-   `pytest-mock`: convenient mock fixture.
-   `pytest-asyncio`: async test support.
-   `pytest-xdist`: parallel test execution.
-   `pytest-timeout`: guard against hanging tests.
-   `factory-boy`: test object factories.
-   `freezegun`: control date/time in tests.

**Interview answer:** "pytest is my default Python test runner because
it has concise assertions, fixtures, parametrization, markers, and a
large plugin ecosystem. I use it for unit, integration, and API tests,
with test configuration and CI commands kept consistent."

------------------------------------------------------------------------

## 133. What are fixtures in pytest?

A fixture prepares and provides reusable test dependencies. It can
create test data, open a database session, start a test client,
configure a mock, or clean up resources.

Fixtures are requested by naming them as test-function parameters.
pytest resolves the dependency and runs teardown code after the test or
fixture scope completes.

### Basic fixture

``` python
import pytest

@pytest.fixture
def sample_user():
    return {
        "id": 1,
        "name": "Asha",
        "email": "asha@example.com",
    }


def test_user_email(sample_user):
    assert sample_user["email"] == "asha@example.com"
```

### Fixture scopes

  Scope                  Lifetime
  ---------------------- ------------------------
  `function` (default)   Once per test function
  `class`                Once per test class
  `module`               Once per test module
  `package`              Once per package
  `session`              Once per test session

Use the narrowest scope that is practical. A shared mutable fixture can
cause test-order dependencies.

### Setup and teardown with `yield`

``` python
import pytest

@pytest.fixture
def temporary_resource():
    resource = create_resource()

    yield resource  # Test runs while resource is available.

    resource.close()  # Teardown runs after the test.
```

If setup fails before `yield`, code after `yield` is not run for that
fixture; use context managers or `try/finally` when setup itself needs
careful cleanup.

### Fixture dependency

``` python
@pytest.fixture
def test_user():
    return User(email="asha@example.com")


@pytest.fixture
def authenticated_user(test_user):
    return create_authenticated_context(test_user)


def test_profile_access(authenticated_user):
    assert authenticated_user.user.email == "asha@example.com"
```

### Autouse fixture

``` python
@pytest.fixture(autouse=True)
def reset_feature_flags():
    clear_feature_flags()
    yield
    clear_feature_flags()
```

An `autouse=True` fixture runs automatically for tests in its scope. Use
it sparingly because hidden setup can make tests harder to understand.

### Example: FastAPI TestClient fixture

``` python
import pytest
from fastapi.testclient import TestClient
from app.main import app

@pytest.fixture
def client():
    with TestClient(app) as test_client:
        yield test_client


def test_health_endpoint(client):
    response = client.get("/health")

    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

Using the client as a context manager ensures application lifespan
startup/shutdown is handled by the test client.

### `conftest.py`

Put fixtures shared across test modules in `conftest.py`:

``` text
project/
  app/
  tests/
    conftest.py
    test_users.py
    test_orders.py
```

pytest discovers fixtures in applicable `conftest.py` files without
importing them in every test.

**Senior-level guidance:** Use fixtures to manage lifecycle and shared
setup, not to hide the behavior under test. Prefer factory fixtures when
each test needs different data, and isolate database state between
tests.

------------------------------------------------------------------------

## 134. What is mocking?

Mocking replaces a dependency with a controlled test double so a test
can focus on the behavior of the component under test. It is useful when
a dependency is slow, unreliable, expensive, or outside the unit's
responsibility.

### Example: mock an external payment provider

Production code:

``` python
class PaymentService:
    def __init__(self, payment_gateway):
        self.payment_gateway = payment_gateway

    def charge(self, customer_id: str, amount: int):
        if amount <= 0:
            raise ValueError("Amount must be positive")

        return self.payment_gateway.charge(
            customer_id=customer_id,
            amount=amount,
        )
```

Test with `unittest.mock`:

``` python
from unittest.mock import Mock

def test_payment_service_calls_gateway():
    gateway = Mock()
    gateway.charge.return_value = {"payment_id": "pay-123"}

    service = PaymentService(gateway)
    result = service.charge("customer-1", 5000)

    assert result == {"payment_id": "pay-123"}
    gateway.charge.assert_called_once_with(
        customer_id="customer-1",
        amount=5000,
    )
```

### Mock exceptions

``` python
from unittest.mock import Mock

def test_payment_gateway_failure():
    gateway = Mock()
    gateway.charge.side_effect = TimeoutError("provider timeout")

    service = PaymentService(gateway)

    with pytest.raises(TimeoutError):
        service.charge("customer-1", 5000)
```

### Patch an imported dependency

Suppose `app/orders.py` imports `send_email`:

``` python
# app/orders.py
from app.email import send_email

def confirm_order(order):
    send_email(order.customer_email, "Order confirmed")
    return {"status": "confirmed"}
```

Patch the name where the code under test looks it up:

``` python
from unittest.mock import patch
from app.orders import confirm_order

def test_confirm_order_sends_email():
    order = SimpleNamespace(customer_email="asha@example.com")

    with patch("app.orders.send_email") as mocked_send:
        result = confirm_order(order)

    assert result == {"status": "confirmed"}
    mocked_send.assert_called_once_with(
        "asha@example.com",
        "Order confirmed",
    )
```

**Critical rule:** Patch the symbol in the namespace where it is used
(`app.orders.send_email`), not necessarily the module where it was
originally defined (`app.email.send_email`).

### `MagicMock`, `Mock`, and `patch`

-   `Mock`: general-purpose mock object.
-   `MagicMock`: also implements many Python magic methods, such as
    iteration and context-manager behavior.
-   `patch`: temporarily replaces a named object during a test.
-   `patch.object`: temporarily replaces an attribute on an object.
-   `autospec=True` / `spec_set`: constrain mocks to a real object's
    interface, catching some incorrect calls.

Example:

``` python
from unittest.mock import create_autospec

class UserRepository:
    def get_by_id(self, user_id: int):
        ...

repository = create_autospec(UserRepository, instance=True)
repository.get_by_id.return_value = {"id": 1}

assert repository.get_by_id(1) == {"id": 1}
```

### Mock vs fake vs stub

-   **Mock:** Often verifies interactions (was a method called with the
    expected arguments?).
-   **Stub:** Returns predetermined values.
-   **Fake:** A lightweight working implementation, such as an in-memory
    repository.

### When not to mock

-   Do not mock every internal method; tests can become coupled to
    implementation details.
-   Do not mock the database in a test whose purpose is to verify SQL,
    constraints, or ORM behavior.
-   Do not mock a simple deterministic function without a reason.
-   Prefer dependency injection over patching deep module globals.

**Senior-level point:** Mock external boundaries, not the behavior you
are trying to prove. Keep a smaller number of integration tests to
verify that real components work together.

------------------------------------------------------------------------

## 135. How do you test FastAPI endpoints?

FastAPI provides `TestClient`, built on Starlette's test client, for
synchronous tests. It lets tests call application routes without
starting a real network server.

### Basic endpoint test

Application:

``` python
# app/main.py
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()

class ItemCreate(BaseModel):
    name: str = Field(min_length=2)
    price: float = Field(gt=0)

@app.post("/items", status_code=201)
def create_item(item: ItemCreate):
    return {"id": 1, **item.model_dump()}

@app.get("/health")
def health():
    return {"status": "ok"}
```

Test:

``` python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_health():
    response = client.get("/health")

    assert response.status_code == 200
    assert response.json() == {"status": "ok"}


def test_create_item():
    response = client.post(
        "/items",
        json={"name": "Keyboard", "price": 49.99},
    )

    assert response.status_code == 201
    assert response.json()["name"] == "Keyboard"
```

### Test validation errors

``` python
def test_create_item_rejects_invalid_price():
    response = client.post(
        "/items",
        json={"name": "Keyboard", "price": -1},
    )

    assert response.status_code == 422
```

### Override dependencies

FastAPI exposes `app.dependency_overrides`, which is useful for
substituting a test database session or authenticated user.

Application:

``` python
from fastapi import Depends

def get_current_user():
    # Real implementation validates a token and loads a user.
    ...

@app.get("/me")
def read_me(user=Depends(get_current_user)):
    return {"id": user.id, "email": user.email}
```

Test:

``` python
from types import SimpleNamespace
from fastapi.testclient import TestClient
from app.main import app, get_current_user

def fake_current_user():
    return SimpleNamespace(id=7, email="test@example.com")

def test_me_endpoint():
    app.dependency_overrides[get_current_user] = fake_current_user

    try:
        with TestClient(app) as test_client:
            response = test_client.get("/me")

        assert response.status_code == 200
        assert response.json() == {
            "id": 7,
            "email": "test@example.com",
        }
    finally:
        app.dependency_overrides.clear()
```

In a larger test suite, use a fixture to install and reliably restore
dependency overrides. Do not allow overrides to leak between tests.

### Test database dependency override

``` python
@pytest.fixture
def client(test_db_session):
    def override_get_db():
        yield test_db_session

    app.dependency_overrides[get_db] = override_get_db

    try:
        with TestClient(app) as test_client:
            yield test_client
    finally:
        app.dependency_overrides.pop(get_db, None)
```

`test_db_session` should be configured to use an isolated test
database/transaction. Ensure each test receives clean state.

### Test authentication and permissions

``` python
def test_private_endpoint_requires_authentication(client):
    response = client.get("/private")

    assert response.status_code == 401


def test_admin_endpoint_forbidden_for_regular_user(client, user_token):
    response = client.delete(
        "/admin/users/10",
        headers={"Authorization": f"Bearer {user_token}"},
    )

    assert response.status_code == 403
```

The exact status code depends on the application's authentication
implementation and security scheme. Assert the contract your API has
chosen.

### Async endpoint tests

For tests that need to await async functions directly or use async
clients, use `httpx.AsyncClient` with `ASGITransport` and an async test
plugin such as `pytest-asyncio`.

``` python
import pytest
from httpx import ASGITransport, AsyncClient
from app.main import app

@pytest.mark.asyncio
async def test_health_async():
    transport = ASGITransport(app=app)

    async with AsyncClient(
        transport=transport,
        base_url="http://test",
    ) as client:
        response = await client.get("/health")

    assert response.status_code == 200
```

Depending on your setup, manage application lifespan explicitly for
async tests; `ASGITransport` does not necessarily run lifespan events by
itself. Use a lifespan manager when the app requires startup resources.

### What should API tests cover?

-   Success response and response schema.
-   Missing/invalid input and validation status.
-   Authentication and authorization.
-   Not-found and conflict cases.
-   Database persistence and transaction behavior.
-   Pagination, filtering, and sorting.
-   Dependency failures and external-service timeouts.
-   Rate limiting and idempotency for critical endpoints.
-   Regression cases for previously fixed bugs.

**Senior-level guidance:** Test the public API contract, not FastAPI
internals. Use dependency overrides for infrastructure boundaries, real
test databases for persistence behavior, and a small number of full
integration tests.

------------------------------------------------------------------------

## 136. What is code coverage?

Code coverage measures how much of the code is executed by a test suite.
It is a useful signal, but it does not prove that the code is correct or
that assertions are meaningful.

### Types of coverage

-   **Statement/line coverage:** Percentage of executable lines run.
-   **Branch coverage:** Whether possible decision outcomes (for
    example, both sides of an `if`) were exercised.
-   **Function coverage:** Whether functions were called.
-   **Condition coverage:** Whether individual Boolean conditions were
    evaluated as true and false; tooling support varies.

### Example

``` python
def classify_age(age: int) -> str:
    if age < 0:
        return "invalid"
    if age < 18:
        return "minor"
    return "adult"
```

A test that only calls `classify_age(25)` executes only the adult path.
Line coverage may look reasonable, but negative and minor cases are not
tested. Branch coverage helps reveal missing decision paths.

### Measure coverage with pytest-cov

Install:

``` bash
pip install pytest pytest-cov
```

Run:

``` bash
pytest --cov=app --cov-report=term-missing
pytest --cov=app --cov-branch --cov-report=html
```

This generates: - Terminal coverage summary. - Missing-line details. -
HTML report under `htmlcov/` when requested.

Example `pyproject.toml` configuration:

``` toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-ra"

[tool.coverage.run]
branch = true
source = ["app"]
omit = [
    "*/migrations/*",
    "*/tests/*",
]

[tool.coverage.report]
show_missing = true
skip_covered = true
fail_under = 85
```

Then run:

``` bash
pytest --cov --cov-report=term-missing
```

### What is a good coverage percentage?

There is no universal target. Some teams set a threshold (for example,
80--90%) to prevent coverage from falling, but the right target depends
on risk and codebase maturity.

Prioritize meaningful tests for: - Financial calculations and business
invariants. - Authentication and authorization. - Data mutation and
transaction boundaries. - Error handling and retry logic. - High-impact
customer workflows.

### Why 100% coverage is not enough

A line can execute without its result being checked. Tests may assert
only that no exception occurred, or they may mock away the behavior that
matters. Coverage cannot prove: - Assertions are correct. - All
meaningful input combinations were tested. - Concurrency behavior is
safe. - Integration contracts work. - Production data behaves as
expected.

**Interview answer:** "Coverage tells me which code paths were executed,
not whether the tests are good. I use line and branch coverage to find
gaps, but prioritize assertions around business rules, security, failure
cases, and integration boundaries."

------------------------------------------------------------------------

## 137. How do you implement logging and error monitoring?

Logging records structured events that help explain what happened. Error
monitoring aggregates exceptions and alerts engineers to new or
recurring failures. Metrics and distributed traces add performance and
cross-service context.

### Logging levels

  Level      Typical use
  ---------- --------------------------------------------------------
  DEBUG      Detailed diagnostics, usually disabled in production
  INFO       Normal application lifecycle/business events
  WARNING    Unexpected but recoverable condition
  ERROR      Operation failed and needs investigation
  CRITICAL   Severe failure that may require immediate intervention

### Basic Python logging

``` python
import logging

logger = logging.getLogger(__name__)

def create_order(order_id: int):
    logger.info(
        "Creating order",
        extra={"order_id": order_id},
    )

    try:
        # Business operation
        ...
    except ValueError:
        logger.exception(
            "Order creation failed",
            extra={"order_id": order_id},
        )
        raise
```

`logger.exception()` should be called inside an exception handler; it
includes exception information in the log record.

### Configure logging centrally

``` python
import logging
import logging.config

LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "standard": {
            "format": (
                "%(asctime)s %(levelname)s %(name)s "
                "%(message)s"
            ),
        },
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "formatter": "standard",
        },
    },
    "root": {
        "handlers": ["console"],
        "level": "INFO",    },
}

logging.config.dictConfig(LOGGING)
```

In production, structured JSON logs are often easier for log platforms
to index. Libraries such as `structlog` can help produce consistent
event fields.

### Correlation/request IDs

A request ID links logs from different layers of one request.

``` python
import logging
import uuid
from fastapi import FastAPI, Request

app = FastAPI()
logger = logging.getLogger(__name__)

@app.middleware("http")
async def request_context(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID") or str(uuid.uuid4())
    request.state.request_id = request_id

    response = await call_next(request)
    response.headers["X-Request-ID"] = request_id

    logger.info(
        "HTTP request completed",
        extra={
            "request_id": request_id,
            "method": request.method,
            "path": request.url.path,
            "status_code": response.status_code,
        },
    )
    return response
```

For a production system, use context variables or a logging integration
to propagate the request ID into logs emitted by deeper service layers.
Validate or generate incoming IDs; do not blindly trust arbitrary client
values as security identities.

### Error monitoring

Common options include Sentry and managed APM/error-monitoring
platforms. A monitoring SDK can capture unhandled exceptions, stack
traces, release versions, environment, and request context.

Illustrative Sentry setup:

``` python
import os
import sentry_sdk

sentry_sdk.init(
    dsn=os.environ.get("SENTRY_DSN"),
    environment=os.environ.get("APP_ENV", "development"),
    traces_sample_rate=0.1,
    send_default_pii=False,
)
```

Choose sampling based on traffic and cost. Configure data scrubbing and
verify what request data the SDK captures. Do not send passwords, access
tokens, payment data, or sensitive personal information.

### Metrics

Metrics provide aggregate measurements over time. Useful backend metrics
include: - Request count by route/status. - Latency histograms
(p50/p95/p99). - Error rate. - Database query duration and connection
pool utilization. - Cache hit/miss ratio. - Queue depth and job
retry/failure count. - CPU and memory utilization.

Use Prometheus-compatible instrumentation or a managed metrics platform.
Avoid high-cardinality labels such as user IDs, email addresses, request
IDs, or raw URLs with arbitrary path parameters.

### Distributed tracing

Tracing follows a request across services and dependencies.
OpenTelemetry is a common instrumentation standard.

A trace can show: - API request duration. - Database spans. - Outbound
HTTP calls. - Queue publish/consume spans. - Which downstream dependency
contributed most to latency.

### Production monitoring workflow

1.  Emit structured logs with timestamp, severity, service, environment,
    request ID, and relevant non-sensitive identifiers.
2.  Capture unhandled exceptions in an error-monitoring service.
3.  Publish RED metrics: request rate, error rate, and duration.
4.  Add distributed tracing for cross-service flows.
5.  Define alerts around user impact and service-level objectives
    (SLOs), not every isolated warning.
6.  Include deployment/release version in telemetry.
7.  Create dashboards and runbooks for common incidents.
8.  Review noisy alerts and tune thresholds.

### Logging and monitoring security

-   Never log passwords, tokens, secrets, full payment data, or
    unnecessary personal data.
-   Sanitize untrusted values to avoid log injection.
-   Apply access controls and retention policies to logs.
-   Ensure telemetry export is encrypted and authenticated.
-   Sample high-volume traces carefully without losing critical error
    visibility.

**Senior-level answer:** "I use structured logs for event context,
metrics for service health and SLOs, traces for cross-service latency,
and an error-monitoring platform for exception aggregation. I propagate
correlation IDs, include release/environment metadata, redact sensitive
data, and alert on user-impacting symptoms such as elevated p95 latency
or error rate."

------------------------------------------------------------------------

# Testing strategy for a senior Python backend

A practical test suite combines several levels:

  -----------------------------------------------------------------------
  Test level              What it verifies        Example
  ----------------------- ----------------------- -----------------------
  Unit                    Business logic in       Price, permission, and
                          isolation               state-transition rules

  Integration             Real component          SQLAlchemy repository
                          interaction             with PostgreSQL

  API/contract            HTTP behavior and       FastAPI status codes,
                          schemas                 validation, auth

  End-to-end              Complete user journey   Create order → pay →
                                                  view order

  Performance             Latency and throughput  Load test a
                          under load              high-traffic list
                                                  endpoint

  Security                Access boundaries and   Tenant isolation, auth,
                          abuse cases             rate limits
  -----------------------------------------------------------------------

## Example project test layout

``` text
project/
  app/
    api/
    services/
    repositories/
    models/
  tests/
    unit/
      test_pricing.py
      test_permissions.py
    integration/
      test_order_repository.py
      test_transactions.py
    api/
      test_auth_endpoints.py
      test_order_endpoints.py
    conftest.py
  pyproject.toml
```

## CI quality gates

A typical pull-request pipeline can run:

``` bash
ruff check .
ruff format --check .
mypy app
pytest -q
pytest --cov=app --cov-branch --cov-report=term-missing
```

Other useful checks: - Dependency and vulnerability scanning. - Secret
scanning. - Migration checks. - API schema compatibility checks. -
Container/image scanning. - Integration tests using ephemeral
services. - Build and deployment smoke tests.

Tools should be selected to match the project. For example, Ruff can
handle linting and formatting; mypy or Pyright can provide static type
checking. Static analysis complements tests but does not replace them.

# Senior-level interview checklist

Be ready to explain:

1.  Unit vs integration vs E2E testing and when to use each.
2.  pytest discovery, assertions, parametrization, markers, and
    fixtures.
3.  Fixture scope, setup/teardown, and test isolation.
4.  Mock vs stub vs fake, and where to patch dependencies.
5.  FastAPI TestClient, dependency overrides, async tests, and lifespan.
6.  Testing authentication, authorization, validation, and database
    behavior.
7.  Line vs branch coverage and why coverage is not correctness.
8.  Structured logging, correlation IDs, metrics, tracing, and error
    monitoring.
9.  How to prevent flaky tests and isolate shared state.
10. How tests and quality gates fit into CI/CD.

## Suggested hands-on practice

For a FastAPI order service: - Unit-test pricing, discounts, inventory
rules, and permissions. - Integration-test repositories and transactions
against a real test PostgreSQL instance. - API-test
create/list/get/cancel order endpoints. - Override authentication and
database dependencies in tests. - Mock payment/email providers in unit
tests; use a sandbox or contract tests for provider integration. - Test
duplicate requests and retry behavior. - Measure branch coverage for
business-critical modules. - Add structured logs and request IDs. -
Capture exceptions and instrument request latency. - Run lint,
formatting, type checks, tests, and coverage in CI.

This demonstrates that you can build software that is not only
functional, but also testable, maintainable, diagnosable, and safe to
change.