# Lesson 18: Object storage

> ← [Lesson 17, Partitioning and sharding](17-partitioning-and-sharding.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 19, Queues and event streaming](19-queues-and-streaming.md) →

## What you'll learn

- What object storage is, its consistency and durability model, and its limits
- How to split data between a metadata database and an object store
- Upload paths: presigned URLs, multipart and resumable uploads, and how to keep the two stores consistent
- Download paths: CDN, signed URLs, range requests
- Lifecycle, cost and security, including the classic misconfigurations

---

## Why it matters

Images, videos, documents, backups, logs, exports and large text belong in object storage, not in a database. It's cheaper per GB by several times, durable by design, and scales without you thinking about capacity. But the real senior signal is the **data path**: at gigabytes per second, the bytes must never flow through your application servers. Clients upload directly to the store and download through a CDN, and your servers only handle metadata and permissions.

---

## The concept

### The model

Object storage (Amazon S3, Google Cloud Storage, Azure Blob Storage, MinIO) stores **objects** (bytes plus metadata) by **key** inside **buckets**:

```text
s3://media-prod/photos/2026/12/01/7f3a9c.jpg
     bucket     key
```

Properties:
- **Durability:** S3 is designed for eleven nines (99.999999999%) per object per year, storing copies across multiple AZs.
- **Consistency:** S3 provides strong read-after-write consistency for PUTs and DELETEs (since December 2020), including listings. The old "eventually consistent S3" advice is outdated.
- **Immutable objects:** you replace an object, you don't edit part of it.
- **Flat namespace:** "folders" are just key prefixes.
- **No queries:** you can't search inside objects or filter by attributes efficiently. Listing is slow and paginated.
- **Throughput:** scales per key prefix (thousands of requests per second per prefix, partitions added automatically).
- **Latency:** first byte in tens of milliseconds, much slower than a cache or database.
- **Pricing:** per GB-month stored, per request (PUT and GET are billed), and per GB transferred out.

### Metadata in the database, bytes in the store

| In the database | In object storage |
|---|---|
| ID, owner, status, created_at | The bytes |
| Object key(s) per version (original, thumbnail, ...) | Content type, cache headers (object metadata) |
| Size, checksum, dimensions, duration | |
| Visibility and permissions | |

The database is the **index**: every query ("this user's photos", "pending uploads older than an hour") runs against it, never against bucket listings.

### Why not the database?

- Storage costs several times more per GB, multiplied by every replica, standby and backup.
- Every byte passes through the WAL and replication, increasing lag.
- Backups and restores grow with the blobs, worsening RTO.
- Large values evict hot rows from the buffer cache.
- Streaming megabytes holds database connections for longer.

Small values (a few KB) are fine inline. A common hybrid is: inline below a threshold (say 64 KB), object store above it.

### The upload path

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Upload API
    participant DB as Metadata DB
    participant S3 as Object store
    participant Q as Queue
    participant W as Processor
    C->>API: POST /uploads {size, type, checksum}
    API->>DB: insert (status = PENDING, key)
    API-->>C: presigned URL(s), expiring
    C->>S3: PUT bytes directly (or multipart parts)
    S3->>Q: ObjectCreated event
    Q->>W: process (validate, scan, resize)
    W->>DB: status = READY (+ derived keys)
