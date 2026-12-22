# Senior Python Developer Interview Guide

## Part 8 --- Django & Django REST Framework (Questions 106--117)

This guide covers Django's architecture, ORM, migrations, query
optimization, middleware, signals, authentication, and the core Django
REST Framework (DRF) components. Examples use modern Django conventions
and DRF.

> **Version note:** APIs and defaults can differ across Django and DRF
> releases. These examples use broadly established patterns; pin project
> dependencies and check the documentation for the versions you deploy.

------------------------------------------------------------------------

## 106. Explain Django architecture (MVT).

Django follows the **Model--View--Template (MVT)** pattern. It is
similar in purpose to MVC, but Django uses different naming:

-   **Model:** Defines application data, database tables, relationships,
    and data-level behavior.
-   **View:** Receives a request, coordinates business logic/data
    access, and returns a response.
-   **Template:** Renders presentation, usually HTML, using context
    data.
-   **URL dispatcher:** Maps URL patterns to view callables.
-   **Middleware:** Wraps request/response processing for cross-cutting
    behavior.

### Request lifecycle

1.  The web server forwards the request to Django.
2.  Django constructs an `HttpRequest`.
3.  Request middleware runs.
4.  URL resolver matches the URL to a view.
5.  The view validates input, calls services/models, and prepares a
    response.
6.  A template may render HTML, or the view may return JSON/another
    response.
7.  Response middleware runs.
8.  Django sends the response.

### Example

`models.py`:

``` python
from django.db import models

class Product(models.Model):
    name = models.CharField(max_length=150)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    is_active = models.BooleanField(default=True)

    def __str__(self):
        return self.name
```

`views.py`:

``` python
from django.shortcuts import render
from .models import Product

def product_list(request):
    products = Product.objects.filter(is_active=True).order_by("name")
    return render(
        request,
        "catalog/product_list.html",
        {"products": products},
    )
```

`urls.py`:

``` python
from django.urls import path
from . import views

urlpatterns = [
    path("products/", views.product_list, name="product-list"),
]
```

`templates/catalog/product_list.html`:

``` html
<h1>Products</h1>
<ul>
  {% for product in products %}
    <li>{{ product.name }} — {{ product.price }}</li>
  {% empty %}
    <li>No products found.</li>
  {% endfor %}
</ul>
```

### MVT vs MVC

  -----------------------------------------------------------------------
  MVC concept                         Django equivalent
  ----------------------------------- -----------------------------------
  Model                               Model

  Controller                          URL dispatcher + much of the view's
                                      request coordination

  View                                Template (presentation)

  Application logic                   Django view and supporting service
                                      code
  -----------------------------------------------------------------------

The naming is not a perfect one-to-one mapping. In Django, a "view" is
the request-handling callable, while a template is the presentation
layer.

**Senior-level discussion:** Django does not force all business logic
into views or model methods. For a large codebase, keep views thin and
move reusable business workflows into service functions/classes. Keep
database invariants in constraints and model/database logic where
appropriate.

------------------------------------------------------------------------

## 107. Django vs FastAPI?

Both can build APIs, but their design goals differ.

  -----------------------------------------------------------------------
  Area                    Django                  FastAPI
  ----------------------- ----------------------- -----------------------
  Philosophy              Batteries-included web  API-focused, modular
                          framework               framework

  Architecture            MVT, apps, ORM,         ASGI application,
                          middleware              routers, dependencies

  ORM                     Built-in Django ORM     No built-in ORM;
                                                  commonly SQLAlchemy

  Admin                   Built-in admin site     No built-in admin

  Authentication          Built-in users,         Security utilities;
                          sessions, permissions   authentication system
                                                  is assembled or
                                                  delegated

  Validation              Forms and model         Pydantic models
                          validation; DRF         
                          serializers for APIs    

  API documentation       Usually added through   OpenAPI generated from
                          DRF schema tooling      routes

  Async                   ASGI and async views;   Native async endpoint
                          some operations remain  model
                          sync-oriented           

  Best fit                Full business           Typed APIs, async
                          applications,           services, microservices
                          admin-heavy systems,    
                          CRUD platforms          
  -----------------------------------------------------------------------

