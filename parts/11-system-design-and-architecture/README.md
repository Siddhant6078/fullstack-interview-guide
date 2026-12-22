# Senior Python Developer Interview Guide

## Part 11 --- System Design & Architecture (Questions 138--147)

At senior level, system-design interviews assess how you translate
requirements into a reliable, scalable, secure, and operable system. A
strong answer makes assumptions explicit, estimates scale, identifies
bottlenecks, explains trade-offs, and evolves the design rather than
jumping straight to technologies.

> **Technology examples:** Python, FastAPI, PostgreSQL, Redis,
> Kafka/RabbitMQ, Celery, WebSockets, Docker, and Kubernetes. These are
> illustrative choices, not mandatory components. Choose tools based on
> requirements, team expertise, and operational constraints.

------------------------------------------------------------------------

# A repeatable system-design interview framework

Use this structure for most design questions:

1.  **Clarify requirements:** users, core workflows, functional
    requirements, latency, availability, consistency, security, and
    compliance.
2.  **Estimate scale:** requests/second, read/write ratio, data growth,
    concurrent users, payload sizes, and retention.
3.  **Define APIs and data model:** resources, request/response
    contracts, keys, constraints, and indexes.
4.  **Draw the high-level architecture:** clients, gateway/load
    balancer, stateless services, data stores, cache, queue, and
    external providers.
5.  **Deep dive into critical flows:** request path, transaction
    boundaries, retries, idempotency, and failure behavior.
6.  **Scale and reliability:** horizontal scaling, partitioning,
    replication, caching, backpressure, failover, and disaster recovery.
7.  **Security and observability:** authentication, authorization,
    encryption, audit, logs, metrics, traces, and alerts.
8.  **Discuss trade-offs:** explain what you would start with and what
    you would add only when scale or requirements justify it.

## Useful non-functional requirements

  -----------------------------------------------------------------------
  Dimension                           Questions to clarify
  ----------------------------------- -----------------------------------
  Latency                             What are the p95/p99 targets?

  Availability                        What uptime is expected? What is
                                      the impact of downtime?

  Consistency                         Must reads immediately reflect
                                      writes?

  Throughput                          Average and peak requests per
                                      second?

  Durability                          Can acknowledged writes ever be
                                      lost?

  Security                            Tenant isolation, PII, encryption,
                                      audit, compliance?

  Recovery                            Required RPO and RTO?

  Cost                                What infrastructure and operational
                                      complexity are acceptable?
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 138. Design a scalable REST API.

A scalable REST API should have clear resource-oriented contracts,
stateless application instances, efficient data access, controlled
request processing, and observable failure behavior.

### 1. Clarify requirements

Assume we are designing an order-management API: - Users can create,
retrieve, list, and cancel orders. - Each order belongs to a
customer/tenant. - The system must support traffic spikes. - Order
creation must be durable and must not create duplicate orders when a
client retries. - List endpoints need pagination and filtering.

### 2. High-level architecture

``` text
Mobile / Web Clients
        |
   CDN / WAF (where applicable)
        |
 Load Balancer / API Gateway
        |
  FastAPI instances (stateless)
     |          |          |
 PostgreSQL   Redis     Message Broker
 (source of    cache    (async events)
  truth)                    |
                        Worker services
                             |
                      Email / Payment APIs
```

Start with a modular monolith if the domain and team are small. Split
services only when independent scaling, deployment, ownership, or
isolation justifies the added complexity.

### 3. API contract

``` http
POST /v1/orders
Authorization: Bearer <access-token>
Idempotency-Key: 6c1a...
Content-Type: application/json
```

Request:

``` json
{
  "items": [
    {"product_id": "p-101", "quantity": 2}
  ],
  "shipping_address_id": "addr-12"
}
```

Response:

``` json
{
  "id": "ord-901",
  "status": "pending",
  "created_at": "2026-12-18T10:00:00Z"
}
```

Useful resource endpoints:

``` text
POST   /v1/orders
GET    /v1/orders/{order_id}
GET    /v1/orders?status=pending&limit=50&cursor=...
POST   /v1/orders/{order_id}/cancel
```

Use consistent status codes: - `201 Created` for successful resource
creation. - `200 OK` for successful reads/actions returning a
representation. - `202 Accepted` when work has been accepted for
asynchronous processing. - `400 Bad Request` for malformed/invalid
requests where appropriate. - `401 Unauthorized` for missing/invalid
authentication. - `403 Forbidden` for authenticated but disallowed
actions. - `404 Not Found` when the resource is absent or intentionally
concealed. - `409 Conflict` for state or idempotency conflicts. -
`422 Unprocessable Content` for schema/business validation where that is
the API convention. - `429 Too Many Requests` for rate limits.

### 4. FastAPI implementation sketch

``` python
from datetime import datetime, timezone
from uuid import UUID, uuid4

from fastapi import FastAPI, Header, HTTPException, status
from pydantic import BaseModel, Field

app = FastAPI()


class OrderItemInput(BaseModel):
    product_id: str
    quantity: int = Field(gt=0, le=100)


class OrderCreate(BaseModel):
    items: list[OrderItemInput] = Field(min_length=1)
    shipping_address_id: str


class OrderResponse(BaseModel):
    id: UUID
    status: str
    created_at: datetime


@app.post(
    "/v1/orders",
    response_model=OrderResponse,
    status_code=status.HTTP_201_CREATED,
)
async def create_order(
    payload: OrderCreate,
    idempotency_key: str = Header(alias="Idempotency-Key"),
):
    if not idempotency_key:
        raise HTTPException(400, "Idempotency-Key is required")

    # Production flow:
    # 1. Authenticate user and determine tenant.
    # 2. Validate ownership of address and products.
    # 3. In one DB transaction, reserve the idempotency key
    #    and create the order.
    # 4. Store an outbox event in the same transaction.
    # 5. Return the existing response for a repeated key/payload.
    order_id = uuid4()

    return OrderResponse(
        id=order_id,
        status="pending",
        created_at=datetime.now(timezone.utc),
    )
```

This is an API contract sketch, not a complete persistence
implementation. In production, idempotency must be enforced by a
database uniqueness constraint, scoped to the authenticated
customer/tenant and endpoint. Store a request hash and result so the
same key with a different payload can be rejected.

### 5. Data model and indexes

``` sql
CREATE TABLE orders (
    id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL,
    customer_id UUID NOT NULL,
    status VARCHAR(30) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_orders_tenant_created
ON orders (tenant_id, created_at DESC, id DESC);

CREATE TABLE idempotency_records (
    tenant_id UUID NOT NULL,
    idempotency_key VARCHAR(200) NOT NULL,
    request_hash VARCHAR(64) NOT NULL,
    response_json JSONB,
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, idempotency_key)
);
```

