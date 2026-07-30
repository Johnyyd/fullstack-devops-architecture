---
name: fullstack-devops-architecture
description: Use when designing, developing, reviewing, or deploying full-stack web/mobile applications, REST/gRPC/WebSocket APIs, databases, or cloud infrastructure. Enforces standardized tech stack selection, software design patterns, API versioning, DB migrations, resilience standards, performance optimizations, security controls, QA testing standards, and deployment checklists.
---

# Full-Stack & DevOps Architecture Guidelines

## Overview

This skill establishes mandatory architectural standards, software design patterns, technology stack configurations, API standards, system resilience protocols, performance optimizations, security rules, and quality assurance checklists for full-stack applications and DevOps infrastructure.

Use this skill to ensure consistent system design, prevent security vulnerabilities, enforce high performance, maintain fault tolerance, and verify deployment readiness across all development tasks.

---

## 1. Technology Stack & Architecture Standards

### 1.1. Core Default Stack (Primary Choice)

Unless explicit requirements dictate otherwise, always default to the following stack:

| Layer                 | Standard Technology              | Primary Use Case                                |
| :-------------------- | :------------------------------- | :---------------------------------------------- |
| **Frontend Web**      | React + TypeScript               | Web UI & Single Page Applications (SPA)         |
| **Frontend Styling**  | Tailwind CSS / Material UI (MUI) | Component styling & responsive design           |
| **Frontend State**    | Redux Toolkit / Zustand          | Client-side state management & caching          |
| **Backend Core**      | Python (FastAPI)                 | Async RESTful APIs & Microservices              |
| **Relational DB**     | SQL Server / PostgreSQL          | Primary transactional relational database       |
| **Caching & Pub/Sub** | Redis                            | Session management, caching, rate limiting      |
| **Containerization**  | Docker & Docker Compose          | Container runtime & local multi-container setup |
| **Reverse Proxy**     | Nginx                            | SSL termination, static serving, load balancing |
| **CI/CD Pipeline**    | GitHub Actions / GitLab CI       | Automated testing, linting, building, & deploy  |
| **OS & Hosting**      | Ubuntu Server (Linux)            | Target server operating system                  |

### 1.2. Secondary / Conditional Stack

Use these technologies ONLY when explicitly requested or required by project scale:

- **Mobile Application:** Flutter (Dart)
- **Desktop Application:** JavaFX
- **Backend Frameworks:** Django (monoliths/admin), Flask (lightweight microservices)
- **Real-Time Communication:** WebSockets / Server-Sent Events (SSE) (for live chat, notifications)
- **NoSQL / Search:** MongoDB (unstructured data), Elasticsearch (full-text search)
- **Data & Messaging:** Apache Kafka / RabbitMQ (message brokering), Apache Spark (big data processing)
- **Internal APIs:** gRPC (high-performance service-to-service communication)
- **Orchestration & Cloud:** Kubernetes (scalable clusters), AWS / Azure (EC2/VMs, S3/Blob, RDS)
- **Monitoring & Observability:** Prometheus & Grafana (metrics), Sentry (error tracking & APM)

### 1.3. System Architecture Pattern

Choose the architectural pattern based on project complexity and scaling requirements:

- **Modular Monolith (Default Standard):**
  - Default for new projects, MVPs, and small-to-medium systems.
  - Enforce clear domain isolation (separate module folders, strict interfaces) while keeping deployment within a single unified service.
  - Maximizes development speed, simplifies database transactions, and minimizes infrastructure/DevOps complexity.

- **Microservices Architecture (Conditional Standard):**
  - Apply ONLY when specific modules require independent horizontal scaling, separate data isolation, or multi-team ownership.
  - Requires dedicated databases per service, an API Gateway (Nginx/Traefik), async inter-service messaging (Kafka/RabbitMQ/Redis Pub-Sub), or gRPC.

### 1.4. Software Design Patterns & SOLID Principles

Enforce clean, scalable code architecture across all backend and frontend components:

