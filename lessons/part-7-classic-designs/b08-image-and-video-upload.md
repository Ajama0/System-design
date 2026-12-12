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

## Data model

```sql
CREATE TABLE media (
    media_id     bigint PRIMARY KEY,           -- Snowflake, embeds logical shard
    owner_id     bigint NOT NULL,
    type         text NOT NULL,                -- IMAGE, VIDEO
    status       text NOT NULL,                -- UPLOADING, UPLOADED, PROCESSING, READY, FAILED, DELETED
    original_key text NOT NULL,                -- s3://media-originals/{owner}/{media_id}
    content_type text,
    size_bytes   bigint,
    checksum     text,
    width        int, height int, duration_ms int,
    created_at   timestamptz DEFAULT now()
);
CREATE INDEX idx_media_owner ON media (owner_id, created_at DESC);
CREATE INDEX idx_media_stale_uploads ON media (created_at) WHERE status = 'UPLOADING';

CREATE TABLE media_variants (
    media_id   bigint,
    variant    text,                           -- thumb_150, feed_1080, full, hls_720p ...
    object_key text,
    status     text,                           -- PENDING, READY, FAILED
    bytes      bigint,
    PRIMARY KEY (media_id, variant)
);
```

## Processing pipeline

```mermaid
flowchart LR
    S3["S3 ObjectCreated"] --> Q["SQS / Kafka<br/>(key = media_id)"]
    Q --> V["Validate + scan<br/>(magic bytes, malware, dimensions)"]
    V --> I["Image workers<br/>resize, strip EXIF, WebP/AVIF"]
    V --> T["Video workers<br/>transcode to HLS ladder"]
    I --> OUT["S3 derived/{media_id}/{variant}"]
    T --> OUT
    OUT --> DB["Update variant status"]
    DB --> N["Notify client (push / SSE)"]
```

- Each variant is produced idempotently (deterministic output keys), so duplicate events or retries just overwrite the same object.
- Video transcoding is split into segments processed in parallel, then stitched into an HLS/DASH manifest.
- Strip EXIF metadata (GPS location) from public images for privacy.

## Failure scenarios

| Scenario | Impact | Handling |
|---|---|---|
| Upload drops at 80% | Wasted bandwidth | Multipart: resume missing parts |
| Upload abandoned | Orphaned parts/rows | Abort-incomplete lifecycle rule; cleanup of stale UPLOADING rows |
| Malicious file | Security risk | Validate and scan before READY; serve from a separate domain |
| Transcoder backlog | Videos slow to appear | Autoscale on queue depth; serve the original or low-res first |
| Worker crashes mid-job | Job redelivered | Idempotent outputs; visibility timeout; DLQ after N attempts |
| Viral image | Hot object | CDN cache; immutable keys |

## Scaling to 10×

- Uploads scale with S3; processing scales with workers (spot instances suit batch transcoding).
- Storage tiering becomes the main cost lever; consider not keeping every rendition hot.
- Regional upload endpoints (S3 Transfer Acceleration or regional buckets) for global users.

## Interviewer follow-ups

1. **"What never touches your app servers?"** → The bytes: uploads go straight to S3 via presigned multipart URLs, downloads come from the CDN.
2. **"How is the photo viewable within two seconds?"** → The row becomes viewable as soon as any usable version exists (the original or the first variant); other sizes follow.
3. **"How do you avoid processing an image twice?"** → Deterministic output keys make processing idempotent; duplicates simply overwrite.
4. **"How do you protect user privacy in photos?"** → Strip EXIF location data in processing, and keep private media behind signed URLs.

---

## Defend it

> "The API only creates a metadata row and returns presigned multipart URLs, so clients upload straight to S3 and resume after drops. S3 events trigger idempotent workers that build each size, with a status per version, so the photo is viewable from the first ready version within a second or two. Everything is served from the CDN with immutable keys, and originals tier down to cheaper storage over time."

---

## Check yourself

<details>
<summary>1. Why produce variants with deterministic object keys?</summary>

Retries and duplicate events write the same keys, so reprocessing is harmless (idempotent) and no orphaned copies accumulate.
</details>

<details>
<summary>2. Why serve user-uploaded content from a separate domain?</summary>

So malicious files (e.g. HTML or SVG with scripts) can't run in the context of your main site's cookies and origin.
</details>

<details>
<summary>3. How does adaptive bitrate streaming help video playback?</summary>

Video is split into short segments at several bitrates; the player switches bitrate per segment based on network conditions, avoiding stalls on slow connections while using quality when bandwidth allows.
</details>

---

## Recap

- Presigned multipart uploads straight to S3; metadata rows track status per version.
- Event-driven, idempotent processing with validation, scanning and privacy stripping.
- Progressive availability: viewable from the first ready version.
- CDN delivery with immutable keys; tiered storage for cost.

---

**Next: [B9, Search autocomplete](b09-autocomplete.md)**