Use cursor/keyset pagination for large, frequently accessed lists:

``` sql
SELECT id, status, created_at
FROM orders
WHERE tenant_id = :tenant_id
  AND (created_at, id) < (:cursor_created_at, :cursor_id)
ORDER BY created_at DESC, id DESC
LIMIT 50;
```

### 6. Scaling and reliability

-   Keep API instances stateless and scale horizontally.
-   Use connection pooling and bound total database connections.
-   Add indexes based on query plans and workload.
-   Cache safe, frequently read data; define invalidation and TTL.
-   Move slow tasks (email, exports, reports) to workers.
-   Apply timeouts, bounded retries, circuit breakers, and bulkheads to
    downstream calls.
-   Use idempotency for retried write requests.
-   Apply per-tenant authorization in every query path.
-   Version contracts and use backward-compatible schema changes.
-   Add request IDs, structured logs, metrics, traces, and SLO-based
    alerts.

**Senior-level answer:** "I begin with the contract, data ownership,
consistency, and expected traffic. I keep the API tier stateless,
optimize database access, add caching only for measured read hotspots,
and move long-running work to queues. For writes, I use transactions,
constraints, and idempotency so retries are safe."

------------------------------------------------------------------------

## 139. Design an authentication and authorization system.

Authentication answers **who are you?** Authorization answers **what are
you allowed to do?** They must be designed as separate but connected
concerns.

### 1. Requirements

-   User registration and login.
-   Secure password storage.
-   Access and refresh token lifecycle, or server-side sessions.
-   Roles and fine-grained permissions.
-   Tenant and resource-level access checks.
-   Logout, account disablement, password reset, and audit events.
-   Protection against brute force, credential stuffing, token theft,
    and privilege escalation.

### 2. Architecture

``` text
Client
  |
API Gateway / WAF
  |
Authentication service / identity provider
  |             |
User store   Signing keys / key management
  |
API services
  |
Authorization policy + tenant/resource checks
```

For many products, use a mature identity provider rather than
implementing every identity protocol and security control yourself.

### 3. Authentication choices

**Server-side session** - Server stores session state. - Browser sends a
secure session cookie. - Useful for traditional web applications. -
Requires CSRF protection for cookie-authenticated state-changing
requests.

**JWT access token** - Signed token contains claims such as subject,
issuer, audience, expiry, and scopes/roles. - Services validate
signature and claims. - Useful for distributed APIs, but revocation and
permission changes need deliberate design.

**OAuth 2.0 / OpenID Connect** - OAuth 2.0 is an authorization framework
for delegated access. - OpenID Connect adds an identity layer. - Use
Authorization Code flow with PKCE for public clients such as
browser/mobile applications. - Avoid the Resource Owner Password
Credentials grant for modern systems.

### 4. JWT structure

A JWT consists of header, payload, and signature. The payload is
encoded, not encrypted by default. Never put passwords, secrets, or
sensitive personal data in ordinary JWT claims.

Example claims:

``` json
{
  "iss": "https://identity.example.com",
  "sub": "user-123",
  "aud": "orders-api",
  "exp": 1797600000,
  "iat": 1797596400,
  "jti": "token-unique-id",
  "tenant_id": "tenant-42",
  "scope": "orders:read orders:create"
}
```

### 5. FastAPI verification sketch

Use a maintained JWT/OIDC library and a secure key-management process.
This simplified example demonstrates claim validation; production code
must also handle key rotation, issuer/audience configuration, algorithm
allowlisting, and revocation policy.

``` python
from fastapi import Depends, HTTPException
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from jose import JWTError, jwt

security = HTTPBearer()

PUBLIC_KEY = "loaded-from-secure-key-management"
ALGORITHM = "RS256"
EXPECTED_ISSUER = "https://identity.example.com"
EXPECTED_AUDIENCE = "orders-api"


def get_current_claims(
    credentials: HTTPAuthorizationCredentials = Depends(security),
):
    token = credentials.credentials

    try:
        claims = jwt.decode(
            token,
            PUBLIC_KEY,
            algorithms=[ALGORITHM],
            issuer=EXPECTED_ISSUER,
            audience=EXPECTED_AUDIENCE,
            options={"require_exp": True, "require_sub": True},
        )
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid access token")

    return claims
```

Do not accept the algorithm from an untrusted token header without a
fixed allowlist. Use a trusted JWKS endpoint or securely configured keys
and support key rotation.

### 6. Authorization models

**RBAC --- Role-Based Access Control**

Roles map to permissions:

``` text
admin  -> users:read, users:write, orders:read, orders:cancel
manager -> orders:read, orders:cancel
viewer -> orders:read
```

**ABAC --- Attribute-Based Access Control**

Decisions depend on attributes such as: - User department. - Resource
owner. - Tenant ID. - Resource classification. - Time, location, or risk
context.

**Resource/ownership checks**

A user with `orders:read` should not automatically read every tenant's
orders. The database query should be scoped to the caller's authorized
tenant/ownership boundary.

### 7. FastAPI permission dependency

``` python
from fastapi import Depends, HTTPException

def require_scope(required_scope: str):
    def dependency(claims=Depends(get_current_claims)):
        scopes = set(claims.get("scope", "").split())

        if required_scope not in scopes:
            raise HTTPException(status_code=403, detail="Forbidden")

        return claims

    return dependency


@app.get("/v1/orders")
def list_orders(
    claims=Depends(require_scope("orders:read")),
):
    tenant_id = claims["tenant_id"]
    # Always scope the query by authorized tenant.
    return {"tenant_id": tenant_id, "items": []}
```

For resource-level authorization, fetch the object through an authorized
queryset/repository, rather than loading an arbitrary ID and trusting
the client.

### 8. Security best practices

-   Hash passwords with Argon2id or another currently recommended
    password-hashing scheme; never encrypt or store plaintext passwords.
-   Use MFA for sensitive accounts and operations.
-   Rate-limit login, password reset, and token endpoints.
-   Use short-lived access tokens and carefully managed refresh tokens.
-   Rotate refresh tokens and detect reuse where supported.
-   Store browser tokens in a design appropriate to the threat model;
    avoid exposing long-lived tokens to JavaScript where possible.
-   Use HTTPS, secure cookies, `HttpOnly`, `Secure`, and appropriate
    `SameSite` settings.
