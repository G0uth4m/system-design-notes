## 1. Message Queues (Core Concepts)

Message queues act as a buffer between producers and consumers, providing **decoupling** between services.

### Key Benefits
* **Latency Reduction:** Offloads heavy, time-consuming tasks (like image processing) to be handled asynchronously.
* **Failure Isolation:** If a consumer crashes while processing, the message isn't lost; it can be redelivered.
* **Load Leveling:** Buffers bursty traffic to prevent backend systems from collapsing under sudden traffic spikes.

### Core Mechanics & Delivery Guarantees
* **Acknowledgements (ACKs):** Consumers must explicitly signal they have finished a task. If no ACK is received, the message is redelivered.
* **At least once:** The most practical approach in distributed systems. It requires **idempotent consumers** because network blips might cause duplicate deliveries.
* **At most once:** Fire-and-forget. Used for non-critical data like logging or telemetry analytics where losing a message is acceptable.
* **Exactly once:** Extremely complex, resource-heavy, and difficult to achieve in distributed systems. 

### Advanced MQ Topics (Bottlenecks & Scaling)
* **Scaling via Partitioning:** Split queues into smaller, parallel streams to increase throughput. 
* **Consumer Groups:** Allow multiple instances of a service to distribute work from a topic/queue evenly.
* **Partition Keys:** Choosing the right key requires balancing **strict ordering** (same key = same partition = strict order) against **load distribution** (avoiding hot partitions).
* **Poisoned Messages & DLQs:** Use **dead letter queues (DLQs)** to isolate messages that repeatedly fail processing so they don't block the rest of the queue.
* **Back Pressure:** When producers outpace consumers, the queue fills up. The system must implement back pressure (e.g., rejecting new requests with HTTP 429) to protect itself from running out of memory.
