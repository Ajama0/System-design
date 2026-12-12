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

## Going deeper

### Where load balancers sit

```mermaid
flowchart LR
    U["Users"] --> G["Global: GeoDNS / anycast<br/>(choose region)"]
    G --> E["Edge L7: CDN / WAF"]
    E --> R["Regional L7 LB<br/>(ALB, Envoy, NGINX)"]
    R --> S1["Service instances (3 AZs)"]
    S1 --> I["Internal LB or client-side LB<br/>(service-to-service)"]
    I --> S2["Downstream services"]
```

Most systems have several layers: global traffic steering between regions, an edge layer, a regional L7 load balancer per service or gateway, and internal balancing between services (often client-side or via a service mesh sidecar).

### Algorithms in more depth

| Algorithm | How | Strength | Weakness |
|---|---|---|---|
| Round robin | Rotate through backends | Simple | Ignores load and request cost |
| Weighted round robin | Proportional to weights | Mixed instance sizes, canaries | Static weights |
| Least connections | Fewest open connections | Long-lived connections | Connections ≠ load for short requests |
| **Least outstanding requests** | Fewest in-flight requests | Variable request cost; avoids slow instances | Needs L7 visibility |
| **Power of two choices** | Pick two random backends, send to the less loaded | Near-optimal balance, no global state, avoids herding | Slightly more complex |
| Consistent hashing | Hash a key (user, cache key) to a backend | Affinity for caches and stateful services | Hot keys; needs bounded loads |
| Latency-aware (EWMA) | Prefer backends with lower recent latency | Routes around slow instances | Can oscillate without damping |

**Herding:** with "least loaded" computed from stale data, many balancers send traffic to the same "best" backend at once and overload it. Power-of-two-choices avoids this by adding randomness.

### Health checks, outlier detection and slow start

- **Active health checks:** the LB probes `/health/readiness` every few seconds; N failures remove the instance, M successes add it back.
- **Passive health checks / outlier detection:** the LB watches real traffic and ejects instances returning errors or timing out (Envoy outlier detection), catching failures faster than probes.
- **Slow start:** newly added instances receive gradually increasing traffic, so cold JVMs and caches aren't overwhelmed.
- **Connection draining (deregistration delay):** when an instance is removed, in-flight requests finish before it's terminated.
- **Fail open:** if every instance fails its health check (often a shared dependency is down), many LBs route to all of them anyway rather than returning errors for everything. Know your LB's behaviour.

### Health check design

| Probe | Should check | Should not check |
|---|---|---|
| Liveness | Process responsive, not deadlocked | Database, downstream services |
| Readiness | Can serve traffic: warmed up, critical local resources ready | Optional dependencies |
| Startup | Finished initialising | |

A readiness check that includes a shared database marks **every** instance unready when the database blips, removing all capacity at once. Be deliberate: include only what makes this instance specifically unable to serve.

### Session affinity and state

- Sticky sessions (cookie or IP based) keep a user on one backend. They unbalance load, break on instance loss, and complicate deploys.
- Prefer stateless services with state in Redis or tokens.
- Legitimate uses: WebSocket connections (inherently stateful), local caches where affinity improves hit ratio (use consistent hashing with bounded loads rather than sticky cookies).

### L4 vs L7 trade-offs in practice

- **L4** (AWS NLB): very high throughput, preserves client IP, static IPs, handles any TCP/UDP protocol, minimal latency. Can't route by path or retry individual HTTP requests.
- **L7** (AWS ALB, Envoy, NGINX): path/host/header routing, TLS termination, HTTP retries, request-level balancing for HTTP/2 and gRPC, WAF integration, authentication offload. Slightly more latency and cost.
- Common pattern: L4 at the very edge for raw throughput or static IPs, L7 behind it for application routing.

### The load balancer as a dependency

- Managed LBs scale and span AZs automatically, but have limits (pre-warming for sudden huge spikes, connection limits).
- Self-hosted LBs need redundancy: active-passive pairs with a floating IP (keepalived/VRRP), or many instances behind DNS or anycast.
- Client-side load balancing (service discovery plus a library) removes the central LB hop for internal traffic, at the cost of logic in every client.

## Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| Liveness probe depends on the database | Restart storm during a DB blip | Liveness checks only the process |
| Round robin with variable request cost | Some instances saturated, others idle | Least outstanding requests, power of two choices |
| New instances overwhelmed | Errors after scale-out or deploy | Slow start, warm-up |
| Herding on "least loaded" | One backend overloaded at a time | Power of two choices |
| Abrupt termination | 502s during deploys | Connection draining, graceful shutdown |
| Uneven gRPC load | One backend gets one client's whole stream | L7 or client-side balancing |

## At scale: what changes

- Service meshes provide L7 balancing, outlier detection and retries for every service-to-service call.
- Global load balancing across regions with health-based failover and traffic shifting.
- Load-balancer capacity and limits become part of capacity planning for big events.

## The follow-up ladder

1. **"How is traffic spread across instances?"** → An L7 load balancer across three AZs, least outstanding requests.
2. **"Why not round robin?"** → Request costs vary, so round robin overloads instances that drew expensive requests; least outstanding requests adapts.
3. **"An instance is up but returning errors. What happens?"** → Outlier detection ejects it based on real traffic, faster than active probes.
4. **"The database blips. Do all instances get pulled?"** → No: readiness excludes shared dependencies, so instances stay in rotation and the service degrades instead of disappearing.

---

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

<details>
<summary>2. Why is "power of two choices" better than always picking the least-loaded backend?</summary>

Load information is slightly stale, so every balancer picks the same "least loaded" backend at once and overloads it (herding). Choosing the better of two random backends gives near-optimal balance without herding.
</details>

<details>
<summary>3. Why shouldn't a readiness check include the shared database?</summary>

A database blip would mark every instance unready at the same time, removing all capacity and turning a partial degradation into a total outage. Readiness should reflect what makes this instance specifically unable to serve.
</details>

<details>
<summary>4. When is an L4 load balancer the better choice?</summary>

For very high throughput, non-HTTP protocols, preserving client IPs, static IPs, or long-lived TCP connections where request-level features aren't needed.
</details>

---

## Recap

- Layered balancing: global, edge, regional L7, and internal (often client-side or mesh).
- Prefer least outstanding requests or power of two choices over round robin when request costs vary.
- Active checks plus outlier detection, slow start and connection draining keep failures invisible.
- Liveness checks the process; readiness checks this instance's ability to serve, not shared dependencies.
- Avoid sticky sessions; use L7 for HTTP/2 and gRPC.

---

**Next: [Lesson 9, API gateways and reverse proxies](09-api-gateways.md)**