- **SOLID Principles:**
  - **S (Single Responsibility):** Classes, components, and modules must have one clear reason to change.
  - **O (Open/Closed):** Open for extension, closed for modification (e.g., using interfaces/abstract classes).
  - **L (Liskov Substitution):** Subtypes must be substitutable for their base types.
  - **I (Interface Segregation):** Keep interfaces small and client-focused rather than monolithic.
  - **D (Dependency Inversion):** Depend on abstractions (interfaces), not concrete implementations (e.g., Dependency Injection).
- **Core Design Patterns:**
  - **Repository & Service Layer Pattern:** Separate data access logic (ORMs/DB queries) from core business rules and API controllers.
  - **DTO (Data Transfer Object) Pattern:** Enforce strict separation between external API schemas (Pydantic / Zod) and internal DB models.
  - **Factory & Strategy Patterns:** Use for configurable business rules, payment gateway integrations, or notification provider switching.
  - **Observer / Event-Driven Pattern:** Use pub-sub events for async background tasks (e.g., sending emails after user registration).

### 1.5. API Design & Versioning Standards

- **API Versioning:** Prefix all public API routes with explicit versioning (e.g., `/api/v1/...`).
- **DTO Structure Versioning:** Data Transfer Objects (DTOs) must also be versioned in folder structures (e.g., `v1/requests`, `v1/responses`) to ensure backward compatibility.
- **RESTful Conventions:** Use standard HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) and proper HTTP status codes (200, 201, 204, 400, 401, 403, 404, 422, 500).
- **Standardized Response Envelope:** Format API responses consistently:
  ```json
  {
    "success": true,
    "data": { ... },
    "error": null
  }
  ```
- **OpenAPI / Swagger Spec:** Maintain auto-generated OpenAPI documentation for all API endpoints.

---

## 2. Security & Defense-in-Depth Protocols

All code, API endpoints, and configuration files MUST strictly comply with these security layers:

### 2.1. Authentication & Authorization
- **JWT Authentication:** Pass tokens exclusively via `HttpOnly`, `Secure`, and `SameSite` cookies.
- **Access Control:** Enforce Role-Based Access Control (RBAC) / Attribute-Based Access Control (ABAC) on all protected routes.
- **Identity Providers:** Integrate OAuth2 / OpenID Connect for third-party identity providers where applicable.
- **Session Control:** Enforce strict Token Expiration, Refresh Token rotation, and invalidation blacklists.

### 2.2. Injection Prevention & Input Handling
- **SQL Injection:** Exclusively use ORMs (e.g., SQLAlchemy / asyncpg / Entity Framework) with parameterized queries. Never concatenate raw SQL strings.
- **Cross-Site Scripting (XSS):** Sanitize all dynamic inputs, enforce Content Security Policy (CSP) headers, and rely on framework-level auto-escaping.
- **Code Execution:** Absolutely forbid execution of arbitrary strings (`eval()`, `exec()`, or unsafe OS shell commands).
- **Prompt Injection (AI Integration):** Implement strict input validation, data sanitization, context bounding, and output escaping for any LLM interaction.

