# 📓 CollabNote —  A Hybrid, Scalable Collaborative Notes API

>**FastAPI Basics- Capstone Project**  
> **Instructor:** Tahnik Ahmed  
> **Phase:** 0 — Infrastructure Requirements Document  
> **Document:** `requirements.md`  
> **Status:** Ready for Review   
> **Date of Submission:** 18 May, 2026

---

## 🗂️ Overview

CollabNote is a production-grade collaborative notes API where authenticated users can create,
manage, and search rich-text notes in real time. It combines a REST and GraphQL interface backed
by a hybrid database architecture — PostgreSQL for user data and MongoDB for notes and activity
logs. The entire stack runs behind an Nginx load balancer, containerized with Docker Compose, and
deployed through a GitHub Actions CI/CD pipeline.

---

## Section A — 🗃️ Service Inventory

A table listing every service planned to run, the Docker image, the port it will expose, and a
one-sentence description of its role.

| Service | Docker Image | Port(s) | Role |
|---|---|---|---|
| 🐘 PostgreSQL | `postgres:16` | `5432` | Relational store for user profiles and hashed passwords |
| 🍃 MongoDB | `mongo:7` | `27017` | Document store for notes (title, content, tags) and activity logs |
| 🔴 Redis | `redis:7-alpine` | `6379` | Cache layer for hot note reads; invalidated on every write |
| 📨 Kafka (KRaft) | `confluentinc/cp-kafka:7.6.0` | `9092` | Event bus for publishing and consuming activity events |
| 🔍 Elasticsearch | `docker.elastic.co/elasticsearch/elasticsearch:8.11.1` | `9200` | Full-text search index for fuzzy note search |
| ⚡ FastAPI (×2) | `custom build` | `8001, 8002` | Application layer handling REST and GraphQL endpoints |
| 🌐 Nginx | `nginx:1.25-alpine` | `80` | Load balancer and reverse proxy distributing traffic round-robin |
| ⚙️ Kafka Consumer | `custom build` | `—` | Background process consuming Kafka events and writing to MongoDB |

---

## Section B — 📊 Resource Estimate

A best-estimate breakdown of RAM and CPU required by each service, derived from the service
inventory above.

| Service | Min RAM (MB) | Min CPU (cores) | Notes |
|---|---|---|---|
| 🔍 Elasticsearch | 768 | 0.5 | JVM heap set to `-Xms384m -Xmx384m`; remaining 384 MB reserved for OS-level page cache and segment merges during fuzzy search indexing. |
| 🐘 PostgreSQL | 128 | 0.25 | Auth and user profile data is low-volume; `shared_buffers` default is sufficient and connection pooling keeps memory flat under expected load. |
| 🍃 MongoDB | 128 | 0.25 | WiredTiger cache explicitly capped at 128 MB via `wiredTigerCacheSizeGB=0.1` to prevent unbounded growth across notes and activity log collections. |
| 📨 Kafka (KRaft) | 384 | 0.3 | Single-broker KRaft mode without Zookeeper; bumped from 256 MB to 384 MB to tolerate async event bursts during concurrent note creation without backpressure. |
| 🔴 Redis | 64 | 0.1 | In-memory cache for hot note reads only; 64 MB comfortably holds active keys with 1-hour TTL; AOF persistence enabled for durability without heavy I/O overhead. |
| ⚡ FastAPI (×2) | 128 | 0.25 | Each instance estimated at 64 MB under normal async load; 128 MB total covers both instances handling REST and GraphQL endpoints simultaneously. |
| 🌐 Nginx | 32 | 0.1 | Alpine-based image with minimal footprint; handles reverse proxy and round-robin load balancing across two FastAPI instances at dev-scale traffic. |
| ⚙️ Kafka Consumer | 64 | 0.1 | Single Python process batch-consuming activity events and writing to MongoDB; low memory footprint with no blocking or heavy in-process computation. |
| 🖥️ OS + Overhead | 768 | 0.5 | Accounts for Docker daemon (~300 MB), kernel buffers, container restart spikes, and burst headroom to prevent OOM kills during development. |
| **TOTAL** | **2464 MB (~2.5 GB)** | **~2.35 cores** | **Request VM with 6 GB RAM / 4 vCPU** — provides ~3.5 GB headroom for debugging, monitoring, and simultaneous container restarts. |