### When would you choose Django?

-   The product needs a built-in admin interface, users, groups,
    permissions, ORM, migrations, and sessions.
-   The team wants a consistent, batteries-included architecture.
-   The application is a business platform with many CRUD workflows.

### When would you choose FastAPI?

-   The service is API-first and benefits from Pydantic schemas and
    dependency injection.
-   It has many async network/database interactions.
-   The system is split into small services with independently chosen
    persistence components.

### Interview answer

"I choose based on the application rather than assuming one framework is
always faster. Django provides an integrated ORM, admin, authentication,
and application conventions, which can speed up business applications.
FastAPI is attractive for typed API services, generated OpenAPI
contracts, and async I/O. In either framework, database design, query
efficiency, caching, and deployment architecture usually matter more
than the framework label."

------------------------------------------------------------------------

## 108. What is Django ORM?

Django ORM (Object-Relational Mapper) maps Python model classes to
relational database tables. It lets developers query and modify data
through Python expressions rather than manually writing SQL for every
operation.

### Define a model

``` python
from django.db import models

class Department(models.Model):
    name = models.CharField(max_length=100, unique=True)

class Employee(models.Model):
    name = models.CharField(max_length=120)
    email = models.EmailField(unique=True)
    salary = models.DecimalField(max_digits=12, decimal_places=2)
    department = models.ForeignKey(
        Department,
        on_delete=models.PROTECT,
        related_name="employees",
    )
    created_at = models.DateTimeField(auto_now_add=True)
```

### CRUD operations

``` python
# Create
department = Department.objects.create(name="Engineering")

employee = Employee.objects.create(
    name="Asha",
    email="asha@example.com",
    salary="120000.00",
    department=department,
)

# Read
employee = Employee.objects.get(pk=employee.pk)
engineering_employees = Employee.objects.filter(department__name="Engineering")

# Update
Employee.objects.filter(pk=employee.pk).update(salary="125000.00")

# Delete
Employee.objects.filter(pk=employee.pk).delete()
```

### Relationships

-   `ForeignKey`: many-to-one.
-   `OneToOneField`: one-to-one.
-   `ManyToManyField`: many-to-many.

### Aggregation and annotation

``` python
from django.db.models import Avg, Count

department_stats = (
    Department.objects
    .annotate(
        employee_count=Count("employees"),
        average_salary=Avg("employees__salary"),
    )
)
```

### Transactions

``` python
from django.db import transaction

@transaction.atomic
def transfer_employee(employee_id: int, target_department_id: int):
    employee = Employee.objects.select_for_update().get(pk=employee_id)
    target = Department.objects.get(pk=target_department_id)

    employee.department = target
    employee.save(update_fields=["department"])
```

`transaction.atomic` groups operations into a transaction.
`select_for_update()` obtains row-level locks on databases that support
it, and should be used with a clear transaction boundary.

### Why use the ORM?

-   Database portability across supported relational databases.
-   Parameterized queries and protection from common SQL injection
    patterns when used correctly.
-   Relationship handling and expressive filtering.
-   Migrations integrated with models.
-   Query composition and lazy evaluation.

**Important:** The ORM does not remove the need to understand SQL.
Inspect generated queries, indexes, execution plans, transaction
isolation, and database constraints for production systems.

------------------------------------------------------------------------

## 109. What are Django migrations?

Migrations are version-controlled instructions for evolving the database
schema as models change. They allow teams to apply and, where possible,
reverse schema changes in a controlled sequence.

### Typical workflow

``` bash
python manage.py makemigrations
python manage.py sqlmigrate catalog 0001
python manage.py migrate
python manage.py showmigrations
```

-   `makemigrations`: compares model state with migration history and
    creates migration files.
-   `sqlmigrate`: displays SQL Django plans to execute.
-   `migrate`: applies pending migrations.
-   `showmigrations`: shows migration application status.

### Example migration

