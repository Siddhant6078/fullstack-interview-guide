# Senior Python Developer Interview Guide

## Part 7 --- FastAPI Interview Questions (Questions 91--105)

FastAPI is a high-priority framework for modern Python backend and
full-stack roles. This guide focuses on how to explain the framework in
interviews and how to build production-oriented APIs with validation,
authentication, persistence, background work, and performance in mind.

> **Version note:** Examples use common FastAPI, Pydantic v2, SQLAlchemy
> 2.x, and Python 3.10+ conventions. Pin compatible dependency versions
> in a real project and consult the documentation for version-specific
> changes.

------------------------------------------------------------------------

## 91. What is FastAPI?

FastAPI is a modern Python web framework for building HTTP APIs. It is
built on **Starlette** for the ASGI web layer and uses **Pydantic** for
data parsing and validation. It uses Python type hints to define request
parameters, request bodies, dependencies, and response schemas.

### Main features

1.  **Type-driven validation:** Function annotations and Pydantic models
    describe accepted input.
2.  **Automatic API documentation:** OpenAPI schema, Swagger UI, and
    ReDoc are generated from route definitions.
3.  **ASGI support:** Supports asynchronous request handling and works
    with ASGI servers such as Uvicorn.
4.  **Dependency injection:** Reusable dependencies for database
    sessions, authentication, authorization, and configuration.
5.  **Serialization and response models:** Response models validate and
    serialize output, and can prevent accidental exposure of internal
    fields.
6.  **Standards-based security:** Utilities support OAuth2 flows, bearer
    tokens, API keys, and HTTP authentication schemes.

### Example

``` python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI(title="Inventory API", version="1.0.0")


class ProductCreate(BaseModel):
    name: str = Field(min_length=2, max_length=100)
    price: float = Field(gt=0)
    quantity: int = Field(ge=0)


class ProductResponse(BaseModel):
    id: int
    name: str
    price: float


@app.post("/products", response_model=ProductResponse, status_code=201)
async def create_product(product: ProductCreate):
    # A real implementation would persist the product.
    return {
        "id": 101,
        "name": product.name,
        "price": product.price,
    }


@app.get("/health")
async def health():
    return {"status": "ok"}
```

Run locally:

``` bash
uvicorn main:app --reload
```

-   Swagger UI: `/docs`
-   ReDoc: `/redoc`
-   OpenAPI schema: `/openapi.json`

### How to explain it in an interview

"I use FastAPI to build typed, validated HTTP APIs. Pydantic validates
incoming and outgoing data, Starlette provides the ASGI request/response
layer, and dependency injection helps keep infrastructure concerns such
as database sessions and authentication separate from endpoint logic.
The generated OpenAPI schema also makes API contracts easier to share
with frontend and integration teams."

**Important distinction:** FastAPI is not automatically faster than
every alternative in every workload. Database queries, network calls,
serialization, CPU work, and deployment configuration often dominate
total latency.

------------------------------------------------------------------------

## 92. FastAPI vs Flask vs Django

These frameworks solve overlapping but different problems.

  ------------------------------------------------------------------------
  Area              FastAPI           Flask              Django
  ----------------- ----------------- ------------------ -----------------
  Primary focus     Typed APIs and    Lightweight,       Full-featured web
                    async-capable     flexible web apps  applications
                    services          and APIs           

  Core style        ASGI-oriented     Traditionally      Traditionally
                                      WSGI; async        WSGI; supports
                                      support has        ASGI deployment
                                      limitations and    
                                      differs from       
                                      ASGI-native        
                                      frameworks         

  Validation        Pydantic          Usually extensions Forms,
                    integration       or manual          serializers via
                                      validation         Django REST
                                                         Framework

  API docs          OpenAPI generated Usually            Usually Django
                    automatically     extension/manual   REST Framework
                                                         plus schema
                                                         tooling

  ORM               No built-in ORM   No built-in ORM    Built-in Django
                                                         ORM

  Admin UI          No built-in admin No built-in admin  Built-in admin

  Async             Native async      Async views        Async views and
                    endpoint support  supported, but     ASGI support;
                                      traditional WSGI   some ORM
                                      lifecycle limits   operations remain
                                      concurrency        sync-oriented
                                      benefits           depending on
                                                         version

  Structure         Minimal framework Minimal and        Batteries
                    plus explicit     flexible           included
                    components                           

  Good fit          Microservices,    Small services,    Content-heavy
                    API backends,     custom web apps,   apps, admin
                    typed services    simple APIs        workflows,
                                                         monolithic
                                                         business apps
  ------------------------------------------------------------------------

### When would you choose each?

-   **FastAPI:** A service needs clear API contracts, validation,
    OpenAPI docs, async I/O, and dependency injection.
-   **Flask:** A small service needs a minimal framework, or an existing
    Flask ecosystem is already established.
-   **Django:** The product needs authentication, ORM, admin,
    migrations, templates, and a cohesive full-stack framework.

### Example comparison

FastAPI route:

``` python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class UserInput(BaseModel):
    email: str

@app.post("/users")
async def create_user(user: UserInput):
    return {"email": user.email}
```

Flask route:

``` python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.post("/users")
def create_user():
    data = request.get_json()
    if not data or not isinstance(data.get("email"), str):
        return jsonify({"error": "email is required"}), 400
    return jsonify({"email": data["email"]}), 201
```

Django REST Framework route:

``` python
# serializers.py
from rest_framework import serializers

class UserSerializer(serializers.Serializer):
    email = serializers.EmailField()

# views.py
from rest_framework.decorators import api_view
from rest_framework.response import Response
from rest_framework import status
from .serializers import UserSerializer

@api_view(["POST"])
def create_user(request):
    serializer = UserSerializer(data=request.data)
    serializer.is_valid(raise_exception=True)
    return Response(serializer.validated_data, status=status.HTTP_201_CREATED)
```

**Interview tip:** Avoid saying one framework is universally best or
that async automatically makes an application faster. Explain the
project requirements and operational ecosystem behind your choice.

------------------------------------------------------------------------

## 93. What are Pydantic models?