-   Validate `iss`, `aud`, `exp`, signature, and allowed algorithms.
-   Keep signing keys in a secret manager/KMS and rotate them.
-   Audit privileged actions and permission changes.
-   Test IDOR, tenant escape, role escalation, and disabled-user
    behavior.

**Senior-level answer:** "I separate identity verification from
authorization. I use a proven OIDC provider or well-maintained
libraries, validate token claims and key rotation, and enforce
permissions at both route and resource/query level. Tenant isolation is
not just a role check---it must be applied to data access."

------------------------------------------------------------------------

## 140. Design a URL shortener using Python.

A URL shortener accepts a long URL and returns a short code. Visiting
the short URL redirects to the original destination.

### 1. Requirements

Functional: - Create a short link. - Redirect short code to original
URL. - Optional custom alias and expiry. - Optional click analytics.

Non-functional: - Redirects should be low latency. - Codes must be
unique. - The service should handle a read-heavy workload. - Abuse
prevention and malicious URL controls are required.

### 2. API design

``` text
POST /v1/links
GET  /{short_code}
GET  /v1/links/{short_code}/stats
DELETE /v1/links/{short_code}
```

Create request:

``` json
{
  "url": "https://example.com/products/very-long-path",
  "expires_at": null
}
```

Response:

``` json
{
  "short_code": "aZ81kP",
  "short_url": "https://sho.rt/aZ81kP"
}
```

### 3. Code generation options

-   Random Base62 string: simple, but collisions must be detected and
    retried.
-   Numeric ID encoded as Base62: compact and collision-free if IDs are
    unique, but sequential IDs can be guessed.
-   Distributed ID (such as Snowflake-style): useful for distributed
    generation, with operational trade-offs.

Base62 uses `0-9`, `a-z`, and `A-Z`.

``` python
ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
BASE = len(ALPHABET)


def encode_base62(number: int) -> str:
    if number < 0:
        raise ValueError("number must be non-negative")
    if number == 0:
        return ALPHABET[0]

    result = []
    while number:
        number, remainder = divmod(number, BASE)
        result.append(ALPHABET[remainder])

    return "".join(reversed(result))


def decode_base62(code: str) -> int:
    number = 0
    for char in code:
        number = number * BASE + ALPHABET.index(char)
    return number


assert decode_base62(encode_base62(123456)) == 123456
```

For unpredictable codes, generate random codes with `secrets` and
enforce a unique database constraint.

``` python
import secrets
import string

ALPHABET = string.ascii_letters + string.digits

def generate_code(length: int = 7) -> str:
    return "".join(secrets.choice(ALPHABET) for _ in range(length))
```

### 4. Data model

``` sql
CREATE TABLE links (
    id BIGSERIAL PRIMARY KEY,
    short_code VARCHAR(32) NOT NULL UNIQUE,
    original_url TEXT NOT NULL,
    owner_id UUID,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at TIMESTAMPTZ,
    is_active BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE INDEX idx_links_owner_created
ON links(owner_id, created_at DESC);
```

### 5. FastAPI implementation sketch

``` python
from datetime import datetime, timezone
from fastapi import FastAPI, HTTPException
from fastapi.responses import RedirectResponse
from pydantic import BaseModel, HttpUrl

app = FastAPI()

# Replace with a persistent repository and Redis in production.
links: dict[str, dict] = {}


class LinkCreate(BaseModel):
    url: HttpUrl


@app.post("/v1/links")
def create_link(payload: LinkCreate):
    code = generate_code()

    # Production: insert into DB with UNIQUE(short_code);
    # retry on unique-constraint collision.
    links[code] = {
        "url": str(payload.url),
        "created_at": datetime.now(timezone.utc),
        "expires_at": None,
    }

    return {
        "short_code": code,
        "short_url": f"https://sho.rt/{code}",
    }


@app.get("/{short_code}")
def redirect(short_code: str):
    record = links.get(short_code)

    if record is None:
        raise HTTPException(status_code=404, detail="Link not found")

    expires_at = record["expires_at"]
    if expires_at and expires_at <= datetime.now(timezone.utc):
        raise HTTPException(status_code=410, detail="Link expired")

    return RedirectResponse(
        url=record["url"],
        status_code=302,
    )
```

The dictionary is only a teaching example. It loses data on restart and
is not shared across workers. A production implementation needs
persistent storage and collision handling.

### 6. Read path and caching

``` text
GET /{code}
   |
   v
Redis GET link:{code}
   | cache hit
   +--------------------> redirect
   |
 cache miss
   v
PostgreSQL lookup
   |
   +--> populate Redis with TTL
   |
 redirect
```

Use a cache-aside strategy. Expiry in Redis should not exceed the link's
remaining lifetime. Handle deleted/disabled links and cache
invalidation.

### 7. Analytics

Do not make redirect latency depend on a synchronous analytics insert.
Publish a click event to a queue and aggregate asynchronously:

``` json
{
  "short_code": "aZ81kP",
  "occurred_at": "2026-12-18T10:10:00Z",
  "country": "IN",
  "referrer_domain": "example.org"
}
```

Avoid collecting unnecessary personal data; define retention and privacy
rules.

### 8. Abuse and security

-   Allow only `http` and `https` schemes.
-   Reject dangerous schemes such as `javascript:`.
-   Protect link creation with rate limits and abuse detection.
-   Scan/report malicious destinations.
-   Consider phishing and malware reputation checks.
-   Do not fetch arbitrary destination URLs from the server; doing so
    can create SSRF risks.
-   Use 302/307 for temporary redirects and 301/308 only when permanent
    caching semantics are intended.

**Trade-off:** A database-generated ID encoded as Base62 is simple and
unique; random codes are harder to enumerate but need collision
handling. The choice depends on privacy, predictability, and scale.

------------------------------------------------------------------------

## 141. Design a notification service.

A notification service delivers email, SMS, push, and in-app
notifications triggered by business events.

### 1. Requirements

-   Multiple channels and providers.
-   User preferences and quiet hours.
-   Template management and localization.
-   Retry transient failures.
-   Prevent duplicate delivery where possible.
-   Track status and delivery outcomes.
-   Support priority and scheduled notifications.

### 2. Architecture

``` text
Order / Payment / User Services
             |
         Domain Event
             |
       Message Broker
             |
     Notification Workers
       /      |       \
    Email    SMS      Push
   Provider Provider Provider
       \      |       /
        Delivery Status
             |
     Notification DB
             |
      In-app API / UI
```

### 3. Event contract

