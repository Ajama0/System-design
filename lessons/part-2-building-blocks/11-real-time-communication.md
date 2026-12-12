# Lesson 11: Real-time communication

> ← [Lesson 10, API design](10-api-design.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 12, CDNs](12-cdns.md) →

## What you'll learn

- Polling, long polling, Server-Sent Events, WebSockets and webhooks: how each works and when to use it
- How to scale persistent connections: gateways, connection registries, pub/sub routing
- Delivery guarantees over unreliable connections: acknowledgements, replay and offline catch-up
- Operating a connection tier: deploys, reconnect storms, heartbeats, limits
- How webhooks are made reliable and secure

---

## Why it matters

Chat, notifications, live scores, collaborative editing, ride tracking and trading dashboards all need the server to push data as soon as it exists. The technique you pick changes your connection model, your load balancing, your failure modes and your cost.

The senior insight is that **the connection is not the system of record**. Connections drop constantly (mobile networks, deploys, laptops sleeping). A good design persists first, pushes as an optimisation, and lets clients catch up from a known position when they reconnect.

---

## The concept

### The options

**Short polling:** the client asks every N seconds.

```text
Client: anything new?  → Server: no
Client: anything new?  → Server: no
Client: anything new?  → Server: yes, here
```

Simple, works everywhere, but wastes requests and adds up to N seconds of delay. Fine for rare updates (a job status every 10 seconds).

**Long polling:** the client asks, and the server holds the request open until data arrives or a timeout (e.g. 30 s), then the client immediately asks again. Near real-time without special protocols, but each client holds a request, and every message costs a new request.

**Server-Sent Events (SSE):** one long-lived HTTP response with `Content-Type: text/event-stream`; the server writes events as they happen.

```text
event: notification
id: 1042
data: {"text":"Your order shipped"}

event: notification
id: 1043
data: {"text":"Payment received"}
```

- Server to client only.
- Plain HTTP: works through most proxies, uses HTTP/2 multiplexing.
- Built-in reconnect in browsers, which send `Last-Event-ID` so the server can replay what was missed.
- Ideal for notifications, live feeds, progress updates and streaming LLM tokens.

**WebSockets:** an HTTP request upgraded to a full-duplex, message-based TCP connection.

- Both directions, low overhead per message.
- The connection is stateful: it lives on one server, which complicates load balancing, deploys and scaling.
- Ideal when the client sends frequently too: chat, multiplayer games, collaborative editing, trading.

**Webhooks:** your server calls a URL the other party registered when an event happens. Server to server, used for integrations (payment providers, Git hosting, SaaS events).

| | Direction | Latency | Server cost | Best for |
|---|---|---|---|---|
| Short polling | Pull | Up to interval | Many wasted requests | Rare updates, simplicity |
| Long polling | Pull (emulated push) | Low | Held requests | Fallback |
| SSE | Server → client | Low | Held connections | Notifications, feeds, progress, token streaming |
| WebSockets | Both | Lowest | Held stateful connections | Chat, games, collaboration |
| Webhooks | Server → server | Low | Outbound calls with retries | Integrations |
| Mobile push (APNs/FCM) | Server → device | Seconds, best effort | Provider calls | Waking apps that aren't connected |

**Rule of thumb:** SSE if only the server pushes, WebSockets if the client also sends often, webhooks between organisations, mobile push for offline devices.

### Scaling persistent connections

A user's connection lives on one gateway server, but the event for them is produced somewhere else. You need two pieces:

```mermaid
flowchart LR
    U1["User A"] --- G1["Gateway 1"]
    U2["User B"] --- G2["Gateway 2"]
    U3["User C"] --- G2
    SVC["Chat / notification service"] --> DB[("Store<br/>source of truth")]
    SVC --> BUS["Pub/sub<br/>Redis or Kafka"]
    BUS --> G1
    BUS --> G2
    G1 --> REG["Connection registry<br/>user → gateway (TTL)"]
    G2 --> REG
```

