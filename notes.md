# Backend Engineering Notes

---

## Table of Contents

1. [Backend Overview](#1-backend-overview)
2. [HTTP Protocol](#2-http-protocol)
3. [Routing](#3-routing)
4. [Serialization & Deserialization](#4-serialization--deserialization)
5. [Authentication & Authorization](#5-authentication--authorization)
6. [Data Validation & Transformation](#6-data-validation--transformation)
7. [Middleware](#7-middleware)
8. [Context Propagation](#8-context-propagation)
9. [Backend Architecture: Handlers, Services, Repositories](#9-backend-architecture-handlers-services-repositories)
10. [CRUD Operations](#10-crud-operations)
11. [REST API Design](#11-rest-api-design)
12. [Caching](#12-caching)
13. [Task Queues & Background Processing](#13-task-queues--background-processing)
14. [Elasticsearch & Full-Text Search](#14-elasticsearch--full-text-search)
15. [Configuration Management](#15-configuration-management)
16. [Logging, Monitoring & Observability](#16-logging-monitoring--observability)
17. [Error Handling Strategies](#17-error-handling-strategies)

---

## 1. Backend Overview

### What is the Backend?

The backend is the **server-side part** of an application that handles data processing, business logic, and communication with databases and services behind the scenes. It powers what the frontend displays by receiving requests, performing operations, and returning responses securely and efficiently.

### How the Backend Works

At a high level, the backend consists of servers, application code, databases, and APIs:

- **Routing:** Request is routed to application logic
- **Business Logic:** Domain rules and workflows are applied
- **Data Access:** Backend reads/writes data through databases
- **Integrations:** External APIs (payments, email) are called when required
- **Response:** Serialized results (e.g., JSON) returned with HTTP status code

**Common server-side languages:** Node.js, Python, Java, Ruby, PHP, C#  
**Common frameworks:** Express, Django, Spring, Rails, ASP.NET

### Step-by-Step Request Flow

| Step | Description |
|------|-------------|
| Request Handling | Client sends an HTTP(S) request to a server endpoint |
| Routing | Request (URL + method) is routed to a controller/handler |
| Authentication/Authorization | Identity verified, access checked |
| Business Logic | Domain rules, transformations, workflows executed |
| Data Access | Read/write via databases or data stores |
| Integrations | External APIs called when required |
| Response | HTTP status code + serialized body returned |
| Observability | Logging, metrics, tracing record behavior |

### Benefits

- **Robustness:** Centralized business logic enforces consistent rules
- **Security:** Server-side controls protect data with defense-in-depth
- **Scalability:** Architectures scaled horizontally or via services
- **Reuse:** APIs allow multiple frontends to share the same capabilities

### Challenges

- **Complexity:** Distributed systems and integrations add overhead
- **Concurrency:** High traffic, consistency, and transaction demands
- **Performance tuning:** Query optimization, caching, network overhead
- **Security risks:** Injection, broken authentication, data exposure

---

## 2. HTTP Protocol

### Foundation: Resources vs. Representations

- **Resource:** The "target" of an HTTP request — an abstract entity (user profile, search result) identified by a URI
- **Representation:** Information that reflects the state of a resource in a format (JSON, HTML, JPEG) that can be transferred
- **Selected Representation:** When a resource has multiple versions, the server uses content negotiation to choose the most applicable one

### Architecture Principles

#### Statelessness

Every request must be **entirely self-contained** — the server retains no record of the transaction. Subsequent requests from the same client are treated as brand new events.

**Benefits:**
- **Architectural Simplicity:** Removes need to store session state
- **Scalability:** Requests can be distributed across multiple server instances

#### Client-Server Model

- Client (browser) initiates communication by sending a request
- Server receives and processes the request, returning a response
- HTTP primarily relies on **TCP** as its transport layer

### HTTP Versions

| Version | Key Features |
|---------|-------------|
| HTTP/1.0 | Simple request-response; each request needed a new TCP connection |
| HTTP/1.1 | Persistent connections, chunked transfer encoding, cache controls |
| HTTP/2 | Multiplexing — multiple requests/responses over one connection |
| HTTP/3 | Uses QUIC (built on UDP); faster handshake, better packet loss handling |

### HTTP Methods

| Method | Purpose | Idempotent? | Safe? |
|--------|---------|-------------|-------|
| GET | Information retrieval | Yes | Yes |
| HEAD | Same as GET, no body returned | Yes | Yes |
| POST | Create resource / process data | No | No |
| PUT | Complete state replacement | Yes | No |
| PATCH | Partial resource modification | No | No |
| DELETE | Remove resource | Yes | No |
| OPTIONS | Query server capabilities (CORS preflight) | Yes | Yes |

#### PATCH vs PUT Explained

```json
// Original resource
{ "name": "Siddharth", "email": "sid@email.com", "age": 20 }

// PATCH request — partial update
{ "name": "Tony" }
// Result: { "name": "Tony", "email": "sid@email.com", "age": 20 }

// PUT request — complete replacement
{ "name": "tony", "email": "tony@email.com" }
// Result: { "name": "tony", "email": "tony@email.com" }  ← age is removed
```

### HTTP Headers

Headers act as metadata on the "envelope" of a request — they convey the target URI, data format, authentication credentials, and caching instructions.

**Header Categories:**

| Type | Description |
|------|-------------|
| Request Headers | Define client expectations (e.g., `GET /index.html`) |
| General Headers | Overarching metadata (e.g., timestamps) |
| Representation Headers | Describe data format (`Content-Type: application/json`) |
| Security Headers | Mandate encrypted connections via HTTPS |

### Content Negotiation

Clients express preferences using `Accept-` headers and quality factors (`q`):

```
Accept: text/html, text/plain;q=0.5
Accept-Language: en
Accept-Encoding: gzip
```

### HTTP Status Codes

| Class | Range | Meaning | Examples |
|-------|-------|---------|---------|
| Informational | 1xx | Request received, continue | 100 Continue |
| Success | 2xx | Request processed successfully | 200 OK, 201 Created, 204 No Content |
| Redirection | 3xx | Further action required | 301 Moved Permanently, 304 Not Modified |
| Client Error | 4xx | Issue in the client's request | 400 Bad Request, 404 Not Found, 429 Too Many Requests |
| Server Error | 5xx | Failure on server side | 500 Internal Error, 503 Unavailable |

### CORS (Cross-Origin Resource Sharing)

Browsers implement the **same-origin policy** — scripts on one domain cannot access resources on a different domain. CORS uses the `OPTIONS` method (preflight) to negotiate permissions.

**Simple Request:**
```http
GET /api/products/123 HTTP/1.1
Host: api.anotherdomain.com
Origin: client.com
Accept: application/json
```

**Preflight Request** (triggered by unsafe methods, custom headers, or `application/json` content-type):
```http
OPTIONS services/api.server.com HTTP/1.1
Access-Control-Request-Method: PUT, DELETE
Access-Control-Request-Headers: Authorization
```

### Security & TLS

- **HTTPS** = HTTP + TLS encryption layer
- SSL is legacy; **TLS** is the modern secure standard
- Prevents tampering, unauthorized access, and man-in-the-middle attacks

---

## 3. Routing

### What is Routing?

Routing defines **where** an HTTP request is directed within the application. The combination of intent (HTTP method) and route (URI) acts as a unique key that dispatches the request to the correct handler.

```
GET /api/profile/me  →  Fetch user profile
POST /api/profile    →  Update user profile
```

### Route Handler Example (GET)

```javascript
app.get('/api/profile/me', (c) => {
  return c.json({
    name: 'Steve Rogers',
    role: 'Captain America',
    team: 'Avengers'
  });
});
```

### Route Handler Example (POST)

```javascript
app.post('/api/profile', async (c) => {
  const body = await c.req.json();
  return c.json({
    message: 'Profile updated successfully',
    data: body
  });
});
```

### Types of Routing

#### Static Routing
Routes with no variable parameters:
```
GET /api/profile/me
```

#### Dynamic Routing
URI segments that change based on the specific resource:
```
GET /api/profile/:id
GET /api/profile/101  →  retrieves profile for user 101
```

#### Query Parameters
Used to pass auxiliary data in GET requests:
```javascript
app.get('/api/search', (c) => {
  const query = c.req.query('query');
  return c.json({ message: `You searched for: ${query}` });
});
// Request: /api/search?query=batman
```

#### Nested Routes
Hierarchical URI structure:
```
/api/profile/me/12/posts/101
│              │   └── Post 101 for user 12
│              └── User ID 12
└── Base endpoint
```

#### Route Versioning
```
/api/v1/profile/me   ←  Version 1
/api/v2/profile/me   ←  Version 2 (new features without breaking legacy clients)
```

#### Catch-All Routes
```javascript
app.all('*', (c) => {
  return c.json({
    error: 'Route not found',
    availableEndpoints: ['/api/profile/me', '/api/profile/:id']
  }, 404);
});
```
- `*` wildcard matches all unhandled URIs
- `app.all()` dispatches handlers for any HTTP method

---

## 4. Serialization & Deserialization

### Core Concepts

- **Serialization:** Converting an object's state into a byte stream for storage or transmission
- **Deserialization:** Reverse process — converting a byte stream back into a functional in-memory object

Networks only transfer bits and bytes, so all complex data structures must be serialized before transmission.

### Common Formats

#### Text-Based (Human-Readable)

| Format | Use Case |
|--------|---------|
| **JSON** | Lightweight; industry standard for REST APIs |
| **XML** | Highly structured; used in SOAP APIs |
| **YAML** | Human-friendly; used in configuration and DevOps |

#### Binary (High-Performance)

| Format | Use Case |
|--------|---------|
| **Protobuf** | Schema-based; used in gRPC for internal communication |
| **Avro** | Dynamic schemas; used in big data environments |
| **MessagePack** | JSON-like structure with binary speed |

### Format Comparison

| Feature | JSON / XML (Text) | Protobuf / Avro (Binary) |
|---------|-------------------|--------------------------|
| Human Readable | Yes | No |
| Payload Size | Larger | Compact / Smaller |
| Parsing Speed | Slower | Faster |
| Use Case | Public APIs, Web Browsers | Internal Microservices, Big Data |

### API Lifecycle

1. **Client Serialize:** Login credentials → JSON
2. **Server Deserialize:** JSON → `LoginRequest` object
3. **Server Serialize:** Result → byte stream
4. **Client Deserialize:** byte stream → UI update

### Engineering Considerations

- **Performance:** Serialization is CPU and memory intensive
- **Versioning:** Adding/renaming fields can break older clients
- **Security:** Insecure deserialization is a critical vulnerability — only deserialize from trusted sources
- **Platform Dependencies:** Cross-language compatibility issues in distributed systems

---

## 5. Authentication & Authorization

### AuthN vs AuthZ

| Feature | Authentication (AuthN) | Authorization (AuthZ) |
|---------|----------------------|----------------------|
| Question | *Who are you?* | *What can you do?* |
| Purpose | Verifying identity | Deciding access level |
| Methods | Passwords, Biometrics, MFA, 2FA | RBAC, Scopes, Permissions |
| Timing | Occurs first | Occurs after identity confirmed |
| Example | Logging into a bank app | App allowing balance view but not account deletion |

### Single Sign-On (SSO)

SSO allows users to **sign in once** to an Identity Provider (IdP) and gain access to multiple Service Providers (SPs) without re-entering credentials.

**Key Roles:**
- **Identity Provider (IdP):** Stores digital identities, verifies credentials, issues tokens
- **Service Provider (SP):** Delegates authentication to IdP, grants access based on tokens

### Authentication & Authorization Standards

#### SAML (Security Assertion Markup Language)
- XML-based standard for Authentication and SSO
- **How it works:** SP sends SAML request → IdP authenticates → IdP sends signed XML assertion
- **Best for:** Enterprise environments with central user databases
- **Limitations:** Complex, large XML payloads, not suited for modern API communication

#### OAuth 2.0
- Industry standard for **delegated authorization**
- Allows third-party apps to access specific data without the user's password
- Introduces **Refresh Tokens** for seamless re-authentication
- **Best for:** Modern web/mobile apps and API-to-API communication

#### OpenID Connect (OIDC)
- Identity layer built **on top of OAuth 2.0**
- Provides an **ID Token** (JWT) that tells the app **who the user is**
- **Best for:** "Login with Google/Facebook" functionality

### JSON Web Tokens (JWT)

A compact, self-contained way to securely send information as a JSON object. Enables **stateless authentication** — no server-side session storage needed.

**JWT Structure:**
```
Header.Payload.Signature
```

| Part | Content |
|------|---------|
| **Header** | Token type + signing algorithm (e.g., HS256) |
| **Payload** | Claims: user ID, expiration (`exp`), issuer (`iss`) |
| **Signature** | Verifies sender legitimacy and message integrity |

**Signing Methods:**
- **Symmetric (HMAC):** Same secret key for signing and verification — fast but risky if key exposed
- **Asymmetric (RSA):** Private key signs, Public key verifies — ideal for distributed systems

### Choosing the Right Strategy

| Project Type | Recommended Standard | Why |
|-------------|---------------------|-----|
| Enterprise Internal Tools | SAML | Robust cross-domain SSO |
| Public API / Third-Party | OAuth 2.0 | Fine-grained access control |
| Mobile App / SPA with Social Login | OIDC | Combines identity + authorization |
| Stateless Microservices | JWT | No server-side session storage |

### Best Practices

- **Always Use HTTPS:** Encrypt tokens during transmission
- **Secure Token Storage:** Use `HttpOnly` cookies to prevent XSS attacks
- **Separate Concerns:** Treat authentication and authorization as distinct steps

---

## 6. Data Validation & Transformation

### Why Validation Matters

Data validation ensures that input data adheres to expected structural and semantic rules. Without it, systems are exposed to security vulnerabilities, logic errors, and integrity failures.

**Core Benefits:**
- Mitigation of corrupt data at the entry point
- Optimized user experience with actionable feedback
- Reduced attack surface for injection exploits
- Reliable data integrity throughout the pipeline

### Validation with TypeScript & Zod

```typescript
export enum CountryEnum {
  Afghanistan = "Afghanistan",
  Denmark = "Denmark",
  // ...
}

export const countryCityMap: Partial<Record<CountryEnum, Record<string, string>>> = {
  Denmark: { CPH: "Copenhagen", AAR: "Aarhus" }
};

const siteAddressZodSchema = z.object({
  country: z.nativeEnum(CountryEnum),
  city: z.string().min(1)
}).refine((data) => {
  return countryCityMap[data.country]?.[data.city] !== undefined;
}).transform((data) => ({
  ...data,
  city: countryCityMap[data.country][data.city]
}));

// Input:  { country: "Denmark", city: "CPH" }
// Output: { country: "Denmark", city: "Copenhagen" }
```

### Classification of Validations

#### 1. Syntactic Validation
Verifies data adheres to a predefined structure or format.

```go
emailRegex := regexp.MustCompile(`^[a-zA-Z0-9._%+\-]+@[a-zA-Z0-9.\-]+\.[a-zA-Z]{2,}$`)
if !emailRegex.MatchString(req.Email) {
   return errors.New("invalid email format")
}
```

#### 2. Semantic Validation
Ensures data is logically consistent within the application domain.

```go
if user.DOB.After(time.Now()) {
   return errors.New("date of birth cannot be in the future")
}
```

#### 3. Type Validation
Guarantees input data types match the server's expected schema — prevents runtime panics.

### Data Transformation

Converts arbitrary client data into standardized representations.

**Pagination Management:**
```go
page, err := strconv.Atoi(pageStr)
if err != nil || page <= 0 { page = 1 }
limit, err := strconv.Atoi(limitStr)
if err != nil || limit <= 0 { limit = 10 }
```

**Data Normalization (Email):**
```go
user.Email = strings.ToLower(user.Email)
// Ensures "RANDOM@test.com" and "random@test.com" are treated as the same identity
```

### Architectural Integration (Go)

```
repository/user_repository.go
service/user_service.go
controller/user_controller.go
middleware/validation.go
```

**Middleware Pipeline:**
```go
http.HandleFunc("/api/validations", validationMiddleware(userController))

func validationMiddleware(next http.HandlerFunc) http.HandlerFunc {
  return func(w http.ResponseWriter, r *http.Request) {
    var req ValidationRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil { return }
    req.Email = strings.ToLower(req.Email)
    if err := validateRequest(req); err != nil { http.Error(w, err.Error(), 400); return }
    ctx := context.WithValue(r.Context(), "validatedData", req)
    next(w, r.WithContext(ctx))
  }
}
```

### Validation Best Practices

- **Fail Fast:** Intercept invalid data at the entry point
- **Meaningful Semantics:** Provide detailed, actionable error messages
- **Schema Proximity:** Enforce validation rules at the schema level
- **Enum Utilization:** Use constants to restrict inputs to verified datasets
- **Centralized Logic:** Maintain single sources of truth for validation rules

---

## 7. Middleware

### What is Middleware?

Middleware is a function or series of functions that **process HTTP interactions** — modifying the request before it reaches a handler, or altering the response before client delivery. It handles cross-cutting concerns without modifying route logic.

### Common Use Cases

| Use Case | Description |
|----------|-------------|
| Auth Verification | Ensures only authorized identities access resources |
| System Logging | Captures IP, request latency, metadata |
| Error Orchestration | Centralizes error handling for semantic consistency |
| Payload Compression | Optimizes response sizes |
| Rate Limiting | Defensive throttling to prevent resource abuse |
| Caching | Serves frequent requests from temporary storage |
| Request Validation | Enforces structural and semantic compliance |

### Execution Order Matters

```javascript
app.use(logRequest);       // 1. Log first
app.use(authenticateUser); // 2. Then authenticate
app.use(rateLimit);        // 3. Then rate limit
```

> Swapping authentication and rate-limiting could allow unauthenticated traffic to trigger throttling and waste resources.

### The `next()` Function

```javascript
app.use((req, res, next) => {
  // do something
  next(); // pass control to the next middleware
});
```

`next()` signals that middleware has completed and delegates control to the subsequent function in the pipeline.

### Framework Examples

**Express (Node.js):**
```javascript
app.use(compression());
app.use((req, res, next) => { next(); });
app.get('/home', (req, res) => { res.send('Welcome to Home Page'); });
```

**ASP.NET (.NET):**
```csharp
app.UseResponseCompression();
app.Use(async (context, next) => { await next(); });
app.MapGet("/home", () => "Welcome to Home Page");
```

**Go Fiber:**
```go
app.Use(compress.New());
app.Use(func(c *fiber.Ctx) error { return c.Next() });
app.Get("/home", func(c *fiber.Ctx) error { return c.SendString("Welcome") });
```

### Practical Examples (Node.js / Express)

**Logging Middleware:**
```javascript
function logRequests(req, res, next) {
  console.log(`${req.method} ${req.url}`);
  next();
}
app.use(logRequests);
```

**Authentication Middleware:**
```javascript
function authenticate(req, res, next) {
  const authToken = req.headers['authorization'];
  if (authToken === 'mysecrettoken') { next(); }
  else { res.status(401).send('Unauthorized'); }
}
```

**Error Handling Middleware:**
```javascript
function errorHandler(err, req, res, next) {
  console.error(err.stack);
  res.status(500).send('Internal Failure');
}
app.use(errorHandler); // Must be placed LAST
```

**JSON Parsing:**
```javascript
app.use(express.json());
app.post('/data', (req, res) => {
  console.log(req.body);
  res.send('Received');
});
```

---

## 8. Context Propagation

### Go: Context over HTTP

Go's built-in `context` package (Go 1.7+) is a foundational mechanism for propagating request-scoped metadata across functions and service boundaries.

```go
func WithID(ctx context.Context, id string) context.Context {
    return context.WithValue(ctx, contextIDKey, id)
}

func IDFromContext(ctx context.Context) string {
    v := ctx.Value(contextIDKey)
    if v == nil { return "" }
    return v.(string)
}
```

**HTTP Transport (serialize context into outgoing headers):**
```go
type Transport struct { Base http.RoundTripper }
func (t *Transport) RoundTrip(r *http.Request) (*http.Response, error) {
    rid := request.IDFromContext(r.Context())
    if rid != "" { r.Header.Add("request-id", rid) }
    return t.Base.RoundTrip(r)
}
```

**HTTP Handler (reconstruct context from incoming headers):**
```go
type Handler struct { Base http.Handler }
func (h *Handler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    rid := r.Header.Get("request-id")
    if rid != "" { r = r.WithContext(request.WithID(r.Context(), rid)) }
    h.Base.ServeHTTP(w, r)
}
```

### Node.js: `AsyncLocalStorage`

`AsyncLocalStorage` from `node:async_hooks` provides per-request context propagation without parameter drilling.

```javascript
import { AsyncLocalStorage } from 'node:async_hooks';

const store = new AsyncLocalStorage();

app.post('/preview', (req, res) => {
  store.run({ draftData: req.body }, () => {
    addEventToCalendar(); // accesses store internally via getStore()
    res.json({ success: true });
  });
});

function addEventToCalendar() {
  const { draftData } = store.getStore(); // no parameter drilling needed
}
```

> "Each instance of AsyncLocalStorage maintains an independent storage context. Multiple instances can safely exist simultaneously without risk of interfering with each other's data."

---

## 9. Backend Architecture: Handlers, Services, Repositories

### Request Lifecycle

```
Client → Router → Middleware (CORS, Auth, Logging) → Handler → Service → Repository → Database → Response
```

### Layer Responsibilities

| Layer | Primary Responsibility | Technical Scope |
|-------|----------------------|-----------------|
| Handler | Input/output serialization, HTTP orchestration | Request/Response objects |
| Service | Core business logic and domain processing | Internal system operations |
| Repository | Data persistence and database interactions | SQL queries, data stores |
| Middleware | Management of cross-cutting concerns | Logging, auth, error handling |
| Context | State management for individual requests | Shared request state |

### Handler / Controller Layer

**Responsibilities:**
1. **Extract Data** — Query params (GET), Request body (POST/PUT/DELETE)
2. **Deserialize / Bind** — JSON → native structs/objects
3. **Validate** — required fields, types, constraints
4. **Transform** — apply defaults, normalize data
5. **Delegate** — pass clean data to service layer
6. **Respond** — set HTTP status code and response body

```go
func CreateUserHandler(w http.ResponseWriter, r *http.Request) {
    var user User
    json.NewDecoder(r.Body).Decode(&user)
    if err := validateUser(user); err != nil {
        http.Error(w, err.Error(), http.StatusBadRequest)
        return
    }
    result := userService.Create(user)
    json.NewEncoder(w).Encode(result)
}
```

> **Key Principle:** Handlers manage transport formats; services implement core logic.

### Service Layer

- **Independent of HTTP** — no request/response objects
- **Business Logic Execution** — domain-specific rules
- **Orchestration** — calls multiple repository methods, combines data
- **External Interactions** — email, external APIs, messaging

> Each service method should be reusable in non-HTTP contexts.

### Repository Layer

Abstracts all database operations — prevents SQL leakage across the codebase.

```go
func (r *UserRepository) FindByEmail(email string) (*User, error) {
    query := "SELECT * FROM users WHERE email = ?"
    row := r.db.QueryRow(query, email)
    var user User
    err := row.Scan(&user.ID, &user.Name, &user.Email)
    return &user, err
}
```

**Design Rules:**
- Each method performs **one specific operation** (Single Responsibility)
- No business logic — only data access

### Request Context

Stores request-scoped metadata accessible across middleware and handler layers:

```go
// Middleware — store user ID after token verification
ctx := context.WithValue(r.Context(), "userId", user.ID)
r = r.WithContext(ctx)

// Handler — access from context (not from client input — prevents impersonation)
userId := r.Context().Value("userId")
```

### Common Use Cases for Request Context

| Use Case | Description |
|----------|-------------|
| Authentication Data | User ID, Roles, Permissions |
| Request Tracking | UUID for logging and distributed tracing |
| Logging & Debugging | Consistent tracking across components |
| Microservices Communication | Pass request ID via headers to downstream services |
| Cancellation & Timeouts | Signal to cancel long-running operations |

---

## 10. CRUD Operations

### CRUD Semantic Mapping

| Operation | HTTP Method | Description |
|-----------|------------|-------------|
| **Create** | POST | Add new records to data store |
| **Read** | GET | Retrieve data from persistence layer |
| **Update** | PUT / PATCH | Modify existing data |
| **Delete** | DELETE | Remove data from persistence |

### Implementation with Node.js / Express

```javascript
const express = require('express');
const app = express();
app.use(express.json());

// CREATE
app.post('/items', (req, res) => {
  const newItem = req.body;
  res.status(201).json(newItem);
});

// READ (all)
app.get('/items', (req, res) => {
  res.json([/* collection */]);
});

// READ (by id)
app.get('/items/:id', (req, res) => {
  const itemId = req.params.id;
  res.json({ id: itemId });
});

// UPDATE
app.put('/items/:id', (req, res) => {
  const itemId = req.params.id;
  const updatedData = req.body;
  res.json({ id: itemId, ...updatedData });
});

// DELETE
app.delete('/items/:id', (req, res) => {
  res.status(204).send();
});

app.listen(3000, () => console.log('Server listening on port 3000'));
```

### CRUD at Scale: The Paradox

> *"Backend at scale is still just CRUD — everything reduces to Create, Read, Update, Delete."*

This is **true but incomplete.** The difficulty lies in **orchestrating CRUD correctly across distributed boundaries.**

| Architecture | CRUD Reality |
|-------------|-------------|
| **CQRS** | Commands = C/U/D; Queries = R. Still CRUD, just separated. |
| **Event Sourcing** | Events are append-only Creates. Projections use Read + Update. |
| **Sharding** | Every operation is CRUD targeted to a specific shard. |
| **Microservices** | Each service performs local CRUD on its own data store. |

**The Complexity Spectrum:**

| Level | Description |
|-------|-------------|
| Level 1 | Simple CRUD — monolithic, synchronous |
| Level 2 | Scaled CRUD — read replicas, Redis caching |
| Level 3 | Distributed — sharding, message brokers |
| Level 4 | Global Scale — multi-region, polyglot persistence, stream processing |

---

## 11. REST API Design

### What is REST?

**Representational State Transfer (REST)** is an architectural style for distributed hypermedia systems, created by Dr. Roy Fielding in 2000. It represents the state of a resource via JSON/XML and returns it to the client.

### Six Architectural Constraints

| Constraint | Description |
|-----------|-------------|
| **Stateless** | Every request is self-contained; no server-side session memory |
| **Client-Server** | Decoupled; independent development of frontend and backend |
| **Uniform Interface** | Unambiguous resource identification, self-descriptive messages, HATEOAS |
| **Caching** | Responses labeled as cacheable to optimize future requests |
| **Layered System** | Interactions restricted to adjacent layers; enables load balancing |
| **Code on Demand** | (Optional) Extend client via downloadable scripts/applets |

### Resource & URI Design

```
/customers                       # Collection resource
/customers/{id}                  # Singleton resource
/customers/{id}/accounts         # Sub-collection
/customers/{id}/accounts/{accId} # Specific sub-resource
```

**URI Best Practices:**

| ✅ Do | ❌ Don't |
|------|--------|
| Use lowercase: `/managed-devices` | Use uppercase: `/Managed-Devices` |
| Use hyphens: `/device-management` | Use underscores: `/device_management` |
| Use nouns: `/books` | Use verbs: `/getBooks` |
| Use plural: `/customers` | Use singular: `/customer` |
| Include version: `/api/v1/users` | Omit entirely |
| `/managed-devices` | `/managed-devices/` (no trailing slash) |

**Never include CRUD names in URIs:**
```
✗  HTTP GET  /get-managed-devices
✗  HTTP POST /create-managed-devices

✓  HTTP GET  /managed-devices
✓  HTTP POST /managed-devices
```

### HTTP Method Semantics

| Method | Idempotent? | Safe? | Cacheable? |
|--------|-------------|-------|------------|
| GET | Yes | Yes | Yes |
| POST | No | No | No |
| PUT | Yes | No | No |
| DELETE | Yes | No | No |

### Idempotency

An operation is **idempotent** if multiple identical requests produce the same result as a single request.

**Scenario — PUT email update:**
```http
PUT /users/1234/email
Content-Type: application/json

{ "email": "user@example.com" }
```
- First request: persists email
- Subsequent retries: state unchanged — no duplicates, no side effects

**Idempotency Keys (for POST):**
```http
POST /payments
Idempotency-Key: 123e4567-e89b-12d3-a456-426614174000

{ "amount": 100, "currency": "USD" }
```

**Idempotent SQL:**
```sql
UPDATE users SET email = 'new@example.com'
WHERE id = 123 AND email != 'new@example.com';
```

### API Versioning Strategies

| Strategy | Description | Example |
|----------|-------------|---------|
| URI Versioning | Version in the path | `/api/v1/resources` |
| Header Versioning | Custom header | `X-API-Version: v1` |
| Content Negotiation | Media type header | `Accept: application/vnd.v1+json` |

### Rate Limiting Strategies

| Strategy | Mechanism |
|----------|-----------|
| Fixed Window | 100 requests/minute with hard reset |
| Sliding Window | 15 requests within any 10-minute rolling period |
| Token Bucket | Initial bucket of 10; refills at 1 token/second |

### HATEOAS

Responses include navigatable links so clients can discover related resources dynamically:
```json
{
  "books": [{
    "id": 1,
    "links": {
      "self": "/books/1",
      "reviews": "/books/1/reviews"
    }
  }]
}
```

### Caching Headers

| Header | Function | Example |
|--------|----------|---------|
| `Cache-Control` | Caching policies | `max-age=3600` |
| `ETag` | Resource version hash | `"34e2-abc"` |

### REST API Best Practices Summary

1. Use noun-based, resource-oriented URIs
2. Use correct HTTP methods for correct semantics
3. Return appropriate HTTP status codes
4. Implement versioning from day one
5. Use rate limiting for abuse prevention
6. Implement filtering, sorting, and pagination
7. Secure with OAuth2/JWT + HTTPS
8. Maintain OpenAPI/Swagger documentation
9. Monitor performance with structured logging

---

## 12. Caching

### What is Caching?

Caching stores frequently accessed data in a fast auxiliary medium (the cache), allowing applications to serve responses with minimal computational overhead — bypassing redundant database queries.

### Types of Caches

| Type | Description | Tools |
|------|-------------|-------|
| **In-memory** | Data stored in RAM — fastest but volatile | Application RAM, Node.js Map |
| **Distributed** | Cache shared across multiple nodes | Redis, Memcached |
| **Client-side** | Resources stored in the browser | `localStorage`, browser cache |

### Cache Strategies

#### Cache-Aside
Application logic manages the cache. On a miss, data is fetched from DB and stored.
- ✅ System available even during cache failure
- ❌ Requires external synchronization

#### Write-Through
Every write goes to both cache and database simultaneously.
- ✅ Cache always mirrors the DB
- ❌ Increased write latency

#### Write-Behind (Write-Back)
Data written to cache first; DB updated asynchronously.
- ✅ Fast writes
- ❌ Risk of data loss if cache fails before async write

#### Read-Through
Cache is the primary interface; on a miss, cache fetches and stores from DB automatically.
- ✅ Best for read-heavy services with slow persistence layers

### Cache Efficiency Metrics

| Metric | Description |
|--------|-------------|
| **Hit Ratio** | % of requests resolved via cache (higher = better) |
| **Eviction Rate** | Elevated rate = TTL too short or cache too small |
| **Staleness** | Longer TTL = higher hit ratio but risk of stale data |

### Eviction Heuristics

| Policy | Description |
|--------|-------------|
| **FIFO** | Oldest entries purged first |
| **LRU** | Least Recently Used — removes idle entries |
| **LFU** | Least Frequently Used — removes low-access entries |

### In-Memory Cache Example (Node.js)

```javascript
put(key, value, expirationTime = this.expirationTime) {
  const now = new Date().getTime();
  const expiration = now + expirationTime;
  this.cache.set(key, { value, expiration });
}

get(key) {
  const now = new Date().getTime();
  const cached = this.cache.get(key);
  if (cached && cached.expiration > now) { return cached.value; }
  this.cache.delete(key); // Remove expired entry
  return null;
}
```

### Distributed Cache with Redis

```javascript
await redis.set(MY_KEY, 'Hello, Redis!', 'EX', EXPIRATION_TIME);
const data = await redis.get(MY_KEY);
```

### Client-Side Cache (Browser)

```javascript
const cachedData = localStorage.getItem(currency);
if (cachedData && isWithinFreshness(cachedData)) {
  return JSON.parse(cachedData);
}
// Otherwise fetch and store
localStorage.setItem(currency, JSON.stringify(response));
```

---

## 13. Task Queues & Background Processing

### Why Background Processing?

Background task systems isolate non-critical, high-latency, or failure-prone operations from the primary request-response lifecycle.

**Problems with Synchronous Execution:**
- External API latency degrades response time directly
- Third-party downtime breaks the entire lifecycle
- Risk of request timeouts

**Async Workflow Solution:**
1. Backend processes foundational logic
2. Task metadata serialized and enqueued
3. API returns immediate success response to client
4. Decoupled worker dequeues and processes task independently

### Architecture: Producer → Broker → Worker

| Component | Role |
|-----------|------|
| **Producer** | Packages task metadata (JSON) and enqueues into broker |
| **Broker** | Buffers tasks, manages FIFO ordering (Redis, RabbitMQ, SQS) |
| **Worker** | Polls broker, dequeues, deserializes, executes logic |

### Task Types

| Type | Example |
|------|---------|
| One-off Events | Verification email, password reset |
| Recurring Tasks | Daily reports, DB vacuuming, session expiry |
| Chained Tasks (DAG) | Video upload → encode → transcribe |
| Batch Processing | Account deletion, mass notifications |

### Go Task Queue Libraries

| Library | Broker | Best For |
|---------|--------|---------|
| **Asynq** | Redis | Production-grade; scheduling, Prometheus, asynqmon dashboard |
| **Machinery** | RabbitMQ, SQS, Redis | Complex multi-broker workflows, chains, chords |
| **gocraft/work** | Redis | High-throughput, minimal-logic, simplicity |

#### Asynq Example

```go
cli := asynq.NewClient(asynq.RedisClientOpt{Addr: "127.0.0.1:6379"})
task := asynq.NewTask("email:send", payload, asynq.MaxRetry(5))
_, err := cli.Enqueue(task, asynq.Queue("critical"))
```

#### Machinery Example

```go
cnf := &config.Config{ Broker: "amqp://guest:guest@127.0.0.1:5672/" }
server, _ := machinery.NewServer(cnf)
server.SendTask(&tasks.Signature{Name: "send_email", Args: args})
```

### Defensive Design Principles

- **Idempotency:** Re-executing the same task yields the same result
- **Exponential Backoff:** Progressively increase retry intervals to avoid overwhelming failing services
- **Visibility Timeout:** Task locked by worker; if not ACK'd within window, broker reassigns it
- **Dead Letter Queue (DLQ):** Failed tasks after max retries moved for manual inspection

### PostgreSQL as Task Queue

```sql
-- Atomic task claiming without race conditions
UPDATE jobs SET status = 'processing'
WHERE id = (
  SELECT id FROM jobs
  WHERE status = 'pending'
  ORDER BY scheduled_at ASC
  LIMIT 1
  FOR UPDATE SKIP LOCKED
) RETURNING *;
```

**Advantages:** ACID transactions, unified storage, familiar SQL  
**Trade-offs:** Higher latency vs Redis, ~10,000 tasks/minute throughput ceiling

### Rate Limiting: Token Bucket

```go
func (a *Middleware) RateLimit() gin.HandlerFunc {
   return func(c *gin.Context) {
      keyID, _ := c.Get("api_key_id")
      if !a.rateLimiter.Allow(keyID.(string)) {
         c.AbortWithStatusJSON(429, gin.H{"error": "Rate limit exceeded"})
         return
      }
      c.Next()
   }
}
```

### Tools by Language

| Language | Recommended Library |
|----------|-------------------|
| Go | Asynq |
| Node.js | BullMQ |
| Python | Celery |

---

## 14. Elasticsearch & Full-Text Search

### The Problem with Traditional SQL Search

```sql
-- Works with 5,000 rows (~50ms), fails with millions (30+ seconds)
SELECT * FROM products WHERE name LIKE '%laptop%';
```

**Why it's slow:** Full Table Scan — examines every character in every row. Also has no **relevance ranking**.

### The Inverted Index Solution

Instead of searching documents for terms, flip the relationship — map each unique word to the documents it appears in:

| Term | Document IDs | Occurrences |
|------|-------------|-------------|
| Machine | Doc 1, Doc 4, Doc 10 | Doc 1 (Title), Doc 4 (Page 5) |
| Learning | Doc 1, Doc 2, Doc 15 | Doc 1 (Title), Doc 2 (Page 1) |

**Result:** Search time reduces from O(n) linear scan → O(1) / O(log n) index lookup.

### Elasticsearch Overview

- **Distributed**, open-source search and analytics engine built on Apache Lucene
- RESTful JSON-based API
- Part of the **ELK Stack:** Elasticsearch + Logstash + Kibana

### Core Primitives

| Primitive | Description |
|-----------|-------------|
| **Index** | Primary storage unit for semantically related documents (like a database) |
| **Shard** | Logical fragment of an index — enables horizontal scaling |
| **Segment** | Self-contained inverted index inside a shard |
| **Document** | Primary information unit serialized as JSON |
| **Replica** | Copy of a primary shard for high availability |
| **Node** | Individual server instance in a cluster |
| **Cluster** | Multiple nodes working together; managed by elected master node |

### Node Roles

| Role | Function |
|------|----------|
| Master Node | Cluster-wide coordination |
| Data Node | CRUD operations and persistence |
| Ingest Node | Pre-processing and transformation pipelines |
| Coordinating Node | Routes client interactions to appropriate nodes |

### Relevance Scoring: BM25 Algorithm

Elasticsearch ranks results using the **BM25 (Best Matching 25)** algorithm:

| Factor | Description |
|--------|-------------|
| **Term Frequency (TF)** | How often the term appears in the document |
| **Document Frequency (DF)** | How common the term is across all docs; rare terms score higher |
| **Document Length** | Match in short title worth more than match in long book |
| **Field Boosting** | Title match can be 10x more important than description match |

### Advanced Features

- **Fuzzy Matching (Typo Tolerance):** Levenshtein Distance — `"laptp"` → finds `"laptop"`
- **Type-Ahead:** Search-as-you-type suggestions

### Benchmark: PostgreSQL vs Elasticsearch

| Feature | Postgres (ILIKE) | Elasticsearch |
|---------|-----------------|---------------|
| Query Speed | ~3.5s to 7.5s | ~500ms |
| Search Logic | Character-by-character pattern | Inverted Index lookup |
| Relevance | Random / by ID | Scored by BM25 |
| Scalability | Struggles with large text | Built for billions of documents |

### Common Field Types

| Type | Purpose |
|------|---------|
| `text` | Full-text search |
| `keyword` | Exact matches, aggregations |
| `long` / `integer` | Numerical values |
| `date` | ISO timestamp |
| `boolean` | Logic flags |
| `ip` | IPv4/IPv6 addresses |
| `geo_point` | Latitude/longitude for spatial queries |

### Real-World Deployments

| Company | Use Case |
|---------|---------|
| eBay | Product retrieval across millions of listings |
| Sprint | Network operational intelligence |
| The Guardian | Archival content search |
| LinkedIn | Real-time search telemetry |
| Goldman Sachs | Fraud detection and security analytics |
| Tinder | Matching algorithm refinement |
| Adobe | Digital marketing data analysis |

---

## 15. Configuration Management

### What is Configuration Management?

The systematic orchestration of organizing, persisting, and maintaining **technical parameters** of a backend application.

> Configuration is the **DNA** of the service — source code stays the same across environments, but configuration dictates behavioral profiles.

### What Configuration Controls

| Domain | Examples |
|--------|---------|
| Persistence Identifiers | DB host, port, credentials, schema |
| Service Integration | Stripe, Resend, Clerk API keys |
| Feature Flags | Enable/disable features per region without redeployment |
| Performance Heuristics | Connection pool size, `GOMAXPROCS` |
| Security Primitives | Session expiration, JWT secrets, CORS policies |
| Domain Rules | Max transaction limit per user |

### Storage Options

| Method | Description |
|--------|-------------|
| **Environment Variables** | Primary for Node.js & Go; `dotenv` for local development |
| **YAML** | Hierarchical metadata with comment support |
| **JSON** | Common but lacks annotation support |
| **TOML** | Newer standard; high readability |
| **Key-Value Stores** | Consul, etcd — dynamic distributed state |
| **Cloud Secrets Managers** | HashiCorp Vault, AWS Parameter Store — enterprise encryption |

### Environment-Specific Priorities

| Environment | Priority |
|------------|---------|
| Development | Engineer productivity; verbose logging, minimal resources |
| Testing | Automated verification; unit and integration test support |
| Staging | Production mirroring; pre-flight validation |
| Production | High-fidelity reliability; strict security, high-throughput |

### Security Best Practices

- **Credential Isolation:** Never persist secrets in source code or version control
- **Encrypted Transmission:** Encryption-at-rest and in-transit for all sensitive metadata
- **Least Privilege Access:** Frontend agents should only access UI-related metadata
- **Deterministic Rotation:** Regularly rotate security tokens

### Schema Validation at Boot

```typescript
// Using Zod — validate all config at startup before accepting traffic
const configSchema = z.object({
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  PORT: z.number().default(3000),
});

const config = configSchema.parse(process.env);
```

> **Rule:** Before processing requests, verify all variables. Missing mandatory parameters must **fail immediately** with clear telemetry.

---

## 16. Logging, Monitoring & Observability

### The Black Box Problem

In production, your application runs across heterogeneous servers and regions — you can't inspect internal state without external telemetry.

### Three Distinct Concepts

| Concept | Description |
|---------|-------------|
| **Logging** | Serialization of discrete, timestamped events — the narrative |
| **Monitoring** | Continuous check of system health via numerical heartbeat data |
| **Observability** | Deriving internal state solely from external outputs (Logs + Metrics + Traces) |

---

### Pillar I: Logs

#### Log Levels

| Level | Purpose |
|-------|---------|
| DEBUG | Verbose; disabled in production |
| INFO | High-level operational milestones |
| WARN | Non-critical anomalies requiring monitoring |
| ERROR | Operation failures requiring immediate action |
| FATAL | Catastrophic issues triggering process termination |

#### Structured Logging (JSON) — Production Standard

```json
{
  "timestamp": "2026-04-02T12:00:00Z",
  "level": "ERROR",
  "traceId": "abc-123",
  "userId": "user-456",
  "service": "payment-service",
  "message": "Payment processing failed"
}
```

**Critical Context Fields:**
- `Trace/Request ID` — links logs across distributed services
- `User/Tenant ID` — identifies the failing actor
- `Timestamp` — ISO 8601 format
- `Service version` and `host`

---

### Pillar II: Metrics

#### RED Method (for Services)
- **R**ate — Request volume
- **E**rrors — Failure count
- **D**uration — Latency percentiles

#### USE Method (for Infrastructure)
- **U**tilization — Resource percentage
- **S**aturation — Queue depth
- **E**rrors — Systemic failures

> **High Cardinality Warning:** Avoid using `user_id` as a Prometheus label — use low-cardinality labels like `status_code` or `region`.

---

### Pillar III: Distributed Traces

A distributed trace represents the **end-to-end journey** of a single interaction across microservices.

| Concept | Description |
|---------|-------------|
| **Span** | Discrete unit of work (function call, DB query) |
| **Trace** | Collection of spans linked by a unique Trace ID |
| **Context Propagation** | Passing trace metadata via W3C Trace-Context headers |

**Sampling Strategies:**
- **Head-based:** Decision made at request entry point
- **Tail-based:** Capture only high-latency or erroneous interactions

---

### Professional Troubleshooting Workflow

1. **Alert** → Metric threshold breach triggers notification
2. **Analysis** → Dashboard shows geographical/temporal trends
3. **Correlation** → Associated logs reveal failure root cause
4. **Deep Dive** → Trace shows latency and bottlenecks across services

---

### Technology Ecosystem

#### Open-Source Grafana Stack

| Tool | Purpose |
|------|---------|
| **Prometheus** | Time-series metrics (pull-based) |
| **Loki** | Log aggregation (Prometheus-style labels) |
| **Grafana** | Visualization dashboard |
| **Jaeger** | Distributed trace visualization |

#### OpenTelemetry (OTel)

- **SDK Instrumentation** — integrated within application logic
- **OTel Collector** — processes and exports telemetry to multiple backends, preventing vendor lock-in

---

## 17. Error Handling Strategies

### DDD Layered Error Handling

In Domain-Driven Design (DDD), each layer has a distinct role in the error handling pipeline:

```
Infrastructure Layer  →  throw low-level exceptions (SqlException, IOException)
    ↓
Domain Layer          →  catch + transform → DomainException
    ↓
Application Layer     →  catch + enrich context + decide (retry/rollback/log)
    ↓
Presentation Layer    →  catch ApplicationException → standardized HTTP response
```

**Goal:** A database error (`SqlException`) must **never** reach the UI directly.

---

### Layer-by-Layer Breakdown

#### Infrastructure Layer

- Interacts with external systems: DB, file systems, APIs, queues
- Catch low-level exceptions → transform into abstract domain exceptions
- Log technical details here (status codes, stack traces)

```php
public function findById(UserId $userId): UserInterface
{
    return $this->repository->find($userId->toRfc4122())
        ?? throw new UserNotFoundException($userId);
}
```

#### Domain Layer

Errors arise from **business rule violations** — not technical failures.

**Types of Domain Errors:**

| Type | Example |
|------|---------|
| Aggregate Invariant Violation | `InvalidOrderStateException` |
| Invalid Value Object | `InvalidEmailFormatException` |
| Business Rule Violation | `InsufficientFundsException` |

**Transition Strategies:**

| Strategy | Description |
|----------|-------------|
| Direct Transformation | `FtpConnectionException` → `FileStorageUnavailableException` |
| Context Enrichment | Enrich domain exception with debugging context |
| Error Aggregation | Combine multiple errors → `MultiFileUploadFailedException` |

**Anti-Patterns:**
- ❌ Propagating "naked" infrastructure exceptions across layer boundaries
- ❌ Excessive technical logging in the domain layer
- ❌ Losing technical context during transformation

#### Application Layer

Acts as **orchestrator and translator** — has full context (which use case, what input, who invoked it).

```php
try {
    $user = $this->userService->changeEmail($userId, $newEmail);
    return ApplicationResult::success([
        'userId' => $user->getId(),
        'email'  => $user->getEmail()
    ]);
} catch (DomainException $e) {
    return ApplicationResult::failure('domain_error', $e->getMessage(), 400);
} catch (Throwable $e) {
    $this->logger->error($e->getMessage(), ['exception' => $e]);
    throw new ApplicationException('An internal system error occurred', 500, $e);
}
```

**Anti-Patterns:**
- ❌ Re-throwing without enriching context
- ❌ Swallowing exceptions (empty catch block)
- ❌ Using `\Exception` instead of specific types
- ❌ Logging without `userId`, `use-case`, or `traceId`

#### Presentation Layer

**Single point of interception** — one centralized exception handler for all unhandled exceptions.

**Standardized HTTP Error Response:**
```json
{
  "error": {
    "type": "BUSINESS_RULE_VIOLATION",
    "code": "USER_BLOCKED",
    "message": "Your account is blocked.",
    "details": {
      "field": "email",
      "reason": "invalid_format"
    }
  }
}
```

**HTTP Status Code Mapping:**

| Error Type | HTTP Status |
|-----------|-------------|
| Validation Error | 400 Bad Request |
| Authentication Failure | 401 Unauthorized |
| Access Denied | 403 Forbidden |
| Resource Not Found | 404 Not Found |
| Business Rule Violation | 409 Conflict |
| Technical / Server Error | 500 Internal Server Error |

---

### ErrorObject vs Throwing Exceptions

| Approach | When to Use |
|----------|-------------|
| `throw Exception` | Exceptional / unrecoverable situations; violations of contracts |
| `ErrorObject` (Return) | Expected business outcomes; validation with multiple simultaneous errors |

**Performance Consideration:**
- A typical PHP exception: **4–10 KB** (stack trace overhead)
- An error object: **0.5–2 KB**
- For high-load hot paths → prefer `ErrorObject`

---

### Railway-Oriented Programming (ROP)

Functional approach — all functions return a `Result` type:

```php
interface Result {
    public function isSuccess(): bool;
    public function isFailure(): bool;
    public function map(callable $fn): Result;
    public function flatMap(callable $fn): Result;
}

$result = $service->someMethod();
if ($result->isSuccessful()) {
    $data = $result->getData();
} else {
    $error = $result->getErrorMessage();
}
```

---

### `throw` vs `goto`

| Feature | `throw` | `goto` |
|---------|---------|--------|
| Purpose | Structured error signaling | Arbitrary code jumping |
| Structure | Requires `try-catch` | No structural requirement |
| Readability | Explicit error signal | Breaks predictability |
| Debugging | Full call stack, type, message | No context |
| Tool Support | IDEs analyze + autocomplete | Not analyzed by static tools |
| Community | Standard best practice | Anti-pattern (Dijkstra, 1968) |

---

### Fail Fast Principle

> **Detect errors early, terminate immediately, signal clearly.**

```php
function createUser(string $email): User
{
    if (empty($email)) {
        throw new InvalidArgumentException('Email cannot be empty');
    }
    if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
        throw new InvalidEmailFormatException($email);
    }
    return new User($email);
}
```

**Benefits:**
- Simplified debugging — error detected near its source
- Prevents cascading failures
- Protects data integrity
- Saves resources — stops unnecessary processing

---

### Final Best Practices

- ✅ Don't catch all exceptions indiscriminately — handle only expected ones
- ✅ Use strict typing and specialized exception classes
- ✅ Always log exceptions — never swallow silently
- ✅ Never expose internal error details to the user
- ✅ Use enums for error codes: `ErrorCode::USER_NOT_FOUND`
- ✅ Integrate with monitoring: Sentry, Bugsnag
- ✅ Add `TraceId` / `RequestId` to every log entry
- ✅ Support Retry / Backoff strategies for temporary failures
- ✅ Use `ErrorObject` for critical, high-load paths

---

*End of Notes — Backend Engineering*
