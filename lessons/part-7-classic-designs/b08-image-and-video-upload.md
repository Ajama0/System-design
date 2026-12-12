# B8: Image and video upload and delivery

> ← [B7, Payment system](b07-payments.md) · [Course index](../README.md) · [Part 7: Classic Designs](./README.md) · [B9, Search autocomplete](b09-autocomplete.md) →

## Requirements

- **Functional:** upload images and videos from web and mobile; serve them in several sizes or bitrates; viewable within a couple of seconds of upload even if not all versions are ready.
- **Non-functional:** uploads survive flaky mobile connections; fast delivery worldwide (p99 ~100 to 200 ms on CDN hits); acknowledged uploads never lost; very read-heavy; bytes never pass through app servers.

## Estimates

From [Lesson 3](../part-1-foundations/03-estimation.md): 50M uploads/day, ~1,500 writes/s at peak, ~150,000 reads/s at peak, ~100 TB/day of originals, ~10 GB/s egress.

## High-level design

```mermaid
flowchart LR
    C["Client"] -->|"1. request upload"| API["Upload API"]
    API --> DB[("Metadata DB<br/>status per version")]
    API -->|"2. presigned multipart URLs"| C
    C -->|"3. upload parts directly"| S3O["S3: originals"]
    S3O -->|"4. ObjectCreated event"| Q["Queue"]
    Q --> W["Processing workers<br/>resize / transcode"]
    W --> S3D["S3: derived versions"]
    W --> DB
    V["Viewer"] --> CDN["CDN"]
    CDN --> S3D
    CDN --> S3O
```

## Deep dive 1: the upload path (what never touches app servers)

- The app servers handle **metadata and authorisation only**. The bytes go client → S3 directly via presigned **multipart** upload URLs; each part retries independently, so a dropped mobile connection resumes rather than restarting.
- The metadata row starts as `UPLOADING`. S3's completion event (or a client "complete" call that the server verifies) moves it to `UPLOADED`.
- Content type and size are constrained in the presigned request; content is validated and scanned asynchronously.

## Deep dive 2: processing and progressive availability

- Workers consume upload events and generate thumbnail, feed and full sizes (or HLS/DASH renditions at several bitrates for video). Each version has its own status.
- The photo is viewable as soon as **any** usable version exists, which can be the original (served through the CDN, resized at the edge if available) while the others are produced. Clients pick the best version marked ready.
- Processing is idempotent (output keys are deterministic), so retries and duplicate events are safe. Failed jobs retry, then go to a DLQ.

## Deep dive 3: delivery and cost

- Versioned, immutable object keys allow year-long CDN caching with no invalidation.
- Video: segmented adaptive streaming so players switch bitrate with network conditions.
- Originals tier down to infrequent-access and archive storage via lifecycle rules; hot derived versions stay in standard storage.
- The uploader sees their upload immediately (read-your-writes on their own metadata); other users see it when it propagates.

## Defend it

> "The API only creates a metadata row and returns presigned multipart URLs, so clients upload straight to S3 and resume after drops. S3 events trigger idempotent workers that build each size, with a status per version, so the photo is viewable from the first ready version within a second or two. Everything is served from the CDN with immutable keys, and originals tier down to cheaper storage over time."

---

**Next: [B9, Search autocomplete](b09-autocomplete.md)**
