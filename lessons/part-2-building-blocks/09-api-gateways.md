# Lesson 9: API gateways and reverse proxies

> ← [Lesson 8, Load balancers](08-load-balancers.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 10, API design](10-api-design.md) →

## Why it matters

As soon as you have more than one service, cross-cutting concerns (auth, rate limiting, routing, TLS) need a home. Doing them in every service is duplicated and inconsistent.

## The concept

A **reverse proxy** sits in front of servers and forwards requests (NGINX, Envoy). An **API gateway** is a reverse proxy with API features:

- Routing (`/orders/**` to the order service)
- Authentication (validate the JWT once at the edge)
- Rate limiting and quotas per client
- Request and response transformation, versioning
- Aggregation (one client call fans out to several services)
- Observability: request IDs, access logs, metrics

**Backend for Frontend (BFF):** a gateway per client type (web, mobile), shaping responses to each client's needs instead of one generic API.

**Service mesh** (Istio, Linkerd): sidecar proxies handle service-to-service concerns (mTLS, retries, timeouts, traffic shifting) without code changes. Powerful, but operationally heavy.

## Trade-offs

| Gain | Cost |
|---|---|
| One place for auth, limits, routing | An extra hop (~1 ms) on every request |
| Consistent policies | A critical component that must be highly available |
| Clients see one stable API | Risk of business logic leaking into the gateway |

## In Spring Boot