Pydantic models define data schemas using Python type annotations. They
parse input into Python types, validate constraints, and provide
serialization methods. FastAPI uses them extensively for request bodies,
response models, and settings.

### Basic model

``` python
from pydantic import BaseModel, EmailStr, Field

class UserCreate(BaseModel):
    name: str = Field(min_length=2, max_length=80)
    email: EmailStr
    age: int = Field(ge=18, le=120)


user = UserCreate(
    name="Asha",
    email="asha@example.com",
    age=28,
)

print(user.name)
print(user.model_dump())
print(user.model_dump_json())
```

Invalid values raise a Pydantic `ValidationError`.

### Separate create, update, and response models

Avoid using one model for every operation. A create schema may accept a
password, while a response schema must never return it.

``` python
from pydantic import BaseModel, EmailStr, Field

class UserCreate(BaseModel):
    name: str
    email: EmailStr
    password: str = Field(min_length=12)

class UserUpdate(BaseModel):
    name: str | None = None

class UserRead(BaseModel):
    id: int
    name: str
    email: EmailStr
```

### Nested models

``` python
class Address(BaseModel):
    city: str
    country: str

class CustomerCreate(BaseModel):
    name: str
    address: Address
```

### Custom validation with Pydantic v2

``` python
from pydantic import BaseModel, field_validator

class Registration(BaseModel):
    username: str

    @field_validator("username")
    @classmethod
    def username_must_be_trimmed(cls, value: str) -> str:
        normalized = value.strip()
        if len(normalized) < 3:
            raise ValueError("username must contain at least 3 characters")
        return normalized
```

### Why use `response_model`?

``` python
@app.get("/users/{user_id}", response_model=UserRead)
async def get_user(user_id: int):
    # Internal data may contain password_hash, but the public schema does not.
    return {
        "id": user_id,
        "name": "Asha",
        "email": "asha@example.com",
        "password_hash": "never-return-this",
    }
```

The response model defines the public response contract and filters
fields not included in the schema.

**Interview points:**

-   Pydantic validates/parses data at application boundaries; it is not
    a replacement for database constraints.
-   Use `model_dump(exclude_unset=True)` for PATCH-style updates so
    omitted fields are distinguishable from explicit `null`.
-   Use `model_validate()` when validating an existing Python
    object/dictionary.
-   Do not expose secrets in response models or logs.

------------------------------------------------------------------------

## 94. What is dependency injection in FastAPI?

Dependency injection (DI) means a component receives the services it
needs instead of constructing them internally. FastAPI's `Depends`
resolves dependencies and can manage reusable logic, including nested
dependencies and request-scoped resources.

### Simple dependency

``` python
from fastapi import Depends, FastAPI

app = FastAPI()

def get_page_size(limit: int = 20):
    return min(max(limit, 1), 100)

@app.get("/items")
async def list_items(page_size: int = Depends(get_page_size)):
    return {"page_size": page_size}
```

### Database session dependency

``` python
from collections.abc import Generator
from sqlalchemy.orm import Session

def get_db() -> Generator[Session, None, None]:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

Use it in an endpoint:

``` python
from fastapi import Depends
from sqlalchemy.orm import Session

@app.get("/users/{user_id}")
def get_user(user_id: int, db: Session = Depends(get_db)):
    return db.get(User, user_id)
```

The `yield` dependency allows setup before yielding and cleanup after
the request's dependency scope completes.

### Authentication dependency

``` python
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/token")

def get_current_user(token: str = Depends(oauth2_scheme)):
    user = verify_access_token_and_load_user(token)
    if user is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication credentials",
            headers={"WWW-Authenticate": "Bearer"},
        )
    return user

@app.get("/me")
async def read_me(current_user = Depends(get_current_user)):
    return {"id": current_user.id, "email": current_user.email}
```

`verify_access_token_and_load_user` is an application function you
implement; it is not provided automatically by FastAPI.

### Why DI matters

-   Reuse database, auth, configuration, and service dependencies.
-   Keep endpoint code focused on HTTP orchestration.
-   Substitute dependencies in tests.
-   Manage resource cleanup.
-   Compose dependencies (for example, current user → permissions →
    endpoint).

### Testing dependency overrides

``` python
def fake_current_user():
    return {"id": 1, "role": "admin"}

app.dependency_overrides[get_current_user] = fake_current_user

# Run tests against the app, then clean up:
app.dependency_overrides.clear()
```

**Senior-level consideration:** Dependencies should have clear
lifetimes. Do not create a global database session shared across
requests. Use a session per request or unit of work, and use application
lifespan for long-lived shared resources such as connection pools.

------------------------------------------------------------------------

## 95. What is middleware?

Middleware is a component that wraps request/response processing. It can
run code before a request reaches the route and after the route produces
a response.

### Common use cases

-   Request IDs and correlation IDs.
-   Access logging and latency metrics.
-   CORS handling.
-   Security headers.
-   Authentication at a broad boundary (fine-grained authorization is
    usually better at dependencies/service level).
-   Request/response transformations.

### HTTP middleware example

``` python
import time
import uuid
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware("http")
async def add_request_context(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
    start = time.perf_counter()

    response = await call_next(request)

    duration_ms = (time.perf_counter() - start) * 1000
    response.headers["X-Request-ID"] = request_id
    response.headers["X-Process-Time-Ms"] = f"{duration_ms:.2f}"
    return response
```

### CORS middleware

``` python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE"],
    allow_headers=["Authorization", "Content-Type", "X-Request-ID"],
)
```

Do not use `allow_origins=["*"]` with credentials. Restrict origins,
methods, and headers to what the application actually needs.

### Middleware vs dependency

  -----------------------------------------------------------------------
  Middleware                          Dependency
  ----------------------------------- -----------------------------------
  Applies broadly to requests         Attached to selected routes or
                                      routers

  Good for request-wide concerns      Good for typed, reusable
                                      application requirements

  Usually works at HTTP boundary      Can provide values to endpoint
                                      parameters

  Not ideal for resource-specific     Good for current-user and
  authorization                       permission checks
  -----------------------------------------------------------------------

**Caution:** Middleware ordering matters. Exceptions, streaming
responses, and background tasks can affect when middleware code runs.
Avoid logging credentials, authorization headers, or sensitive request
bodies.

------------------------------------------------------------------------

## 96. How does FastAPI handle async requests?

FastAPI is built on the ASGI ecosystem. An ASGI server (for example,
Uvicorn) receives the connection and invokes the application using the
ASGI protocol. The event loop schedules coroutines and switches between
them when they await non-blocking operations.

### Example: concurrent I/O

``` python
import asyncio
import httpx
from fastapi import FastAPI