``` json
{
  "event_id": "evt-123",
  "event_type": "order.confirmed",
  "tenant_id": "tenant-1",
  "user_id": "user-42",
  "occurred_at": "2026-12-18T10:00:00Z",
  "data": {
    "order_id": "ord-901"
  }
}
```

Use a versioned event schema and include an event ID for deduplication.

### 4. Data model

``` sql
CREATE TABLE notifications (
    id UUID PRIMARY KEY,
    event_id VARCHAR(100) NOT NULL,
    user_id UUID NOT NULL,
    channel VARCHAR(20) NOT NULL,
    template_key VARCHAR(100) NOT NULL,
    status VARCHAR(20) NOT NULL,
    attempts INT NOT NULL DEFAULT 0,
    scheduled_at TIMESTAMPTZ,
    sent_at TIMESTAMPTZ,
    provider_message_id VARCHAR(200),
    last_error TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(event_id, user_id, channel)
);
```

The uniqueness key depends on business semantics. One event may
legitimately create multiple messages to the same user/channel, so
production deduplication may need a notification-purpose or recipient
key.

### 5. Worker example with Celery

``` python
from celery import Celery
from celery.utils.log import get_task_logger

celery_app = Celery(
    "notifications",
    broker="redis://localhost:6379/0",
)

logger = get_task_logger(__name__)


@celery_app.task(
    bind=True,
    autoretry_for=(TimeoutError, ConnectionError),
    retry_backoff=True,
    retry_jitter=True,
    max_retries=5,
)
def send_email(self, notification_id: str):
    notification = repository.get(notification_id)

    if notification.status == "sent":
        return  # Idempotent duplicate delivery attempt.

    try:
        result = email_provider.send(
            to=notification.recipient,
            subject=notification.subject,
            body=notification.body,
            idempotency_key=str(notification.id),
        )
        repository.mark_sent(
            notification.id,
            provider_message_id=result.message_id,
        )
    except PermanentProviderError as exc:
        repository.mark_failed(notification.id, str(exc))
        raise
```

Provider idempotency support varies. If the provider does not support
idempotency, a timeout after provider acceptance can leave delivery
status uncertain and duplicate delivery may still occur. Design for
at-least-once processing and deduplicate where possible.

### 6. Reliability patterns

-   Transactional outbox: commit business change and event record
    together.
-   Consumer idempotency: record processed event IDs.
-   Retry transient errors with exponential backoff and jitter.
-   Dead-letter queue for poison messages or exhausted retries.
-   Separate queues by channel/priority to prevent one slow provider
    blocking others.
-   Apply provider rate limits and concurrency limits.
-   Track queued, processing, sent, failed, and dead-letter states.
-   Reconcile uncertain provider outcomes where provider APIs permit it.

### 7. User preferences

Before delivery, evaluate: - Opt-in/opt-out by channel and notification
category. - Verified destination. - Quiet hours and timezone. -
Legal/consent rules for marketing messages. - Priority/critical-message
policy.

### 8. Observability

Measure queue lag, delivery latency, success/failure by
provider/channel, retries, dead-letter count, and provider rate-limit
responses. Do not log message bodies or sensitive recipient details
unnecessarily.

**Senior-level answer:** "I use event-driven ingestion, durable queues,
independent channel workers, templates/preferences, and idempotent
processing. The transactional outbox prevents losing events between a
business DB commit and broker publish. Retries, DLQs, provider
throttling, and delivery-state reconciliation make the system
operationally reliable."

------------------------------------------------------------------------

## 142. Design a real-time chat application.

A chat system supports one-to-one and group conversations, message
persistence, low-latency delivery, read receipts, presence, and offline
synchronization.

### 1. Requirements

Functional: - Create conversations and manage participants. - Send and
receive messages in real time. - Persist message history. - Support
reconnect and offline message retrieval. - Read/delivery receipts and
typing indicators. - Group chat and attachment metadata.

Non-functional: - Low message-delivery latency. - High concurrent
connection count. - Ordered messages within a conversation. - Durable
message storage. - Tenant and participant privacy.

### 2. Architecture

``` text
Web / Mobile Clients
        |
 Load Balancer (WebSocket aware)
        |
 WebSocket Gateway Fleet
        |
 Connection / Presence Store (Redis)
        |
 Chat Service
   |           |
Message DB   Message Broker
                 |
          Fanout / Delivery Workers
                 |
          WebSocket Gateways
                 |
             Recipients
```

### 3. WebSocket connection

Client connects with an authenticated session/token. The server
validates the identity, then authorizes access to each conversation
before accepting send/join operations.

FastAPI sketch:

``` python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

class ConnectionManager:
    def __init__(self):
        self.connections: dict[str, set[WebSocket]] = {}

    async def connect(self, user_id: str, websocket: WebSocket):
        await websocket.accept()
        self.connections.setdefault(user_id, set()).add(websocket)

    def disconnect(self, user_id: str, websocket: WebSocket):
        sockets = self.connections.get(user_id, set())
        sockets.discard(websocket)
        if not sockets:
            self.connections.pop(user_id, None)

    async def send_to_user(self, user_id: str, message: dict):
        for websocket in list(self.connections.get(user_id, set())):
            await websocket.send_json(message)


manager = ConnectionManager()


@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    # Demonstration only: production must authenticate before
    # granting access and authorize every conversation operation.
    user_id = await authenticate_websocket(websocket)

    await manager.connect(user_id, websocket)
    try:
        while True:
            payload = await websocket.receive_json()
            await handle_chat_message(user_id, payload)
    except WebSocketDisconnect:
        manager.disconnect(user_id, websocket)
```

This in-memory manager works only within one process and is not a
multi-instance design. In production, connection registries are
distributed or gateway instances subscribe to broker channels for the
users/conversations they host. Authenticate the WebSocket handshake
securely; do not trust a client-supplied user ID.

### 4. Message data model

``` sql
CREATE TABLE conversations (
    id UUID PRIMARY KEY,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE conversation_members (
    conversation_id UUID NOT NULL REFERENCES conversations(id),
    user_id UUID NOT NULL,
    joined_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (conversation_id, user_id)
);

CREATE TABLE messages (
    id UUID PRIMARY KEY,
    conversation_id UUID NOT NULL REFERENCES conversations(id),
    sender_id UUID NOT NULL,
    client_message_id VARCHAR(100) NOT NULL,
    body TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(sender_id, client_message_id)
);

CREATE INDEX idx_messages_conversation_created
ON messages(conversation_id, created_at DESC, id DESC);
```

