# Lesson 0: The senior system design interview

> [Course index](../README.md) · [Part 0: The Interview](./README.md) · [Lesson 1, Latency, throughput and percentiles](../part-1-foundations/01-latency-and-percentiles.md) →

## What you'll learn

- The seven-step framework, how long each step takes, and what "good" looks like at each one
- How to turn a vague prompt into prioritised functional and quantified non-functional requirements
- How interviewers actually score a senior candidate, and how that differs from mid-level
- How to choose and drive your own deep dives, handle pushback, and manage the clock
- A complete 45-minute walkthrough, minute by minute

---

## Why it matters

The same diagram can pass or fail. At senior level, interviewers aren't checking whether you know Redis exists. They're checking whether you can **take an ambiguous problem, drive it to a defensible design, and make trade-offs explicitly**, the way you would leading a design review at work.

Most failed senior interviews don't fail on knowledge. They fail on process:

- spending 15 minutes on requirements and never reaching the hard part
- designing a generic system instead of the one that was asked for
- waiting for the interviewer to say what to do next
- presenting choices without the trade-off, so the interviewer has to drag it out of you
- never mentioning failure, so the design only works on a sunny day

A framework fixes all of these. You spend your energy on the problem, not on wondering what comes next.

---

## The concept

### The framework

```mermaid
flowchart LR
    R["1. Requirements<br/>functional + non-functional"] --> E["2. Estimation<br/>only what changes the design"]
    E --> D["3. Core entities"]
    D --> A["4. API"]
    A --> H["5. High-level design<br/>satisfy the functional reqs"]
    H --> DD["6. Deep dives<br/>satisfy the non-functional reqs"]
    DD --> W["7. Wrap up<br/>bottlenecks, evolution"]
```

| Step | 45 min | 60 min | Output |
|---|---|---|---|
| Functional requirements | 3 | 4 | 3 to 5 prioritised capabilities, plus an explicit out-of-scope list |
| Non-functional requirements | 3 | 4 | Quantified targets, per operation |
| Estimation | 3 | 4 | QPS, read:write ratio, storage, bandwidth, and the decision each drives |
| Core entities | 2 | 2 | The handful of nouns and how they relate |
| API | 4 | 5 | The endpoints for the functional requirements |
| High-level design | 12 | 15 | A working system: every functional requirement has a path |
| Deep dives | 15 | 22 | The two or three hardest problems, solved properly |
| Wrap up | 3 | 4 | Bottlenecks, failure modes, what changes at 10x |

These are guides, not rules. Some interviewers skip estimation, some want to go deep on one component for 30 minutes. Adapt, but always know where you are.

### Step 1: Functional requirements

You're turning "design Instagram" into a small, concrete scope.

**Ask questions that change the design**, not questions for the sake of it:

| Good question | Why it matters |
|---|---|
| "Is this photos only, or video too?" | Video adds transcoding and adaptive streaming, a different system |
| "Is the feed chronological or ranked?" | Ranking adds a candidate-generation and scoring pipeline |
| "Do we need search?" | Adds an index and a CDC pipeline |
| "Can users edit or delete?" | Changes caching, invalidation and fan-out cleanup |
| "Is this global, or one region?" | Changes latency targets, CDN and multi-region |

Then **write them down as user capabilities** and prioritise:

```text
Core:
1. Users can upload a photo with a caption
2. Users can follow other users
3. Users can view a feed of photos from people they follow

Out of scope (say it out loud): comments, DMs, stories, search, ads
```

Three to five is enough. Saying what's out of scope is a senior signal: it shows you're managing time and scope deliberately.

### Step 2: Non-functional requirements

Use the checklist so you never forget one: **CADLRS**.

- **C**onsistency: strong or eventual, *per operation*
- **A**vailability: a target per critical path
- **D**urability: which data must never be lost
- **L**atency: p99 targets for the key reads and writes
- **R**ead/write ratio: read-heavy or write-heavy
- **S**cale: users, QPS, data volume, growth

Then the domain extras: security, privacy, compliance, cost, freshness, fairness.

**Bad versus good NFRs:**

| Weak | Strong |
|---|---|
| "Low latency" | "Feed loads in under 200 ms at p99" |
| "Highly available" | "Viewing the feed: 99.99%. Uploading: 99.9%" |
| "Eventually consistent" | "A new post can take a few seconds to reach followers, but the author sees it immediately" |
| "Scalable" | "100M DAU, read-heavy at roughly 100:1" |
| "Secure" | "Private accounts' photos are only visible to approved followers" |

Each strong NFR will later justify a specific component. That's the point.

### Step 3: Estimation

Only compute numbers that **change a decision**. Typical set:

- writes/s and reads/s, average and peak
- storage growth, split by where it lives (database versus object storage)
- bandwidth in and out
- sometimes cache size for the hot set

Then say the decision out loud: "1,500 writes/s at peak, so a single primary handles metadata. 150,000 reads/s, so the design is about caching and a CDN." Lesson 3 covers this in depth.

### Step 4: Core entities