app = FastAPI()

async def fetch_status(client: httpx.AsyncClient, url: str) -> int:
    response = await client.get(url)
    return response.status_code

@app.get("/aggregate")
async def aggregate():
    async with httpx.AsyncClient(timeout=5.0) as client:
        statuses = await asyncio.gather(
            fetch_status(client, "https://service-a.example.com/health"),
            fetch_status(client, "https://service-b.example.com/health"),
        )

    return {"statuses": statuses}
```

While one request waits for network I/O, the event loop can run other
ready coroutines.

### What happens conceptually?

1.  The ASGI server accepts a request.
2.  FastAPI matches the route and resolves dependencies.
3.  The endpoint coroutine runs until it reaches an `await` on an
    awaitable operation.
4.  The coroutine suspends while the event loop can run other tasks.
5.  When the I/O operation completes, the coroutine resumes.
6.  FastAPI builds and sends the response.

### What async does not do

-   It does not make CPU-heavy Python code execute in parallel.
-   It does not make a synchronous database driver non-blocking.
-   It does not help if the endpoint performs blocking work directly on
    the event-loop thread.

**Production guidance:** Use async-compatible HTTP and database clients
in async paths. Reuse connection pools. Set timeouts. Limit concurrency
when calling downstream services. Use a process pool or task system for
CPU-heavy workloads.

------------------------------------------------------------------------

## 97. What is the difference between `def` and `async def` endpoints?

FastAPI handles synchronous and asynchronous endpoints differently.

-   An `async def` endpoint runs as a coroutine on the event loop.
-   A normal `def` endpoint is run in an external thread pool by
    FastAPI/Starlette so blocking synchronous code does not directly
    block the event-loop thread.

### Example

``` python
import time
import asyncio
from fastapi import FastAPI

app = FastAPI()

@app.get("/sync")
def sync_endpoint():
    time.sleep(1)  # Blocking operation
    return {"mode": "sync"}

@app.get("/async")
async def async_endpoint():
    await asyncio.sleep(1)  # Non-blocking suspension
    return {"mode": "async"}
```

### Which should I use?

  -----------------------------------------------------------------------
  Situation                           Recommended endpoint
  ----------------------------------- -----------------------------------
  Async database driver / async HTTP  `async def`
  client                              

  Blocking synchronous library        `def`, or offload the blocking call

  Purely CPU-bound computation        Neither makes it parallel; use
                                      process workers or a separate
                                      compute service

  Simple code with no I/O             Either can be appropriate
  -----------------------------------------------------------------------

### Common mistake

``` python
@app.get("/bad")
async def bad_endpoint():
    time.sleep(5)  # Blocks the event loop
    return {"ok": True}
```

Correct:

``` python
@app.get("/better")
async def better_endpoint():
    await asyncio.sleep(5)
    return {"ok": True}
```

If a blocking library must be called from an async endpoint, explicitly
offload it:

``` python
from starlette.concurrency import run_in_threadpool

def blocking_operation():
    time.sleep(1)
    return "done"

@app.get("/offload")
async def offload():
    result = await run_in_threadpool(blocking_operation)
    return {"result": result}
```

**Interview answer:** "I choose `async def` when the code uses
non-blocking async I/O. For synchronous blocking libraries, a normal
`def` route lets the framework execute the route in a thread pool. I
avoid blocking calls inside async routes because they stall the event
loop."

------------------------------------------------------------------------

## 98. How do you implement JWT authentication?

JWT (JSON Web Token) is a compact, signed token format. A typical access
token contains claims such as subject (`sub`), expiry (`exp`), issuer
(`iss`), and audience (`aud`).

### Typical flow

1.  Client submits credentials to a token endpoint over HTTPS.
2.  Server verifies the password against a securely stored password
    hash.
3.  Server creates a short-lived signed access token.
4.  Client sends `Authorization: Bearer <token>` on protected requests.
5.  Server verifies signature, expiry, issuer/audience as configured,
    then resolves the user.
6.  Refresh tokens, if used, follow a separate rotation and revocation
    policy.

### Example using `python-jose` and Passlib

Install compatible packages and pin versions in your project:

``` bash
pip install fastapi uvicorn "python-jose[cryptography]" "passlib[bcrypt]" python-multipart
```

The following is an illustrative pattern. Keep the signing secret in a
secret manager or environment variable, not source control.

``` python
from datetime import datetime, timedelta, timezone
import os

from fastapi import Depends, FastAPI, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from jose import JWTError, jwt
from passlib.context import CryptContext

app = FastAPI()

SECRET_KEY = os.environ["JWT_SECRET_KEY"]  # Generate a strong random secret.
ALGORITHM = "HS256"
ACCESS_TOKEN_MINUTES = 15

password_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/token")

# Demo only: use a database-backed user repository in a real service.
fake_users = {
    "asha@example.com": {
        "id": 1,
        "email": "asha@example.com",
        "hashed_password": password_context.hash("demo-password-change-me"),
        "disabled": False,
        "role": "user",
    }
}

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return password_context.verify(plain_password, hashed_password)

def create_access_token(subject: str) -> str:
    now = datetime.now(timezone.utc)
    payload = {
        "sub": subject,
        "iat": now,
        "exp": now + timedelta(minutes=ACCESS_TOKEN_MINUTES),
        "iss": "example-api",
        "aud": "example-client",
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

def authenticate_user(email: str, password: str):
    user = fake_users.get(email)
    if not user or not verify_password(password, user["hashed_password"]):
        return None
    if user["disabled"]:
        return None
    return user

@app.post("/auth/token")
async def login(form: OAuth2PasswordRequestForm = Depends()):
    user = authenticate_user(form.username, form.password)
    if user is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect username or password",
            headers={"WWW-Authenticate": "Bearer"},
        )

    token = create_access_token(user["email"])
    return {"access_token": token, "token_type": "bearer"}

