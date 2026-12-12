# Lesson 7: Networking essentials

> ← [Lesson 6, Durability, RPO and RTO](../part-1-foundations/06-durability-rpo-rto.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 8, Load balancers](08-load-balancers.md) →

## Why it matters

You don't need to be a network engineer, but you will be asked why you chose WebSockets, why HTTP/2 helps, or where TLS terminates. These choices affect latency, connection limits and load balancing.

## The concept

**DNS** maps names to IP addresses. It's cached at many layers with TTLs, so changes propagate slowly. It's also a routing tool: GeoDNS returns the nearest region, weighted records shift traffic, and health-checked records fail over (e.g. Route 53).

**TCP vs UDP:**

| | TCP | UDP |
|---|---|---|
| Delivery | Reliable, ordered, retransmits | Best effort, no ordering |
| Setup | Handshake (plus TLS handshake) | None |
| Use for | Almost everything: HTTP/1.1, HTTP/2, databases | Real-time media, games, DNS, QUIC (HTTP/3) |

**HTTP versions:**
- **HTTP/1.1:** one request at a time per connection, so browsers open several connections.
- **HTTP/2:** many streams multiplexed over one TCP connection, header compression. gRPC runs on it. A lost packet still stalls all streams (TCP head-of-line blocking).
- **HTTP/3:** runs over QUIC (UDP). Fixes head-of-line blocking and has faster handshakes. Good for mobile and lossy networks.

**TLS** encrypts traffic. Where it terminates matters:
- At the load balancer or CDN: simplest, offloads crypto, and lets the L7 load balancer inspect requests.
- End-to-end (re-encrypt to the backend) or **mTLS** between services: needed for zero-trust and compliance.

**Connections are expensive resources.** Each TCP and TLS setup costs round trips, so use connection pooling (HTTP clients, database pools) and keep-alive.

## Going deeper

### What happens when a user opens your site

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as DNS resolver
    participant E as CDN / edge
    participant LB as Load balancer
    participant S as Service
    B->>R: resolve api.example.com
    R-->>B: nearest edge IP (GeoDNS / anycast), cached for TTL
    B->>E: TCP + TLS handshake (1–2 round trips, 0–1 with TLS 1.3 resumption)
    B->>E: HTTP/2 request
    E->>LB: forward on a warm, pooled connection
    LB->>S: route by path, health and load
    S-->>B: response back along the same path
