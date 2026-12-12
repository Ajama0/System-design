# Lesson 8: Load balancers

> ← [Lesson 7, Networking essentials](07-networking.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 9, API gateways and reverse proxies](09-api-gateways.md) →

## Why it matters

The load balancer is what makes horizontal scaling and high availability possible. Its algorithm, health checks and layer decide how evenly load spreads and how failures are hidden.

## The concept

**Layer 4 vs layer 7:**

| | L4 (transport) | L7 (application) |
|---|---|---|
| Sees | IPs, ports, TCP/UDP | HTTP: paths, headers, cookies |
| Can do | Fast forwarding of connections | Path-based routing, TLS termination, retries, header rewrites, auth |
| Example | AWS NLB | AWS ALB, NGINX, Envoy |
| Use when | Raw throughput, non-HTTP protocols, long-lived TCP | Most web APIs and microservices |

**Algorithms:**
- **Round robin:** simple, assumes requests cost the same.
- **Least connections / least outstanding requests:** better when request cost varies or connections are long-lived (WebSockets).
- **Weighted:** for mixed instance sizes or canary traffic.
- **Consistent hashing on a key:** keeps the same user or key on the same backend, useful for caches with local state.

**Health checks:** the load balancer stops sending traffic to failed instances. Distinguish:
- **Liveness:** is the process alive? (Failing means restart it.)
- **Readiness:** can it serve traffic now? (Failing means stop routing to it, e.g. during startup or when a dependency is down.)

**Sticky sessions** pin a user to one backend. Avoid them for normal APIs: they unbalance load and lose sessions on failure. Keep services stateless instead (Lesson 21). They're acceptable for WebSockets, where the connection itself is stateful.

**The load balancer must not be a single point of failure:** managed load balancers are redundant across AZs; self-hosted ones use active-passive pairs with a floating IP.

## In Spring Boot

Expose readiness and liveness separately so the platform can act correctly:

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true          # /actuator/health/liveness and /actuator/health/readiness
      group:
        readiness:
          include: readinessState, db   # not ready if the DB is unreachable
```

Don't include downstream dependencies in **liveness**: a database outage would make every instance restart in a loop.

## Defend it

> "An L7 load balancer across three AZs routes by path and terminates TLS. I'd use least-outstanding-requests since request cost varies. Readiness checks remove instances that can't reach the database without restarting them, and the services are stateless, so no sticky sessions except for the WebSocket tier."

## Common mistakes

- Putting dependency checks in liveness probes, causing restart storms.
- Sticky sessions as a substitute for externalising state.
- Round robin with very uneven request costs.

## Check yourself

<details>
<summary>1. Your WebSocket servers are behind a round-robin L4 load balancer. After a deploy, the new instances get no traffic while old ones are overloaded. Why?</summary>

WebSocket connections are long-lived. Round robin only balances new connections, and existing ones stay where they are. Use least-connections, and gradually drain old instances (close connections so clients reconnect and spread out).
</details>

---

**Next: [Lesson 9, API gateways and reverse proxies](09-api-gateways.md)**