def get_current_user(token: str = Depends(oauth2_scheme)):
    credentials_error = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )

    try:
        payload = jwt.decode(
            token,
            SECRET_KEY,
            algorithms=[ALGORITHM],
            issuer="example-api",
            audience="example-client",
        )
        subject = payload.get("sub")
        if not subject:
            raise credentials_error
    except JWTError:
        raise credentials_error

    user = fake_users.get(subject)
    if user is None or user["disabled"]:
        raise credentials_error
    return user

@app.get("/auth/me")
async def read_me(current_user = Depends(get_current_user)):
    return {
        "id": current_user["id"],
        "email": current_user["email"],
        "role": current_user["role"],
    }
```

### Important security practices

-   Use HTTPS everywhere; never send bearer tokens over plaintext HTTP.
-   Use a strong secret or asymmetric signing keys, and rotate keys
    safely.
-   Pin the accepted algorithm in server configuration; never trust an
    algorithm chosen by an untrusted token header.
-   Validate expiry, issuer, and audience.
-   Keep access tokens short-lived.
-   Store passwords using a modern password-hashing algorithm (for
    example, Argon2id or a suitably configured bcrypt implementation);
    never store plaintext passwords.
-   Do not put secrets or sensitive personal data in JWT claims. A
    signed JWT is generally readable by its holder; signing does not
    encrypt it.
-   Plan refresh-token rotation, reuse detection, revocation, logout
    semantics, and key rotation.
-   Avoid logging tokens.

**Interview distinction:** JWT is a token format, not an authentication
protocol by itself. OAuth2 defines authorization flows; OpenID Connect
adds an identity layer.

------------------------------------------------------------------------

## 99. How do you implement role-based access control (RBAC)?

RBAC grants permissions based on a user's role. Authentication
establishes who the user is; authorization decides what that user can
do.

### Simple role dependency

``` python
from enum import Enum
from fastapi import Depends, HTTPException, status

class Role(str, Enum):
    ADMIN = "admin"
    EDITOR = "editor"
    USER = "user"

def require_roles(*allowed_roles: Role):
    def dependency(current_user = Depends(get_current_user)):
        if current_user["role"] not in allowed_roles:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="Insufficient permissions",
            )
        return current_user
    return dependency

@app.delete("/users/{user_id}")
async def delete_user(
    user_id: int,
    current_user = Depends(require_roles(Role.ADMIN)),
):
    return {"deleted_user_id": user_id, "performed_by": current_user["id"]}
```

### Permission-based authorization

Roles often become too coarse for complex systems. A role can map to
permissions:

``` python
ROLE_PERMISSIONS = {
    "admin": {"user:read", "user:write", "user:delete"},
    "editor": {"user:read", "user:write"},
    "user": {"user:read"},
}

def require_permission(permission: str):
    def dependency(current_user = Depends(get_current_user)):
        permissions = ROLE_PERMISSIONS.get(current_user["role"], set())
        if permission not in permissions:
            raise HTTPException(status_code=403, detail="Forbidden")
        return current_user
    return dependency

@app.post("/users")
async def create_user(
    current_user = Depends(require_permission("user:write")),
):
    return {"created": True}
```

### Production considerations

-   Store roles and permissions in a database or identity provider when
    they are dynamic.
-   Enforce tenant and resource ownership checks; a user with
    `document:read` may still only read documents in their tenant.
-   Deny by default.
-   Validate authorization on the server for every protected operation.
-   Avoid trusting role values supplied by the client.
-   Audit sensitive actions.
-   Consider policy-based or attribute-based access control when
    decisions depend on resource ownership, tenant, region, or data
    classification.

**401 vs 403:** 401 means authentication is missing or invalid. 403
means the request is understood but the authenticated principal is not
allowed to perform the action.

------------------------------------------------------------------------

## 100. How do you handle exceptions globally?

FastAPI supports exception handlers. Use `HTTPException` for expected
HTTP errors and register handlers for domain exceptions or validation
errors when a consistent response format is needed.

### Custom domain exception

``` python
class ProductNotFoundError(Exception):
    def __init__(self, product_id: int):
        self.product_id = product_id
```

### Global handler

``` python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

app = FastAPI()

@app.exception_handler(ProductNotFoundError)
async def product_not_found_handler(
    request: Request,
    exc: ProductNotFoundError,
):
    return JSONResponse(
        status_code=404,
        content={
            "error": {
                "code": "PRODUCT_NOT_FOUND",
                "message": f"Product {exc.product_id} was not found",
            }
        },
    )
```

Raise it from a service or route:

``` python
@app.get("/products/{product_id}")
async def get_product(product_id: int):
    product = None  # Replace with repository lookup.
    if product is None:
        raise ProductNotFoundError(product_id)
    return product
```

### Override request validation error formatting

``` python
from fastapi.exceptions import RequestValidationError

@app.exception_handler(RequestValidationError)
async def validation_exception_handler(
    request: Request,
    exc: RequestValidationError,
):
    return JSONResponse(
        status_code=422,
        content={
            "error": {
                "code": "VALIDATION_ERROR",
                "message": "Request validation failed",
                "details": exc.errors(),
            }
        },
    )
```

### Handle unexpected exceptions

You can register a handler for `Exception` to return a generic 500
response, but log the full exception with a correlation ID using your
logging/observability system. Never expose stack traces, SQL, secrets,
or internal implementation details to clients.

**Best practices:**

-   Keep a consistent error envelope (`code`, `message`, optional
    `details`, `request_id`).
-   Use correct HTTP status codes.
-   Separate expected business errors from unexpected infrastructure
    failures.
-   Do not swallow exceptions and return a misleading 200 response.
-   Avoid returning raw exception strings to clients.
-   Ensure logs include enough context but redact sensitive values.

------------------------------------------------------------------------

## 101. How do you implement pagination?

Pagination limits the amount of data returned by an endpoint. It
improves response size, database workload, and client experience.

### Offset/limit pagination

``` python
from fastapi import Query
@app.get("/products")
async def list_products(
    skip: int = Query(default=0, ge=0),
    limit: int = Query(default=20, ge=1, le=100),
):
    # Replace with a database query.
    all_products = [{"id": i, "name": f"Product {i}"} for i in range(1, 501)]
    items = all_products[skip:skip + limit]

    return {
        "items": items,
        "skip": skip,
        "limit": limit,
        "total": len(all_products),
    }
