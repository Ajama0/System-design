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

## Defend it

> "An API gateway terminates TLS, validates JWTs, applies per-user rate limits and routes to services, so those concerns aren't reimplemented everywhere. It runs as a stateless, horizontally scaled tier across AZs. Business logic stays in the services."

## Common mistakes

- Putting business logic in the gateway.
- Making the gateway call the auth service on every request instead of validating tokens locally.
- Forgetting the gateway itself must scale and be redundant.

---

**Next: [Lesson 10, API design](10-api-design.md)**