Use a per-conversation sequence or another ordering strategy if strict
ordering is required. Timestamps alone can tie and clocks can differ; a
database-generated sequence/partition ordering key is stronger.

### 5. Message send flow

1.  Client sends message with a client-generated idempotency ID.
2.  Gateway authenticates the user.
3.  Chat service verifies membership and message constraints.
4.  Message is persisted.
5.  An event is published (ideally through an outbox).6.  Fanout workers route it to connected recipients.
7.  Offline recipients retrieve it later from message history.
8.  Delivery/read receipts are persisted or represented as compact
    state.

Persist before acknowledging durable acceptance if the product promises
message durability.

### 6. Scaling fanout

-   One-to-one: deliver to one recipient's active connections.
-   Small groups: fan out to each participant.
-   Very large groups: consider fanout-on-read, partitioned fanout, or
    hybrid strategies.
-   Partition broker traffic by conversation ID when per-conversation
    ordering is needed.
-   Keep presence ephemeral in Redis with TTL; do not treat presence as
    durable truth.
-   Use backpressure and bounded outbound buffers so slow clients cannot
    exhaust gateway memory.

### 7. Attachments and security

Store files in object storage, not in message rows. Use signed
upload/download URLs, malware scanning, size limits, content-type
validation, and authorization checks. Encrypt traffic and sensitive data
at rest. Consider end-to-end encryption only if product requirements
support its key-management and search/moderation trade-offs.

### 8. Reconnection

Client reconnects with the last acknowledged message cursor:

``` http
GET /v1/conversations/{id}/messages?after=message-abc&limit=100
```

The server returns missed messages in stable order. Use acknowledgements
and idempotent client message IDs to handle retries.

**Senior-level answer:** "I separate persistent message storage from
transient WebSocket connections. The gateway handles live sessions, the
chat service authorizes and persists messages, and a broker distributes
events across gateway instances. Offline clients sync from durable
history using cursors. Ordering, idempotency, group fanout, and
slow-client backpressure are key design decisions."

------------------------------------------------------------------------

## 143. How would you implement Redis caching?

Redis is an in-memory data store often used for caching, rate limiting,
sessions, ephemeral state, and coordination. A cache should reduce
expensive work without becoming the source of truth for critical
business data unless deliberately designed that way.

### 1. Cache-aside pattern

``` text
Request
  |
Redis GET key
  | hit
  +------> return cached value
  |
 miss
  v
Database query
  |
Redis SET key with TTL
  |
Return result
```

### 2. Python example

``` python
import json
from redis import Redis

redis_client = Redis.from_url(
    "redis://localhost:6379/0",
    decode_responses=True,
    socket_connect_timeout=1,
    socket_timeout=1,
)

def get_product(product_id: int):
    key = f"product:{product_id}"

    try:
        cached = redis_client.get(key)
        if cached is not None:
            return json.loads(cached)
    except Exception:
        # Cache failure should not necessarily fail a read.
        pass

    product = repository.get_product(product_id)
    if product is None:
        return None

    payload = {
        "id": product.id,
        "name": product.name,
        "price": str(product.price),
    }

    try:
        redis_client.set(
            key,
            json.dumps(payload),
            ex=300,
        )
    except Exception:
        pass

    return payload
```

Production code should catch expected Redis exceptions rather than
broadly suppress every exception, emit metrics for cache failures, and
define which operations may safely fall back to the database.

### 3. Cache invalidation

After a product update:

``` python
def update_product(product_id: int, changes: dict):
    product = repository.update_product(product_id, changes)

    redis_client.delete(f"product:{product_id}")

    return product
```

For reliable invalidation across multiple services, publish an
invalidation event or use versioned keys. Consider the race where a
reader loads old DB data while a writer updates and invalidates the key.
Stronger strategies may require versioning, write-through behavior, or
carefully ordered operations.

### 4. Cache patterns

-   **Cache-aside:** Application checks cache, then database on miss.
-   **Read-through:** Cache layer loads from backing store on miss.
-   **Write-through:** Write cache and backing store as one coordinated
    operation.
-   **Write-behind:** Cache accepts writes and persists later; requires
    careful durability design.
-   **Refresh-ahead:** Refresh popular entries before expiry.

### 5. Cache stampede

Many requests can miss the same expired key and simultaneously hit the
database. Mitigations: - Per-key distributed lock or single-flight
request coalescing. - TTL jitter to spread expirations. -
Stale-while-revalidate for data where slightly stale reads are
acceptable. - Background refresh for hot keys.

### 6. Redis TTL and memory

Set TTLs for ephemeral/cache entries. Configure an eviction policy
appropriate to the workload and monitor memory. Redis eviction policy,
persistence, replication, and failover should be chosen based on whether
data is disposable cache data or operationally important state.

### 7. What should be cached?

Good candidates: - Product/catalog details with manageable
invalidation. - Public configuration. - Expensive, repeatable aggregate
results. - Permission-independent reference data. - Rate-limit counters
and short-lived sessions (with appropriate durability assumptions).

Be careful caching: - User-specific or tenant-specific responses. -
Authorization decisions that can change quickly. - Financial balances or
inventory without a consistency strategy. - Highly volatile data where
cache invalidation is more expensive than querying.

### 8. Cache key design

Include version and relevant scope:

``` text
v2:tenant:{tenant_id}:product:{product_id}
v1:user:{user_id}:permissions
v1:catalog:category:{category_id}:page:{cursor}
```

Never let one tenant's cached response be served to another tenant.
Avoid putting secrets or sensitive personal information in keys.

**Senior-level answer:** "I use cache-aside first, choose keys that
include tenant and version context, set TTLs, and define invalidation on
writes. I monitor hit ratio, latency, evictions, and memory. I also plan
for cache outages and stampedes, and I never assume Redis is a durable
source of truth for data that belongs in the primary database."

------------------------------------------------------------------------

## 144. How would you design a microservices architecture?

Microservices split a system into independently deployable services
organized around business capabilities. Each service owns a bounded
context and ideally controls its own data.

### 1. When to use microservices

Good reasons: - Different domains need independent release cycles. -
Teams need clear ownership. - Components have materially different
scaling requirements. - Fault or security isolation is valuable. - The
domain boundaries are understood.

Poor reasons: - "Microservices are always more scalable." - Splitting a
small CRUD application without operational capability. - Using services
to hide unclear domain boundaries.

A modular monolith is often a better starting point.

### 2. Example architecture: commerce

