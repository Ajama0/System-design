# Lesson 18: Object storage

> ← [Lesson 17, Partitioning and sharding](17-partitioning-and-sharding.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 19, Queues and event streaming](19-queues-and-streaming.md) →

## Why it matters

Images, videos, documents, backups and large text belong in object storage, not the database. Getting the upload and download paths right keeps gigabytes per second away from your app servers.

## The concept

Object storage (S3, GCS, Azure Blob) stores immutable blobs by key, with:
- very high durability (S3 is designed for eleven nines) across multiple AZs
- effectively unlimited capacity, priced per GB-month plus requests and egress
- strong read-after-write consistency (S3, since 2020)
- no partial updates, no queries inside objects, slow listing

The database keeps **metadata** (owner, status, size, object key). The object store keeps **bytes**.

## Keeping bytes off your servers

**Uploads with presigned URLs:**

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Upload API
    participant DB as Metadata DB
    participant S3 as S3
    C->>API: POST /uploads (filename, size, type)
    API->>DB: insert row (status = PENDING)
    API-->>C: presigned PUT URL (expires in 15 min)
    C->>S3: PUT bytes directly
    S3-->>API: ObjectCreated event (via SQS/EventBridge)
    API->>DB: status = UPLOADED, trigger processing
```

- For large files or flaky mobile networks, use **multipart upload**: the file is split into parts (5 MB minimum except the last), each uploaded and retried independently, so a dropped connection resumes instead of restarting.
- Validate size and content type in the presigned request, and scan or process uploads asynchronously.

**Downloads:** public content via a CDN with the bucket as origin; private content via short-lived presigned GET URLs or CDN signed URLs.

## Lifecycle and cost

- Storage classes: Standard, Infrequent Access, Glacier tiers. Move old, rarely read objects down automatically with lifecycle rules.
- Lifecycle expiry runs asynchronously at day granularity, so enforce short expiries in your application.
- Watch out for per-request costs on millions of tiny objects, and minimum object sizes and durations in colder classes.

## In Spring Boot

Generating a presigned upload URL with the AWS SDK v2:

```java
@Service
class UploadService {
    private final S3Presigner presigner;

    UploadService(S3Presigner presigner) { this.presigner = presigner; }

    public URL presignUpload(String objectKey, String contentType, long contentLength) {
        PutObjectRequest put = PutObjectRequest.builder()
                .bucket("media-uploads")
                .key(objectKey)
                .contentType(contentType)
                .contentLength(contentLength)
                .build();

        PutObjectPresignRequest presign = PutObjectPresignRequest.builder()
                .signatureDuration(Duration.ofMinutes(15))
                .putObjectRequest(put)
                .build();

        return presigner.presignPutObject(presign).url();
    }
}
```

Because the content type and length are part of the signature, the client must upload exactly what it declared.

## Defend it

> "Image bytes never touch our app servers. The API creates a pending metadata row and returns a presigned multipart upload, so mobile clients resume after drops. An S3 event triggers async processing into thumbnail and feed sizes. Reads go through the CDN with the bucket as origin, and private images use short-lived signed URLs."

## Common mistakes

- Streaming uploads through the app servers.
- Storing multi-MB blobs in the database.
- Writing the object and the metadata row without handling partial failure (use a status flag and a cleanup job).
- Public buckets.

---

**Next: [Lesson 19, Queues and event streaming](19-queues-and-streaming.md)**
