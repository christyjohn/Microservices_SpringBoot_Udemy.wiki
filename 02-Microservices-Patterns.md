## 1️⃣  Decomposition Patterns

**How you split the system**

🔹 **Decompose by Business Capability**   
    
* Each microservice maps to a business domain
* Example: Accounts, Payments, Notifications
* Strong alignment with **DDD bounded contexts**

**Why it’s good**
    
* Teams own services end-to-end
* Changes don’t ripple everywhere

🔹 **Decompose by Subdomain (DDD)**

* Split into Core / Supporting / Generic subdomains
* Core domains get the most investment

**Example**

* Core: Loan Approval
* Supporting: Credit Score Adapter
* Generic: Email Service

🔹 **Strangler Fig Pattern**

* Gradually replace a monolith with microservices
* New functionality → microservices
* Old functionality → slowly “strangled”
    
**Used heavily in legacy modernization**

## 2️⃣ Data Management Patterns

**How services handle data**

🔹 **Database per Service**

* Each microservice owns its own database
* No shared schemas

**Benefits**

* Loose coupling
* Independent scaling

**Trade-off**

* Complex queries across services

🔹 **Saga Pattern**

Handles **distributed transactions** without 2PC

1. 🔸 **Choreography**

* Services emit events
* Others react

2. 🔸 **Orchestration**

* Central saga coordinator controls flow

**Example**

* Order → Payment → Inventory → Shipping

🔹 **Event Sourcing**

* Store events, not current state
* State = replay of events

**Powerful but heavy**

* Great for audit & financial systems
* Complex to reason about

🔹 **CQRS (Command Query Responsibility Segregation)**

* Separate write and read models
* Often paired with Event Sourcing

## 3️⃣ Communication Patterns

**How services talk**

🔹 **Synchronous Communication**

* REST / gRPC
* Simple, but tightly coupled

🔹 **Asynchronous Messaging**

* Kafka / RabbitMQ
* Event-driven architecture

**Benefits**

* Loose coupling
* Better resilience

🔹 **API Composition**

* One service calls multiple downstream services
* Often used by API Gateway

## 4️⃣ Integration & API Patterns

**How clients interact**

🔹 **API Gateway**

* Single entry point
* Handles auth, rate limiting, routing

🔹 **Backend for Frontend (BFF)**

* Separate backend per client (Web, Mobile)
* Avoids over-fetching

🔹 **Aggregator Pattern**

* Aggregates responses from multiple services
* Similar to BFF but more generic

## 5️⃣ Resilience & Fault Tolerance Patterns

**How systems survive failure**

🔹 **Circuit Breaker**

* Stops calling a failing service
* Prevents cascading failures

🔹 **Retry Pattern**

* Retry transient failures
* Must use backoff + limits

🔹 **Bulkhead Pattern**

* Isolate failures using thread pools / resource limits

🔹 **Timeout Pattern**

* Never wait forever (ever)

🔹 **Fallback Pattern**

* Return cached / default response when things break

## 6️⃣ Discovery & Configuration Patterns

**How services find each other**

🔹 **Service Discovery**

* Services register and discover dynamically

Examples:

* Eureka
* Consul

🔹 **Client-Side vs Server-Side Discovery**

* Client picks instance vs Load Balancer picks

🔹 **Externalized Configuration**

* Config stored outside the service
* Centralized config servers

## 7️⃣ Deployment & Infrastructure Patterns

**How services run in production**

🔹 **Blue-Green Deployment**

* Two identical environments
* Switch traffic instantly

🔹 **Canary Release**

* Release to a small % of users
* Gradually increase

🔹 **Sidecar Pattern**

* Attach helper containers (logging, security, proxies)

**Popular with**

* Service meshes (Istio, Linkerd)

🔹 **Ambassador Pattern**

* Offload connectivity concerns to a helper service

## 8️⃣ Observability Patterns

**How you know what’s going on**

🔹 **Centralized Logging**

* ELK / EFK stack

🔹 **Distributed Tracing**

* Trace a request across services
* OpenTelemetry, Zipkin, Jaeger

🔹 **Metrics & Monitoring**

* Prometheus + Grafana

## 9️⃣ Security Patterns

**How you secure everything**

🔹 API Gateway Authentication

* OAuth2 / JWT
* Gateway validates tokens

🔹 **Zero Trust Security**

* Every service authenticates every request
* mTLS between services

🔹 **Secrets Management**

* Never store secrets in code
* Use Vault / KMS

## 0️⃣ **Anti-Patterns **

> ❌ Shared database
> ❌ Chatty synchronous calls
> ❌ God API Gateway
> ❌ Distributed monolith
> ❌ No observability
> ❌ Too many microservices too early