```

SQLAlchemy example:

``` python
from sqlalchemy import select, func

def get_products(db, skip: int, limit: int):
    total = db.scalar(select(func.count()).select_from(Product))
    items = db.scalars(
        select(Product)
        .order_by(Product.id)
        .offset(skip)
        .limit(limit)
    ).all()

    return {"items": items, "skip": skip, "limit": limit, "total": total}
```

### Cursor/keyset pagination

Offset pagination can become expensive for large offsets and can produce
duplicates or omissions when records are inserted between requests.
Cursor pagination uses a stable ordering key.

``` python
from fastapi import Query
from sqlalchemy import select

@app.get("/products/cursor")
def list_products_cursor(
    after_id: int | None = Query(default=None, ge=0),
    limit: int = Query(default=20, ge=1, le=100),
    db = Depends(get_db),
):
    statement = select(Product).order_by(Product.id).limit(limit + 1)

    if after_id is not None:
        statement = statement.where(Product.id > after_id)

    rows = db.scalars(statement).all()
    has_more = len(rows) > limit
    items = rows[:limit]

    next_cursor = items[-1].id if has_more and items else None

    return {
        "items": items,
        "next_cursor": next_cursor,
        "has_more": has_more,
    }
```

### Offset vs cursor

  -----------------------------------------------------------------------
  Offset/limit                        Cursor/keyset
  ----------------------------------- -----------------------------------
  Simple client contract              Slightly more complex contract

  Supports jumping to page N          Best for next/previous traversal

  Large offsets may be slow           Efficient with a suitable index

  Concurrent inserts can shift pages  More stable with deterministic
                                      ordering
  -----------------------------------------------------------------------

**Production tips:**

-   Always use deterministic ordering, ideally with a unique
    tie-breaker.
-   Add an index matching the filter and ordering columns.
-   Cap page size.
-   For composite ordering, encode all ordering values in the cursor.
-   Treat cursors as untrusted input; validate or sign them if they
    encode sensitive query state.

------------------------------------------------------------------------

## 102. How do you handle file uploads?

FastAPI supports uploads through `UploadFile` and `File`. `UploadFile`
uses a spooled temporary file, which is generally more suitable than
reading the entire upload into memory.

Install multipart parsing support:

``` bash
pip install python-multipart
```

### Basic upload endpoint

``` python
from fastapi import FastAPI, UploadFile, File, HTTPException

app = FastAPI()

ALLOWED_CONTENT_TYPES = {"image/png", "image/jpeg"}
MAX_FILE_SIZE = 5 * 1024 * 1024  # 5 MB

@app.post("/uploads")
async def upload_file(file: UploadFile = File(...)):
    if file.content_type not in ALLOWED_CONTENT_TYPES:
        raise HTTPException(status_code=415, detail="Unsupported file type")

    content = await file.read(MAX_FILE_SIZE + 1)
    if len(content) > MAX_FILE_SIZE:
        raise HTTPException(status_code=413, detail="File too large")

    # Validate actual file signature/content before trusting the file.
    # Store using a generated name, not the user-supplied filename.
    return {
        "filename": file.filename,
        "size": len(content),
        "content_type": file.content_type,
    }
```

### Stream to storage in chunks

For larger files, avoid loading the entire file into memory. The example
below writes chunks to a local path; in production, prefer controlled
object storage or a dedicated upload service.

``` python
from pathlib import Path
from uuid import uuid4

UPLOAD_DIR = Path("/tmp/app-uploads")
UPLOAD_DIR.mkdir(parents=True, exist_ok=True)

@app.post("/uploads/stream")
async def upload_stream(file: UploadFile = File(...)):
    generated_name = f"{uuid4().hex}.upload"
    destination = UPLOAD_DIR / generated_name
    total_size = 0
    chunk_size = 1024 * 1024
    max_size = 100 * 1024 * 1024

    try:
        with destination.open("wb") as output:
            while chunk := await file.read(chunk_size):
                total_size += len(chunk)
                if total_size > max_size:
                    raise HTTPException(status_code=413, detail="File too large")
                output.write(chunk)
    except Exception:
        destination.unlink(missing_ok=True)
        raise
    finally:
        await file.close()

    return {"file_id": generated_name, "size": total_size}
```

### Security checklist

-   Do not trust `file.filename` or `content_type`; both can be forged.
-   Enforce limits at proxy, server, and application layers.
-   Validate file signatures and parse files safely.
-   Generate storage names; prevent path traversal.
-   Store uploads outside the web root or in object storage.
-   Scan files for malware where appropriate.
-   Restrict permissions and use short-lived signed download URLs.
-   Consider quotas, retention policies, and audit logs.
-   Avoid logging file contents or sensitive metadata.

For large uploads, a common architecture is direct
browser-to-object-storage upload using a short-lived pre-signed URL,
followed by an API callback or event to process the object
asynchronously.

------------------------------------------------------------------------

## 103. How do you implement background tasks?

FastAPI provides `BackgroundTasks` for small tasks that should run after
the response is sent. It is useful for lightweight work such as sending
a simple notification or writing an audit event when losing the task on
process failure is acceptable.

### Example

``` python
from fastapi import BackgroundTasks, FastAPI

app = FastAPI()

def write_audit_log(event: str):
    with open("audit.log", "a", encoding="utf-8") as file:
        file.write(event + "\n")

@app.post("/orders")
async def create_order(background_tasks: BackgroundTasks):
    order_id = 123
    background_tasks.add_task(write_audit_log, f"order_created:{order_id}")
    return {"order_id": order_id, "status": "created"}