Spring Cloud Gateway route with a Redis-backed rate limit:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: orders
          uri: lb://order-service
          predicates:
            - Path=/api/v1/orders/**
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 50     # tokens per second
                redis-rate-limiter.burstCapacity: 100    # bucket size
                key-resolver: "#{@userKeyResolver}"
```

Newer Spring Cloud Gateway releases move these properties under `spring.cloud.gateway.server.webflux.*`, so check the prefix for your version.

```java
@Bean
KeyResolver userKeyResolver() {
    return exchange -> exchange.getPrincipal()
            .map(Principal::getName)
            .defaultIfEmpty("anonymous");
}
```

## Going deeper

### Request lifecycle through a gateway

```mermaid
flowchart LR
    C["Client"] --> T["TLS termination"]
    T --> A["Authentication<br/>(validate JWT locally)"]
    A --> RL["Rate limit / quota<br/>(per key)"]
    RL --> RT["Route<br/>(path, version, canary weight)"]
    RT --> X["Transform / aggregate<br/>(optional)"]
    X --> S["Service"]
    S --> O["Observability<br/>(trace ID, logs, metrics)"]
```

Order matters: reject unauthenticated and over-limit requests **before** routing, so abusive traffic never reaches services.

### What belongs in the gateway, and what doesn't

| Belongs in the gateway | Belongs in services |
|---|---|
| TLS, authentication (token validation) | Authorisation decisions on specific resources |
| Coarse authorisation (scopes, plan tiers) | Business rules and validation |
| Rate limiting and quotas | Data access |
| Routing, versioning, canary traffic splits | Orchestrating domain workflows |
| Request IDs, tracing headers, access logs | Domain-specific error handling |
| CORS, size limits, basic input checks | |

The anti-pattern is a "smart gateway" accumulating business logic and becoming a monolith that every team must change.

### Backend for Frontend (BFF)

Different clients need different shapes of data: a mobile app wants a compact, aggregated payload; the web app wants more detail; partners want a stable public API.

```mermaid
flowchart LR
    M["Mobile app"] --> BM["Mobile BFF"]
    W["Web app"] --> BW["Web BFF"]
    P["Partners"] --> PA["Public API gateway"]
    BM --> SVC["Domain services"]
    BW --> SVC
    PA --> SVC
```

- Each BFF is owned by the team that owns the client, aggregates calls and shapes responses.
- Reduces round trips for mobile clients on slow networks.
- Risk: duplicated logic across BFFs. Keep business rules in domain services.

GraphQL is often used as a BFF layer: clients query exactly what they need, and resolvers call domain services (with batching to avoid N+1 calls).

### Gateway vs service mesh

| | API gateway | Service mesh |
|---|---|---|
| Traffic | North-south (clients → services) | East-west (service ↔ service) |
| Concerns | Auth, quotas, public routing, API products | mTLS, retries, timeouts, traffic shifting, telemetry between services |
| Deployment | A tier of proxies at the edge | A sidecar (or node proxy) next to every service |
| Examples | Spring Cloud Gateway, Kong, AWS API Gateway, Envoy Gateway | Istio, Linkerd, Consul |

They complement each other; many platforms use both, sometimes with the same proxy (Envoy).

### Availability and performance

- The gateway is on **every** request: it must be stateless, horizontally scaled across AZs, and fast (~1 ms overhead).
- Avoid synchronous calls from the gateway to other services per request (an auth service round trip doubles your dependency count). Validate JWTs locally with cached signing keys (JWKS), cache authorisation data, use Redis only where necessary (rate limits).
- Protect the gateway itself with concurrency limits and load shedding.
- Version and deploy gateway configuration like code, with canaries; a bad routing rule can take down everything.

### Managed vs self-hosted

- **Managed** (AWS API Gateway, Apigee, Azure APIM): quick to start, built-in keys, quotas, developer portals; per-request pricing that can be expensive at high volume; limits on payload size and timeouts.
- **Self-hosted** (Spring Cloud Gateway, Kong, Envoy, NGINX): cheaper at scale, fully customisable, but you operate it.

## Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| Gateway calls auth service per request | Auth outage = total outage; extra latency | Local JWT validation with cached keys |
| Business logic creep | Gateway becomes a bottleneck team and monolith | Clear ownership rules |
| Bad config deploy | All routes broken at once | Config as code, validation, canary rollout |
| Gateway overloaded | Every API fails | Autoscaling, load shedding, edge rate limits |
| Large payloads through the gateway | Memory pressure, timeouts | Presigned URLs for uploads; size limits |

## At scale: what changes

- Multiple gateways per domain or per client type, rather than one shared bottleneck.
- Gateways become a platform product with self-service route and policy management.
- Edge (CDN) workers take over some gateway duties close to users: auth checks, A/B routing, header manipulation.

## The follow-up ladder

1. **"What does the gateway do?"** → TLS, JWT validation, per-key rate limits, routing and observability headers.
2. **"Does it call the auth service on every request?"** → No, it validates JWT signatures locally against cached keys, so auth isn't a per-request dependency.
3. **"Where does authorisation happen?"** → Coarse scopes at the gateway; resource-level checks in the services, which own the data.
4. **"What if the gateway goes down?"** → It's stateless and runs across three AZs behind an L4 load balancer; config changes are canaried because a bad rule affects every route.

---

## Defend it

> "An API gateway terminates TLS, validates JWTs, applies per-user rate limits and routes to services, so those concerns aren't reimplemented everywhere. It runs as a stateless, horizontally scaled tier across AZs. Business logic stays in the services."

## Common mistakes

- Putting business logic in the gateway.
- Making the gateway call the auth service on every request instead of validating tokens locally.
- Forgetting the gateway itself must scale and be redundant.

---

## Check yourself

<details>
<summary>1. Why validate JWTs at the gateway locally instead of calling the identity service?</summary>

A per-request call adds latency and makes the identity service a hard dependency of every request. Local signature validation with cached public keys keeps the path fast and available, at the cost of revocation only taking effect at token expiry.
</details>

<details>
<summary>2. What's the difference between an API gateway and a service mesh?</summary>

A gateway handles client-to-service (north-south) concerns like authentication, quotas and public routing. A mesh handles service-to-service (east-west) concerns like mTLS, retries, timeouts and telemetry via sidecars.
</details>

<details>
<summary>3. Why might a team introduce a Backend for Frontend?</summary>

Different clients need different data shapes. A BFF lets the mobile team aggregate several service calls into one compact response for slow networks, without forcing that shape on other clients.
</details>

---

## Recap

- A gateway centralises cross-cutting concerns: TLS, auth, rate limits, routing, observability.
- Keep business logic in services; keep the gateway stateless, fast and redundant.
- Validate tokens locally; avoid per-request dependencies.
- BFFs tailor APIs per client; meshes handle east-west traffic.
- Treat gateway configuration as code with canaries.

---

**Next: [Lesson 10, API design](10-api-design.md)**
