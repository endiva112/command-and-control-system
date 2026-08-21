# Command & Control

Educational Command & Control backend focused on software engineering for defense and critical infrastructure environments.

The project is designed to explore how to build a **secure, resilient, observable and maintainable distributed backend** using modern .NET technologies.

> **Scope:** This project is for educational and software engineering purposes. It does not implement weapon control, targeting, fire-control or weapon employment capabilities.

---

## Objectives

The main objectives of this project are:

* Learn and apply modern C# and .NET.
* Build a production-oriented ASP.NET Core backend.
* Design a domain model inspired by defense operations.
* Implement authentication and authorization.
* Implement auditing and accountability.
* Explore asynchronous and distributed systems.
* Design for failure and partial system unavailability.
* Implement observability.
* Build automated tests.
* Containerize and deploy the application.
* Document architectural and technical decisions.

---

# Technology & Learning Roadmap

## 1. C# / .NET

**Foundation of the project.**

Topics:

* C# syntax and language fundamentals
* Object-oriented programming
* Interfaces and abstractions
* Generics
* Collections
* LINQ
* Exceptions
* `async` / `await`
* `CancellationToken`
* Dependency Injection
* Configuration
* Logging

**Why:** Everything else in the project depends on understanding the .NET ecosystem and the C# language.

---

## 2. ASP.NET Core

**The HTTP/API layer of the system.**

Topics:

* ASP.NET Core
* Controllers / Minimal APIs
* Middleware
* Dependency Injection
* DTOs
* Model validation
* Error handling
* HTTP status codes
* API versioning
* OpenAPI / Swagger
* Health checks

**Why:** The Command & Control platform needs a reliable interface through which clients and other services can communicate with the system.

---

## 3. PostgreSQL

**Persistent storage.**

Topics:

* Relational database design
* SQL
* Indexes
* Transactions
* Constraints
* Foreign keys
* Database migrations
* Query optimization
* Isolation levels

**Why:** Operational state, users, units, assets, commands and audit information need reliable persistent storage.

---

## 4. Entity Framework Core

**Database access from .NET.**

Topics:

* EF Core
* DbContext
* Entities
* Relationships
* Migrations
* Transactions
* Concurrency
* Query performance

**Why:** Provides the application with a structured way to work with PostgreSQL while allowing the domain model to remain independent from database details.

---

## 5. Authentication & Authorization

**Who are you, and what are you allowed to do?**

Topics:

* Authentication
* JWT
* OAuth 2.0
* OpenID Connect
* Roles
* Claims
* RBAC
* Policy-based authorization
* Least privilege
* Token expiration and revocation

**Why:** A command platform cannot simply trust anyone who can reach its API. Identity and authorization must be explicit parts of the architecture.

---

## 6. Audit & Accountability

**Knowing what happened and who caused it.**

Topics:

* Audit events
* Structured audit records
* Correlation IDs
* Actor identification
* Resource identification
* Success/failure recording
* Audit data protection
* Separation between application logs and audit logs

**Why:** In security-sensitive and critical environments, being able to reconstruct what happened can be as important as preventing unauthorized actions.

---

## 7. RabbitMQ

**Asynchronous communication between components.**

Topics:

* Queues
* Exchanges
* Routing
* Producers
* Consumers
* Acknowledgements
* Retry policies
* Dead-letter queues
* Message persistence
* Duplicate messages

**Why:** Not every operation should depend on a synchronous HTTP request. Messaging allows components to communicate asynchronously and provides better resilience when parts of the system become temporarily unavailable.

---

## 8. Background Workers

**Processing asynchronous work.**

Topics:

* .NET Worker Services
* BackgroundService
* Message consumers
* Graceful shutdown
* Cancellation
* Retry handling
* Failure recovery

**Why:** Commands and events may need to be processed independently from the API request that created them.

---

## 9. Idempotency

**Preventing duplicate operations.**

Topics:

* Idempotency keys
* Duplicate requests
* Message deduplication
* Exactly-once vs at-least-once processing

**Why:** Networks fail. Clients retry. Messages can be delivered more than once. The system must prevent retries from accidentally creating duplicate operations.

---

## 10. Concurrency

**Handling multiple users and processes modifying the same state.**

Topics:

* Optimistic concurrency
* Versioning
* Race conditions
* Transactions
* Conflict detection
* HTTP `ETag` / `If-Match`

**Why:** Multiple operators or services may attempt to modify the same resource simultaneously.

---

## 11. Resilience

**Designing for failure instead of assuming everything works.**

Topics:

* Timeouts
* Retries
* Exponential backoff
* Jitter
* Circuit breakers
* Graceful degradation
* Dead-letter queues
* Failure recovery

**Why:** Distributed systems fail. Databases, brokers, networks and external services will eventually become unavailable.

The system should fail predictably rather than silently losing data or operations.

---

## 12. Domain & State Machines

**Representing operational processes correctly.**

Topics:

* Domain modelling
* Entities
* Value objects
* Aggregates
* Domain events
* State machines
* Valid state transitions

Example:

```text
PENDING
   │
   ▼
DISPATCHED
   │
   ▼
ACKNOWLEDGED
   │
   ├──────────────┐
   ▼              ▼
COMPLETED       FAILED
```

**Why:** Operational entities often have a lifecycle. Explicit state transitions prevent invalid states and make business rules easier to understand and test.

---

## 13. Redis

**Caching and temporary distributed state.**

Topics:

* Caching
* TTL
* Distributed locks
* Rate limiting
* Temporary state

**Why:** Some information does not need to be retrieved from PostgreSQL on every request. Redis can also support distributed application features.

> Redis should not become the source of truth for critical persistent state.

---

## 14. Observability

**Understanding what the system is doing.**

Topics:

* Structured logging
* Metrics
* Distributed tracing
* Correlation IDs
* OpenTelemetry
* Prometheus
* Grafana
* Latency
* Error rates
* Queue depth

**Why:** A production system should not require guessing when something goes wrong.

The system should allow us to answer:

> What happened?

> Where did it happen?

> How long did it take?

> Which component failed?

> Which operation was affected?

---

## 15. Testing

**Proving that the system behaves correctly.**

Topics:

* Unit tests
* Integration tests
* API tests
* End-to-end tests
* Test containers
* Failure testing
* Concurrency testing

Important scenarios:

* Unauthorized access
* Duplicate requests
* Database unavailable
* Message broker unavailable
* Worker failure
* Concurrent modifications
* Expired authentication
* Invalid state transitions

**Why:** A system intended for critical environments cannot rely solely on manual testing.

---

## 16. Docker

**Reproducible development and deployment.**

Components may include:

```text
API
Worker
PostgreSQL
Redis
RabbitMQ
OpenTelemetry
Grafana
```

**Why:** The entire development environment should be reproducible with minimal manual configuration.

Target:

```bash
docker compose up
```

---

## 17. CI/CD

**Automating quality and deployment.**

Topics:

* GitHub Actions
* Build pipelines
* Automated tests
* Static analysis
* Dependency scanning
* Container builds
* Container security scanning
* Deployment
* Rollback

**Why:** Every change should be automatically validated before it can reach a deployment environment.

---

## 18. Security

**Defense in depth.**

Topics:

* Least privilege
* Secure authentication
* Authorization
* Input validation
* Rate limiting
* TLS
* Secrets management
* Secure configuration
* Dependency vulnerabilities
* Container security
* Security headers

**Why:** Security should be part of the architecture rather than something added after the application has been built.

---

## 19. Architecture

**Keeping the system maintainable as it grows.**

Potential structure:

```text
src/
├── Api/
├── Application/
├── Domain/
├── Infrastructure/
└── Worker/
```

Concepts:

* Separation of concerns
* Clean Architecture
* Dependency Inversion
* Domain-driven design
* Modular design
* Architectural boundaries

**Why:** The project should demonstrate that complexity can be controlled as the system grows.

---

## 20. Documentation & Architecture Decisions

Every significant technical decision should be documented.

Examples:

```text
ADR-001 — Database Selection
ADR-002 — Authentication Strategy
ADR-003 — Message Broker Selection
ADR-004 — API Versioning
ADR-005 — Concurrency Strategy
```

Each decision should explain:

```text
Context
Options
Decision
Consequences
```

**Why:** Professional engineering is not only about writing code. It is also about understanding and communicating why the system was designed the way it was.

---

# Domain Vocabulary

The initial domain will use concepts such as:

```text
Organization
Operator
Unit
Asset
Operation
Mission
Task
Command
Event
Telemetry
Location
Status
Capability
Assignment
Alert
Audit Event
```

The vocabulary will evolve as the domain model becomes more mature.

---

# High-Level Architecture

Initial architecture:

```text
                         ┌─────────────────┐
                         │    Web Client   │
                         └────────┬────────┘
                                  │
                                HTTPS
                                  │
                                  ▼
                         ┌─────────────────┐
                         │  ASP.NET Core   │
                         │       API       │
                         └───────┬─────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
              ▼                  ▼                  ▼
        ┌───────────┐      ┌───────────┐      ┌───────────┐
        │ PostgreSQL│      │   Redis   │      │ RabbitMQ  │
        └───────────┘      └───────────┘      └─────┬─────┘
                                                     │
                                                     ▼
                                              ┌─────────────┐
                                              │    Worker   │
                                              └─────────────┘
```

This architecture is intentionally a starting point and will evolve as the project develops.

---

# Project Philosophy

The objective is not to build the largest possible system.

The objective is to understand **why** each component exists, what problem it solves, what failure modes it introduces, and how the system behaves when things go wrong.

> Build it. Break it. Understand why it broke. Fix it. Document the decision.

---

# Status

🚧 Early design / learning phase

The architecture, technology choices and domain model are expected to evolve throughout the project.