``` python
from django.db import migrations, models

class Migration(migrations.Migration):
    dependencies = []

    operations = [
        migrations.CreateModel(
            name="Category",
            fields=[
                ("id", models.BigAutoField(primary_key=True, serialize=False)),
                ("name", models.CharField(max_length=100, unique=True)),
            ],
        ),
    ]
```

### Data migrations

Use `RunPython` for data transformations that need to accompany a schema
change.

``` python
from django.db import migrations

def populate_slug(apps, schema_editor):
    Article = apps.get_model("blog", "Article")
    for article in Article.objects.filter(slug=""):
        article.slug = f"article-{article.pk}"
        article.save(update_fields=["slug"])

def reverse_populate_slug(apps, schema_editor):
    # A reverse operation can be a no-op when the old data cannot be reconstructed.
    pass

class Migration(migrations.Migration):
    dependencies = [("blog", "0004_article_slug")]

    operations = [
        migrations.RunPython(populate_slug, reverse_populate_slug),
    ]
```

Use historical models from `apps.get_model()` inside migrations, not
imports of the current application model class. This keeps old
migrations stable as models evolve.

### Production best practices

1.  Commit migration files to version control.
2.  Review generated operations and SQL; autogeneration is not
    infallible.
3.  Back up data and test migrations on production-like data.
4.  Avoid destructive changes without a rollout plan.
5.  For zero/low-downtime changes, use an expand-and-contract sequence:
    -   Add a nullable/new column.
    -   Deploy code that can work with both old and new schema.
    -   Backfill data in batches.
    -   Switch reads/writes.
    -   Remove old schema in a later deployment.
6.  Run migrations as a controlled release step, not independently in
    every web worker at startup.
7.  Be careful with long locks and table rewrites on large tables.

------------------------------------------------------------------------

## 110. What is a QuerySet?

A Django `QuerySet` represents a database query. It is **lazy**:
building a queryset usually does not hit the database. The query
executes when the queryset is evaluated.

### Example

``` python
active_products = Product.objects.filter(is_active=True)  # Usually no query yet
cheap_products = active_products.filter(price__lt=100)    # Still lazy

for product in cheap_products:  # Query executes here
    print(product.name)
```

### Common evaluation triggers

-   Iteration (`for` loop).
-   `list(queryset)`.
-   `len(queryset)` (loads results).
-   `bool(queryset)`.
-   `repr(queryset)` in contexts that display it.
-   Indexing/slicing that requires database access.
-   Methods such as `get()`, `first()`, `count()`, and `exists()`
    execute queries.

### QuerySet chaining

``` python
products = (
    Product.objects
    .filter(is_active=True)
    .exclude(stock=0)
    .order_by("-created_at")
)
```

Each refinement returns a new queryset; it does not mutate the original
queryset.

### `count()` vs `len()` and `exists()` vs `bool()`

``` python
queryset = Product.objects.filter(is_active=True)

total = queryset.count()       # Database COUNT query
has_items = queryset.exists()  # Efficient existence query
```

Use `count()` when only the count is needed and `exists()` when only
existence is needed. If you already need all objects, evaluating once
and using `len()` may avoid an additional query.

### QuerySet caching

After a queryset is fully evaluated, Django generally caches its results
on that queryset instance. Reusing that same evaluated queryset can
reuse the cached objects. A newly constructed queryset normally executes
a new query.

### Useful methods

``` python
Product.objects.filter(category_id=5)
Product.objects.exclude(is_active=False)
Product.objects.get(pk=1)
Product.objects.order_by("-created_at")
Product.objects.values("id", "name")
Product.objects.values_list("id", flat=True)
Product.objects.only("id", "name")
Product.objects.defer("large_description")
Product.objects.aggregate(average_price=Avg("price"))
Product.objects.annotate(order_count=Count("orders"))
```

**Interview point:** A QuerySet is a composable query description, not
simply a Python list. Its lazy behavior helps Django combine filters and
database operations before execution.

------------------------------------------------------------------------

## 111. Difference between `select_related()` and `prefetch_related()`?

Both reduce the N+1 query problem, but they work differently.

-   `select_related()` performs SQL joins and is designed for
    single-valued relationships: `ForeignKey` and `OneToOneField`.
