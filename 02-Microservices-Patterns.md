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