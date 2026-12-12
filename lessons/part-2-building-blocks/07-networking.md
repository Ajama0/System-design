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

---

**Next: [Lesson 8, Load balancers](08-load-balancers.md)**