-   `prefetch_related()` runs separate queries and joins the results in
    Python. It supports many-valued relationships such as reverse
    foreign keys and many-to-many relations, and can also be used for
    single-valued relationships.

### Problem: N+1 queries

``` python
orders = Order.objects.all()

for order in orders:
    print(order.customer.name)
```

If there are N orders and customer access triggers a query per order,
the endpoint can execute approximately 1 + N queries.

### Fix with `select_related()`

``` python
orders = Order.objects.select_related("customer")

for order in orders:
    print(order.customer.name)
```

Django fetches the order and its customer in a joined query.

### Fix with `prefetch_related()`

Suppose each order has many items:

``` python
orders = Order.objects.prefetch_related("items")

for order in orders:
    for item in order.items.all():
        print(item.product_name)
```

Django fetches orders and related items separately, then associates them
in Python.

### Comparison

  -----------------------------------------------------------------------
  Feature                 `select_related()`      `prefetch_related()`
  ----------------------- ----------------------- -----------------------
  Mechanism               SQL JOIN                Separate queries +
                                                  Python association

  Best for                ForeignKey, OneToOne    ManyToMany, reverse
                                                  ForeignKey; also other
                                                  relations

  Query count             Usually one query for   Usually one query per
                          selected joins          prefetched relation
                                                  (may be more for nested
                                                  paths)

  Memory                  Joined rows may repeat  Holds related result
                          related columns         sets for association

  Filtering related       Use joins/filters in    Use `Prefetch` with a
  objects                 queryset                custom queryset
  -----------------------------------------------------------------------

### Custom prefetch

``` python
from django.db.models import Prefetch

orders = Order.objects.prefetch_related(
    Prefetch(
        "items",
        queryset=OrderItem.objects.filter(is_active=True).select_related("product"),
        to_attr="active_items",
    )
)

for order in orders:
    for item in order.active_items:
        print(item.product.name)
```

`to_attr` stores the prefetched results in a list attribute and avoids
ambiguity with the related manager's normal cache.

**Senior-level guidance:** Use Django Debug Toolbar, query logging, or
tracing to identify N+1 patterns. Do not add every possible relation to
`select_related`/`prefetch_related` without considering payload size and
memory usage.

------------------------------------------------------------------------

## 112. What is middleware in Django?

Django middleware is a layer of hooks around request/response
processing. Middleware can inspect or modify the request before the view
and the response after the view. It can also short-circuit request
handling by returning a response.

### Common built-in middleware

-   `SecurityMiddleware`: security-related response behavior.
-   `SessionMiddleware`: session support.
-   `CommonMiddleware`: common request/response features.
-   `CsrfViewMiddleware`: CSRF protection.
-   `AuthenticationMiddleware`: associates the authenticated user with
    the request (depends on session middleware).
-   `MessageMiddleware`: message framework support.

### Custom middleware example

``` python
import time
import uuid

class RequestMetricsMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        request.request_id = request.headers.get(
            "X-Request-ID",
            str(uuid.uuid4()),
        )
        start = time.perf_counter()

        response = self.get_response(request)

        duration_ms = (time.perf_counter() - start) * 1000
        response["X-Request-ID"] = request.request_id
        response["X-Process-Time-Ms"] = f"{duration_ms:.2f}"
        return response
```

Register it in `settings.py`:

``` python
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "myapp.middleware.RequestMetricsMiddleware",
]
```

### Middleware ordering

Request processing enters middleware from top to bottom, and response
processing unwinds in reverse order. Order matters---for example,
authentication middleware requires session middleware to run first.

### Sync and async middleware

Django supports synchronous and asynchronous request handling.
Middleware must declare/handle the appropriate callable style and
capabilities. A middleware component that forces sync/async adaptation
can add overhead. Use Django's documented middleware patterns for the
version in use.

**Do not:** Log passwords, authorization tokens, or sensitive request
bodies. Avoid expensive database work in middleware because it runs for
broad portions of traffic.

------------------------------------------------------------------------

## 113. What are Django signals?