List the nouns and their relationships. Not a full schema yet:

```text
User 1 ── N Photo        (a user posts many photos)
User N ── N User         (follows: modelled as a Follow table)
Photo: id, owner_id, caption, created_at, media keys, status
```

Fields come later, when they matter for a deep dive (e.g. the shard key).

### Step 5: API

Write the endpoints that serve the functional requirements. Senior details to include:

```text
POST /api/v1/photos              → 201 { photoId, uploadUrls }     (Idempotency-Key header)
POST /api/v1/users/{id}/follow   → 204
GET  /api/v1/feed?cursor=...     → 200 { items, nextCursor }
```

- The user comes from the auth token, never the body.
- Cursor pagination on lists.
- Idempotency keys on creates.
- Say whether a call is synchronous or returns 202 and processes asynchronously.

### Step 6: High-level design

**Walk through each functional requirement in turn** and draw the path it takes. Don't draw everything at once.

1. "Upload a photo": client → API → presigned URL → S3 → event → processing workers → metadata DB.
2. "Follow": client → API → follow service → follow table.
3. "View feed": client → feed service → feed cache → hydrate from post cache → CDN for images.

Keep it simple first. It's fine to have a single database at this stage; the deep dives will scale it. A common mistake is adding Kafka, sharding and multi-region before you've shown the basic flow works.

### Step 7: Deep dives

This is where senior interviews are decided. **Choose them yourself**, using your NFRs as the menu:

> "The interesting parts of this problem are the celebrity fan-out problem on the feed, and making uploads reliable over flaky mobile connections. I'd like to go deep on those two. Is there anything you'd rather I focus on?"

For each deep dive:
1. State the problem precisely, with a number if you can.
2. Give two or three options.
3. Compare them on the dimensions that matter here.
4. Pick one and say what it costs.
5. Say how it fails and how you'd detect it.

### Step 8: Wrap up

In the last few minutes, without being asked:
- the first bottleneck at 10x traffic, and what you'd do
- the most likely failure, and how the system degrades
- what you'd monitor
- what you deliberately left out

---

## How interviewers score you

Most companies use a rubric close to this:

| Dimension | What they look for |
|---|---|
| **Problem navigation** | Scoped the problem, asked the questions that matter, prioritised |
| **Solution design** | A working design that meets the requirements, built from appropriate components |
| **Technical depth** | Could go deep on the hard parts and explain mechanisms, not just names |
| **Trade-offs** | Stated alternatives and costs unprompted, and chose for stated reasons |
| **Communication** | Clear, structured, checked in at decision points, handled pushback well |

**What changes from mid-level to senior:**

| Mid-level | Senior |
|---|---|
| Follows the interviewer's lead | Drives the conversation, checks in at decision points |
| "We'll use Kafka" | "We need durable, ordered, replayable events per order, so a log, keyed by order ID" |
| Lists components | States what each component costs and how it fails |
| One design | A design for today, plus how it evolves at 10x and 100x |
| Happy path | Failure modes: node, AZ, region and dependency loss |
| Technology names | Mechanisms: why the technology behaves that way |
| Ignores operations | Mentions deploys, migrations, observability and cost |
| Adds everything | Removes what it can't justify |

---

## Worked example: a 45-minute run

**Prompt:** "Design a URL shortener."

| Minute | What you do | What you say |
|---|---|---|
| 0–3 | Functional requirements | "Create a short link, redirect, optional custom alias and expiry. Out of scope: user accounts and analytics dashboards, though I'll keep click events flowing for later." |
| 3–6 | NFRs | "Redirects p99 under 100 ms, 99.99% available, links never lost once created, codes must not be guessable, read-heavy around 100:1." |
| 6–9 | Estimates | "100M links a month is about 40 writes/s, so writes are trivial. 4,000 reads/s average, 20,000 peak: caching matters. 12 billion links over 10 years means 7 base62 characters." |
| 9–11 | Entities | "Link: code, long URL, owner, created_at, expires_at." |
| 11–15 | API | "POST /links returns 201 with the code. GET /{code} returns a 302." |
| 15–27 | HLD | Client → LB → stateless link service → Redis → Postgres. Key generation service. Walk create, then redirect. |
| 27–42 | Deep dives | (1) Key generation: hash vs random vs counter vs KGS, uniqueness, guessability. (2) Read path: 301 vs 302, caching, hot links, analytics off the hot path. |
| 42–45 | Wrap up | "At 10x, reads are still cached; the first pressure is Redis memory and hot keys. If Postgres storage grows past a few TB, shard by code. I'd alert on redirect p99 and cache hit ratio." |

---

## Handling pushback

Pushback isn't always a sign you're wrong. Often the interviewer is testing whether you can defend a choice or adapt it.

1. **Restate the concern** so you're answering the right question: "You're worried that Redis becomes a single point of failure?"
2. **Answer with the mechanism:** "Redis isn't the source of truth. If it's down, reads fall back to Postgres replicas, with load shedding to protect them."
3. **Concede when they're right**, and adjust: "Good point, at that write rate a single primary won't hold. Let me shard by user ID."
4. **Don't flip-flop.** If your choice was reasonable, explain the trade-off rather than abandoning it at the first question.