---

## Section C — 🗄️ Data Model Summary

CollabNote uses a hybrid polyglot persistence architecture where relational and document data are
strictly separated by ownership and access pattern. PostgreSQL enforces ACID compliance for
structured identity data, MongoDB handles flexible document storage for notes and audit trails,
and Elasticsearch maintains a denormalized search index optimized for fuzzy full-text queries.

---

### 🐘 Relational Store — PostgreSQL

| Table | Key Fields | Ownership & Purpose |
|---|---|---|
| `users` | `id (UUID, PK)`, `email (VARCHAR, UNIQUE, Indexed)`, `password_hash (VARCHAR)`, `is_active (BOOLEAN)`, `created_at (TIMESTAMP)`, `updated_at (TIMESTAMP)` | Auth service: stores verified user identities and hashed credentials; referenced downstream via `user_id` |
| `user_sessions` | `id (UUID, PK)`, `user_id (UUID, FK → users.id)`, `refresh_token (VARCHAR, UNIQUE)`, `expires_at (TIMESTAMP)` | Auth service: tracks active JWT refresh tokens and session expiry boundaries |

---

### 🍃 Document Store — MongoDB

| Collection | Key Fields | Ownership & Purpose |
|---|---|---|
| `notes` | `_id (ObjectId, PK)`, `user_id (UUID, Indexed)`, `title (String)`, `content (String, rich-text)`, `tags (Array of String, Indexed)`, `is_archived (Boolean)`, `created_at (Datetime)`, `updated_at (Datetime)` | Notes service: primary storage for rich-text note content; schema flexibility supports variable content structure and frequent updates |
| `activity_logs` | `_id (ObjectId, PK)`, `user_id (UUID)`, `action_type (String)`, `entity_type (String)`, `entity_id (String)`, `metadata (Document)`, `timestamp (Datetime)` | Event processor: immutable append-only audit trail written asynchronously by the Kafka consumer |

---

### 🔍 Search Index — Elasticsearch

| Index | Key Fields | Ownership & Purpose |
|---|---|---|
| `notes_index` | `note_id (PK)`, `user_id`, `title (text)`, `content (text)`, `tags (keyword)`, `created_at` | Search service: denormalized copy of MongoDB notes optimized for fuzzy matching, relevance ranking, and highlighted snippet return |

---

### ✅ Hybrid Architecture Verification

- **Separation of Concerns:** PostgreSQL manages structured transactional data requiring relational
  integrity; MongoDB handles semi-structured, variable-length document payloads; Elasticsearch
  serves read-optimized search queries without overloading primary databases.

- **Cross-Service Reference:** `user_id` in MongoDB collections and Elasticsearch index references
  PostgreSQL `users.id` — referential integrity is enforced at the application layer since no
  native foreign key exists across database boundaries.

- **Data Flow:**
  ```
  POST /notes
    → MongoDB (primary write)
    → Kafka event published
    → Elasticsearch index synced + Redis cache invalidated
    → activity_logs written asynchronously by Kafka consumer
  ```

---

## Section D — 🛣️ Endpoint Inventory

All REST endpoints and GraphQL operations are grouped into implementation phases. Request and
response schemas are intentionally omitted; only endpoint definitions and responsibilities are
documented.

---

### Phase 1 — 🔐 Authentication & User Management

This phase establishes identity management and session lifecycle handling. It covers user
registration, authentication, JWT issuance, refresh token rotation, logout flows, profile
retrieval, and service health monitoring.

