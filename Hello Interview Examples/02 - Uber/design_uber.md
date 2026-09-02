# System Design: Uber (Hello Interview)

**Video Link:** [System Design Interview: Design Uber](https://youtu.be/lsKU38RKQSo)

This document provides a structured deep-dive into designing Uber, a classic geo-distributed, event-driven system design interview question, as framed by Hello Interview.

## Func Req
The system must support the following core functional requirements:
*   **Get Estimate:** Users can input a start location and destination to get an estimated fare.
*   **Request Ride:** Users can request a ride based on the estimate and get matched with a nearby available driver in real-time.
*   **Driver Actions:** Drivers can receive requests, accept/deny them, and navigate to the pickup and drop-off locations.

*(Note: Advanced features like carpooling, scheduled rides, and ratings are explicitly kept out of scope to focus on the core flow).*

## Non Func Req
*   **Low Latency:** Real-time matching and live location tracking on the map require extremely low latency.
*   **High Scalability (Write-Heavy):** The system must gracefully handle massive write throughput, specifically millions of GPS location updates per second from drivers.
*   **High Availability & Reliability:** The system must handle mobile network unreliability (e.g., drivers going through tunnels) and prevent state inconsistencies.

## Core Entities

**Rider**
- `rider_id` (PK)
- `name`
- `payment_info`

**Driver**
- `driver_id` (PK)
- `vehicle_info`
- `status` (Online | Offline)

**Ride**
- `ride_id` (PK)
- `rider_id` (FK)
- `driver_id` (FK, nullable)
- `start_loc` (Lat/Lon)
- `end_loc` (Lat/Lon)
- `status` (Requested | Accepted | En_Route | Completed | Canceled)

**Location Update (High Volume)**
- `driver_id`
- `latitude`
- `longitude`
- `timestamp`

## API Design
*   `POST /fares/estimate`
    *   *Body:* `start_loc`, `end_loc`
    *   *Returns:* `fare_id`, `estimated_price`
*   `POST /rides/request`
    *   *Body:* `rider_id`, `fare_id`
    *   *Returns:* `ride_id`, `status`
*   `POST /rides/{ride_id}/accept`
    *   *Body:* `driver_id`
    *   *Returns:* `status` (Success / Already_Taken)
*   *(High Throughput)* `POST /drivers/{driver_id}/location`
    *   *Body:* `lat`, `lon`
    *   *Note:* In practice, this is often handled via persistent WebSockets rather than distinct HTTP POST requests to reduce overhead.

## High Level Design

```mermaid
flowchart TD
    Rider[Rider App] <-->|WebSockets| RTG[Real-Time Gateway]
    Driver[Driver App] <-->|WebSockets| RTG
    
    RTG -->|Location Pings| Kafka[Kafka Event Stream]
    Kafka --> LocSvc[Location Service]
    LocSvc -->|Update| GeoIndex[(Redis Geospatial<br>Current Locations)]
    LocSvc -->|Archive| Cassandra[(Cassandra<br>Location History)]
    
    RTG --> API[API Gateway]
    API --> MatchSvc[Matching Service]
    API --> RideSvc[Ride Execution Service]
    
    MatchSvc -->|Query Nearby| GeoIndex
    MatchSvc -->|Lock Driver| RedisLock[(Redis Lock)]
    MatchSvc -->|Push Offer| RTG
    
    RideSvc --> PrimaryDB[(PostgreSQL<br>Ride State)]
```

1.  **Location Tracking:** Drivers stream their location via WebSockets. To handle the massive write load, these pings are buffered in Kafka. The Location Service consumes them, updating an in-memory geospatial index (Redis) for fast reads and appending to Cassandra for historical routing/analytics.
2.  **Matching Flow:** When a rider requests a ride, the Matching Service queries the Redis Geospatial index to find nearby drivers. It then sends an offer to the closest driver via the Real-Time Gateway.
3.  **Ride Execution:** The Ride Service manages the state machine of the ride (Requested -> Accepted -> En Route) inside a relational database (PostgreSQL) for ACID compliance on transactions and payments.

## Deep Dive

### 1. Handling High Throughput (1M+ GPS Writes/sec)
*   **Decoupling with Kafka:** You cannot write 1 million GPS pings per second directly to a traditional database. Pings are sent to Kafka first. This acts as a shock absorber.
*   **In-Memory Current State vs. Persistent History:** 
    *   *Current Location:* Stored in memory (Redis) because the matching service only cares about *right now*.
    *   *Historical Route:* Batched and written to a highly scalable NoSQL wide-column store like Cassandra.

### 2. Geospatial Indexing
Finding drivers within a 3-mile radius requires specialized data structures.
*   **Google S2 / Uber H3:** These libraries divide the world into granular hexagonal or square cells. When a driver pings their location, they are assigned a cell ID. To find nearby drivers, the matching service just queries the rider's cell ID and adjacent cell IDs.
*   **Redis Geospatial:** Redis natively supports `GEOADD` and `GEORADIUS` commands, which abstract the complex math and make proximity searches extremely fast.

### 3. Concurrency & Double Matching
How do we ensure two riders aren't matched with the exact same driver simultaneously?
*   **Distributed Locking (Redis):** Before sending a ride offer to a driver, the Matching Service acquires a lock on that `driver_id` (using Redis `SET NX EX`). If the lock fails, it means the driver is currently evaluating another offer, and the service moves to the next closest driver.
*   **Database Constraints:** As a fallback, the PostgreSQL `Ride` table uses optimistic concurrency control (e.g., updating with a `version` field) to prevent race conditions during ride acceptance.

### 4. Fault Tolerance & Network Drops
Drivers frequently lose connection (e.g., driving through a tunnel).
*   **Client-Side Caching & Retry:** The driver app buffers GPS pings locally when offline and bulk-syncs them when the connection returns.
*   **Orchestration (Temporal / Cadence):** The ride lifecycle is long-running and failure-prone. Using an orchestration engine like Temporal manages retries, timeouts (e.g., if a driver doesn't accept in 15 seconds, ping the next one), and state recovery automatically.