``` text
                 API Gateway
                      |
       +--------------+--------------+
       |              |              |
   User Service   Order Service   Catalog Service
       |              |              |
   User DB          Order DB       Catalog DB
                      |
                 Event Broker
                 /     |      \
          Payment   Inventory  Notification
          Service   Service    Service
             |         |          |
          Payment   Inventory   Provider
          Provider  DB           APIs
```

Each service owns its data. Other services interact through APIs or
events, not direct database access.

### 3. Define service boundaries

Potential bounded contexts: - Identity/users. - Catalog. - Orders. -
Payments. - Inventory. - Notifications.

Avoid splitting by technical layer (for example, one service for all
controllers and another for all repositories). Split by business
capability and ownership.

### 4. Communication patterns

**Synchronous HTTP/gRPC** - Useful when an immediate response is
required. - Adds runtime dependency and latency. - Requires timeouts,
retries, circuit breakers, and careful failure handling.

**Asynchronous messaging** - Useful for events and long-running
workflows. - Decouples producer and consumer availability. - Introduces
eventual consistency, duplicate delivery, ordering, and schema evolution
concerns.

### 5. Data consistency and distributed transactions

Avoid sharing a single database schema across all services as a
shortcut. Each service should own its data.

For a multi-service workflow, use a **Saga**: - Orchestration: a
coordinator tells services what to do. - Choreography: services react to
events.

Example order workflow:

``` text
Order Created
    |
Reserve Inventory
    |
Authorize Payment
    |
Confirm Order
```

If payment fails after inventory reservation, issue a compensating
action to release inventory. A compensation is a new business action,
not a database rollback across services.

### 6. Reliability patterns

-   API gateway for routing, authentication integration, and edge
    controls.
-   Service discovery or platform DNS.
-   Timeouts on every network call.
-   Bounded retries with exponential backoff and jitter.
-   Circuit breakers for repeatedly failing dependencies.
-   Bulkheads to isolate resource pools.
-   Idempotent consumers.
-   Transactional outbox and inbox/deduplication patterns.
-   Dead-letter queues and replay tooling.
-   Backward-compatible event/API schema evolution.

### 7. Observability

Propagate trace context across HTTP and message headers. Use: -
Structured logs. - Metrics for rate, errors, duration, saturation, and
queue lag. - Distributed traces. - Service-level objectives and
dependency dashboards.

### 8. Python service example

A FastAPI service should expose its own API and own its persistence
layer:

``` python
from fastapi import FastAPI

app = FastAPI(title="Order Service")

@app.get("/health/live")
def liveness():
    return {"status": "alive"}

@app.get("/health/ready")
def readiness():
    # Check critical dependencies with short timeouts.
    # Do not expose secrets or detailed internal topology.
    return {"status": "ready"}
```

Health endpoints should distinguish process liveness from readiness to
receive traffic. Readiness should not create a cascading failure by
making every transient optional dependency failure remove all instances
from service.

### 9. Deployment and platform

-   Package services as containers.
-   Use CI/CD with automated tests and staged rollout.
-   Use Kubernetes or another orchestrator when its operational benefits
    justify it.
-   Centralize secrets and configuration.
-   Apply resource requests/limits and autoscaling.
-   Support graceful shutdown and connection draining.
-   Use infrastructure as code.

**Senior-level answer:** "I define services around business capabilities
and data ownership, not around code layers. I start with synchronous
calls where immediate results are needed and events for decoupled
workflows. I plan for eventual consistency, idempotency, observability,
and independent deployment. I would not introduce microservices before
the team can operate them."

------------------------------------------------------------------------

## 145. How would you implement rate limiting?

Rate limiting controls how many requests a client, user, tenant, or API
key can make during a time window. It protects availability, cost, and
fairness.

### 1. Common algorithms

**Fixed window** - Count requests in fixed time buckets. - Simple and
memory-efficient. - Can allow a burst at the boundary between windows.

**Sliding log** - Store timestamps of requests. - Accurate but
memory-intensive.

**Sliding window counter** - Combines current and previous window
counts. - Approximate sliding-window behavior with lower storage.

**Token bucket** - Tokens refill at a configured rate up to a maximum
capacity. - Allows controlled bursts while limiting long-term average
rate.

**Leaky bucket** - Processes requests at a steady rate. - Useful for
smoothing bursts.

### 2. Token bucket with Redis and Lua

A token bucket stores: - Current token count. - Last refill timestamp. -
Capacity. - Refill rate.

Using a Redis Lua script makes the read/refill/consume sequence atomic.

``` lua
-- KEYS[1] = bucket key
-- ARGV[1] = capacity
-- ARGV[2] = refill tokens per second
-- ARGV[3] = current time in milliseconds
-- ARGV[4] = requested token count

local capacity = tonumber(ARGV[1])
local refill_rate = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local requested = tonumber(ARGV[4])

local values = redis.call("HMGET", KEYS[1], "tokens", "timestamp")
local tokens = tonumber(values[1]) or capacity
local last = tonumber(values[2]) or now

local elapsed = math.max(0, now - last) / 1000
tokens = math.min(capacity, tokens + elapsed * refill_rate)

local allowed = 0
if tokens >= requested then
    tokens = tokens - requested
    allowed = 1
end

redis.call("HSET", KEYS[1], "tokens", tokens, "timestamp", now)
redis.call("PEXPIRE", KEYS[1], math.ceil(capacity / refill_rate * 1000 * 2))

return {allowed, tokens}
```

In production, validate all parameters, handle Redis errors, define
behavior when Redis is unavailable, and use a trusted server-side clock.
The key should include the appropriate identity and route/policy.

### 3. FastAPI integration concept

``` python
from fastapi import Depends, HTTPException, Request

async def enforce_rate_limit(request: Request):
    # Resolve identity from a validated token or API key.
    # Do not trust arbitrary X-Forwarded-For unless the proxy is trusted.
    identity = get_authenticated_identity(request)
    route_policy = "orders:create"

    allowed, remaining = await token_bucket_allow(
        key=f"rate:{identity}:{route_policy}",
        capacity=20,
        refill_rate=1,
    )

    if not allowed:
        raise HTTPException(
            status_code=429,
            detail="Rate limit exceeded",
            headers={"Retry-After": "1"},
        )

@app.post("/v1/orders", dependencies=[Depends(enforce_rate_limit)])
async def create_order():
    return {"status": "accepted"}
```

### 4. Rate-limit dimensions

-   IP address for unauthenticated traffic.
-   User ID for account fairness.
-   Tenant/API key for customer quotas.
-   Route/operation for expensive endpoints.
-   Global service limit for provider/database protection.

Use multiple layers where needed: edge gateway, application, and
downstream provider-specific limits.

