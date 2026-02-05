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