**"What if X fails?"** has a standard answer shape: what breaks, how the system detects it, how it degrades, and how it recovers.

---

## Communication techniques

- **Signpost:** "I'll do requirements, then a quick estimate, then the API, then design."
- **Think out loud:** the interviewer grades your reasoning, not only the diagram.
- **Check in at decisions, not constantly:** "I'm choosing a hybrid fan-out here. Does that direction work for you?"
- **Name trade-offs before being asked.**
- **Keep the diagram tidy:** label arrows with what flows (events, reads, writes). A messy board makes a good design look bad.
- **Time-box:** glance at the clock at the end of each step.

---

## Failure modes (of the interview itself)

| What happens | Why | Fix |
|---|---|---|
| Never reached deep dives | Too long on requirements or estimation | Time-box steps; skip estimation detail if numbers won't change a decision |
| Designed the wrong system | Didn't confirm scope | Read back the requirements and get a nod |
| Interviewer took over | Waited to be told what to do | Propose the deep dives yourself |
| "Seems shallow" feedback | Named technologies without mechanisms | For each key component, explain *how* it achieves the property you need |
| "Over-engineered" feedback | Added components the numbers didn't justify | Tie every box to a requirement or number |
| Lost on a follow-up | Didn't know the internals | Study [Part 6](../part-6-internals/README.md) |

---

## The follow-up ladder

Senior interviews go three levels down. Practise answering each level:

1. **"Why a cache?"** → Reads dominate 100:1, and the hot set is small, so a cache removes most database load.
2. **"How do you keep it consistent?"** → Cache-aside with delete-on-write after commit, plus a TTL as a safety net.
3. **"What about the race between delete and a concurrent read?"** → A reader can repopulate the old value between commit and delete. Either evict after commit and accept the short TTL window, or drive invalidation from CDC events, which follow commit order.
4. **"And if the cache cluster dies?"** → Fall back to replicas with load shedding and request coalescing, then warm the hottest keys first.

If you can go four levels on every box in your diagram, you're interviewing at senior level.

---

## Defend it

> "I'll start with functional requirements, then the non-functional ones per operation, because those drive the architecture. I'll only estimate the numbers that change a decision. Then I'll design the simplest system that meets the functional requirements and spend most of the time on the two or three parts that make this problem hard, including how they fail."

---

## Common mistakes

- **Jumping to boxes before requirements.** You end up designing a different problem.
- **Estimation theatre.** Ten minutes of maths whose results you never use.
- **Generic NFRs.** "Scalable, available, fast" says nothing.
- **Premature complexity.** Sharding, multi-region and microservices for 50 QPS.
- **Never stating trade-offs.** Every choice has a cost. Say it first.
- **Silence.** Think out loud.
- **Letting the interviewer pick every deep dive.** Propose them.
- **No failure discussion.** A senior design says how it breaks.

---

## Check yourself

<details>
<summary>1. You have 45 minutes. After requirements, the interviewer says "skip estimation". What do you do?</summary>

Skip the maths but state the one or two assumptions that drive the design, for example "reads dominate writes about 100 to 1, which pushes us towards caching and a CDN". An assumption you never state can't justify your choices later.
</details>

<details>
<summary>2. Why should NFRs be stated per operation?</summary>

Different operations need different guarantees. Seat reservation needs strong consistency, while browsing can be eventually consistent and cached. Stating them per operation means you only pay for expensive guarantees where stale or lost data causes harm.
</details>

<details>
<summary>3. What's the difference in purpose between the high-level design and the deep dives?</summary>

The high-level design proves the system works: every functional requirement has a path. The deep dives prove it works well: they address scale, latency, consistency and failure.
</details>

<details>
<summary>4. Twenty minutes in, the interviewer says "this won't scale". You think it will. What do you do?</summary>

Ask which part they're worried about, then answer with numbers and mechanisms ("at 1,500 writes/s one primary is fine; reads are cached"). If they have a point you missed, concede and adjust. Neither cave immediately nor argue without evidence.
</details>

<details>
<summary>5. You've finished the design with five minutes left. What should you cover?</summary>

The first bottleneck at 10x and the next scaling step, the most likely failure and how the system degrades, what you'd monitor, and what you deliberately left out.
</details>

---

## Recap

- Follow the framework: requirements, estimation, entities, API, high-level design, deep dives, wrap up. Time-box each step.
- Scope with questions that change the design, and say what's out of scope.
- Quantify NFRs per operation with CADLRS; each one should justify a component later.
- Build the simple working system first, then spend most of your time on the hard parts.
- Choose your own deep dives, compare options, state costs and failure modes.
- Be ready to go three or four levels deep on any box: that's what senior means.

---

**Next: [Lesson 1, Latency, throughput and percentiles](../part-1-foundations/01-latency-and-percentiles.md)**