1. **Connection registry:** which user is connected to which gateway, usually in Redis with a TTL refreshed by heartbeats (so dead gateways' entries expire).
2. **Routing:** two common approaches:
   - **Targeted:** look up the user's gateway in the registry and publish to that gateway's channel. Efficient at large scale.
   - **Broadcast to all gateways:** each gateway checks whether it holds the user. Simple, but every gateway processes every message, so it doesn't scale to large fleets.
   - For **group or channel** traffic, gateways subscribe to the channels their connected users are in.

**Per-gateway capacity:** an idle connection costs memory (buffers, TLS state) and a file descriptor. Tens to hundreds of thousands of connections per server is achievable with non-blocking servers (Netty, Spring WebFlux) or virtual threads, with tuned OS limits. Plan for **messages per second** too, not just connection counts.

### Delivery guarantees over unreliable connections

The socket can drop at any moment, so:

1. **Persist before push.** The message or notification is written to the store first; the push is best effort.
2. **Sequence numbers or event IDs** per stream (conversation, user feed).
3. **Client acknowledgements:** the client acks what it received; the server tracks the last acked position.
4. **Catch-up on reconnect:** the client sends its last seen ID (`Last-Event-ID` for SSE, a sequence number for WebSockets), and the server replays everything after it from the store.
5. **Idempotent client handling:** duplicates are possible during replay, so the client deduplicates by ID.
6. **Offline users:** if no connection exists, send a mobile push notification; the app fetches on open.

This gives at-least-once delivery with deduplication, which is effectively exactly-once to the user.

### Operating a connection tier

- **Heartbeats:** ping/pong every 20 to 30 seconds keeps NAT mappings and load-balancer idle timeouts alive and detects dead connections.
- **Load balancing:** use least-connections; round robin only balances new connections. Make sure load-balancer idle timeouts exceed your heartbeat interval.
- **Deploys:** stop accepting new connections on the old instance, then close existing ones gradually; clients reconnect with **exponential backoff plus jitter** so a fleet restart doesn't create a reconnect storm.
- **Reconnect storms:** after an outage, millions of clients reconnecting at once can overload authentication and the registry. Jitter, rate-limit reconnects, and make the reconnect path cheap (validate tokens locally).
- **Backpressure per connection:** if a client reads slowly, its outbound buffer grows. Cap it, and drop or disconnect slow consumers rather than letting them exhaust memory.
- **Authentication:** authenticate on connect (token in the first message or a short-lived ticket), and handle token expiry on long-lived connections (re-auth or disconnect).

### Making webhooks reliable

As a **sender**:
- Sign payloads (HMAC with a per-subscriber secret, plus a timestamp to prevent replays).
- Retry with exponential backoff for hours or days; disable endpoints that keep failing and notify the owner.
- Include an event ID so receivers can deduplicate; deliver at least once, possibly out of order.
- Use the outbox pattern so an event is never lost between your commit and the send.

As a **receiver**:
- Verify the signature and timestamp.
- Respond 2xx quickly and process asynchronously (queue it), otherwise slow processing causes sender timeouts and retries.
- Deduplicate by event ID and handle out-of-order events (check state transitions, or fetch the latest state from the sender's API).

---

## Worked example: live order tracking

**Requirement:** customers see their order's status and courier location update live; 5M concurrent users at peak.

- **Transport:** SSE. Updates flow server to client only, and SSE reconnects with `Last-Event-ID` automatically.
- **Gateways:** a stateless-ish SSE tier, 100,000 connections each → ~50 instances plus headroom, behind a least-connections L7 load balancer with idle timeout above the heartbeat interval.
- **Routing:** order status changes are published to Kafka (keyed by order ID). A router consumes and publishes to the Redis channel of the gateway holding the customer's connection (from the registry).
- **Courier location:** high-frequency (every 4 s), so it's throttled per order and sent as "latest position" (dropping intermediate points is fine).
- **Reliability:** status events are persisted with sequence numbers; on reconnect, the gateway replays events after `Last-Event-ID` from the order's event log.
- **Offline:** if no connection is registered, the status change triggers a mobile push for important transitions ("out for delivery").

---

## Trade-offs

| Choice | Gain | Cost |
|---|---|---|
| WebSockets over SSE | Bidirectional, lower per-message overhead | Stateful connections, custom reconnect and replay logic |
| SSE over polling | Real-time, fewer requests | Held connections, one direction |
| Targeted routing | Scales to huge fleets | Registry to maintain and keep consistent |
| Broadcast routing | Simple | Every gateway sees every message |
| Persist-then-push | No lost messages | Write before delivery adds a little latency |

---

## In Spring Boot

**SSE with replay on reconnect:**

```java
@RestController
class OrderStreamController {
    private final Map<String, SseEmitter> emitters = new ConcurrentHashMap<>();
    private final OrderEventStore events;

    OrderStreamController(OrderEventStore events) { this.events = events; }

    @GetMapping(path = "/api/v1/orders/{orderId}/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    SseEmitter stream(@PathVariable String orderId,
                      @RequestHeader(value = "Last-Event-ID", required = false) Long lastEventId,
                      Principal user) throws IOException {
        orderAccess.assertCanView(orderId, user.getName());               // object-level authorisation

        SseEmitter emitter = new SseEmitter(Duration.ofMinutes(30).toMillis());
        String key = orderId + ":" + user.getName();
        emitters.put(key, emitter);
        emitter.onCompletion(() -> emitters.remove(key));
        emitter.onTimeout(() -> emitters.remove(key));

        // Replay anything missed while disconnected, from the source of truth
        for (OrderEvent e : events.after(orderId, lastEventId == null ? 0 : lastEventId)) {
            emitter.send(SseEmitter.event().id(String.valueOf(e.seq())).name(e.type()).data(e));
        }
        registry.register(user.getName(), gatewayId);                    // user → this gateway, with TTL
        return emitter;
    }

    @Scheduled(fixedRate = 20_000)
    void heartbeat() {
        emitters.forEach((key, emitter) -> {
            try { emitter.send(SseEmitter.event().comment("ping")); }
            catch (IOException e) { emitter.completeWithError(e); }
        });
    }
}
```

**WebSockets with STOMP and a broker relay** (lets several Spring instances share subscriptions through an external broker):

```java
@Configuration
@EnableWebSocketMessageBroker
class WebSocketConfig implements WebSocketMessageBrokerConfigurer {
    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").setAllowedOriginPatterns("https://*.example.com");
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableStompBrokerRelay("/topic", "/queue")   // RabbitMQ (STOMP plugin) fans out across instances
                .setRelayHost("rabbitmq").setRelayPort(61613);
        registry.setApplicationDestinationPrefixes("/app");
        registry.setUserDestinationPrefix("/user");
    }
}
```

---

## Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| Socket drops mid-stream | Missed messages | Persist first, sequence numbers, replay on reconnect |
| Gateway crashes | Thousands of clients disconnect at once | Jittered reconnects; registry entries expire via TTL |
| Load balancer idle timeout shorter than heartbeat | Connections silently cut every N seconds | Heartbeat below the timeout |
| Slow client | Outbound buffer grows, memory exhausted | Per-connection buffer caps, drop or disconnect |
| Reconnect storm after outage | Auth service and registry overloaded | Backoff with jitter, cheap local token validation, admission control |
| Stale registry entry | Messages routed to the wrong gateway | TTL refreshed by heartbeats; gateway drops unknown users and the message falls back to the store |
| Webhook receiver slow | Sender retries, duplicates | Ack fast, queue internally, dedupe by event ID |

---

## At scale: what changes

- **100M+ connections:** a dedicated gateway tier with its own capacity planning, targeted routing, and regional deployment close to users.
- **Fan-out to huge channels** (a live sports event with millions of viewers): hierarchical fan-out (edge relays), sampling or batching updates, and accepting some delay.
- **Presence** traffic can exceed message traffic: debounce, batch, and only broadcast to interested, online contacts.

---

## The follow-up ladder

1. **"Why WebSockets for chat?"** → Messages flow both ways frequently, so a full-duplex connection beats SSE plus separate POSTs.
2. **"How does a message reach a user on another server?"** → A Redis registry maps users to gateways; the delivery service publishes to that gateway's channel.
3. **"What if the user's connection drops just as you send?"** → The message was persisted with a sequence number before sending; on reconnect, the client asks for everything after its last sequence and gets it.
4. **"You deploy the gateway tier. What happens to 10 million connections?"** → Drain gradually, clients reconnect with jittered backoff to other instances, and reconnects are cheap because tokens are validated locally.

---

## Defend it

> "Notifications only flow server to client, so SSE: it's plain HTTP, reconnects automatically and sends Last-Event-ID so we can replay. Chat uses WebSockets on a gateway tier, with a Redis registry mapping users to gateways and targeted pub/sub routing. Every message is persisted with a sequence number before it's pushed, clients acknowledge and resume from their last sequence, and offline users get a mobile push. Deploys drain connections gradually and clients reconnect with jittered backoff."

---

## Common mistakes

- WebSockets for one-way updates.
- Treating the socket as the source of truth.
- Round-robin load balancing for long-lived connections.
- No heartbeats, so idle connections die silently behind NAT and load balancers.
- Forgetting reconnect storms after deploys and outages.
- Processing webhooks synchronously before responding.

---

## Check yourself

<details>
<summary>1. Your WebSocket servers are behind a round-robin load balancer. After a deploy, new instances are idle while old ones are overloaded. Why?</summary>

Connections are long-lived and round robin only balances new ones. Use least-connections and drain old instances gradually so clients reconnect and spread out.
</details>

<details>
<summary>2. How does SSE handle a dropped connection without losing events?</summary>

Each event has an ID. The browser reconnects automatically and sends `Last-Event-ID`; the server replays events after that ID from a persistent store.
</details>

<details>
<summary>3. A gateway crashes. How do messages for its users avoid being lost?</summary>

Messages are persisted before delivery. The registry entries for that gateway expire via TTL. Clients reconnect to other gateways and request everything after their last acknowledged sequence number.
</details>

<details>
<summary>4. You receive webhooks from a payment provider and your handler takes 20 seconds. What goes wrong and how do you fix it?</summary>

The provider times out and retries, producing duplicates and possibly disabling your endpoint. Verify the signature, enqueue the event, respond 2xx immediately, process asynchronously, and deduplicate by event ID.
</details>

<details>
<summary>5. After a 5-minute outage, 20 million clients reconnect in the same second. What protects you?</summary>

Client-side exponential backoff with jitter, cheap reconnect paths (local token validation, no heavy per-connect queries), admission control on the gateways, and autoscaled or pre-provisioned capacity.
</details>

---

## Recap

- Polling for rare updates, SSE for server-to-client streams, WebSockets for two-way, webhooks between organisations, mobile push for offline devices.
- Scale connections with a gateway tier, a connection registry and targeted pub/sub routing.
- Persist before push; sequence numbers, acks and replay make delivery reliable over flaky sockets.
- Heartbeats, least-connections balancing, graceful draining and jittered reconnects keep the tier healthy.
- Webhooks: sign, retry, deduplicate, and acknowledge fast.

---

**Next: [Lesson 12, CDNs](12-cdns.md)**