```
Method      Path                    Purpose
------------------------------------------------------------------------------------------------------
POST        /auth/signup            Register new user; validate credentials and store hashed password in PostgreSQL; publish signup event to Kafka
POST        /auth/login             Authenticate user credentials; issue JWT access token and create session record in PostgreSQL
POST        /auth/refresh           Validate active refresh token and issue new short-lived JWT access token
POST        /auth/logout            Revoke refresh token and destroy active session record in PostgreSQL
GET         /users/me               Return authenticated user's profile data from PostgreSQL
GET         /health                 Return service and database connectivity status; used by Nginx for upstream health checks and round-robin routing decisions
```

---

### Phase 2 — 📝 Notes CRUD

This phase introduces the core note management workflow. It includes creation, retrieval, update,
deletion, pagination, cache integration, and synchronization across MongoDB, Redis, Elasticsearch,
and Kafka.

```
Method      Path                    Purpose
------------------------------------------------------------------------------------------------------
POST        /notes                  Create new note in MongoDB; publish NOTE_CREATED event to Kafka; invalidate Redis cache
GET         /notes                  List all notes belonging to authenticated user with pagination support
GET         /notes/{id}             Fetch single note; Redis cache-first, MongoDB fallback on cache miss
PUT         /notes/{id}             Update note title, content, or tags in MongoDB; invalidate associated Redis cache
DELETE      /notes/{id}             Delete note from MongoDB and remove from Elasticsearch index
```

---

### Phase 3 — 🔍 Search & Discovery

This phase enables note discovery and filtering capabilities by integrating Elasticsearch-based
search and Redis cache inspection mechanisms.

```
Method      Path                         Purpose
------------------------------------------------------------------------------------------------------
GET         /search?q={query}            Query Elasticsearch for fuzzy-matched, ranked note results with highlighted snippets
GET         /notes/{id}/cache-status     Debug endpoint to inspect Redis TTL and hit/miss state for a specific note
```

---

### Phase 4 — 🔷 GraphQL Interface

This phase exposes an alternative GraphQL access layer over the existing REST architecture.
GraphQL operations reuse the same business logic and event pipeline implemented by REST endpoints.

```
Type        Operation               Purpose
------------------------------------------------------------------------------------------------------
Query       user                    Fetch authenticated user profile from PostgreSQL
Query       notes                   Fetch paginated list of notes belonging to authenticated user from MongoDB
Query       activityLog             Fetch user action history from MongoDB activity_logs collection
Mutation    createNote              Create note via GraphQL; triggers same Kafka event pipeline as REST
Mutation    updateNote              Update note title, content, or tags via GraphQL interface
Mutation    deleteNote              Delete note and trigger Elasticsearch index removal via GraphQL
```

---

### Phase 5 — 📈 Activity Tracking & CI/CD

This phase provides audit visibility and deployment automation through activity tracking and
GitHub Actions workflows.

```
Method / Process     Path / Trigger            Purpose
------------------------------------------------------------------------------------------------------
GET                  /users/me/activity        Retrieve paginated user action history from MongoDB activity_logs collection
GitHub Actions       push to main branch       Runs flake8 linting, pytest suite, builds Docker image, and pushes to Docker Hub automatically
```

---

## Section E — 🏛️ Architecture Decision Log (ADL)

Each entry follows the format: **Context → Decision → Rationale.**

---

### ADL-01 — 🍃 Notes Stored in MongoDB Instead of PostgreSQL

**Context:** CollabNote notes contain rich-text content bodies, dynamic tag arrays, and optional
metadata that vary significantly across documents. Enforcing a fixed relational schema for this
data would require frequent `ALTER TABLE` migrations as note structure evolves, and JSONB
workarounds in PostgreSQL undermine relational design principles without delivering true document
flexibility.

**Decision:** Store all note documents and activity logs in MongoDB. Reserve PostgreSQL exclusively
for structured user identity data — credentials, profiles, and session tokens — where relational
integrity and ACID guarantees are non-negotiable.

**Rationale:** MongoDB's document model maps directly to the note payload structure, eliminating
complex ORM joins and schema migration overhead as content evolves. PostgreSQL remains the source
of truth for authentication data where constraint enforcement is critical, while MongoDB scales
efficiently for content-heavy, write-frequent workloads. This dual-engine separation enforces
clean service ownership boundaries and keeps each database operating within its architectural
strengths.