### 2.3. Cryptography & Web Protection
- **Data Exchange:** Implement RSA Public Key Infrastructure (PKI) key pairs or AES-256 for sensitive payload encryption.
- **Web Defense:** Enforce Anti-CSRF tokens, strict CORS origin whitelisting, and strict Rate Limiting on all public API endpoints.
- **Transport Security:** Enforce SSL/TLS encryption (Let's Encrypt / HTTPS / WSS) in production environments.
- **Server Defense:** Configure UFW firewall (allow 80/443/SSH only), Fail2Ban, and ed25519 SSH key authentication.

### 2.4. Database Integrity & Transaction Management (ACID)
- **ACID Guarantees:** Multi-step database operations MUST be wrapped in explicit database transactions (`BEGIN`, `COMMIT`, `ROLLBACK`) to guarantee Atomicity, Consistency, Isolation, and Durability.
- **Transaction Scope:** Keep transactions as short and tight as possible. NEVER invoke slow I/O operations (e.g., third-party HTTP requests, email sending) inside an open DB transaction.
- **Isolation & Concurrency:** Configure proper transaction isolation levels (e.g., `READ COMMITTED` or `REPEATABLE READ`) and handle deadlocks/race conditions using optimistic/pessimistic locking where needed.
- **Data Integrity Constraints:** Enforce schema-level constraints (Foreign Keys, Unique Indexes, NOT NULL, Check Constraints) directly in SQL Server / PostgreSQL schemas.

### 2.5. Database Schema Migrations
- **Version-Controlled Migrations:** Never alter production database schemas manually. Use automated migration tools (e.g., Alembic, Flyway, EF Migrations).
- **Backward Compatibility:** Write database migrations that allow zero-downtime deployment (e.g., expand-and-contract pattern for schema changes).

---

## 3. Performance, Resilience & Observability Guidelines

Maintain high throughput, fast response times, fault tolerance, and clear system visibility across all layers:

### 3.1. Database Query Performance & Connection Pooling
- **Query Optimization:** Prevent N+1 query problems by using eager loading (`joinedload` / `selectinload` / `Include`).
- **Index Management:** Add composite and partial indexes on frequently filtered, joined, or sorted columns. Avoid unindexed table scans.
- **Connection Pooling:** Always configure DB connection pools (e.g., SQLAlchemy Pool, HikariCP) with max pool sizes and timeout limits.
- **Database Pagination:** Enforce Keyset (Cursor) or Limit-Offset pagination on all list endpoints to avoid loading unbounded datasets into memory.

### 3.2. Caching Strategy
- **Read-Aside Caching:** Cache high-read/low-write query results in Redis with appropriate Time-To-Live (TTL) expiration.
- **Cache Invalidation:** Implement explicit cache purging or event-driven invalidation when underlying records are updated.
- **Cache Stampede Protection:** Use lock mechanisms or probabilistic early expiration for expensive cached data.

### 3.3. Frontend & Asset Optimization
- **Code Splitting & Lazy Loading:** Use dynamic imports (`React.lazy`, Suspense) to reduce initial JavaScript bundle sizes.
- **Asset Compression & CDN:** Compress static assets with Gzip/Brotli and serve images/assets via CDN.
- **Render Optimization:** Use memoization (`useMemo`, `useCallback`, React.memo) to prevent unnecessary component re-renders.

### 3.4. System Resilience & Fault Tolerance
- **Container Dependency & Healthchecks:** In Docker Compose, application services MUST use `depends_on` with `condition: service_healthy` coupled with explicit `healthcheck` definitions on database containers (SQL Server / PostgreSQL / Redis). This ensures backend nodes patiently wait for database engines to fully initialize before opening connections, preventing startup crash loops upon `docker compose up`.
- **Timeouts & Deadlines:** Configure explicit timeouts on all HTTP requests, database queries, and Redis operations.
- **Retries & Backoff:** Implement Retry with Exponential Backoff and Jitter for transient network or external API failures.
- **Graceful Shutdown:** Intercept `SIGTERM` / `SIGINT` signals to drain in-flight HTTP requests and gracefully close database connection pools before process exit.

### 3.5. Structured Logging & Tracing
- **Structured JSON Logging:** Output all application logs in structured JSON format.
- **Request Trace ID:** Generate and propagate a unique `X-Request-ID` / `trace_id` header across all log entries and downstream API calls.

### 3.6. Concurrency, Scaling & Asynchronous Workers
- **Async I/O & Server Worker Tuning:** Utilize non-blocking async I/O for all network/DB tasks. Tune application server workers (e.g., Uvicorn/Gunicorn workers = `2 * cores + 1`, Nginx `worker_processes auto`).
- **Distributed Locking & Race Prevention:** Use distributed locks (e.g., Redis `Redlock`) to prevent race conditions and double-processing when updating shared state across concurrent backend instances.
- **Asynchronous Task Queues:** Offload heavy or long-running tasks (emailing, PDF generation, video encoding) to background worker queues (e.g., Celery, ARQ, BullMQ) to avoid blocking HTTP request handlers.
- **DevOps & Pipeline Concurrency Locks:** Enforce CI/CD pipeline concurrency controls (e.g., `concurrency` groups in GitHub Actions) to prevent race conditions during simultaneous deployments. Enforce state locking in Infrastructure-as-Code (e.g., Terraform S3 + DynamoDB state locking).

---

## 4. Mandatory Development Checklist

Before marking any feature, API, or infrastructure setup as complete, verify every item below:

### [ ] Frontend Quality Checklist
1. **Type Safety:** All props, parameters, and API responses have explicit TypeScript/Dart interfaces (no loose `any` types).
2. **Responsive Layout:** UI adapts gracefully across mobile, tablet, and desktop breakpoints.
3. **State Management:** Loading indicators, error banners, and empty data states are handled cleanly.
4. **Performance:** Code-splitting is used for routes, images are optimized, and unnecessary re-renders are eliminated.
5. **Data Privacy:** Sensitive keys, credentials, or debug logs are stripped from client-side bundles and browser console logs.

### [ ] Backend & API Quality Checklist
1. **API Security:** All non-public endpoints require authentication, RBAC authorization, and active rate limiting.
2. **API Design & Versioning:** Routes are versioned (`/v1/`), DTO schemas are versioned in directory structures (`v1/requests`, `v1/responses`), adhere to REST standards, and return standardized JSON envelopes.
3. **Architecture & Patterns:** Logic follows Repository/Service pattern, separating data access from API schemas (DTOs).
4. **Request Validation:** Inbound request models validate schemas strictly (e.g., Pydantic / Zod).
5. **Data Access & Migrations:** DB queries are parameter-bound and optimized (N+1 queries resolved). Multi-step state mutations MUST use explicit ACID database transactions. Schemas are updated via migration scripts.
6. **Concurrency & Async Tasks:** Heavy operations are offloaded to background task queues. Shared state updates across instances use distributed locking.
7. **Exception Handling:** Global exception handlers catch unhandled errors without leaking stack traces or internal server details to clients.

### [ ] QA & Testing Checklist
1. **Unit Tests:** Critical business logic, helpers, and utility functions have passing unit tests (Pytest / Jest).
2. **Integration Tests:** Endpoint routes and DB operations are covered with mock-backed integration tests.
3. **Edge Cases:** Error boundaries, invalid inputs, and unexpected network drops are explicitly tested.

### [ ] DevOps & Infrastructure Checklist
1. **Environment Variables:** All secrets and credentials are loaded via `.env` or Secret Managers—NEVER hardcoded in source.
2. **Network Isolation:** Databases (SQL Server / PostgreSQL / Redis) and internal services are isolated from public network access.
3. **Volume Persistence:** Persistent storage paths are mapped correctly to prevent data loss across container restarts.
4. **Container Health & Dependencies:** Dockerfiles multi-stage builds are optimized, health checks are defined for DB/Redis containers, services enforce `depends_on: { condition: service_healthy }`, and graceful shutdown is handled cleanly.
5. **Pipeline & Infrastructure Concurrency:** CI/CD deployment pipelines enforce concurrency locks, and IaC uses state locking.
6. **Monitoring & Logging:** Centralized error logging (Sentry), structured JSON logs with trace IDs, and metrics collection (Prometheus) are configured.

---

## 5. Execution Rules & Red Flags

### Operational Rules
- **Never Assume Missing Context:** If an API payload or architecture detail is ambiguous, request clarification before writing speculative code.
- **Complete Code Files:** Output complete, runnable code or clear, precise insertion diffs. Never leave stub functions like `// handle this later`.
- **Test-Driven Rigor:** Provide automated tests alongside every new feature implementation.

### Red Flags - STOP and Fix
- 🚩 Hardcoding API keys, JWT secrets, or DB passwords in source control.
- 🚩 Executing multi-table or multi-step database mutations without explicit ACID transactions and rollback handling.
- 🚩 Modifying production database schemas manually without version-controlled migration scripts.
- 🚩 Omitting `condition: service_healthy` in Docker Compose `depends_on` blocks for database dependencies, causing application startup crashes.
- 🚩 Running heavy or slow operations (e.g. PDF generation, sending emails) directly inside synchronous HTTP request threads.
- 🚩 Writing unindexed database queries or ignoring N+1 query performance bottlenecks.
- 🚩 Making outbound external HTTP calls without explicit timeouts or retry policies.
- 🚩 Catching generic exceptions (`except Exception: pass`) without logging or proper error handling.
- 🚩 Exposing raw database ports directly to `0.0.0.0` without firewall rules.
- 🚩 Disabling CORS, CSRF, or SSL verification as a shortcut during debugging.