Signals allow decoupled parts of an application to be notified when
certain events occur. Django provides built-in signals such as
`pre_save`, `post_save`, `pre_delete`, `post_delete`, and
request-related signals.

### Example: receiver after a model is saved

``` python
# signals.py
from django.db.models.signals import post_save
from django.dispatch import receiver
from .models import UserProfile

@receiver(post_save, sender=UserProfile)
def profile_saved(sender, instance, created, **kwargs):
    if created:
        print(f"Profile created for user {instance.user_id}")
```

Ensure the signal module is imported, commonly in the app configuration:

``` python
# apps.py
from django.apps import AppConfig

class ProfilesConfig(AppConfig):
    name = "profiles"

    def ready(self):
        from . import signals  # noqa: F401
```

### When are signals useful?

-   Small, decoupled reactions to model lifecycle events.
-   Updating a lightweight derived record.
-   Internal application notifications where the coupling is understood.

### Risks and limitations

-   Hidden control flow: saving a model can trigger work in another
    module.
-   Signals may run more often than expected.
-   `QuerySet.update()` and bulk operations do not call each model's
    `save()` and therefore do not emit the same model save signals.
-   A signal handler can introduce extra queries or unexpected latency.
-   Signals do not automatically make external side effects reliable.

### External side effects and `transaction.on_commit`

If a signal or service needs to enqueue work only after a database
transaction commits, use `transaction.on_commit()`:

``` python
from django.db import transaction

def create_order_and_schedule(order_data):
    with transaction.atomic():
        order = Order.objects.create(**order_data)

        transaction.on_commit(
            lambda: send_order_confirmation.delay(order.pk)
        )

    return order
```

This avoids publishing a task for a transaction that later rolls back.
For stronger delivery guarantees across database and broker failures,
use the **transactional outbox pattern**.

**Interview answer:** "Signals are useful for decoupled model lifecycle
hooks, but I avoid using them as a hidden service layer. For critical
business workflows I prefer explicit service calls, and for external
side effects I use `on_commit` or an outbox-based design."

------------------------------------------------------------------------

## 114. What are serializers in Django REST Framework?

A DRF serializer converts complex data such as model instances and
querysets into primitive Python data types suitable for rendering as
JSON, and validates incoming primitive data before creating or updating
objects.

### ModelSerializer example

``` python
from rest_framework import serializers
from .models import Product

class ProductSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = ["id", "name", "price", "is_active"]
        read_only_fields = ["id"]
```

### Use serializer for input validation

``` python
serializer = ProductSerializer(data={
    "name": "Keyboard",
    "price": "49.99",
    "is_active": True,
})

serializer.is_valid(raise_exception=True)
product = serializer.save()
```

`ModelSerializer` can infer fields and default create/update behavior
from a model. Custom behavior can be implemented by overriding
`create()` and `update()`.

### Custom field validation

``` python
class ProductSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = ["id", "name", "price"]

    def validate_price(self, value):
        if value <= 0:
            raise serializers.ValidationError("Price must be positive")
        return value

    def validate(self, attrs):
        # Object-level validation across multiple fields.
        if attrs.get("name", "").lower() == "free" and attrs.get("price", 0) > 0:
            raise serializers.ValidationError(
                {"name": "A product named 'free' must have zero price."}
            )
        return attrs
```

### Nested serializer

``` python
class OrderItemSerializer(serializers.ModelSerializer):
    class Meta:
        model = OrderItem
        fields = ["id", "product", "quantity"]

class OrderSerializer(serializers.ModelSerializer):
    items = OrderItemSerializer(many=True, read_only=True)

    class Meta:
        model = Order
        fields = ["id", "created_at", "items"]
```

For writable nested serializers, explicitly define how nested
create/update operations should work; DRF does not infer every complex
nested persistence behavior automatically.

### Serializer vs model

-   Model: persistence structure and database-level behavior.
-   Serializer: API representation, input validation, and conversion
    between primitive data and Python/model objects.

**Security:** Explicitly list serializer fields. Avoid
`fields = "__all__"` for public APIs unless you deliberately want every
model field exposed as the model evolves.