```

**Presigned URLs:** your server signs a URL with its credentials for one specific operation (PUT this key, with this content type and size, for 15 minutes). The client uses it without AWS credentials. The bucket stays private.

**Multipart upload** for large files and unreliable networks:
1. The server starts a multipart upload and returns presigned URLs for each part (minimum part size 5 MB, except the last; up to 10,000 parts).
2. The client uploads parts in parallel, retrying failed parts individually.
3. The client (or server) calls "complete" with the list of part ETags.
4. A dropped connection resumes from the next missing part instead of restarting. On mobile networks that's the difference between "works" and "never finishes".
5. Lifecycle rules abort incomplete multipart uploads after N days (otherwise you pay for orphaned parts).

**Validation:** constrain content type and size in the signature; verify the actual content asynchronously (magic bytes, malware scan, image decoding) before marking it ready; never trust the client's file name or MIME type.

### Keeping the database and the store consistent

The two can't be committed atomically. The standard pattern is a **status flag**:

1. Insert the metadata row as `PENDING` (this also reserves the ID and key).
2. The client uploads to the store.
3. The store's event (or a verified "complete" call) sets the row to `UPLOADED`/`READY`.
4. Readers only show `READY` rows.
5. A cleanup job deletes `PENDING` rows older than a threshold, and their objects if any.

This makes orphans easy to find with an indexed query (`status = 'PENDING' AND created_at < now() - interval '1 day'`), instead of listing the whole bucket.

Deletion goes the other way: mark the row `DELETED`, then delete the object asynchronously (via an outbox for reliability), and let readers ignore deleted rows immediately.

### The download path

- **Public content:** a CDN with the bucket as origin. Lock the bucket so only the CDN can read it (CloudFront Origin Access Control). Use **immutable, versioned keys** so you can cache for a year and never invalidate.
- **Private content:** your API checks permissions, then returns a short-lived **presigned GET URL** (or a CDN signed URL/cookie, which gives access control and edge caching together). The client downloads directly.
- **Range requests:** clients can fetch byte ranges, which video players and resumable downloads use.
- **Image resizing:** either precompute sizes on upload, or resize on demand at the edge and cache the results.

### Lifecycle and cost

| Storage class (S3 names) | Use | Trade-off |
|---|---|---|
| Standard | Hot data | Highest storage price, no retrieval fee |
| Intelligent-Tiering | Unknown or changing access | Small monitoring fee; moves objects automatically |
| Standard-IA / One Zone-IA | Infrequently read | Cheaper storage, retrieval fee, minimum size and duration |
| Glacier tiers | Archives | Very cheap storage; retrieval takes minutes to hours and costs more |

**Lifecycle rules** move objects between classes and expire them by age. Expiry is asynchronous and day-granular, so short expiries ("delete in 10 minutes") must be enforced in your application.

Cost watch-outs:
- **Egress** to the internet is often the biggest bill; CDN traffic from the origin is cheaper or free.
- **Request costs** on millions of tiny objects (combine them or keep tiny values in a database).
- **Minimum object size and duration** charges in colder classes.
- **Versioning** keeps old versions until a lifecycle rule removes them.

### Security

- **Block public access** at the account and bucket level; serve public content via a CDN.
- **Least-privilege IAM:** the upload service can only PUT to its prefix; processors can read uploads and write derived versions.
- **Encryption at rest** (default SSE, or KMS keys for audit and control).
- **Versioning and Object Lock** for protection against accidental and malicious deletion (ransomware).
- **Short presigned URL lifetimes**, and never log full presigned URLs.
- **Validate uploads**: size limits, content checks, malware scanning, and serve user content from a separate domain to avoid script injection on your main domain.

---

## Worked example: document upload for a B2B app

**Requirements:** files up to 2 GB, unreliable corporate VPNs, private to the tenant, virus-scanned before anyone can download.

1. `POST /api/v1/documents` with name, size, type: creates a row `PENDING_UPLOAD` with key `tenants/{tenantId}/docs/{docId}`, starts a multipart upload, returns part URLs (expiring in 1 hour).
2. The browser uploads 16 MB parts in parallel, retrying failed parts; on reconnect it asks the server which parts are complete (`ListParts`) and resumes.
3. On complete, S3 emits an event to SQS; a scanner downloads, scans, and sets `READY` or `QUARANTINED`.
4. `GET /api/v1/documents/{id}/download`: checks tenant membership and status `READY`, then returns a 5-minute presigned GET URL with `Content-Disposition: attachment`.
5. Lifecycle: abort incomplete multipart uploads after 2 days; move documents to Infrequent Access after 90 days.
6. Cleanup job deletes `PENDING_UPLOAD` rows older than a day.

---

## Trade-offs

| Gain | Cost |
|---|---|
| Cheap, durable, effectively unlimited | Higher latency than a cache or database |
| Bytes bypass app servers | Two stores to keep consistent |
| Lifecycle tiering | Retrieval fees and delays for cold tiers |
| CDN-friendly | Egress and request costs |
| Strong read-after-write consistency | No partial updates, no queries |

---

## In Spring Boot

**Presigned multipart upload:**

```java
@Service
class DocumentUploadService {
    private final S3Client s3;
    private final S3Presigner presigner;
    private static final String BUCKET = "docs-prod";

    DocumentUploadService(S3Client s3, S3Presigner presigner) {
        this.s3 = s3;
        this.presigner = presigner;
    }

    public UploadSession start(String key, String contentType, int partCount) {
        String uploadId = s3.createMultipartUpload(b -> b.bucket(BUCKET).key(key).contentType(contentType))
                .uploadId();

        List<URL> partUrls = IntStream.rangeClosed(1, partCount)
                .mapToObj(partNumber -> presigner.presignUploadPart(p -> p
                        .signatureDuration(Duration.ofHours(1))
                        .uploadPartRequest(u -> u.bucket(BUCKET).key(key)
                                .uploadId(uploadId).partNumber(partNumber))).url())
                .toList();

        return new UploadSession(uploadId, partUrls);
    }