---

### ADL-02 — 🔴 Redis TTL Set to One Hour with Explicit Write Invalidation

**Context:** Frequently read notes place repetitive query load on MongoDB, degrading response
times under concurrent access. Caching without expiry risks serving stale content after updates,
while too aggressive an invalidation strategy eliminates the performance benefit of caching
entirely.

**Decision:** Cache note reads in Redis with a one-hour TTL. Additionally, explicitly invalidate
the corresponding cache key on every `PUT` or `DELETE` operation against that note, regardless of
remaining TTL.

**Rationale:** This hybrid cache-aside strategy delivers sub-millisecond read latency on cache
hits while guaranteeing data freshness on writes. The one-hour TTL acts as a safety net for edge
cases such as cache invalidation failure, without locking stale data indefinitely. Explicit
write-through invalidation ensures that any note mutation forces a fresh MongoDB read on the next
request, maintaining absolute consistency for the end user without sacrificing throughput.

---

### ADL-03 — 📨 Kafka Consumer Runs as a Separate Process Instead of a FastAPI Background Task

**Context:** Every user action publishes side effects — Elasticsearch indexing, activity log
writes, cache invalidation — that must not block the primary request/response cycle. FastAPI's
native background tasks could handle this inline, but coupling event consumption to the web
server process creates a single point of failure for the entire event pipeline.

**Decision:** Deploy the Kafka consumer as a dedicated, independently containerized Python process
in Docker Compose, completely decoupled from FastAPI worker threads.

**Rationale:** A separate consumer process provides independent failure isolation — event
processing continues uninterrupted even if the FastAPI layer crashes, restarts, or scales
horizontally. It also allows independent CPU and RAM tuning for the consumer without impacting
request latency on the API side. Operating Kafka in KRaft mode further eliminates the ZooKeeper
dependency, keeping the overall stack lean within the 6 GB VM constraint. This pattern mirrors
how production event-driven systems isolate async side-effects from core request handling.

---

### ADL-04 — 🔍 Elasticsearch Used for Search Instead of PostgreSQL Full-Text Search

**Context:** CollabNote requires fuzzy full-text search across note titles, content, and tags
with relevance-ranked results and highlighted snippets. PostgreSQL offers native full-text search
via `tsvector` and GIN indexes, which could eliminate the need for a dedicated search service.

**Decision:** Use Elasticsearch as the dedicated search engine. Notes are indexed on creation and
re-indexed on every update via the Kafka event pipeline, keeping the search index synchronized
with MongoDB without direct coupling.

**Rationale:** PostgreSQL full-text search lacks native fuzzy matching, relevance scoring, and
snippet highlighting at the fidelity Elasticsearch delivers out of the box. Elasticsearch's
inverted index architecture handles search queries significantly faster as the notes corpus grows,
without competing with write operations on the primary relational database. Decoupling search
into its own service also means search load never degrades PostgreSQL transactional performance
for authentication flows — a critical separation at production scale.

---

### ADL-05 — 🌐 Nginx Used as Load Balancer Instead of Direct FastAPI Exposure

**Context:** CollabNote runs two FastAPI instances on ports 8001 and 8002 to distribute request
load. Exposing both instances directly to clients would require clients to manage routing logic,
and neither instance would have visibility into the health of the other.

**Decision:** Place Nginx at the stack entry point on port 80, performing round-robin load
balancing across both FastAPI instances. All client traffic flows exclusively through Nginx,
keeping the underlying instance topology invisible to consumers.

**Rationale:** Nginx offloads connection handling, request distribution, and upstream health
checks entirely from the application layer. FastAPI instances focus purely on business logic
without managing routing concerns. If one instance becomes unavailable, Nginx automatically
removes it from the upstream pool without any application-level intervention, improving fault
tolerance and system resilience. This reverse proxy pattern is standard in production deployments
and directly reflects how services like Notion and Linear manage multi-instance API traffic at
scale.

---

> 📌 **Submitted for Phase 0 Approval** — Poridhi, Backend Engineering with Python & AWS