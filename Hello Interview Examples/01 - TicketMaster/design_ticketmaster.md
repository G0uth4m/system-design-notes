# System Design: Ticketmaster (Hello Interview)

**Video Link:** [System Design Interview: Design Ticketmaster](https://youtu.be/fhdPyoO6aXI)

This document provides a structured deep-dive into the Ticketmaster system design problem, as framed by Hello Interview.

## Func Req
The system must support the following core functional requirements:
*   **Search and Discovery:** Users can search for events by name, artist, location, or date.
*   **View Availability:** Users can view an event's details, including the venue seating map and current seat availability.
*   **Reserve Seats:** Users can select specific seats and temporarily hold them.
*   **Payment and Booking:** Users can pay for their held seats to finalize the booking and receive their tickets.

## Non Func Req
*   **High Availability:** Event search and browsing must be highly available and responsive.
*   **Strict Consistency:** For ticket reservations, there must be absolute consistency. No double-booking of the same seat is allowed under any circumstances.
*   **Extreme Scalability:** The system must gracefully handle massive traffic spikes during "flash sales" or popular ticket drops (e.g., a Taylor Swift concert), where traffic can spike 1000x in seconds.
*   **Fairness:** Users should be served on a first-come, first-served basis during high-demand events.

## Core Entities
Defining the data model is crucial for understanding how the system maintains state. The `Ticket` table is the most critical as it acts as the state-bearer for reservations.

**User**
- `user_id` (PK)
- `name`
- `email`
- `payment_info`

**Venue**
- `venue_id` (PK)
- `name`
- `location`
- `total_capacity`

**Event**
- `event_id` (PK)
- `venue_id` (FK)
- `artist_name`
- `date_time`

**Seat**
- `seat_id` (PK)
- `venue_id` (FK)
- `row`
- `number`
- `tier`

**Ticket**
- `ticket_id` (PK)
- `event_id` (FK)
- `seat_id` (FK)
- `user_id` (FK, nullable)
- `status` (Available | Locked | Booked)
- `locked_until` (timestamp, used for TTL)

**Booking**
- `booking_id` (PK)
- `user_id` (FK)
- `event_id` (FK)
- `total_price`
- `status` (Pending | Confirmed | Failed)

## API Design
*   `GET /events/search?query={keyword}&location={loc}&date={date}`
    *   *Returns:* A list of events matching the search criteria.
*   `GET /events/{event_id}/seats`
    *   *Returns:* The seating layout and current availability status (Available, Locked, Booked) for all seats.
*   `POST /bookings/reserve`
    *   *Body:* `user_id`, `event_id`, `list[seat_ids]`
    *   *Returns:* `booking_id`, `status` (Success, Unavailable), `expires_at`
*   `POST /bookings/{booking_id}/pay`
    *   *Body:* `user_id`, `payment_token`
    *   *Returns:* `ticket_urls`, `receipt`

## High Level Design

```mermaid
flowchart TD
    Client[Client / Mobile App] -->|HTTPS| CDN[CDN / Static Assets]
    CDN --> LB[Load Balancer]
    
    LB --> APIG[AWS API Gateway]
    
    APIG --> SS[Search Service]
    APIG --> BS[Booking Service]
    APIG --> PS[Payment Service]
    
    SS -->|Read Events/Venues| Cache[(Redis Cache)]
    BS -->|1. Enqueue| WQ[(Redis Sorted Set<br>Virtual Waiting Queue)]
    
    WQ -.->|Dequeue / Notify SSE| BS
    BS -->|2. Acquire Lock| Lock[(Redis Lock)]
    BS -->|3. Update Ticket| PrimaryDB[(PostgreSQL<br>Sharded by Event/Venue)]
    
    PS --> External[External Payment Gateway]
    PS -->|4. Confirm Booking| PrimaryDB
```

1.  **Search Flow:** Users hit the Search Service. The system heavily caches static data (Events, Venues, Performers) in Redis for extreme read performance. Dynamic ticket status queries hit PostgreSQL directly.
2.  **Booking Flow (Flash Sales):** Users attempting to book high-demand tickets enter a Virtual Waiting Queue (Redis Sorted Set). When their turn arrives, they are notified (via SSE).
3.  **Locking Flow:** The Booking Service acquires a Redis Distributed Lock for the specific seat to ensure strong consistency before updating PostgreSQL.
4.  **Payment Flow:** The Payment Service processes the transaction and finalizes the ticket state in the primary database.

## Deep Dive

### 1. Handling Flash Sales (The "Taylor Swift" Problem)
During a highly anticipated ticket drop, millions of users will hit the booking endpoints simultaneously.
*   **Virtual Waiting Queue (Redis Sorted Set):** Instead of hitting the DB directly, users are placed into a Redis Sorted Set (acting as a priority queue based on arrival time). 
*   **Event-Driven Admission:** As seats are booked or timed out, event-driven logic pulls the next batch of users off the Redis queue.
*   **User Notification:** The user is notified (e.g., via Server-Sent Events / SSE) that it's their turn to book, preventing the primary database from being overwhelmed.

### 2. Distributed Locking & Strong Consistency
To achieve strong consistency and prevent double-booking:
*   **Redis Lock:** When a user selects a seat, the system acquires a distributed Redis lock. This is extremely fast and ensures only one request can attempt to mutate the seat state at a time.
*   **PostgreSQL:** After the lock is acquired, the actual ticket state is safely updated in PostgreSQL.

### 3. Scaling the Database (Sharding)
The presenter emphasizes scaling the relational database to handle the load.
*   **Sharding Strategy:** The PostgreSQL database is sharded. A good sharding key would be **Event ID** (since most queries fetch all tickets for a specific event) or **Venue ID** (if geographic distribution is important).

### 4. Aggressive Caching (Events vs. Tickets)
*   **Cache What is Static:** Events, Venues, and Performers rarely change. They are cached in Redis to make the View API "wicked fast".
*   **Don't Cache Tickets:** Ticket states change constantly during a drop. The system avoids caching ticket availability, querying the DB (or locking mechanism) directly to prevent stale reads.
