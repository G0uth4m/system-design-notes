## 12. API Gateways (Routing & Middleware)

API Gateways act as a thin layer in front of microservices, providing a single client-facing endpoint and handling cross-cutting concerns.

### Evolution of Architecture
* **The Monolith Era (2000s):** Applications lived in a single server where clients hit one endpoint. It was simple but lacked scalability.
* **The Microservices Shift (2010s):** Monoliths were broken into independent microservices. This created a problem: clients had to track multiple service URLs, or a single service became a bottleneck for routing.
* **The API Gateway Solution (2013-Present):** A thin layer added in front of microservices. It provides a single client-facing endpoint and handles cross-cutting concerns.

### Core Functions of an API Gateway
An API Gateway is responsible for four primary tasks:
1. **Request Validation:** Checking headers, body formatting, and dropping malformed requests early.
2. **Middleware Execution:** Handling cross-cutting concerns like *TLS termination*, *authentication/OAuth*, *rate limiting*, and *logging*.
3. **Routing:** Using a configuration map to direct incoming traffic to the correct downstream microservice.
4. **Response Transformation:** Modifying responses (e.g., converting *gRPC* to *JSON/REST*) before returning them to the client.

### Popular API Gateway Solutions
* **Managed Solutions:** *AWS API Gateway*, *Azure API Management*.
* **Open Source:** *Kong*, *Tyk*, *Express Gateway*.

### System Design Interview Strategy
* **Don't over-engineer:** In an interview, the API Gateway is an expected component of a microservices architecture. Place it on your diagram, explain its basic role in routing and middleware, and **move on**. Spending too much time here is a common pitfall.