------------------------------------------------------------------------

## 115. What are APIView and ViewSet?

Both are DRF abstractions for implementing API endpoints, but they
provide different levels of structure.

### APIView

`APIView` is similar to Django's class-based views but adds DRF behavior
such as authentication, permissions, throttling, content negotiation,
and request parsing.

``` python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from rest_framework.permissions import IsAuthenticated

class ProductListCreateAPIView(APIView):
    permission_classes = [IsAuthenticated]

    def get(self, request):
        products = Product.objects.filter(is_active=True)
        serializer = ProductSerializer(products, many=True)
        return Response(serializer.data)

    def post(self, request):
        serializer = ProductSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        serializer.save()
        return Response(serializer.data, status=status.HTTP_201_CREATED)
```

### ViewSet

A `ViewSet` groups related actions around a resource. A `ModelViewSet`
supplies standard CRUD actions when its queryset and serializer are
configured.

``` python
from rest_framework.viewsets import ModelViewSet
from rest_framework.permissions import IsAuthenticated

class ProductViewSet(ModelViewSet):
    queryset = Product.objects.all().order_by("id")
    serializer_class = ProductSerializer
    permission_classes = [IsAuthenticated]
```

Register it with a router:

``` python
from rest_framework.routers import DefaultRouter
from .views import ProductViewSet

router = DefaultRouter()
router.register("products", ProductViewSet, basename="product")

urlpatterns = router.urls
```

A router maps standard actions to routes such as list, create, retrieve,
update, partial update, and destroy.

### Add a custom action

``` python
from rest_framework.decorators import action
from rest_framework.response import Response

class ProductViewSet(ModelViewSet):
    queryset = Product.objects.all()
    serializer_class = ProductSerializer

    @action(detail=True, methods=["post"])
    def deactivate(self, request, pk=None):
        product = self.get_object()
        product.is_active = False
        product.save(update_fields=["is_active"])
        return Response({"status": "deactivated"})
```

### Comparison

  -----------------------------------------------------------------------
  APIView                             ViewSet
  ----------------------------------- -----------------------------------
  Explicit HTTP methods (`get`,       Resource/action-oriented methods
  `post`, etc.)                       

  Fine-grained control over each      Convenient for standard CRUD
  endpoint                            

  URL patterns are commonly explicit  Routers generate URL patterns

  Useful for custom workflows         Useful for resource APIs
  -----------------------------------------------------------------------

**Senior-level guidance:** Do not use `ModelViewSet` automatically for
every endpoint. Restrict exposed actions and queryset scope. Use
`get_queryset()` to enforce tenant/ownership filtering, and use
permissions for authorization.

------------------------------------------------------------------------

## 116. How does Django authentication work?

Django includes a user model, password hashing, sessions, authentication
backends, groups, and permissions.

### Typical session authentication flow

1.  User submits credentials.
2.  `authenticate()` checks the credentials using configured
    authentication backends.
3.  `login()` stores the user's identity in the session.
4.  Session middleware manages the session cookie.
5.  Authentication middleware attaches the user to `request.user` on
    subsequent requests.
6.  `logout()` clears the session.

### Example login and logout views

``` python
from django.contrib.auth import authenticate, login, logout
from django.http import JsonResponse
from django.views.decorators.http import require_POST

@require_POST
def login_view(request):
    username = request.POST.get("username")
    password = request.POST.get("password")

    user = authenticate(request, username=username, password=password)
    if user is None:
        return JsonResponse({"detail": "Invalid credentials"}, status=401)

    login(request, user)
    return JsonResponse({"detail": "Logged in"})

@require_POST
def logout_view(request):
    logout(request)
    return JsonResponse({"detail": "Logged out"})
```

For browser session authentication, use HTTPS, secure cookie settings,
CSRF protection, and appropriate SameSite policy. Do not disable CSRF
protection simply to make a frontend request work.

### Password handling

Django stores password hashes, not plaintext passwords. Use the user
model's `set_password()` method:

``` python
from django.contrib.auth import get_user_model

User = get_user_model()

user = User(username="asha", email="asha@example.com")
user.set_password("a-strong-password")
user.save()
```

