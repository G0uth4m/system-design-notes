## 11. Distributed Transactions (Microservices & Consistency)

Moving from a single monolithic database to microservices means data is split across independent machines, and traditional ACID guarantees no longer apply.

### 1. Two-Phase Commit (2PC)
2PC is a traditional academic approach using a **coordinator** to manage a prepare/commit process across participants.
* **Mechanism:** The coordinator asks participants to "prepare" (lock rows/record changes) and then sends a "commit" message if everyone votes yes.
* **Why it fails in production:** It is a **blocking protocol**. If the coordinator crashes or a participant is slow, locks remain held, causing the entire system to freeze. It is generally avoided across independent services in modern production environments.

### 2. The Saga Pattern
Sagas manage work across services by chaining independent local transactions, prioritizing **eventual consistency** over immediate strong consistency.
* **Compensating Actions:** Because there is no central rollback, you must implement business-level "undo" operations (e.g., refunds) for every step.
* **Implementation Styles:**
    * **Choreography:** Decentralized, event-driven communication. Best for simple flows but hard to track as complexity grows.
    * **Orchestration:** Uses a central engine (like *Temporal* or *AWS Step Functions*) to manage the workflow. Highly recommended for complex systems.

### 3. Reliability Patterns
To make Sagas production-ready, teams utilize specific patterns:
* **Idempotency:** Ensuring that retrying a compensating action (like a refund) does not produce side effects.
* **Transactional Outbox Pattern:** Solving the "dual write" problem by saving the database change and the event into an outbox table within a single local transaction, then using a background processor to publish the event.

### Key Takeaway
Avoid distributed transactions when possible by designing service boundaries to keep related data together. If you must use them, prefer **Saga orchestration** with idempotent operations and the **transactional outbox pattern**.