```

Each step costs round trips. That's why connection reuse, TLS 1.3, HTTP/2 multiplexing and terminating TLS close to the user (at a CDN edge) all matter: on a 100 ms mobile round trip, saving two handshakes saves 200 ms.

### DNS in more depth

- **Record types:** A/AAAA (address), CNAME (alias), NS (delegation), TXT (verification), SRV (service discovery), MX (mail).
- **Caching:** browsers, operating systems and resolvers all cache by TTL; some ignore very low TTLs.
- **Routing policies:** latency-based, geolocation, weighted (canary 5% of traffic to a new stack), failover with health checks.
- **Internal service discovery:** Kubernetes DNS (`orders.default.svc.cluster.local`) or a registry like Consul. Client-side load balancing resolves all instance IPs and balances itself.
- **DNS as a dependency:** if your resolver or DNS provider fails, everything fails. Use resilient providers, caching, and sensible TTLs.

### TCP details that bite in production

- **Handshake cost:** a new connection costs a round trip before data flows; TLS adds more. Pool connections.
- **Slow start:** new connections start with a small congestion window, so the first large response on a fresh connection is slower. Another reason to keep connections warm.
- **Head-of-line blocking:** TCP delivers bytes in order; one lost packet stalls everything behind it on that connection, including all HTTP/2 streams. HTTP/3 over QUIC fixes this per stream.
- **Retransmission timeouts:** a lost packet can add hundreds of milliseconds (minimum RTO is typically ~200 ms), a classic source of p99 spikes.
- **Ephemeral port and file descriptor exhaustion:** high-throughput services opening many short-lived outbound connections run out of ports (TIME_WAIT). Pool and reuse connections.
- **Keep-alive and idle timeouts:** load balancers and NATs drop idle connections; clients must handle stale pooled connections (validation, max lifetime shorter than the LB's idle timeout).

### HTTP/2 and HTTP/3 in practice

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP | TCP | QUIC over UDP |
| Requests per connection | One at a time | Many multiplexed streams | Many independent streams |
| Head-of-line blocking | Per connection | At the TCP layer | Eliminated per stream |
| Header compression | No | HPACK | QPACK |
| Handshake | TCP + TLS | TCP + TLS | Combined, 0-RTT resumption possible |
| Best for | Simple clients | Most APIs, gRPC | Mobile and lossy networks |

HTTP/2's long-lived multiplexed connections change load balancing: an L4 balancer pins all of a client's streams to one backend. gRPC traffic needs **L7 (request-level) load balancing** or client-side balancing, or one backend gets all the load.

### TLS and mTLS

- **TLS termination** at the CDN or load balancer: simplest, offloads crypto, lets L7 features inspect requests; traffic behind it is plaintext unless re-encrypted.
- **TLS passthrough:** the backend terminates; the LB can't route on HTTP details.
- **mTLS between services:** both sides present certificates, giving service identity and encryption (zero trust). Usually provided by a service mesh, with automatic certificate rotation.
- **Certificate expiry** is a classic outage cause: automate renewal (ACME/Let's Encrypt, cloud certificate managers) and alert well before expiry.

### Bandwidth and latency numbers

- Same-AZ round trip ~0.5 ms; cross-AZ ~1–2 ms; cross-region tens to hundreds of ms.
- Network links are quoted in **bits**: 10 Gbps ≈ 1.25 GB/s.
- Cross-AZ and cross-region traffic is **billed** by cloud providers; chatty cross-AZ designs cost real money.

## Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| DNS TTL too long during failover | Users keep hitting the dead endpoint for minutes | Low TTLs on failover records, anycast/global LB |
| Expired certificate | Total outage for clients | Automated renewal, expiry alerts |
| LB idle timeout < pool keep-alive | Requests fail on stale connections | Max connection lifetime below the idle timeout; validation |
| Port exhaustion | Outbound calls fail under load | Connection pooling, reuse |
| gRPC behind an L4 LB | One backend overloaded | L7 or client-side load balancing |
| Packet loss | p99 spikes from retransmits | Investigate network; HTTP/3 for mobile clients |

## At scale: what changes

- Anycast and global load balancers replace pure DNS routing for faster failover.
- Service meshes handle mTLS, retries and traffic shifting uniformly across hundreds of services.
- Network cost (cross-AZ, egress) becomes a design input: co-locate chatty services, compress, and cache at the edge.

## The follow-up ladder

1. **"Where does TLS terminate?"** → At the load balancer, with mTLS between services for zero trust.
2. **"Why gRPC internally?"** → Typed contracts, HTTP/2 multiplexing and streaming.
3. **"Any load-balancing gotcha with that?"** → Long-lived HTTP/2 connections make L4 balancing uneven, so I'd use L7 or client-side balancing.
4. **"How fast can you fail over between regions?"** → DNS failover takes minutes because of caching; anycast or a global load balancer shifts traffic in seconds.

---

## Defend it

> "TLS terminates at the load balancer, with mTLS between internal services. Service-to-service calls use gRPC over HTTP/2 for multiplexing and typed contracts, while the public API is REST over HTTPS. DNS-based routing sends users to the nearest region and fails over on health checks, with short TTLs on those records."

## Common mistakes

- Relying on DNS for fast failover with long TTLs. Clients cache records.
- Forgetting connection pooling to the database: each request opening a new connection is slow and can exhaust the database.
- Proposing UDP for something that needs reliable delivery.

## Check yourself

<details>
<summary>1. Why is DNS a poor mechanism for failing over within seconds?</summary>

Resolvers and clients cache records for the TTL, and some ignore low TTLs. Failover through DNS takes minutes for some users. Within a region, use load balancer health checks; across regions, combine low-TTL DNS with anycast or a global load balancer.
</details>

<details>
<summary>2. Why can a new connection's first large response be slower than later ones?</summary>

TCP slow start: a fresh connection begins with a small congestion window and grows it as acknowledgements arrive. Warm, pooled connections avoid paying this repeatedly.
</details>

<details>
<summary>3. Why does gRPC traffic often end up on one backend behind an L4 load balancer?</summary>

gRPC multiplexes many requests over one long-lived HTTP/2 connection. An L4 balancer balances connections, not requests, so all of a client's requests go to the backend that connection landed on. Use L7 or client-side load balancing.
</details>

<details>
<summary>4. Your service sometimes fails calls with "connection reset" right after idle periods. What's likely?</summary>

The load balancer or NAT closed idle connections that the client's pool still considers open. Set the pool's max lifetime or idle timeout below the LB's idle timeout, and validate connections.
</details>

---

## Recap

- Every request pays DNS, TCP and TLS round trips unless connections are reused; terminate TLS close to users.
- DNS is cached and slow to change; use anycast or global load balancers for fast failover.
- TCP head-of-line blocking, slow start and retransmits shape tail latency; HTTP/3 helps lossy networks.
- HTTP/2 and gRPC need L7 or client-side load balancing.
- mTLS for service identity; automate certificates.
- Network traffic across AZs and regions costs money and latency.

---

**Next: [Lesson 8, Load balancers](08-load-balancers.md)**