Do not assign a raw password directly to `user.password`.

### Groups and permissions

Django supports model permissions such as `add`, `change`, `delete`, and
`view`, and groups can collect permissions.

``` python
from django.contrib.auth.decorators import permission_required

@permission_required("catalog.change_product", raise_exception=True)
def update_product(request, product_id):
    ...
```

### DRF authentication

DRF supports authentication classes such as:

-   `SessionAuthentication`-   `BasicAuthentication` (use only over HTTPS and with a suitable
    threat model)
-   `TokenAuthentication`
-   Third-party JWT authentication packages

Example settings:

``` python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.SessionAuthentication",
        "rest_framework.authentication.TokenAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
}
```

For JWT, use a maintained package such as Simple JWT and configure token
expiry, signing keys, refresh rotation, and revocation according to the
application's security requirements.

**Authentication vs authorization:** - Authentication: Who is the
caller? - Authorization: What is the caller allowed to do?

Authentication alone does not protect an object from insecure direct
object reference (IDOR). Always scope object lookups and enforce
object-level permissions.

------------------------------------------------------------------------

## 117. How do you optimize slow Django queries?

Start by measuring. Determine which endpoint is slow, identify the SQL
queries it executes, inspect query plans, and distinguish database
latency from Python serialization, network, and template rendering time.

### 1. Find the expensive queries

Useful tools include: - Django Debug Toolbar in development. - Django
database query logging (carefully configured). - APM/distributed
tracing. - Database slow-query logs. - `QuerySet.explain()` for query
plans.

``` python
queryset = Order.objects.filter(status="pending").order_by("-created_at")
print(queryset.explain())
```

Use `analyze=True` only where supported and appropriate; it can execute
the query and may have operational impact.

### 2. Fix N+1 queries

Bad:

``` python
orders = Order.objects.all()

for order in orders:
    print(order.customer.email)
    for item in order.items.all():
        print(item.product.name)
```

Better:

``` python
orders = (
    Order.objects
    .select_related("customer")
    .prefetch_related("items__product")
)

for order in orders:
    print(order.customer.email)
    for item in order.items.all():
        print(item.product.name)
```

### 3. Fetch only required fields

``` python
products = Product.objects.only("id", "name", "price")
```

Or return primitive values directly:

``` python
products = Product.objects.values("id", "name", "price")
```

Be careful with `only()` and `defer()`: accessing a deferred field later
can cause another query per object.

### 4. Add appropriate indexes

``` python
class Order(models.Model):
    status = models.CharField(max_length=20)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        indexes = [
            models.Index(fields=["status", "-created_at"]),
        ]
```

Index columns used in frequent filters, joins, and ordering, but account
for write overhead and storage. A composite index's column order
matters; validate with real query plans.

### 5. Use pagination

Avoid loading an unbounded number of rows:

``` python
from django.core.paginator import Paginator

def order_list(request):
    queryset = Order.objects.order_by("-created_at", "-id")
    page = Paginator(queryset, 50).get_page(request.GET.get("page"))
    return render(request, "orders/list.html", {"page": page})
```

For large datasets, consider keyset/cursor pagination instead of
high-offset pagination.

### 6. Use database aggregation

Avoid pulling all rows into Python just to calculate totals:

``` python
from django.db.models import Sum, Count

summary = Order.objects.filter(status="paid").aggregate(
    order_count=Count("id"),
    revenue=Sum("total_amount"),
)
```

Use `annotate()` when a calculated value is needed per row/group.

### 7. Avoid unnecessary saves and queries

``` python
product.name = "Updated name"
product.save(update_fields=["name"])
```

`update_fields` can limit updated columns. For bulk updates:

``` python
Product.objects.filter(category_id=10).update(is_active=False)
```

Bulk operations can bypass model `save()` methods and signals, so do not
rely on those hooks for required business behavior.

### 8. Cache suitable reads

Use local memory for process-local short-lived caching or Redis for
shared cache data across workers. Define TTL and invalidation rules.
Cache keys must include tenant/user context when results are
permission-dependent.