    public void complete(String key, String uploadId, List<CompletedPart> parts) {
        s3.completeMultipartUpload(b -> b.bucket(BUCKET).key(key).uploadId(uploadId)
                .multipartUpload(m -> m.parts(parts)));
    }
}
```

**Presigned download after an authorisation check:**

```java
@GetMapping("/api/v1/documents/{id}/download")
ResponseEntity<Void> download(@PathVariable UUID id, Principal user) {
    Document doc = documents.findReadyForTenantMember(id, user.getName());   // 404 if not allowed or not READY
    URL url = presigner.presignGetObject(p -> p
            .signatureDuration(Duration.ofMinutes(5))
            .getObjectRequest(g -> g.bucket("docs-prod").key(doc.key())
                    .responseContentDisposition("attachment; filename=\"" + doc.safeFileName() + "\""))).url();
    return ResponseEntity.status(HttpStatus.FOUND).location(URI.create(url.toString())).build();
}
```

---

## Failure modes

| Failure | Cause | Mitigation |
|---|---|---|
| Upload never completes on mobile | Single PUT restarts on every drop | Multipart with per-part retry and resume |
| Rows pointing at missing objects | Row marked ready before upload finished | Status flag driven by the store's event |
| Orphaned objects and parts | Abandoned uploads | Cleanup job on pending rows; abort-incomplete lifecycle rule |
| Data leak | Public bucket, long-lived presigned URLs | Block public access, short expiries, CDN with origin access control |
| Huge bill | Egress without CDN, millions of tiny objects, forgotten versions | CDN, batching small values, lifecycle rules |
| Malware served to users | No content validation | Scan before READY; separate download domain |
| Throttling (503 Slow Down) | Extreme request rate on one prefix | Spread keys across prefixes; CDN in front |

---

## At scale: what changes

- Petabytes per year make storage classes and lifecycle policy the dominant cost lever.
- Event-driven processing pipelines (resize, transcode, scan) become their own scaled systems with queues and DLQs.
- Cross-region replication for disaster recovery and data residency, often per prefix or per tenant.
- Deduplication by content hash for identical uploads, if privacy allows.

---

## The follow-up ladder

1. **"Where do the photos go?"** → S3; the database only stores metadata and keys.
2. **"How do bytes get there?"** → Presigned multipart uploads straight from the client, so our servers never handle the bytes.
3. **"What if the database says ready but the object isn't there?"** → It can't: the row only becomes ready from the store's ObjectCreated event; until then it's pending and invisible.
4. **"How do you clean up abandoned uploads?"** → An indexed query for old pending rows, deleting their objects, plus a lifecycle rule that aborts incomplete multipart uploads.

---

## Defend it

> "Bytes never touch our app servers. The API creates a pending metadata row and returns presigned multipart URLs, so clients upload straight to S3 and resume after drops. S3's completion event drives validation and processing, and only then is the row marked ready, so the database and the bucket can't disagree in a way users see. Public content is served through the CDN with origin access control and immutable keys; private content gets five-minute signed URLs after an authorisation check. Lifecycle rules tier old originals down and clean up incomplete uploads."

---

## Common mistakes

- Streaming uploads through the application.
- Storing multi-MB blobs in the database.
- Using bucket listings as a query mechanism.
- Marking metadata ready before the object exists.
- Public buckets and long-lived presigned URLs.
- Forgetting egress cost and lifecycle rules.

---

## Check yourself

<details>
<summary>1. Why use the database, not S3 listings, to find "this user's pending uploads"?</summary>

Listings are slow, paginated and can't filter by attributes. The metadata database is the index: an indexed query answers it instantly.
</details>

<details>
<summary>2. A 1.5 GB video upload keeps failing on mobile at around 70%. What do you change?</summary>

Use multipart upload: parts are uploaded and retried independently, and the client resumes from the missing parts instead of restarting.
</details>

<details>
<summary>3. How do you serve private files without sending the bytes through your servers?</summary>

Check permissions in the API, then return a short-lived presigned GET URL (or CDN signed URL) and let the client download directly.
</details>

<details>
<summary>4. Is it safe to read an object immediately after uploading it to S3?</summary>

Yes. S3 provides strong read-after-write consistency for new objects, overwrites and deletes. Staleness in your system would come from caches or CDNs, not from S3.
</details>

<details>
<summary>5. You need pastes to expire after 10 minutes. Can S3 lifecycle rules do it?</summary>

No. Lifecycle rules work at day granularity and run asynchronously. Enforce expiry in the application (check `expires_at` on read) and delete in the background.
</details>

---

## Recap

- Object storage: cheap, durable, strongly consistent, immutable, no queries, tens of ms latency.
- Metadata in the database (the index), bytes in the store.
- Upload directly with presigned (multipart) URLs; download via CDN or signed URLs.
- Keep the two stores consistent with a status flag driven by store events, plus cleanup.
- Control cost with CDNs, lifecycle tiering and sensible object sizes; lock down access.

---

**Next: [Lesson 19, Queues and event streaming](19-queues-and-streaming.md)**
