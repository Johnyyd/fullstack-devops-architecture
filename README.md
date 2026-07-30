# Full-Stack & DevOps Architecture Agent Skill 🚀

A comprehensive, production-grade **Agent Skill** for AI Coding Assistants (Antigravity, Gemini CLI, Claude Code, Codex, Cursor, etc.) establishing mandatory standards for Full-Stack Application Development, Software Design Patterns, Security Protocols, Performance Optimizations, System Resilience, and DevOps Automation.

---

## 📌 Repository Overview

This repository contains standardized operational guidelines and quality assurance checklists used by AI agents and engineering teams when designing, building, code-reviewing, or deploying enterprise software solutions.

- **Main Skill File:** [`SKILL.md`](file:///e:/GitHub/SKILL/SKILL.md)
- **Skill Name:** `fullstack-devops-architecture`

---

## 🛠 Technology Stack Standards

### Core Default Stack (Primary Choice)

- **Frontend Web:** React + TypeScript (Single Page Application)
- **Frontend Styling:** Tailwind CSS / Material UI (MUI)
- **Frontend State:** Redux Toolkit / Zustand
- **Backend Core:** Python (FastAPI)
- **Relational DB:** SQL Server / PostgreSQL
- **Caching & Pub/Sub:** Redis
- **Containerization:** Docker & Docker Compose (with `depends_on: { condition: service_healthy }`)
- **Reverse Proxy:** Nginx
- **CI/CD Pipeline:** GitHub Actions / GitLab CI
- **Target OS:** Ubuntu Server (Linux)

### Secondary / Special Purpose Stack

- **Mobile / Desktop:** Flutter (Dart) / JavaFX
- **Backend Alternatives:** Django / Flask
- **Real-Time Communication:** WebSockets / Server-Sent Events (SSE)
- **NoSQL / Search:** MongoDB / Elasticsearch
- **Data & Messaging:** Apache Kafka / RabbitMQ / Apache Spark
- **Internal APIs:** gRPC
- **Cloud & Orchestration:** Kubernetes, AWS / Azure
- **Observability:** Prometheus & Grafana, Sentry

---

## 🏛 Key Architecture & Engineering Standards

### 1. Architecture & Design Patterns

- **System Pattern:** Modular Monolith (Default for rapid velocity & low DevOps overhead) vs Microservices (Conditional for high-scale multi-team domains).
- **SOLID Principles:** Single Responsibility, Open-Closed, Liskov Substitution, Interface Segregation, Dependency Inversion.
- **Design Patterns:** Repository & Service Layer Pattern, Data Transfer Objects (DTOs) with versioned folder structures (`v1/requests`, `v1/responses`), Factory/Strategy, Observer.
- **API Standards:** RESTful conventions, `/api/v1/` prefixing, standardized JSON response envelopes (`{ success, data, error }`), and OpenAPI/Swagger documentation.

### 2. Defense-in-Depth Security

- **Authentication & Authorization:** JWT via `HttpOnly`, `Secure`, `SameSite` cookies; Role-Based Access Control (RBAC/ABAC); OAuth2/OIDC.
- **Injection Prevention:** ORM parameterized queries (SQLi), Content Security Policy & input sanitization (XSS), Prompt Injection bounding for AI endpoints.
- **Cryptography & Infra:** RSA PKI / AES-256 encryption, Anti-CSRF, CORS origin whitelisting, Rate Limiting, SSL/TLS (HTTPS/WSS), UFW Firewall, Fail2Ban, ed25519 SSH keys.

### 3. Database Integrity & Transactions

- **ACID Transactions:** Wrap multi-step mutations in explicit `BEGIN` / `COMMIT` / `ROLLBACK` blocks.
- **Database Migrations:** Version-controlled migration scripts (Alembic, Flyway, EF Migrations) for zero-downtime deployments.

### 4. Performance & Scalability

- **Query Optimization:** Eager loading to eliminate N+1 queries, composite indexing, connection pooling, and Keyset/Cursor pagination.
- **Caching Strategy:** Read-aside Redis caching with TTL, invalidation handlers, and stampede protection.
- **Frontend Optimization:** Route code-splitting, asset compression (Gzip/Brotli), CDN, and render memoization (`useMemo`, `useCallback`).

### 5. Resilience & Observability

- **System Resilience:** Explicit HTTP/DB timeouts, exponential backoff retries with jitter, and graceful `SIGTERM` shutdown.
- **Container Readiness:** Strict `healthcheck` definitions and `depends_on: { condition: service_healthy }` in Docker Compose to prevent startup crash loops.
- **Observability:** Structured JSON logging with `X-Request-ID` / `trace_id` correlation across services, Sentry APM, and Prometheus metrics.

---

## 📋 How to Use This Skill

### For AI Agents (Gemini CLI / Antigravity / Claude Code / Codex)

Placing `SKILL.md` in your customization root (`.agents/skills/fullstack-devops-architecture/SKILL.md` or workspace root) automatically registers the skill. AI agents will trigger this skill when encountering prompt keywords like:

- _"design a fullstack web application"_
- _"review code for security and architecture standards"_
- _"setup docker-compose with database dependencies"_
- _"implement REST API endpoints with DTO versioning"_`

---

## 📄 License

This repository is maintained under the MIT License.
