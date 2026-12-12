# Lesson 11: Real-time communication

> ← [Lesson 10, API design](10-api-design.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 12, CDNs](12-cdns.md) →

## Why it matters

Chat, live scores, notifications, collaborative editing and ride tracking all need the server to push data. The technique you choose changes your connection model, load balancing and scaling.

## The options

| Technique | How it works | Direction | Good for | Costs |
|---|---|---|---|---|
| Short polling | Client asks every N seconds | Client to server | Rare updates, simple systems | Wasted requests, delay up to N |
| Long polling | Server holds the request until data arrives or a timeout | Server to client (emulated) | Fallback when others aren't available | A held request per client, reconnect overhead |
| **Server-Sent Events (SSE)** | One long-lived HTTP response streaming events | Server to client only | Notifications, live feeds, progress, LLM token streaming | One-way; plain HTTP, auto-reconnect built in |
| **WebSockets** | Upgraded, full-duplex TCP connection | Both ways | Chat, multiplayer, collaborative editing | Stateful connections, harder load balancing and scaling |
| Webhooks | Server calls a URL you registered | Server to server | Integrations (payments, Git events) | Receiver must be reachable, needs retries and signature checks |

**Rule of thumb:** use SSE if the server only pushes, WebSockets if the client also sends frequently, webhooks between companies.

## Scaling persistent connections

The hard part is that the connection lives on one server, but the message may be produced anywhere:

```mermaid
flowchart LR
    U1["User A"] --- WS1["WS server 1"]
    U2["User B"] --- WS2["WS server 2"]
    P["Chat service"] --> PS["Pub/sub<br/>Redis or Kafka"]
    PS --> WS1
    PS --> WS2
    WS1 --> REG["Connection registry<br/>user → server"]
    WS2 --> REG
```

- Keep a **connection registry** (which user is connected to which server), usually in Redis with a TTL refreshed by heartbeats.
- Route messages through **pub/sub**: the producer publishes to a channel, and the server holding the user's connection delivers it.
- Each server can hold tens to hundreds of thousands of idle connections. Memory and file descriptors become the limit.
- On deploy, drain gracefully: stop accepting, close connections in batches, and let clients reconnect with **jittered backoff** so they don't stampede.
- Messages sent while a client is offline must be persisted and fetched on reconnect (the socket is a delivery optimisation, not the source of truth).

## In Spring Boot

SSE with Spring MVC:

```java
@RestController
class NotificationController {
    private final Map<String, SseEmitter> emitters = new ConcurrentHashMap<>();

    @GetMapping(path = "/api/v1/notifications/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    SseEmitter stream(Principal user) {
        SseEmitter emitter = new SseEmitter(Duration.ofMinutes(30).toMillis());
        emitters.put(user.getName(), emitter);
        emitter.onCompletion(() -> emitters.remove(user.getName()));
        emitter.onTimeout(() -> emitters.remove(user.getName()));
        return emitter;
    }

    // Called by a Redis/Kafka listener when a notification for this user arrives on this node
    void push(String userId, Notification n) throws IOException {
        SseEmitter emitter = emitters.get(userId);
        if (emitter != null) {
            emitter.send(SseEmitter.event().id(n.id()).name("notification").data(n));
        }
    }
}
```

The event `id` lets the browser send `Last-Event-ID` on reconnect, so the server can replay missed events.

## Defend it

> "Notifications only flow server to client, so SSE: it's plain HTTP, works through proxies, and reconnects automatically with Last-Event-ID for replay. For chat I'd use WebSockets, with a Redis registry mapping users to gateway servers and pub/sub to route messages. Messages are persisted first, so a client that was offline catches up on reconnect."

## Common mistakes

- WebSockets for one-way updates.
- Treating the socket as the source of truth (offline users lose messages).
- Forgetting the reconnect storm after a deploy or outage.
- Ignoring connection limits per server.

---

**Next: [Lesson 12, CDNs](12-cdns.md)**