```

### When BackgroundTasks is not enough

It runs in the application process. It is not a durable distributed job
queue. If the process crashes, the work may be lost. It is not ideal for
long-running tasks, CPU-heavy jobs, retries, scheduling, or work shared
across multiple service instances.

### Celery architecture

A typical production design:

1.  API validates request and commits the business transaction.
2.  API publishes a task to a broker such as Redis or RabbitMQ.
3.  Celery worker consumes the task.
4.  Worker executes the job and records status/result.
5.  Retries and dead-letter/error handling cover failures.

Example task:

``` python
# tasks.py
from celery import Celery

celery_app = Celery(
    "worker",
    broker="redis://localhost:6379/0",
    backend="redis://localhost:6379/1",
)

@celery_app.task(
    bind=True,
    autoretry_for=(TimeoutError,),
    retry_backoff=True,
    retry_kwargs={"max_retries": 5},
)
def generate_report(self, report_id: int):
    # Load report data and generate the report.
    return {"report_id": report_id, "status": "completed"}
```

Call from a FastAPI route:

``` python
from fastapi import FastAPI
from tasks import generate_report

app = FastAPI()

@app.post("/reports/{report_id}")
def request_report(report_id: int):
    task = generate_report.delay(report_id)
    return {"task_id": task.id, "status": "queued"}
```

Run worker:

``` bash
celery -A tasks.celery_app worker --loglevel=info
```

### Reliability concerns

-   Make tasks idempotent because delivery/retries can cause repeated
    execution.
-   Use bounded retries with backoff and jitter.
-   Set task timeouts and monitor queue depth.
-   Persist task status if clients need to poll.
-   Use an outbox pattern when publishing a job must be atomic with a
    database transaction.
-   Do not pass large files or secrets directly in task messages; pass
    stable object IDs.
-   Configure broker authentication, network access, persistence, and
    monitoring.

------------------------------------------------------------------------

## 104. How do you integrate SQLAlchemy with FastAPI?

SQLAlchemy is a Python SQL toolkit and ORM. It maps Python classes to
database tables and provides query construction, transactions, and
connection pooling.

The following example uses SQLAlchemy 2.x synchronous sessions. A
synchronous database driver pairs naturally with synchronous `def`
endpoints.

### Define engine, session factory, and base

``` python
# database.py
import os
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, sessionmaker

DATABASE_URL = os.environ["DATABASE_URL"]

engine = create_engine(
    DATABASE_URL,
    pool_pre_ping=True,
    pool_size=10,
    max_overflow=20,
)

SessionLocal = sessionmaker(
    bind=engine,
    autoflush=False,
    expire_on_commit=False,
)

class Base(DeclarativeBase):
    pass
```

For PostgreSQL with a synchronous driver, a URL may look like
`postgresql+psycopg://user:password@host:5432/dbname`. Use environment
variables or a secret manager rather than hardcoding credentials.

### Define a model

``` python
# models.py
from sqlalchemy import String
from sqlalchemy.orm import Mapped, mapped_column
from database import Base

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    name: Mapped[str] = mapped_column(String(100))
```

### Create a request-scoped session dependency

``` python
# dependencies.py
from collections.abc import Generator
from sqlalchemy.orm import Session
from database import SessionLocal

def get_db() -> Generator[Session, None, None]:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

### Create schemas and routes

``` python
# schemas.py
from pydantic import BaseModel, EmailStr, ConfigDict

class UserCreate(BaseModel):
    email: EmailStr
    name: str