### 5. Response headers

Common headers include:

``` http
HTTP/1.1 429 Too Many Requests
Retry-After: 2
RateLimit-Limit: 20
RateLimit-Remaining: 0
RateLimit-Reset: 1734516000
```

Exact standard header names/semantics should follow the API's chosen
rate-limit header specification.

### 6. Distributed considerations

-   Use Redis atomic scripts or another shared atomic store across API
    replicas.
-   Choose key expiry and memory policy carefully.
-   Avoid unbounded key cardinality.
-   Handle Redis outage with an explicit fail-open or fail-closed policy
    based on endpoint risk.
-   Return useful retry information.
-   Separate abuse protection from commercial quota accounting.

**Senior-level answer:** "For a distributed API I use a shared atomic
token bucket or sliding-window counter in Redis, keyed by authenticated
identity and route/tenant policy. I return 429 with retry guidance,
monitor rejected traffic, and decide fail-open versus fail-closed per
endpoint."

------------------------------------------------------------------------

## 146. How would you handle millions of API requests?

"Millions" needs clarification: millions per day is very different from
millions per second. First estimate average and peak requests per
second, payload size, read/write mix, latency targets, and geographic
distribution.

### 1. Estimate traffic

For example, 100 million requests/day:

\[ 100{,}000{,}000 `\div 86{,}`{=tex}400 `\approx 1{,}`{=tex}157
`\text{ requests/second average}`{=tex} \]

Peak traffic may be several times the average. Capacity planning should
use measured peak patterns and load tests, not just daily totals.

### 2. High-level architecture

``` text
Clients
   |
Global DNS / CDN / WAF
   |
Regional Load Balancers / API Gateway
   |
Autoscaled Stateless API Fleet
   |
   +---------+-----------+
   |         |           |
 Redis    PostgreSQL   Message Broker
 Cache    Read/Write      |
             |         Workers
       Read Replicas
```

### 3. Scale the application tier

-   Keep services stateless.
-   Run multiple instances across failure zones.
-   Use horizontal autoscaling based on CPU, request concurrency,
    latency, and queue depth.
-   Use asynchronous I/O for I/O-bound workloads where the libraries are
    truly async.
-   Use process workers or multiple instances to use CPU cores for
    CPU-bound Python work.
-   Set worker concurrency based on downstream capacity, not just CPU
    count.

### 4. Protect the database

The database is often the bottleneck: - Use appropriate indexes and
query plans. - Avoid N+1 and unbounded queries. - Use pagination and
batching. - Pool connections carefully. - Use read replicas for suitable
read workloads. - Partition/shard only when a single database cannot
meet requirements and the access pattern supports it. - Keep
transactions short. - Use queues for burst absorption and asynchronous
writes where business semantics permit.

### 5. Cache hot reads

Use CDN for public cacheable content and Redis for shared application
data. Define TTL, invalidation, stampede protection, and tenant
isolation. Do not cache every response indiscriminately.

### 6. Apply backpressure

-   Queue non-urgent work.
-   Bound queue sizes and worker concurrency.
-   Reject or shed low-priority traffic under overload.
-   Use per-tenant quotas.
-   Protect downstream services with circuit breakers and bulkheads.
-   Set request and dependency timeouts.
-   Avoid unlimited retries, which amplify overload.

### 7. Optimize payload and network

-   Compress appropriate responses.
-   Use pagination and field selection.
-   Avoid oversized JSON payloads.
-   Reuse HTTP/database connections.
-   Use CDN and regional routing for geographically distributed users.

### 8. Reliability and observability

Track: - Request rate, errors, latency percentiles. - Saturation: CPU,
memory, worker queues, connection pools. - Database query latency,
locks, replication lag. - Cache hit ratio and evictions. - Queue lag and
consumer throughput. - Dependency error rates and timeout rates.

Set SLOs, load-test realistic traffic, run failure tests, and maintain
capacity headroom.

### 9. Python-specific considerations

-   Async endpoints help with high-concurrency I/O when all blocking
    operations are kept off the event loop.
-   A blocking database driver or HTTP client inside `async def` can
    stall the event loop.
-   Use multiple worker processes/replicas to use CPU cores.
-   Move CPU-heavy tasks to process workers or specialized compute
    services.
-   Tune database pools across all workers and replicas to stay within
    database limits.
-   Profile before optimizing interpreter-level details.

**Senior-level answer:** "I clarify whether the traffic is millions per
day or per second, model peak load, and identify the bottleneck. I scale
stateless API instances horizontally, protect the database with
efficient queries and pooling, cache measured hot reads, queue
asynchronous work, and enforce backpressure. I validate with load tests
and production metrics rather than assuming more instances solve
everything."

------------------------------------------------------------------------

## 147. How would you implement background processing?

Background processing moves work that does not need to complete within
the HTTP request into a durable queue and worker system.

### 1. When to use it

-   Sending email/SMS/push notifications.
-   Generating large reports or exports.
-   Image/video processing.
-   Data imports and batch jobs.
-   Webhook delivery.
-   Long-running third-party API operations.
-   Scheduled or recurring tasks.

Do not move work to a background queue if the client requires a
synchronous, strongly consistent result immediately.

### 2. Architecture

``` text
Client
  |
FastAPI
  |
Database transaction + Outbox
  |
Outbox Publisher
  |
Message Broker (RabbitMQ / Kafka / Redis)
  |
Worker Fleet (Celery / Dramatiq / custom consumers)
  |
External APIs / Object Storage / Database
```

For simple in-process work, FastAPI `BackgroundTasks` can be adequate.
It is not a durable distributed job queue: process restarts can lose
work, and it does not provide the full retry, scheduling, and
worker-management capabilities of a dedicated queue.

### 3. FastAPI BackgroundTasks example

``` python
from fastapi import BackgroundTasks, FastAPI

app = FastAPI()


def write_audit_log(order_id: str):
    # Short, best-effort work only.
    print(f"Order accepted: {order_id}")


@app.post("/orders", status_code=202)
def create_order(background_tasks: BackgroundTasks):
    order_id = "ord-123"

    # Persist the order before scheduling best-effort work.
    background_tasks.add_task(write_audit_log, order_id)

    return {"order_id": order_id, "status": "accepted"}
```

Do not use this for critical email/payment jobs that must survive
process crashes.

### 4. Celery example

Task module:

