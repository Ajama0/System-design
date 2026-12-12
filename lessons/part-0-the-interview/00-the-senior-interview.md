# Lesson 0: The senior system design interview

> [Course index](../README.md) · [Part 0: The Interview](./README.md) · [Lesson 1, Latency, throughput and percentiles](../part-1-foundations/01-latency-and-percentiles.md) →

## Why it matters

The same diagram can pass or fail. Interviewers at senior level are not checking whether you know that Redis exists. They are checking whether you can **drive an ambiguous problem to a defensible design**, make trade-offs explicitly, and anticipate failure. Knowing the framework means you spend your energy on the hard parts instead of wondering what to do next.

## The framework

```mermaid
flowchart LR
    R["1. Requirements<br/>functional + non-functional"] --> E["2. Estimation<br/>only what changes the design"]
    E --> D["3. Core entities"]
    D --> A["4. API"]
    A --> H["5. High-level design<br/>satisfy the functional reqs"]
    H --> DD["6. Deep dives<br/>satisfy the non-functional reqs"]
    DD --> W["7. Wrap up<br/>bottlenecks, evolution"]
```

A typical 45 to 60 minute split:

| Step | Time | What good looks like |
|---|---|---|
| Functional requirements | 3 to 5 min | 3 to 5 user-facing capabilities, prioritised. Explicitly park the rest ("out of scope: comments, search") |
| Non-functional requirements | 3 to 5 min | Specific, quantified, per operation: "feed reads p99 < 200 ms", not "low latency" |
| Estimation | 2 to 5 min | QPS (average and peak), read:write ratio, storage growth, bandwidth. Each number must lead to a decision |
| Core entities | 2 min | The handful of nouns: User, Paste, Booking. Not a full schema |
| API | 5 min | The endpoints for the functional requirements, with the user taken from the auth token |
| High-level design | 10 to 15 min | Boxes and arrows that satisfy each functional requirement, one by one |
| Deep dives | 10 to 15 min | The two or three hardest problems, chosen by you, tied back to the NFRs |

## The non-functional checklist (CADLRS)

Run through this every time so you never forget one:

- **C**onsistency: strong or eventual, *per operation*
- **A**vailability: a target (99.9%, 99.99%) per critical path
- **D**urability: which data must never be lost (RPO)
- **L**atency: p99 targets for the key reads and writes
- **R**ead/write ratio: read-heavy or write-heavy, which drives caching versus sharding
- **S**cale: users, QPS, data volume, growth

Then add the domain-specific ones: security and privacy, compliance (GDPR, PCI), cost, freshness ("viewable within 2 seconds").

## What makes an answer senior

| Mid-level | Senior |
|---|---|
| Follows the interviewer's lead | Drives the conversation and checks in at decision points |
| "We'll use Kafka" | "We need durable, ordered, replayable events per order, so a log like Kafka, keyed by order ID" |
| Lists components | States what each component costs and how it fails |
| One design | A design that works today, plus how it evolves at 10x and 100x |
| Happy path | Failure modes: what happens when this node, region or dependency dies |
| Technology names | Mechanisms: why the technology behaves the way it does |
| Ignores operations | Mentions deploys, migrations, observability and cost |

## Driving the deep dives

Pick the deep dives yourself. Use the NFRs as the menu: "The two things that make this hard are the hot-key problem on popular items and the exactly-once requirement on payments. I'd like to go deep on those, unless there's something you'd rather see."

## Defend it

> "I'll start with functional requirements, then the non-functional ones per operation, because those drive the architecture. I'll only estimate the numbers that change a decision. Then I'll design the simplest system that meets the functional requirements, and spend the rest of the time on the parts that make this problem hard."

## Common mistakes

- **Jumping to boxes before requirements.** You end up designing a different problem.
- **Estimation theatre.** Ten minutes of maths whose results you never use.
- **Generic NFRs.** "Scalable, available, fast" says nothing. Quantify, and say per operation.
- **Premature complexity.** Sharding, multi-region and microservices for 50 QPS. Seniors scale *when the numbers say so*.
- **Never stating trade-offs.** Every choice has a cost. Say it before the interviewer does.
- **Silence.** Think out loud. The interviewer grades your reasoning, not only your diagram.

## Check yourself

<details>
<summary>1. You have 45 minutes. After requirements, the interviewer says "skip estimation". What do you do?</summary>

Skip the formal maths but still state the one or two assumptions that drive the design, for example "I'll assume reads dominate writes about 100 to 1, which pushes us towards caching and a CDN". Assumptions you never state cannot justify your choices later.
</details>

<details>
<summary>2. Why should the NFRs be stated per operation?</summary>

Because different operations in the same system need different guarantees. Seat reservation needs strong consistency, while browsing events can be eventually consistent and served from a cache. Stating them per operation lets you use expensive guarantees only where stale or lost data causes real harm.
</details>

<details>
<summary>3. What is the purpose of the high-level design step versus the deep dives?</summary>

The high-level design proves the system *works*: every functional requirement has a path through the boxes. The deep dives prove it works *well*: they address the non-functional requirements (scale, latency, consistency, failure).
</details>

---

**Next: [Lesson 1, Latency, throughput and percentiles](../part-1-foundations/01-latency-and-percentiles.md)**