class UserRead(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    email: EmailStr
    name: str
```

``` python
# main.py
from fastapi import Depends, FastAPI, HTTPException, status
from sqlalchemy import select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session

from database import Base, engine
from dependencies import get_db
from models import User
from schemas import UserCreate, UserRead

app = FastAPI()

# For a quick local demo only. Use Alembic migrations in real deployments.
# Base.metadata.create_all(bind=engine)

@app.post("/users", response_model=UserRead, status_code=status.HTTP_201_CREATED)
def create_user(payload: UserCreate, db: Session = Depends(get_db)):
    user = User(email=str(payload.email), name=payload.name)
    db.add(user)

    try:
        db.commit()
        db.refresh(user)
    except IntegrityError:
        db.rollback()
        raise HTTPException(status_code=409, detail="Email already exists")

    return user

@app.get("/users/{user_id}", response_model=UserRead)
def get_user(user_id: int, db: Session = Depends(get_db)):
    user = db.get(User, user_id)
    if user is None:
        raise HTTPException(status_code=404, detail="User not found")
    return user

@app.get("/users", response_model=list[UserRead])
def list_users(db: Session = Depends(get_db)):
    return db.scalars(select(User).order_by(User.id)).all()
```

### Async SQLAlchemy

If using an async database driver, use `create_async_engine`,
`async_sessionmaker`, and `AsyncSession`, and await database operations.
Do not call synchronous SQLAlchemy operations directly from an
`async def` route.

``` python
from sqlalchemy.ext.asyncio import (
    create_async_engine,
    async_sessionmaker,
    AsyncSession,
)

async_engine = create_async_engine(
    "postgresql+asyncpg://user:password@localhost/appdb",
    pool_pre_ping=True,
)

AsyncSessionLocal = async_sessionmaker(
    async_engine,
    expire_on_commit=False,
)

async def get_async_db():
    async with AsyncSessionLocal() as session:
        yield session
```

Example async query:

``` python
from sqlalchemy import select

@app.get("/async-users/{user_id}")
async def get_async_user(
    user_id: int,
    db: AsyncSession = Depends(get_async_db),
):
    result = await db.execute(select(User).where(User.id == user_id))
    user = result.scalar_one_or_none()

    if user is None:
        raise HTTPException(status_code=404, detail="User not found")
    return user
```

### SQLAlchemy best practices

-   Use one session per request/unit of work; never share a session
    globally across concurrent requests.
-   Commit at a clear transaction boundary and roll back on failure.
-   Use parameterized SQL / SQLAlchemy expressions; do not build SQL
    from untrusted strings.
-   Add database constraints and indexes to enforce invariants.
-   Avoid N+1 queries; use appropriate eager loading (`selectinload`,
    `joinedload`) after inspecting query behavior.
-   Keep ORM models separate from public API schemas.
-   Configure pool size in relation to worker count and database
    connection limits.
-   Use Alembic for schema migrations.

------------------------------------------------------------------------

## 105. How do you optimize FastAPI application performance?

Performance optimization starts with measurement. Identify whether
latency comes from the application, database, network, downstream
services, serialization, or CPU work before changing code.

### 1. Measure the system

Track: - Request rate, latency percentiles (p50/p95/p99), and error
rate. - Database query duration, connection pool wait time, and slow
queries. - Downstream HTTP latency and timeout counts. - CPU, memory,
event-loop lag, worker restarts, and queue depth. - Cache hit/miss rate.

Use structured logs, metrics, and distributed tracing (for example,
OpenTelemetry-compatible instrumentation).

### 2. Avoid blocking the event loop

Use async clients and drivers in async routes. Offload unavoidable
blocking work to a thread pool or worker system. Use process workers for
CPU-heavy Python tasks.

### 3. Reuse network clients and connection pools

Do not create a new HTTP client for every downstream call if the
application can safely reuse one. Manage long-lived clients in lifespan:

``` python
from contextlib import asynccontextmanager
import httpx
from fastapi import FastAPI, Request

@asynccontextmanager
async def lifespan(app: FastAPI):
    async with httpx.AsyncClient(
        timeout=httpx.Timeout(5.0),
        limits=httpx.Limits(max_connections=100, max_keepalive_connections=20),
    ) as client:
        app.state.http_client = client
        yield

app = FastAPI(lifespan=lifespan)

@app.get("/external-health")
async def external_health(request: Request):
    response = await request.app.state.http_client.get(
        "https://service.example.com/health"
    )
    return {"status_code": response.status_code}
```

### 4. Optimize database access

-   Add indexes based on actual query plans and workload.
-   Select only needed columns.
-   Avoid N+1 queries.
-   Paginate large result sets.
-   Batch writes when appropriate.
-   Keep transactions short.
-   Tune pool size carefully; more connections are not always better.
-   Use read replicas only when consistency requirements permit.

### 5. Add caching

Redis can cache expensive or frequently requested data. Define TTLs,
invalidation, and stampede protection.

``` python
import json
from fastapi import Depends
from redis.asyncio import Redis

async def get_redis():
    redis = Redis.from_url(
        "redis://localhost:6379/0",
        decode_responses=True,
    )
    try:
        yield redis
    finally:
        await redis.aclose()

@app.get("/catalog/{product_id}")
async def get_catalog_product(
    product_id: int,
    redis: Redis = Depends(get_redis),
):
    cache_key = f"product:{product_id}"
    cached = await redis.get(cache_key)

    if cached is not None:
        return json.loads(cached)

    product = await load_product_from_database(product_id)
    if product is None:
        raise HTTPException(status_code=404, detail="Product not found")

    payload = {"id": product.id, "name": product.name}
    await redis.set(cache_key, json.dumps(payload), ex=60)
    return payload
```

This example demonstrates the pattern, but creating and closing a Redis
client per request is inefficient. In production, create a shared Redis
client in lifespan, store it on `app.state`, and close it at shutdown.

### 6. Control concurrency and downstream pressure

Use timeouts, bounded semaphores, connection limits, circuit breakers,
and bulkheads where appropriate. Avoid unbounded `asyncio.gather` over
thousands of tasks.

### 7. Optimize serialization and payload size

Use response models intentionally, avoid returning unnecessary fields,
compress large responses at the proxy when beneficial, and consider
streaming for large outputs. Profile serialization before introducing
specialized serializers.

### 8. Scale deployment correctly

-   Run behind a production ASGI server configuration and a reverse
    proxy/load balancer.
-   Choose worker count based on CPU, memory, I/O profile, and
    connection limits; benchmark rather than blindly multiplying CPU
    count.
-   Use containers and health/readiness checks.
-   Set graceful shutdown and request timeouts.
-   Scale stateless API replicas horizontally.
-   Move durable long-running jobs to workers.
-   Ensure database and Redis connection totals remain within service
    limits across all replicas.

### Example performance checklist

  -----------------------------------------------------------------------
  Area                    Action                  How to verify
  ----------------------- ----------------------- -----------------------
  Event loop              Remove blocking calls   Event-loop lag, load
                          from async endpoints    test

  Database                Index, paginate, remove Query plans, slow-query
                          N+1 queries             metrics

  HTTP clients            Reuse pooled clients    Downstream latency,
                          and set timeouts        connection metrics

  Cache                   Cache suitable hot      Hit rate and end-to-end
                          reads with explicit     latency
                          TTL/invalidation        

  CPU work                Offload to process pool CPU utilization and
                          or job workers          request latency

  Payload                 Reduce response size    Network transfer and
                                                  serialization time

  Deployment              Tune workers and        Load tests, memory,
                          connection pools        saturation
  -----------------------------------------------------------------------

**Senior-level answer:** "I start with p95/p99 latency and tracing to
find the bottleneck. I then optimize the specific layer: async I/O and
client pooling for network waits, query plans and indexes for database
waits, caching for repeated reads, and process/worker offloading for
CPU-heavy or durable jobs. I validate the change with load tests and
monitor error rates and resource saturation."

------------------------------------------------------------------------

# Additional FastAPI topics to prepare

## A. APIRouter and modular application structure

`APIRouter` groups related routes and allows shared prefixes, tags, and
dependencies. It keeps a growing codebase modular.

``` python
# routers/users.py
from fastapi import APIRouter

router = APIRouter(prefix="/users", tags=["users"])

@router.get("/")
async def list_users():
    return []

@router.get("/{user_id}")
async def get_user(user_id: int):
    return {"id": user_id}
```

``` python
# main.py
from fastapi import FastAPI
from routers import users

app = FastAPI()
app.include_router(users.router, prefix="/api/v1")
```

A common project structure:

``` text
app/
  main.py
  core/
    config.py
    security.py
  api/
    deps.py
    v1/
      router.py
      endpoints/
        users.py
        products.py
  models/
  schemas/
  repositories/
  services/
  db/
    session.py
  workers/
tests/
alembic/
```

Keep HTTP concerns in routers, business rules in services, persistence
operations in repositories where that abstraction helps, and ORM models
in the data layer. Avoid unnecessary layers for trivial applications.

## B. Lifespan events

Use FastAPI's lifespan context manager to initialize and clean up
application-wide resources such as HTTP clients, Redis clients, and
telemetry providers.

``` python
from contextlib import asynccontextmanager
from fastapi import FastAPI
from redis.asyncio import Redis
import httpx

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.redis = Redis.from_url("redis://localhost:6379/0")
    app.state.http = httpx.AsyncClient(timeout=5.0)

    try:
        yield
    finally:
        await app.state.http.aclose()
        await app.state.redis.aclose()

app = FastAPI(lifespan=lifespan)
```

Do not use startup code to run long migrations or lengthy jobs. Run
migrations as a controlled deployment step. Lifespan resources are per
application process, so each worker process generally owns its own
clients/pools.

## C. OAuth2 vs JWT

-   **OAuth2** is an authorization framework that defines ways for
    clients to obtain and use access tokens.
-   **JWT** is a token format that can carry claims and be signed.
-   **OpenID Connect (OIDC)** adds an identity layer on top of OAuth2.

An OAuth2 access token can be opaque rather than JWT. A JWT can also be
used outside an OAuth2 flow. Do not treat the terms as interchangeable.

For user login in a first-party application, choose a suitable
OAuth2/OIDC flow and identity architecture. For browser/mobile clients,
use an established identity provider where possible rather than
inventing a complex authorization server.

## D. Alembic migrations

Alembic manages database schema changes over time. It is commonly used
with SQLAlchemy.

Typical commands:

``` bash
alembic init alembic
alembic revision --autogenerate -m "create users table"
alembic upgrade head
alembic downgrade -1
```

A migration might look like:

``` python
from alembic import op
import sqlalchemy as sa

revision = "abc123"
down_revision = None
branch_labels = None
depends_on = None

def upgrade():
    op.create_table(
        "users",
        sa.Column("id", sa.Integer(), primary_key=True),
        sa.Column("email", sa.String(length=255), nullable=False, unique=True),
    )

def downgrade():
    op.drop_table("users")
```

**Important:** Autogeneration creates a candidate migration, not a
guaranteed correct one. Review generated SQL, constraints, indexes, data
migrations, and downgrade behavior. Run migrations in a controlled
deployment step rather than racing multiple API workers at startup.

## E. Redis caching patterns

Common patterns:

-   **Cache-aside:** Read cache first; on miss read database and
    populate cache.
-   **Write-through:** Update cache as part of the write path.
-   **TTL:** Expire cached values after a bounded time.
-   **Explicit invalidation:** Delete or refresh keys when source data
    changes.

Consider stale data, invalidation races, cache stampedes, serialization
compatibility, and tenant-aware cache keys. Never cache sensitive data
under a key that can be accessed across users or tenants.

## F. Background jobs with Celery

Use a distributed task queue for durable or long-running work such as
report generation, media processing, email campaigns, and scheduled
tasks. Design tasks to be idempotent, retryable, observable, and safe
under duplicate delivery. Keep task payloads small and store large
inputs in object storage or a database.

## G. Rate limiting

Rate limiting protects services from abuse and accidental overload.
Common algorithms include fixed window, sliding window, and token
bucket.

A simple conceptual token-bucket policy:

-   Each client has a bucket with a capacity.
-   Tokens refill at a configured rate.
-   Each request consumes a token.
-   If no token is available, reject with HTTP 429 and optionally a
    `Retry-After` header.

For a multi-worker or multi-replica deployment, use a shared store such
as Redis or enforce limits at an API gateway. An in-memory dictionary is
not globally consistent and can grow without bound.

Example with a Redis-backed limiter library (illustrative integration):

``` bash
pip install slowapi
```

``` python
from fastapi import FastAPI, Request
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.errors import RateLimitExceeded
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)
app = FastAPI()
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.get("/public")
@limiter.limit("10/minute")
async def public_endpoint(request: Request):
    return {"message": "limited endpoint"}