### 9. Reduce serializer and template overhead

-   Avoid serializers that trigger queries for every related object.
-   Use `select_related`/`prefetch_related` for nested serializers.
-   Avoid expensive computed properties in loops.
-   Return only fields clients need.
-   Profile Python-level transformations and JSON rendering.

### 10. Manage transactions and connections

-   Keep transactions short.
-   Avoid holding locks while making external network calls.
-   Configure persistent connections and database connection limits
    appropriately for the deployment.
-   Use connection pooling where supported and suitable.
-   Monitor lock waits and connection pool saturation.

### Example: optimizing a DRF list endpoint

``` python
from rest_framework.generics import ListAPIView
from rest_framework.permissions import IsAuthenticated

class OrderListAPIView(ListAPIView):
    serializer_class = OrderSerializer
    permission_classes = [IsAuthenticated]

    def get_queryset(self):
        return (
            Order.objects
            .filter(customer__user=self.request.user)
            .select_related("customer")
            .prefetch_related("items__product")
            .only(
                "id",
                "status",
                "created_at",
                "customer__id",
                "customer__user_id",
                "items__id",
                "items__order_id",
                "items__product_id",
                "items__product__id",
                "items__product__name",
            )
            .order_by("-created_at", "-id")
        )
```

This example demonstrates ownership scoping and eager loading. The exact
`only()` fields must match what the serializer accesses; omitting needed
fields can trigger deferred-field queries. In practice, profile the
serializer and query count before adding field restrictions.

### Senior-level optimization answer

"I first reproduce the slow endpoint and inspect traces, query count,
and SQL execution plans. I look for N+1 queries, missing indexes,
unbounded result sets, and repeated computation. I then apply eager
loading, pagination, aggregation, selective fields, or caching based on
evidence. Finally, I compare p95/p99 latency, query count, database
load, and memory under a representative load test."

------------------------------------------------------------------------

# Django & DRF quick comparison

  Component        Responsibility
  ---------------- -------------------------------------------------
  Model            Data structure and persistence mapping
  QuerySet         Lazy, composable database query
  Migration        Versioned schema/data change
  Middleware       Cross-cutting request/response processing
  Signal           Event notification between decoupled components
  Serializer       API input validation and output representation
  APIView          Explicit HTTP-method-based API view
  ViewSet          Resource/action-oriented API view
  Authentication   Identifies the caller
  Permission       Determines allowed actions

# Senior-level interview checklist

Be ready to explain or implement:

1.  Django MVT request lifecycle and where business logic belongs.
2.  Django vs FastAPI trade-offs for a real project.
3.  ORM relationships, transactions, constraints, and QuerySet
    evaluation.
4.  `select_related` vs `prefetch_related`, with an N+1 example.
5.  Migration review, data migrations, and zero-downtime schema
    evolution.
6.  Middleware order and sync/async middleware considerations.
7.  Signals vs explicit service-layer calls and `transaction.on_commit`.
8.  DRF serializers, validation, nested writes, and field exposure.
9.  APIView vs ViewSet and router behavior.
10. Django sessions, password hashing, groups, permissions, and DRF
    authentication.
11. Object-level authorization and tenant-aware queryset filtering.
12. Query profiling, indexes, pagination, aggregation, caching, and load
    testing.

## Suggested hands-on project

Build a **multi-tenant order management API** using Django and DRF:

-   Django models for tenants, users, products, orders, and order items.
-   PostgreSQL with migrations and constraints.
-   DRF ModelSerializers with explicit read/write fields.
-   ViewSets and routers for standard resources; APIViews for custom
    workflows.
-   Session or token/JWT authentication.
-   Role and object-level permissions.
-   Tenant-scoped querysets to prevent cross-tenant access.
-   Pagination and search/filtering.
-   `select_related` and `prefetch_related` for order list performance.
-   Redis cache for appropriate read endpoints.
-   Celery for report generation and email delivery.
-   Tests for serializers, permissions, query counts, and transaction
    behavior.

This gives you realistic senior-level examples involving architecture,
data integrity, API design, security, query optimization, and background
processing.