``` python
from celery import Celery

celery_app = Celery(
    "worker",
    broker="redis://localhost:6379/0",
    backend="redis://localhost:6379/1",
)

@celery_app.task(
    bind=True,
    autoretry_for=(TimeoutError, ConnectionError),
    retry_backoff=True,
    retry_jitter=True,
    max_retries=5,
)
def generate_report(self, report_id: str):
    report = repository.get_report(report_id)

    if report.status == "completed":
        return report.result_url

    result_url = report_service.generate(report)
    repository.mark_completed(report_id, result_url)

    return result_url
```

Enqueue from API:

``` python
@app.post("/reports", status_code=202)
def request_report():
    report = repository.create_report(status="queued")
    task = generate_report.delay(str(report.id))

    repository.attach_task_id(report.id, task.id)

    return {
        "report_id": str(report.id),
        "status": "queued",
        "status_url": f"/reports/{report.id}",
    }
```

This simplified example has a dual-write risk: the report can be
committed while publishing the task fails, or the task can be published
before the DB update commits. For critical jobs, create an outbox record
in the same database transaction and publish it asynchronously.

### 5. Job lifecycle

A useful state machine:

``` text
queued -> running -> succeeded
             |
             +-> retrying -> running
             |
             +-> failed / dead-letter
```

Persist job status and timestamps so clients and operators can inspect
progress. Use lease/visibility timeouts and heartbeats for long-running
jobs where supported.

### 6. Reliability patterns

**Idempotency** A task may be delivered more than once. Use a stable job
ID/business key and make the operation safe to repeat.

**Retries** Retry transient failures with bounded exponential backoff
and jitter. Do not retry permanent validation errors indefinitely.

**Dead-letter queue** After retries are exhausted, retain the failed
message for inspection and controlled replay.

**Timeouts** Set timeouts for external calls and task execution. Avoid
tasks that can run forever.

**Concurrency and prefetch** Tune worker concurrency and broker prefetch
based on task duration, memory use, and downstream capacity.

**Ordering** If order matters, partition by a stable key or serialize
processing for that entity. Do not assume a general-purpose queue
guarantees global order.

**Outbox** Commit business state and the event to publish in the same
database transaction. A separate publisher retries delivery. Consumers
deduplicate by event ID.

### 7. Outbox table sketch

``` sql
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    aggregate_type VARCHAR(100) NOT NULL,
    aggregate_id VARCHAR(100) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at TIMESTAMPTZ
);

CREATE INDEX idx_outbox_unpublished
ON outbox_events(created_at)
WHERE published_at IS NULL;
```

Business transaction:

``` python
with session.begin():
    order = create_order_record(session, payload)

    session.add(
        OutboxEvent(
            id=uuid4(),
            aggregate_type="order",
            aggregate_id=str(order.id),
            event_type="order.created",
            payload={"order_id": str(order.id)},
        )
    )
```

A publisher claims unpublished rows safely (for example, with
`FOR UPDATE SKIP LOCKED` where supported), publishes them, and marks
them delivered. The publisher can crash after publishing but before
marking the row; therefore consumers must be idempotent.

### 8. Scheduling

Use Celery Beat or a dedicated scheduler for recurring tasks. Ensure
only one logical schedule is active or use distributed
locking/deduplication to avoid duplicate scheduled work. Store schedule
definitions and execution history where business auditability matters.

### 9. Monitoring

Track: - Queue depth and oldest-message age. - Enqueue-to-start delay. -
Task duration and throughput. - Retry and failure rates. - Dead-letter
count. - Worker CPU/memory and concurrency. - External provider latency
and errors.

Alert on queue lag and failed critical jobs, not just worker process
health.

**Senior-level answer:** "I use a durable broker and independent workers
for critical or long-running work. The API persists the business request
and returns a job/resource ID. Tasks are idempotent, retry transient
failures with backoff, and route exhausted failures to a DLQ. For
reliable event publication I use an outbox, and I expose job status and
queue-lag metrics."

------------------------------------------------------------------------

# Architecture trade-offs to remember

  -----------------------------------------------------------------------
  Concern                 Common approach         Important trade-off
  ----------------------- ----------------------- -----------------------
  API scaling             Stateless horizontal    Downstream systems may
                          replicas                become bottlenecks

  Persistence             PostgreSQL              Strong relational
                                                  integrity; needs
                                                  query/index discipline

  Cache                   Redis cache-aside       Fast reads;
                                                  invalidation and
                                                  staleness complexity

  Async work              Broker + workers        Eventual completion,
                                                  retries, duplicate
                                                  delivery

  Service communication   HTTP + events           Simplicity vs
                                                  coupling/consistency

  Authentication          OIDC provider + API     External identity
                          validation              dependency and token
                                                  lifecycle

  Rate limiting           Shared Redis token      Redis dependency and
                          bucket                  key-cardinality
                                                  management

  Real-time delivery      WebSockets + broker     Connection management
                          fanout                  and slow-client
                                                  handling

  Analytics               Event pipeline          Delayed aggregation and
                                                  privacy obligations
  -----------------------------------------------------------------------

# Senior-level system-design checklist

Before finishing an interview answer, explicitly cover:

1.  Functional and non-functional requirements.
2.  Scale assumptions and peak-load estimates.
3.  API contracts and data ownership.
4.  Database schema, indexes, and pagination.
5.  Authentication, authorization, and tenant isolation.
6.  Cache keys, TTL, invalidation, and outage behavior.
7.  Queue delivery semantics, idempotency, retries, and DLQs.
8.  Concurrency, transactions, consistency, and ordering.
9.  Horizontal scaling, backpressure, and failure isolation.
10. Logs, metrics, traces, SLOs, and operational runbooks.
11. Deployment, migration, rollback, and disaster recovery.
12. Cost and complexity trade-offs.

## Suggested hands-on portfolio project

Build a **multi-tenant order platform** with FastAPI:

-   PostgreSQL as the source of truth.
-   SQLAlchemy 2.x and Alembic migrations.
-   JWT/OIDC authentication and tenant-scoped authorization.
-   Redis cache-aside for catalog reads.
-   Redis token-bucket rate limiting.
-   Celery workers for notifications and report generation.
-   RabbitMQ or Redis as a broker (choose one based on delivery needs).
-   Transactional outbox for order events.
-   Idempotent order creation and inventory reservation.
-   OpenAPI contract, pytest unit/integration/API tests.
-   Docker Compose for local development and CI checks.
-   Structured logs, Prometheus metrics, OpenTelemetry traces, and error
    monitoring.
-   Load tests for list/read endpoints and order creation.

This project lets you discuss API design, data modeling, security,
caching, concurrency, messaging, testing, deployment, and production
operations as one coherent system.