```

For production, verify the limiter's storage backend and configure a
shared Redis store when running multiple instances. Be careful with
proxy headers: only trust forwarded client IP headers from known reverse
proxies. Apply limits by user/API key as well as IP where appropriate.

------------------------------------------------------------------------

# Senior FastAPI interview checklist

Before an interview, be prepared to explain and implement:

1.  A modular FastAPI application using `APIRouter`.
2.  Pydantic v2 request and response schemas, validation, and PATCH
    semantics.
3.  Request-scoped SQLAlchemy sessions and transaction boundaries.
4.  Sync vs async endpoint behavior and how blocking calls affect the
    event loop.
5.  JWT/OAuth2 authentication, token validation, refresh/revocation
    strategy, and password hashing.
6.  Role/permission checks plus tenant and resource ownership
    authorization.
7.  Global exception handling and consistent error responses.
8.  Offset and cursor pagination with database indexes.
9.  Secure file upload validation and object-storage workflows.
10. BackgroundTasks vs Celery and reliable task processing.
11. Lifespan-managed Redis and HTTP connection pools.
12. Alembic migrations and safe deployment sequencing.
13. Rate limiting, timeouts, retries, and circuit breakers.
14. Observability: logs, metrics, traces, p95/p99 latency, and error
    rates.
15. Performance troubleshooting using evidence rather than assumptions.

## Suggested hands-on project

Build a small **multi-tenant task management API** with:

-   FastAPI and APIRouter.
-   PostgreSQL and SQLAlchemy 2.x.
-   Alembic migrations.
-   Pydantic request/response schemas.
-   JWT authentication and role/permission authorization.
-   Tenant-aware queries and ownership checks.
-   Offset pagination initially, then cursor pagination.
-   Redis caching for selected reads.
-   Celery worker for report/email tasks.
-   Rate limiting and structured request logging.
-   Pytest tests for routes, dependencies, permissions, and repository
    behavior.
-   Docker Compose for local API, database, Redis, and worker services.

This project gives you concrete examples to discuss in a senior
interview: architecture, transaction boundaries, async behavior,
security, failure handling, scaling, and trade-offs.