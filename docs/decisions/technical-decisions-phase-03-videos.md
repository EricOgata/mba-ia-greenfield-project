---
scope_type: phase
related_phases: [3]
status: decided
date: 2026-12-30
scope_description: "Video upload (direct presigned multipart to object storage), storage layout, processing queue/worker with FFmpeg/ffprobe, thumbnail generation, streaming/download, status lifecycle, public video identity, and the API/authorization/error contracts for Phase 03."
---

# Technical Decisions — Phase 03: Upload e Processamento de Vídeos

_Subprojects in scope:_

- `nestjs-project/` — backend API, standalone video worker, Docker Compose additions (MinIO, Redis, `video-worker`), video entity/migration, storage module, BullMQ queue, FFmpeg/ffprobe processing, and tests.
- `next-frontend/` — Frontend deferred: video upload/playback UI is out of scope for Phase 03 (backend challenge). No frontend-only TD; cross-layer contracts (TD-02 upload handshake, TD-12 error catalog) document the impact on the future client.

> As escolhas abaixo estão alinhadas com as "Decisões fechadas" do `docs/phases/phase-03-videos/action-plan.md`. Cada TD registra as alternativas consideradas, os trade-offs e a justificativa da escolha.

---

## TD-01: Queue Technology

**Scope:** Backend

**Capability:** Serviço de processamento em segundo plano (filas)

**Context:** Phase 03 needs an asynchronous queue between the API (job producer, triggered after upload completion) and a separate video worker. The project plan leaves the queue technology as TBD. The backend is NestJS 11/TypeScript running in Docker Compose, and the new infrastructure must run locally with the rest of the stack.

**Options:**

### Option A: BullMQ + Redis
- Node.js/TypeScript job queue backed by Redis. Provides `Queue` (producer), `Worker` (consumer), built-in `attempts`/`backoff` retry policies, delayed jobs, job deduplication (`jobId`/`deduplication`), stalled-job recovery, and job events. Official NestJS integration via `@nestjs/bullmq` (`BullModule`, `@Processor`, `WorkerHost`).
- **Pros:** Native TypeScript/Node ecosystem, no extra language runtime. Retry, exponential backoff, deduplication and stalled-job handling are built into the library. Redis is lightweight to run in Compose and can be reused later for caching/rate limiting. Rich Context7/official documentation; `@nestjs/bullmq` aligns with NestJS DI/module patterns. Fits the exact workload: one job per uploaded video, low-to-moderate sustained throughput, CPU-heavy processing.
- **Cons:** Redis is another infrastructure dependency to operate (persistence/healthcheck). BullMQ is Node-centric (not shareable with non-Node services). Redis durability depends on configuration (AOF/RDB); acceptable because the DB remains the source of truth for video status.

### Option B: RabbitMQ (AMQP)
- Broker with exchanges/queues and AMQP client (`amqplib` or `@nestjs/microservices`). Strong routing, acknowledgements and redelivery.
- **Pros:** Mature messaging broker, language-agnostic, powerful routing/ack semantics. Good if many services in different languages need pub/sub.
- **Cons:** Heavier to run and operate in Compose; retry/backoff, delayed jobs and deduplication require manual wiring (DLX, TTL queues, manual ack handling). More boilerplate for a single job type and single worker process. No benefit for this project's Node-only backend.

### Option C: AWS SQS (or SQS-compatible local emulator)
- Managed queue (SQS) used via AWS SDK; local development requires LocalStack/ElasticMQ.
- **Pros:** Fully managed in production, scales automatically, decouples queue infrastructure from application ops.
- **Cons:** Local development needs an extra emulator container and still differs from AWS behavior. No native exponential backoff/delay beyond visibility timeout and max 15-minute visibility; retries/DLQ need manual configuration. Lock-in to AWS and less convenient local testing than BullMQ. Overkill for local/dockerized coursework phase.

**Recommendation:** **Option A (BullMQ + Redis)** — Best fit for a NestJS/TypeScript backend with one job type: retries, backoff, deduplication and stalled-job recovery are built in, Redis is trivial to add to Compose, and `@nestjs/bullmq` provides the official NestJS integration without extra broker machinery. RabbitMQ adds operational/routing complexity with no required benefit; SQS hurts local Docker development with an emulator.

**Decision:** A (BullMQ + Redis)

---

## TD-02: Upload Strategy for 10GB Files

**Scope:** Cross-layer

**Capability:** Transversal — covers: "Upload de vídeos com suporte a arquivos de até 10GB sem impacto na performance", "Pré-cadastro automático do vídeo como rascunho ao iniciar o upload"

**Context:** A 10 GB upload cannot pass through the NestJS API process (memory, bandwidth, request timeout, connection duration) and cannot be a single presigned `PutObject`: Amazon S3 (and MinIO's S3 compatibility) limits a single `PUT` to **5 GB** (AWS docs: "With a single PUT operation, you can upload a single object up to 5 GB in size"). S3 multipart upload supports objects up to 48.8 TiB with up to **10,000 parts**, each part **5 MiB to 5 GiB** (except the last part), and each `UploadPart` can be pre-signed with a short-lived URL so the browser talks directly to MinIO. The API already needs to pre-register the video as `DRAFT` when the upload starts. This is a cross-layer contract: the handshake and JSON payloads constrain both the future Next.js client and the NestJS API (frontend UI is out of scope for Phase 03, but the client contract is fixed here).

**Options:**

### Option A: Direct presigned multipart upload to MinIO (chosen)
- `POST /videos` creates the `DRAFT` video and starts `CreateMultipartUpload` on MinIO (server side, internal endpoint). `POST /videos/:publicId/upload/parts` returns presigned `UploadPart` URLs (signed against `S3_PUBLIC_ENDPOINT`), the client `PUT`s each part directly to MinIO and collects each part's `ETag` response header. `POST /videos/:publicId/upload/complete` sends `{ partNumber, etag }[]`; the API calls `CompleteMultipartUpload` (parts ascending) and enqueues processing. `POST /videos/:publicId/upload/abort` calls `AbortMultipartUpload` and discards the draft. Each part can be retried/re-uploaded independently (the presigned URL can be requested again), so a dropped connection does not restart the 10 GB transfer.
- **Pros:** API never touches video bytes — only a few small JSON calls per upload. Direct browser-to-storage throughput; parallel parts; retry per part; works identically against MinIO locally and S3 in production. 100 MiB parts give **103 parts for 10 GiB** (102 full + 1 partial), far below the 10,000-part cap (max object 10,000 × 100 MiB ≈ 976 GiB). Part size configurable (`S3_PART_SIZE_BYTES`), so tests can use 5 MiB while the default stays 100 MiB.
- **Cons:** More moving parts in the upload handshake (init → sign parts → upload parts → complete/abort) and more API endpoints. Requires a public MinIO endpoint distinct from the internal one (TD-04) and correct CORS setup. Client must send part ETags and handle part failures/retries.

### Option B: Single presigned `PutObject` URL
- API returns one presigned PUT URL for the whole file; the browser uploads in one request.
- **Pros:** Simplest handshake (one URL, one PUT), no part bookkeeping/ETags.
- **Cons:** **Fails the 10 GB requirement**: S3/MinIO single `PUT` is capped at 5 GB. Even below 5 GB, there is no resumability: a dropped connection restarts the entire upload, which is unacceptable for large videos.

### Option C: Proxy upload through the API (streaming/multipart backend)
- Browser uploads to the NestJS API, which streams the body to MinIO.
- **Pros:** Storage stays private behind the API; single client contract; no CORS on storage.
- **Cons:** API pods/containers carry all upload bandwidth and long-lived connections; memory/backpressure and timeouts become API concerns; scaling uploads scales the API; directly contradicts "sem impacto na performance" and "sem travar a API". Rejected by the phase rules.

### Option D: Resumable upload protocol (tus / custom chunked API)
- Use `tusd` or implement a tus-like resumable upload protocol through the API.
- **Pros:** Standard resumable protocol, strong client libraries, resumable across sessions.
- **Cons:** Requires running/operating a separate tus server or building a chunk-storage layer; storage still needs the file copied/assembled into MinIO; extra protocol complexity and a new service for a capability S3 multipart already provides natively.

**Recommendation:** **Option A (presigned multipart directly to MinIO)** — It is the only option that satisfies the 10 GB limit, keeps the API out of the data path, supports per-part retry, and uses the S3 API already present in the stack (MinIO locally, S3 in production). Part size default 100 MiB (~103 parts for 10 GiB), configurable to 5 MiB for tests; presigned URLs default TTL 900 s (15 min, `getSignedUrl` default; SigV4 max 7 days) and can be re-issued per part.

**Decision:** A (Direct presigned multipart upload to MinIO)

**Derived parameters:**
- Max upload size: **10 GiB** (`10 * 1024^3` bytes), rejected before upload if declared size exceeds it.
- Default part size: **100 MiB** (`104,857,600` bytes); configurable via `S3_PART_SIZE_BYTES` (tests use 5 MiB, the S3 minimum non-last part size).
- Part count computed from declared size, capped at 10,000 (validation error if exceeded with configured part size).
- Presigned part URL TTL: **900 s** default, configurable via `S3_PRESIGN_EXPIRES_SECONDS`.
- `CompleteMultipartUpload` requires the full parts list in ascending `PartNumber` order with the `ETag` returned by each `UploadPart`; S3 returns `InvalidPart`, `InvalidPartOrder`, `EntityTooSmall` or `NoSuchUpload` on mismatch (mapped to domain errors, TD-12).

---

## TD-03: Storage Buckets and Key Organization

**Scope:** Backend

**Capability:** Serviço de armazenamento de arquivos (vídeos e thumbnails)

**Context:** MinIO is the local S3-compatible object storage (production swaps to S3 without code changes). We need to decide bucket granularity and object key naming for original videos and generated thumbnails. The bucket must stay **private** because access control (anonymous only for `READY` videos) is enforced by the API proxy (TD-09/TD-11), not by bucket policies.

**Options:**

### Option A: Single private bucket with prefixes and DB-stored keys (chosen)
- One bucket `S3_BUCKET` (default `streamtube`), auto-created idempotently by the storage module on bootstrap (`HeadBucket` → `CreateBucket` when missing). Keys:
  - Original video: `videos/{publicId}/source`
  - Generated thumbnail: `thumbnails/{publicId}.jpg`
- The database stores the exact `storage_key` and `thumbnail_key` columns, so the API/worker read keys from DB rather than rebuilding them.
- **Pros:** One bucket to create/permit/configure; prefixes provide logical separation and allow future lifecycle rules per prefix; no user-supplied filename in keys (avoids path traversal / encoding / duplicate-name issues); keys are stable and opaque; easy to shard later by changing key builder. Works identically in MinIO and S3.
- **Cons:** Single bucket is a shared blast radius for policies/lifecycle; per-prefix lifecycle rules need explicit configuration. Deleting all video assets requires deleting known keys (or listing by prefix), not dropping a bucket.

### Option B: Separate buckets for videos and thumbnails
- Two buckets, e.g. `streamtube-videos` and `streamtube-thumbnails`, each with its own policy/lifecycle.
- **Pros:** Clear separation of concerns; independent policies, quotas and lifecycle rules per asset type.
- **Cons:** More bootstrap code and configuration (`S3_BUCKET` vs two env vars), more IAM/bucket permissions to manage in production, duplicated client wiring for no immediate benefit at this scale.

### Option C: Public buckets / direct object URLs
- Store objects in publicly readable buckets and serve them directly.
- **Pros:** API is not in the playback data path; simplest streaming (browser gets object URL directly).
- **Cons:** Cannot hide `DRAFT`/`PROCESSING`/`ERROR` videos without per-object ACL/policy changes; leaks storage endpoint/structure; conflicts with the chosen API-proxied streaming and anonymous-READY-only rule. Rejected.

**Recommendation:** **Option A (single private bucket with prefixes)** — Simplest bootstrap and permissions, still allows separation via prefixes/lifecycle rules, and keeps the access-control boundary in the API. Keys are stored in DB so naming can evolve without breaking existing rows.

**Decision:** A (Single private bucket `S3_BUCKET`, keys `videos/{publicId}/source` and `thumbnails/{publicId}.jpg`)

---

## TD-04: MinIO Endpoint Topology, S3 Client Configuration and CORS

**Scope:** Backend

**Capability:** Transversal — covers: "Upload de vídeos com suporte a arquivos de até 10GB sem impacto na performance", "Reprodução via streaming (sem necessidade de download completo)"

**Context:** The API and worker run inside the Docker Compose network, where MinIO is reachable as `http://minio:9000`; the browser runs outside Docker and must reach MinIO to upload presigned parts via `http://localhost:9000`. A SigV4 presigned URL signs the `Host` header (endpoint), so a URL signed against `minio:9000` is not valid/resolvable from the browser. The AWS SDK v3 S3 client needs `endpoint`, `forcePathStyle: true`, `region` (e.g. `us-east-1`) and static credentials (`S3_ACCESS_KEY`/`S3_SECRET_KEY`) for MinIO compatibility. MinIO supports S3 multipart APIs and presigned URLs, but **`PutBucketCors`/`DeleteBucketCors` are unsupported** in MinIO; CORS is enabled by default on all buckets for all HTTP verbs and can be restricted via the server setting `MINIO_API_CORS_ALLOW_ORIGIN` (default `*`).

**Options:**

### Option A: Two S3 client instances — internal for data operations, public for presigning upload URLs (chosen)
- `S3_ENDPOINT=http://minio:9000`: used by API and worker for `CreateMultipartUpload`, `CompleteMultipartUpload`, `AbortMultipartUpload`, `HeadObject`, `GetObject` (streaming proxy), `PutObject` (thumbnail) and worker read URLs. All container-to-container traffic stays on the Compose network.
- `S3_PUBLIC_ENDPOINT=http://localhost:9000`: used **only** by the presigner client to generate `UploadPart` URLs handed to the browser (and optionally any browser-facing presigned URL, though playback is API-proxied). Same credentials/bucket/region/`forcePathStyle: true`.
- MinIO CORS: enabled by default for all origins in local dev; to restrict, set `MINIO_API_CORS_ALLOW_ORIGIN` to the allowed frontend origin(s) on the MinIO service. Do **not** call `PutBucketCors` from application code (unsupported by MinIO).
- **Pros:** Correct signature host for both contexts; internal traffic never leaves the Compose network (no hairpin DNS/NAT issues); public endpoint is only used for browser direct upload; works unchanged against real S3 by pointing `S3_ENDPOINT`/`S3_PUBLIC_ENDPOINT` to the AWS endpoint/virtual-host style (with `forcePathStyle` configurable).
- **Cons:** Two endpoints and two client configs to keep in sync (same bucket/credentials/region); deployment must configure both env vars consistently. In production, `S3_PUBLIC_ENDPOINT` may be the same S3 endpoint (or a CDN/proxy), so config must support that.

### Option B: Single endpoint used by everything
- Use `http://minio:9000` for all operations and sign upload URLs against it, or use `http://localhost:9000` everywhere.
- **Pros:** One env var, one client instance.
- **Cons:** `minio:9000` is not resolvable from the browser → presigned uploads fail. `localhost:9000` inside the API/worker containers points to the container itself → backend-to-storage calls fail inside Docker (violates the Docker service-name rule). Using `host.docker.internal` only works on some platforms and relies on host networking/hairpin NAT.

### Option C: Hide storage entirely behind the API (no direct browser-to-MinIO traffic)
- Use only the internal endpoint and proxy upload bytes through the API.
- **Pros:** Only one endpoint and no storage CORS requirements.
- **Cons:** Reintroduces the API bottleneck rejected in TD-02; cannot upload 10 GB without loading the API.

**Recommendation:** **Option A (dual endpoint: internal for data ops, public for presigning)** — Required for direct multipart uploads from a browser to a Compose-internal MinIO. MinIO CORS is handled at the server level (default allows all origins; restrict via `MINIO_API_CORS_ALLOW_ORIGIN` when needed), since `PutBucketCors` is not supported by MinIO.

**Decision:** A (Two S3 clients sharing credentials/bucket; `S3_ENDPOINT` internal for data, `S3_PUBLIC_ENDPOINT` for presigned upload URLs; MinIO CORS via server config/default)

---

## TD-05: Video Worker Runtime and Topology

**Scope:** Backend

**Capability:** Transversal — covers: "Serviço de processamento em segundo plano (filas)", "Processamento automático do vídeo após upload (extração de duração e metadados)"

**Context:** Video processing (ffprobe/ffmpeg) is CPU and I/O intensive and must not compete with HTTP request handling or block the API event loop. The architecture diagram already has a separate "Video Worker (FFmpeg)" container. The backend is a NestJS monorepo-style single package (`nestjs-project/`) with shared modules (`config`, `database`, `storage`, etc.).

**Options:**

### Option A: Separate `video-worker` container running a standalone NestJS application (chosen)
- Add a `video-worker` service to `nestjs-project/compose.yaml` built from the same project/image, running a standalone NestJS bootstrap (no HTTP listener) that registers a BullMQ `@Processor` and disables Nest's HTTP adapter (`NestFactory.createApplicationContext` or `create` without `listen`). Reuses `ConfigModule`, `TypeOrmModule`, `StorageModule`, config factories and entities; ffmpeg/ffprobe installed in the image (or a dedicated worker Dockerfile stage).
- The worker consumes the `video-processing` queue, updates video rows in PostgreSQL, reads the source from MinIO, uploads the thumbnail, and handles retries.
- **Pros:** Complete isolation of CPU/memory-heavy FFmpeg work from API latency; independent scaling/restart of workers; matches the architecture diagram and plan; reuses NestJS DI/config/TypeORM/storage code without duplication; graceful shutdown can close BullMQ workers on SIGTERM/SIGINT.
- **Cons:** Extra service in Compose and a second Node process to build/healthcheck; shared code must avoid API-only assumptions (e.g., no HTTP server); worker image slightly larger due to FFmpeg.

### Option B: In-process worker inside the API container
- Register the BullMQ processor inside the same NestJS process that serves HTTP.
- **Pros:** One process/container, simplest deployment, no extra Compose service.
- **Cons:** FFmpeg/ffprobe CPU spikes and memory use degrade API latency; scaling workers means scaling API; a crash during video processing restarts the API; violates separation of responsibilities and the architecture diagram.

### Option C: Separate plain Node script (no NestJS) for the worker
- A lightweight `node dist/worker.js` script using BullMQ, pg and AWS SDK directly, without NestJS DI.
- **Pros:** Small runtime/dependency footprint; fewer NestJS abstractions in the worker.
- **Cons:** Duplicates config/env validation, TypeORM entity access, storage client setup and test patterns; diverges from the repository conventions (modules/config/repository pattern); harder to keep storage/DB code in sync with the API.

**Recommendation:** **Option A (separate `video-worker` container, standalone NestJS app)** — The worker has a distinct resource profile and lifecycle from the API; a separate container keeps the API responsive and matches the target architecture, while reusing NestJS modules/config/storage code avoids a second codebase. Concurrency starts at 1 (configurable) because FFmpeg is CPU-bound, with graceful shutdown on SIGTERM/SIGINT.

**Decision:** A (Separate `video-worker` container, standalone NestJS application, shared modules, FFmpeg/ffprobe in image)

---

## TD-06: Media Processing and Thumbnail Rule

**Scope:** Backend

**Capability:** Transversal — covers: "Processamento automático do vídeo após upload (extração de duração e metadados)", "Geração automática de thumbnail a partir de um frame do vídeo"

**Context:** After upload completion, the worker must extract duration and video metadata and generate one thumbnail automatically. The target rule fixed in the plan is a **JPEG 640 px wide** thumbnail from a frame at **~10% of duration (minimum 1 s)**. The worker should avoid downloading a 10 GB file to local disk just to probe/seek; FFmpeg/ffprobe can read an HTTP(S) URL and MinIO supports `Range` requests. The tooling choice affects safety (shell injection), testability and dependencies.

**Options:**

### Option A: FFmpeg + ffprobe CLI via `child_process.spawn` with argument arrays (chosen)
- `ffprobe -v error -print_format json -show_format -show_streams <url>` → parse JSON for `format.duration`, `format.size`, video stream `width`, `height`, `codec_name`, etc. Require at least one video stream; reject audio-only/unreadable files as processing errors.
- Thumbnail: compute `seekSeconds = duration > 1 ? min(max(duration * 0.10, 1), duration - 0.1) : 0` (clamped inside the media; fallback to first frame `-ss 0` if the seek produces no frame). Run `ffmpeg -ss <seek> -i <url> -frames:v 1 -vf scale=640:-2 -q:v 3 -f image2pipe -vcodec mjpeg pipe:1` (or a temp file) and upload the resulting JPEG bytes to `thumbnails/{publicId}.jpg` (`Content-Type: image/jpeg`).
- Use a short-lived presigned GET URL generated with the **internal** endpoint (valid e.g. 3600 s) so ffmpeg/ffprobe stream directly from MinIO with HTTP Range, avoiding a 10 GB temp download. Always pass args as arrays, never through a shell (`spawn`/`execFile`, `shell: false`); enforce a timeout and kill the child on cancellation; capture stderr tail for diagnostics.
- **Pros:** No wrapper dependency; full control of flags, timeout and streamed output; direct HTTP range reading avoids 10 GB local temp disk; output bytes go straight to storage; easy to test command construction/sanitization and simple to reproduce the exact CLI locally. JPEG 640 px matches the plan rule (`scale=640:-2` preserves aspect ratio).
- **Cons:** Must parse ffprobe JSON and handle duration edge cases (unknown/zero/short videos); must manage child process lifecycle/timeouts and sanitize error messages; relies on ffmpeg being installed in the worker image (package size).

### Option B: `fluent-ffmpeg` wrapper library
- Use the `fluent-ffmpeg` npm package around the same binaries.
- **Pros:** Fluent API, event helpers, slightly less manual arg building.
- **Cons:** Extra dependency layer; maintenance has been slow; still invokes FFmpeg binaries and has the same edge cases; obscures exact arguments/timeouts. No capability gain over direct spawn for two commands.

### Option C: External transcoding/media service (e.g. AWS MediaConvert/Elastic Transcoder)
- Offload probing/thumbnail generation to a cloud media service.
- **Pros:** Managed scaling for heavy transcoding needs.
- **Cons:** Cloud-only, cost/vendor lock-in, doesn't work fully offline in local Docker; overkill for extracting metadata and a single frame; extra async integration and IAM setup. Not aligned with local-first phase constraints.

**Recommendation:** **Option A (FFmpeg/ffprobe CLI via `spawn`)** — Direct CLI use covers exactly the two needed operations (probe JSON + single-frame JPEG), streams from MinIO via HTTP Range without downloading 10 GB, avoids an extra wrapper dependency, and keeps arguments explicit/safe. The thumbnail rule is fixed to 640 px JPEG at ~10% duration (minimum 1 s, clamped to the video duration, fallback first frame), stored at `thumbnails/{publicId}.jpg`.

**Decision:** A (FFmpeg/ffprobe binary CLI via `child_process.spawn`, streamed via presigned internal GET URL, JPEG 640 px at ~10% duration min 1 s)

---

## TD-07: Video Status Lifecycle, Retries and Failure Handling

**Scope:** Backend

**Capability:** Transversal — covers: "Pré-cadastro automático do vídeo como rascunho ao iniciar o upload", "Processamento automático do vídeo após upload (extração de duração e metadados)", "Geração automática de thumbnail a partir de um frame do vídeo"

**Context:** A video has an explicit lifecycle reflected in the database: `DRAFT` while the upload is in progress, `PROCESSING` while queued/being processed, then `READY` or `ERROR`. The plan fixes BullMQ with **3 attempts**, final error stored with a reason, and the uploaded object kept in storage on failure. We must define transitions, idempotency and retry semantics so retries don't corrupt state and failures don't leave videos stuck in `PROCESSING`.

**Options:**

### Option A: Strict lifecycle `DRAFT → PROCESSING → READY | ERROR`, retries only during `PROCESSING`, terminal `ERROR` after final attempt (chosen)
- `POST /videos` creates `DRAFT` + multipart upload session.
- `POST .../upload/complete` calls `CompleteMultipartUpload`; on success transitions `DRAFT → PROCESSING` and enqueues `process-video` with deterministic `jobId = video.id` (dedup), `attempts: 3`, exponential backoff (e.g., delay 5 s → retries 5 s / 10 s; configurable). Client receives `202` with status `PROCESSING`. If enqueuing fails after storage completion, the video is marked `ERROR` with a reason (not left stuck in `PROCESSING`) and the API returns `503`; the object remains in storage.
- Worker job payload is `{ videoId }`; worker reloads the video from DB (source of truth). On start: if already `READY`, skip (idempotent). Ensure status `PROCESSING`; run ffprobe + thumbnail; on success update duration/metadata, thumbnail key and status `READY`. On failure throw; BullMQ retries until attempts are exhausted. On the final failure (`attemptsMade + 1 >= attempts` or failed event) set `ERROR` and store a sanitized `error_reason`; intermediate attempts keep `PROCESSING`. Uploaded object and any generated assets remain in storage (no deletion).
- The worker is idempotent: retries overwrite metadata/thumbnail keys and re-run processing safely; BullMQ stalled-job recovery may re-deliver a job, and the worker handles it by checking status/upserting outputs.
- `ERROR` is terminal in Phase 03 (reprocessing/re-upload is a future workflow; user can start a new upload).
- **Pros:** Clear, testable state machine; transient failures (timeouts, MinIO blip) get 3 attempts while final failures surface a reason to the owner; object retained allows inspection/reprocessing later; no stuck `PROCESSING` on queue publish failure; deterministic jobId prevents duplicate active jobs for the same video.
- **Cons:** `ERROR` may require a new upload in Phase 03 (no retry endpoint yet); storing sanitized error reasons needs care to avoid exposing presigned URLs/secrets; separate handling needed for the queue-publish-failure edge case.

### Option B: Delete object and reset to `DRAFT` on final failure
- On processing failure after retries, delete the stored object and revert status to `DRAFT` (or allow re-upload).
- **Pros:** No orphan storage/cost from broken files; user can retry in the same draft.
- **Cons:** Destroys user data (a 10 GB upload lost) even when the failure is transient/worker-side; requires re-uploading the entire file; contradicts the plan decision "objeto mantido no storage"; complicates multipart session state since the upload was already completed/aborted.

### Option C: No terminal error / unlimited retries or keep `PROCESSING`
- Retry indefinitely or leave status `PROCESSING` on failures.
- **Pros:** Never falsely marks an upload as failed; transient outages eventually recover.
- **Cons:** Poison files (corrupt/non-video) loop forever, waste worker capacity and hide failure from the owner; `PROCESSING` becomes ambiguous. Violates plan's 3-attempt rule and final error requirement.

**Recommendation:** **Option A (3-attempt BullMQ retries, terminal `ERROR` with sanitized reason, object kept)** — Matches the plan's fixed lifecycle and retry count, gives transient failures a real chance, surfaces permanent failures transparently, and preserves the uploaded file. Deterministic `jobId` + idempotent worker make retries/re-delivery safe.

**Decision:** A (`DRAFT → PROCESSING → READY | ERROR`; BullMQ 3 attempts with exponential backoff; final failure sets `ERROR` + sanitized `error_reason`; object retained)

---

## TD-08: Public Video Identifier (`publicId`)

**Scope:** Backend

**Capability:** URL única por vídeo, sem conflito com outros vídeos

**Context:** Videos need a unique, short, URL-safe identifier used in API paths (`/videos/:publicId/...`) and future public video URLs, separate from the internal database UUID primary key. It must never collide with another video and should not be guessable/sequential.

**Options:**

### Option A: NanoID 12-character URL-safe string in a `public_id` UNIQUE column (chosen)
- Use `nanoid` with the default URL-safe alphabet (`A-Za-z0-9_-`, 64 symbols), fixed size **12** (~72 bits of entropy), stored in `videos.public_id` with a `UNIQUE` constraint. Internal `id` remains a UUID primary key. Generate on video creation; on the (rare) Postgres unique violation (`23505`) retry generation a bounded number of times. `publicId` is immutable.
- **Pros:** Short and URL-safe (12 chars vs 36 for UUID); 64^12 ≈ 4.7×10^21 possibilities → collision probability ~1×10^-10 for 1 million videos, and the DB UNIQUE constraint guarantees correctness regardless; non-sequential/non-guessable; `nanoid` is tiny, secure and well-maintained; decouples public URLs from the internal UUID.
- **Cons:** Extra column + unique index; collision retry logic needed (simple); ID length is a product trade-off (12 chars is less compact than 8 but much safer at scale).

### Option B: Use the internal UUID directly in public URLs
- Expose the existing `id` UUID as the URL identifier.
- **Pros:** No extra column, no collision retry, globally unique by construction.
- **Cons:** Long/unwieldy URLs (36 chars), leaks internal identifier used across relations/logs; not the "URL curta e única" design intent; harder to change later without breaking URLs.

### Option C: Title-derived slug (with suffix on collision)
- Generate a slug from the video title (e.g., `meu-video`) and append `-2`, `-3` on conflicts.
- **Pros:** Human-readable/SEO-friendly URLs; can match title.
- **Cons:** Collisions are common and require uniqueness queries/retries; title edits would change URLs or require redirects; titles may be non-ASCII/empty; not guaranteed unique/opaque; extra complexity for Phase 03 where title editing is Phase 04.

**Recommendation:** **Option A (NanoID 12 chars + UNIQUE constraint)** — Short, URL-safe, opaque and collision-safe with the DB constraint as the hard guarantee. Avoids UUID length and slug-collision/rename issues; keeps internal UUID private.

**Decision:** A (NanoID 12-char URL-safe `public_id`, UNIQUE constraint, retry on unique violation, separate UUID `id`)

---

## TD-09: Streaming and Download Strategy

**Scope:** Backend

**Capability:** Transversal — covers: "Reprodução via streaming (sem necessidade de download completo)", "Download do vídeo pelo usuário"

**Context:** Videos are stored privately in MinIO. Anonymous users must be able to stream `READY` videos (including Range requests for seeking/partial playback) and download them; `DRAFT`/`PROCESSING`/`ERROR` videos must not be playable. The action plan fixes API-proxied endpoints `/stream` (Range/206) and `/download` (`Content-Disposition: attachment`). A 10 GB response must not be buffered in memory.

**Options:**

### Option A: API proxy streaming from MinIO with `Range`/`206` and `stream.pipeline` (chosen)
- `GET /videos/:publicId/stream`: look up video (must be `READY`), call S3 `GetObject` (internal endpoint, optional `Range` header from the request). Return:
  - No `Range`: `200 OK` with `Content-Type`, `Content-Length` (object size), `Accept-Ranges: bytes`; pipe S3 `Body` to the Express response via `stream.pipeline`.
  - Valid single range (`bytes=start-end`, `bytes=start-`, `bytes=-suffix`): `206 Partial Content` with `Content-Range: bytes start-end/total`, `Content-Length`, `Accept-Ranges: bytes`; pipe only that range.
  - Invalid/unsatisfiable range: `416 Range Not Satisfiable` with `Content-Range: bytes */total`.
- `GET /videos/:publicId/download`: `200 OK` full object streamed via `pipeline` with `Content-Disposition: attachment; filename="<sanitized-title>.<ext>"`, `Content-Type`, `Content-Length`. No full-file buffering.
- Backpressure: `stream.pipeline(s3Body, res)` (from `node:stream/promises`) propagates backpressure and errors; configure Express `res.setHeader` before piping; if the client disconnects (`res` close), destroy the S3 stream to stop the upstream transfer; handle S3 errors before/after headers (mapped/destroy connection).
- Thumbnail: `GET /videos/:publicId/thumbnail` streams/PUTs the small JPEG from MinIO with `Content-Type: image/jpeg` (same proxy model).
- **Pros:** Stable API URLs independent of storage endpoint; access control enforced centrally (`READY` only, hides storage); browsers can seek via Range; works with any S3-compatible storage; hides MinIO from clients; no presigned GET expiry/leak issues; pipeline streams without loading the whole file into memory and applies natural backpressure.
- **Cons:** API carries media bandwidth (I/O-bound proxying) — acceptable locally/for this phase, becomes a scaling consideration later (could offload/CDN in production); must carefully implement Range parsing/headers, stream error handling and client-abort cleanup; Express response handling needs direct `@Res()` for 206/headers rather than returning a buffered body.

### Option B: Presigned GET URLs / redirect to MinIO
- API returns a presigned GET URL or `302` redirects to MinIO for `READY` videos.
- **Pros:** API not in media data path; MinIO handles Range/206 natively; simpler proxy code; better throughput at scale.
- **Cons:** Exposes MinIO public endpoint to clients; URL is a bearer token with expiry (leaks on logs/referrers); access gate only checked at redirect/issuance time (revocation/status changes don't invalidate an already-issued URL); inconsistent URL/host in clients; CORS/signing topology already needed for upload; conflicts with the plan decision to proxy streaming/download. Could be a future optimization after Phase 03.

### Option C: Public bucket with object URLs
- Make video objects publicly readable on `READY`.
- **Pros:** Simplest delivery, no API involvement, storage/CDN handles bytes.
- **Cons:** Requires per-object ACL/policy flips on status transitions; public access risk if misconfigured; leaks storage structure; cannot serve private drafts; rejected by plan's anonymous-READY-only via API rule. Rejected.

**Recommendation:** **Option A (API proxy with Range/206 and `pipeline`)** — Enforces `READY`-only anonymous access behind stable API URLs, supports browser seeking via `206 Partial Content`, and streams directly with backpressure (`stream.pipeline`) without buffering. Accept the API bandwidth cost in Phase 03; revisit CDN/offload in a later scaling phase if needed.

**Decision:** A (API proxy from MinIO using `stream.pipeline`, `/stream` with Range/206, `/download` as attachment; thumbnail also proxied)

---

## TD-10: API Surface and Resource Addressing

**Scope:** Backend

**Capability:** Transversal — covers: "Upload de vídeos com suporte a arquivos de até 10GB sem impacto na performance", "Pré-cadastro automático do vídeo como rascunho ao iniciar o upload", "Serviço de armazenamento de arquivos (vídeos e thumbnails)", "Reprodução via streaming (sem necessidade de download completo)", "Download do vídeo pelo usuário", "Geração automática de thumbnail a partir de um frame do vídeo"

**Context:** The API must expose the upload lifecycle (start, sign parts, complete, abort), owner status/metadata, and public playback/download/thumbnail endpoints. Existing REST conventions require plural resource nouns, proper HTTP methods/status codes, and `publicId` addressing (TD-08). Authorization rules are in TD-11, streaming semantics in TD-09.

**Options:**

### Option A: Flat REST resource `/videos` with action sub-resources and `publicId` paths (chosen)
- `POST /videos` — authenticated owner starts upload: validates declared size/type, creates `DRAFT` video + `CreateMultipartUpload`; returns `publicId`, status and multipart info (uploadId/part size/part count).
- `POST /videos/:publicId/upload/parts` — authenticated owner requests presigned part URLs for specified part numbers (`{ partNumbers: number[] }` → `{ parts: [{ partNumber, url }] }`); DRAFT only.
- `POST /videos/:publicId/upload/complete` — authenticated owner sends parts with ETags; API completes multipart upload, transitions to `PROCESSING`, enqueues job; responds `202` with status.
- `POST /videos/:publicId/upload/abort` — authenticated owner aborts a `DRAFT` upload (calls `AbortMultipartUpload`, removes draft) → `204`; not allowed after complete.
- `GET /videos/:publicId` — authenticated owner retrieves status, metadata (duration/dimensions/codec/size), storage flags, error reason (`ERROR`), timestamps.
- `GET /videos/:publicId/stream` — public (anonymous) `READY` video stream; `200`/`206` Range support.
- `GET /videos/:publicId/download` — public `READY` video download with `Content-Disposition: attachment`.
- `GET /videos/:publicId/thumbnail` — public `READY` JPEG thumbnail (`image/jpeg`).
- **Pros:** Matches existing project style (plural nouns, flat controllers like `/auth`), consistent addressing by opaque `publicId`; separates upload session actions from playback paths; upload endpoints map 1:1 to multipart operations; easy to authorize per route with `@Public()` on public endpoints; no channel ID needed in URL (owner derived from JWT).
- **Cons:** Several endpoints in one controller (can split controller/handler concerns internally); action-style sub-paths (`/upload/parts`, `/upload/complete`, `/upload/abort`) are more RPC-like than pure resource CRUD, though standard for multipart upload protocols; future Phase 04 will add list/edit/delete routes.

### Option B: Nested under channel `/channels/:channelId/videos/...`
- Create/upload routes scoped to the user's channel; playback still flat `/videos/:publicId/...`.
- **Pros:** REST hierarchy expresses ownership (`channel has many videos`); useful for listing channel videos in future phases.
- **Cons:** Channel ID exposure/validation adds a path segment and redundant ownership checks (channel is already derivable from JWT); public cross-channel access still needs `/videos/:publicId`; more complex route design with no Phase 03 consumer requiring channel-scoped listing (Phase 04).

### Option C: Separate upload sessions resource (`/uploads`) plus video resource
- `POST /uploads` returns an upload session ID; client calls `/uploads/:sessionId/parts`, `/complete`, `/abort`; completion creates/returns video `publicId`.
- **Pros:** Clean separation of transient upload session from video resource; can support retry/re-init cleanly; avoids overloading video routes with upload actions.
- **Cons:** Extra resource/table/lifecycle to manage (upload session state, cleanup of abandoned sessions); two identifiers (`sessionId` + `publicId`) for clients; more API calls/complexity; the plan's "pré-cadastro automático do vídeo como rascunho ao iniciar o upload" means a video draft must exist from the start, making a separate session resource redundant for Phase 03.

**Recommendation:** **Option A (flat `/videos` with `/upload/*` action sub-resources and `publicId`)** — Fits the existing REST style, keeps owner identity derived from JWT, maps directly to the S3 multipart lifecycle, and keeps public playback endpoints simple and cacheable. A separate `/uploads` resource adds state without a Phase 03 benefit; channel nesting can be added later for Phase 04 listings.

**Decision:** A (Flat `/videos` endpoints with `/upload/parts|complete|abort` actions and `publicId` addressing)

---

## TD-11: Authorization Model and Matrix

**Scope:** Backend

**Capability:** Transversal — covers: "Upload de vídeos com suporte a arquivos de até 10GB sem impacto na performance", "Pré-cadastro automático do vídeo como rascunho ao iniciar o upload", "Serviço de armazenamento de arquivos (vídeos e thumbnails)", "Reprodução via streaming (sem necessidade de download completo)", "Download do vídeo pelo usuário", "Geração automática de thumbnail a partir de um frame do vídeo"

**Context:** The backend already has a global JWT guard (`JwtAuthGuard` + `@Public()` decorator) and `CurrentUser` (`JwtPayload.sub` = user ID, `email`). Each user has a 1:1 `Channel` (`channels.user_id`); videos belong to a channel. Upload/management must require an authenticated owner; stream/download/thumbnail are anonymous for `READY` videos. Public endpoints must not reveal whether a non-`READY` or unknown video exists (avoid existence leaks), and ownership must be enforced server-side (never trusting a client-supplied channel/user ID).

**Options:**

### Option A: Default-authenticated routes + `@Public()` on playback + service-layer ownership check via channel (chosen)
- All `/videos` routes inherit the global `JwtAuthGuard` (authenticated by default). Only `GET .../stream`, `.../download`, `.../thumbnail` are marked `@Public()`.
- Create: resolve the authenticated user's channel (`channels.user_id = currentUser.sub`); if none → `CHANNEL_NOT_FOUND`; video is linked to that channel.
- Owner management routes: load video (including channel relation) by `publicId`; if not found → `404 VIDEO_NOT_FOUND`; if `video.channel.user_id !== currentUser.sub` → `403 VIDEO_FORBIDDEN`; then enforce state rules (`DRAFT` only for upload actions).
- Public playback routes: load video by `publicId` with `status = READY`; if unknown or not `READY` → `404 VIDEO_NOT_FOUND` (no distinction, no `403`); no JWT required (anonymous).
- **Pros:** Reuses existing global guard/`@Public()` pattern (no new auth mechanism); ownership checks centralized in service layer with business rules; public routes leak no draft existence; works for anonymous users; easy to test matrix (401/403/404/409); no client-supplied ownership inputs.
- **Cons:** Service layer must consistently apply owner/status checks on every management method; controllers must remember `@Public()` on all three public routes (tested by e2e/auth tests); public endpoints do not allow owner preview of non-READY video (acceptable for Phase 03).

### Option B: Per-route ownership guard/decorator
- Build an `OwnershipGuard` that loads the video and checks `channel.user_id` before controller execution, using route params/metadata.
- **Pros:** Declarative protection, controller handlers can assume authorized video; consistent enforcement point.
- **Cons:** Extra abstraction and duplicate DB lookup (guard + service) or request-cached entity; guard needs to know resource param name and channel relation; state validation still belongs to service; more framework machinery for few routes; diverges from existing simple guard+service style (`auth/`).

### Option C: Storage-level authorization (presigned playback URLs/public bucket policy for READY)
- Let MinIO/S3 policies decide public access (public objects for READY videos) instead of API checks.
- **Pros:** Offloads authorization to storage; direct media delivery.
- **Cons:** Requires mutating object ACL/policy on status transitions (risk of exposing drafts if update fails); leaks storage; anonymous public access cannot be revoked easily; conflicts with TD-09 API proxy choice. Rejected.

**Recommendation:** **Option A (global JWT default + `@Public()` playback + service-layer ownership by channel)** — Reuses the existing guard/decorator, keeps authorization rules close to business logic, and ensures public playback only exposes `READY` videos without revealing non-READY existence.

**Decision:** A (Global JWT guard default, `@Public()` on stream/download/thumbnail, service-layer owner check via channel, public endpoints require `READY` else `404 VIDEO_NOT_FOUND`)

**Authorization matrix:**

| Endpoint | JWT | Ownership / State Rule | Error outcomes |
|---|---|---|---|
| `POST /videos` | Required | Authenticated user must have a channel; declared size ≤ 10 GiB, contentType `video/*` | 401; 400 `VALIDATION_ERROR`/`UNSUPPORTED_VIDEO_TYPE`; 404 `CHANNEL_NOT_FOUND`; 413 `VIDEO_TOO_LARGE`; 502 `STORAGE_UNAVAILABLE` |
| `POST /videos/:publicId/upload/parts` | Required | Must be owner (`channel.user_id = sub`); status must be `DRAFT` | 401; 403 `VIDEO_FORBIDDEN`; 404 `VIDEO_NOT_FOUND`; 409 `INVALID_VIDEO_STATE`; 400 `VALIDATION_ERROR`; 502 `STORAGE_UNAVAILABLE` |
| `POST /videos/:publicId/upload/complete` | Required | Owner; status `DRAFT`; parts list valid | 401; 403 `VIDEO_FORBIDDEN`; 404 `VIDEO_NOT_FOUND`; 409 `INVALID_VIDEO_STATE`; 400 `INVALID_UPLOAD_PARTS`/`VALIDATION_ERROR`; 502 `STORAGE_UNAVAILABLE`; 503 `PROCESSING_QUEUE_UNAVAILABLE` |
| `POST /videos/:publicId/upload/abort` | Required | Owner; status `DRAFT` | 401; 403 `VIDEO_FORBIDDEN`; 404 `VIDEO_NOT_FOUND`; 409 `INVALID_VIDEO_STATE`; 502 `STORAGE_UNAVAILABLE` |
| `GET /videos/:publicId` | Required | Owner (any status; exposes status/metadata/error) | 401; 403 `VIDEO_FORBIDDEN`; 404 `VIDEO_NOT_FOUND` |
| `GET /videos/:publicId/stream` | Public | Status must be `READY`; single Range optional | 404 `VIDEO_NOT_FOUND` (unknown or not READY); 416 `RANGE_NOT_SATISFIABLE`; 502 `STORAGE_UNAVAILABLE` |
| `GET /videos/:publicId/download` | Public | Status must be `READY` | 404 `VIDEO_NOT_FOUND`; 502 `STORAGE_UNAVAILABLE` |
| `GET /videos/:publicId/thumbnail` | Public | Status must be `READY` and thumbnail exists | 404 `VIDEO_NOT_FOUND`; 502 `STORAGE_UNAVAILABLE` |

---

## TD-12: Error Contract and Catalog for Video Operations

**Scope:** Cross-layer

**Capability:** Transversal — covers: "Upload de vídeos com suporte a arquivos de até 10GB sem impacto na performance", "Pré-cadastro automático do vídeo como rascunho ao iniciar o upload", "Reprodução via streaming (sem necessidade de download completo)", "Download do vídeo pelo usuário", "Geração automática de thumbnail a partir de um frame do vídeo"

**Context:** Phase 02 established the error envelope `{ statusCode, error, message }` via `DomainException` + `DomainExceptionFilter` and `ValidationExceptionFilter` (`VALIDATION_ERROR`). Phase 03 adds video/upload/storage failure modes. Clients need machine-readable codes; internal storage/S3 details (endpoints, presigned signatures, stack traces) must not leak. This is a cross-layer contract: the NestJS API emits the envelope and the future Next.js frontend switches on its codes.

**Options:**

### Option A: Reuse `DomainException` + `DomainExceptionFilter` and add video-specific domain error codes (chosen)
- Add video exception subclasses (or a typed `VideoDomainException`) with explicit codes/HTTP statuses. Map S3/MinIO failures: expected client/input errors (`InvalidPart`, `InvalidPartOrder`, `EntityTooSmall`, `NoSuchUpload`) → `INVALID_UPLOAD_PARTS` (400); unexpected storage errors → `STORAGE_UNAVAILABLE` (502) with generic message, details logged server-side. Keep `VALIDATION_ERROR` from existing DTO validation filter.
- **Pros:** Consistent with the established Phase 02 contract; machine-readable codes for frontend/consumers; central error shape via existing filter; no leakage of S3 internals; catalog documented and testable; easy to add codes later.
- **Cons:** Must keep exception classes/catalog and tests in sync; streaming endpoints (e.g., 416) need header-specific handling (`Content-Range`) in addition to JSON envelope; some framework errors (401 from guard) remain Nest default format as in Phase 02.

### Option B: Throw Nest `HttpException` subclasses directly per service method
- Use `NotFoundException`, `ForbiddenException`, `ConflictException` etc. with custom messages.
- **Pros:** Less code; built-in Nest behavior.
- **Cons:** Inconsistent with the Phase 02 error contract (standard Nest format has `error: "Not Found"` etc. and message strings); clients cannot reliably switch on domain codes; harder to document/test; duplicates mapping logic across services.

### Option C: New video-specific error format (e.g., RFC 9457 Problem Details)
- Adopt a new error envelope just for video endpoints.
- **Pros:** Standardized problem details, potentially richer metadata.
- **Cons:** Inconsistent API-wide error contract; already rejected in Phase 02 TD-07; requires rework of filters/clients; no consumer needs it. Rejected.

**Recommendation:** **Option A (extend existing `DomainException` contract with video codes)** — Preserves one API-wide error format, keeps client handling predictable, and centralizes mapping of storage errors. New catalog below; internal details are logged, not returned.

**Decision:** A (Extend `DomainException` + `DomainExceptionFilter` with video-specific codes; preserve `{ statusCode, error, message }`; map storage errors)

**Error catalog:**

| Code | HTTP | When |
|---|---|---|
| `VALIDATION_ERROR` | 400 | Existing DTO validation failure (missing/invalid fields, title length, part numbers out of range, etc.) |
| `UNSUPPORTED_VIDEO_TYPE` | 400 | Declared `contentType` is not a `video/*` MIME type |
| `INVALID_UPLOAD_PARTS` | 400 | Missing/duplicate/unsorted parts, ETag mismatch, part too small (non-last), or S3 `InvalidPart`/`InvalidPartOrder`/`EntityTooSmall`/`NoSuchUpload` mismatch on complete |
| `VIDEO_FORBIDDEN` | 403 | Authenticated user is not the owner of the video's channel (management routes) |
| `VIDEO_NOT_FOUND` | 404 | Unknown `publicId`; on public endpoints also used when video exists but status ≠ `READY` (do not reveal existence) |
| `CHANNEL_NOT_FOUND` | 404 | Authenticated user has no channel (defensive; registration creates one) |
| `INVALID_VIDEO_STATE` | 409 | Operation not allowed in current status (e.g., sign/complete/abort when not `DRAFT`) |
| `VIDEO_TOO_LARGE` | 413 | Declared upload size exceeds 10 GiB |
| `RANGE_NOT_SATISFIABLE` | 416 | Malformed/unsatisfiable `Range` on `/stream`; response includes `Content-Range: bytes */<total>` |
| `STORAGE_UNAVAILABLE` | 502 | Unexpected MinIO/S3 failure or network error during an API operation (generic message; details logged) |
| `PROCESSING_QUEUE_UNAVAILABLE` | 503 | Queue publish fails after `CompleteMultipartUpload`; video marked `ERROR` with reason, object kept; client may retry/start a new upload |

**Processing failures (no HTTP response):** worker failures are recorded on the video row as `status = ERROR` + `error_reason` after the final attempt, exposed via `GET /videos/:publicId` to the owner. Reasons are sanitized (no presigned URLs, credentials or raw storage endpoints) and may be normalized categories/messages (e.g., unreadable/invalid media, thumbnail generation failed, processing timeout).

---

## Derived Contracts and Operational Notes

### Queue / Events contract (to formalize in plan)

- Queue name: `video-processing`.
- Job name: `process-video`; payload: `{ videoId: string }` (internal UUID; worker reloads the video row from PostgreSQL).
- Job options: `jobId = videoId` (deduplication), `attempts: 3`, `backoff: { type: 'exponential', delay: 5000 }` (default; configurable), cleanup policy `removeOnComplete`/`removeOnFail` with bounded counts (e.g., 1000 completed / 5000 failed).
- Producer: API on `POST /videos/:publicId/upload/complete` after successful `CompleteMultipartUpload`.
- Consumer: `video-worker` `@Processor('video-processing')` (concurrency 1 default, configurable), graceful shutdown on SIGTERM/SIGINT; idempotent by status/results upsert; final failure → `ERROR` + sanitized reason (TD-07).

### Canonical environment variables (cross-component: Compose + Joi validation + config + clients)

| Variable | Local default | Used by |
|---|---|---|
| `S3_ENDPOINT` | `http://minio:9000` | API and worker data operations (internal Compose hostname) |
| `S3_PUBLIC_ENDPOINT` | `http://localhost:9000` | Presigner client for browser-facing `UploadPart` URLs |
| `S3_REGION` | `us-east-1` | S3 clients (MinIO accepts any region) |
| `S3_ACCESS_KEY` / `S3_SECRET_KEY` | `minioadmin` / `minioadmin` (dev only) | S3 clients |
| `S3_BUCKET` | `streamtube` | Bucket auto-created idempotently |
| `S3_FORCE_PATH_STYLE` | `true` | S3 clients (MinIO path-style) |
| `S3_PART_SIZE_BYTES` | `104857600` (100 MiB) | Multipart part sizing (tests use 5 MiB = `5242880`) |
| `S3_PRESIGN_EXPIRES_SECONDS` | `900` | Presigned `UploadPart` URL TTL (SigV4 max 7 days) |
| `S3_MAX_UPLOAD_BYTES` | `10737418240` (10 GiB) | Upload limit validation |
| `REDIS_HOST` / `REDIS_PORT` | `redis` / `6379` | BullMQ producer and worker connections (Compose service `redis`) |

### Operational notes

- **MinIO internal vs public:** containers always use `S3_ENDPOINT=http://minio:9000`; only presigning uses `S3_PUBLIC_ENDPOINT`. Both must share bucket/region/credentials. Compose maps MinIO API port `9000` to host, plus console `9001` (optional).
- **CORS:** direct browser part uploads require MinIO CORS; MinIO enables CORS by default for all origins/verbs and `PutBucketCors` is unsupported, so restrict via `MINIO_API_CORS_ALLOW_ORIGIN` if needed. No per-bucket CORS API call in code.
- **Stalled multipart uploads:** MinIO server has stale multipart upload cleanup (default expiry 24h in MinIO API config); explicit abort endpoint is still the primary cleanup path for user-aborted drafts.
- **Streaming backpressure:** always stream with `node:stream/promises` `pipeline` from the S3 `GetObject` `Body` to the HTTP response; never buffer the object (`Buffer.from`/`transformToByteArray`); set `Content-Length`/`Content-Range` before piping; destroy upstream on client disconnect; handle stream errors that occur after headers (destroy response) vs before headers (map to `STORAGE_UNAVAILABLE`).
- **S3 `CompleteMultipartUpload` quirk:** S3 can return `200 OK` with an embedded error in the body while processing; AWS SDK v3 handles detecting/throwing these, so treat SDK rejection as failure and never assume HTTP 200 at raw level.
- **Worker read access:** generate short-lived presigned GET URLs with the **internal** endpoint for ffprobe/ffmpeg (HTTP Range supported by MinIO) instead of downloading the full object to disk; keep URLs out of persisted `error_reason`/logs.

---

## Decisions Summary

| ID | Scope | Decision | Recommendation | Choice |
|----|-------|----------|---------------|--------|
| TD-01 | Backend | Queue Technology | BullMQ + Redis | A (BullMQ + Redis) |
| TD-02 | Cross-layer | Upload Strategy for 10GB Files | Direct presigned multipart to MinIO | A (presigned multipart, 100 MiB default part size) |
| TD-03 | Backend | Storage Buckets and Key Organization | Single private bucket with prefixes | A (`streamtube` bucket, `videos/{publicId}/source`, `thumbnails/{publicId}.jpg`) |
| TD-04 | Backend | MinIO Endpoint Topology, S3 Config and CORS | Dual endpoint (internal data + public presign) | A (`S3_ENDPOINT` internal, `S3_PUBLIC_ENDPOINT` presign, MinIO server CORS) |
| TD-05 | Backend | Video Worker Runtime and Topology | Separate `video-worker` container (standalone NestJS) | A (separate container, standalone NestJS app, FFmpeg/ffprobe in image) |
| TD-06 | Backend | Media Processing and Thumbnail Rule | FFmpeg/ffprobe CLI via spawn | A (spawn CLI, internal presigned GET URL, JPEG 640 px at ~10% min 1 s) |
| TD-07 | Backend | Status Lifecycle, Retries and Failure Handling | `DRAFT → PROCESSING → READY \| ERROR`, 3 attempts, object kept | A |
| TD-08 | Backend | Public Video Identifier (`publicId`) | NanoID 12 chars + UNIQUE | A |
| TD-09 | Backend | Streaming and Download Strategy | API proxy with Range/206 + `stream.pipeline` | A |
| TD-10 | Backend | API Surface and Resource Addressing | Flat `/videos` + `/upload/*` actions, `publicId` | A |
| TD-11 | Backend | Authorization Model and Matrix | Global JWT + `@Public()` playback + service-layer owner check | A |
| TD-12 | Cross-layer | Error Contract and Catalog | Extend `DomainException` + `DomainExceptionFilter` | A |

---

## Sources consulted (Context7 / official docs)

- **BullMQ** — Context7 `/taskforcesh/bullmq`: retrying failing jobs (`attempts`, exponential `backoff`), auto-removal (`removeOnComplete`/`removeOnFail`), connections, stalled jobs/locks, graceful shutdown (`worker.close` on SIGINT/SIGTERM), job deduplication/idempotency.
- **@nestjs/bullmq** — Context7 `/nestjs/bull`: `BullModule.forRoot`, `@Processor`, `WorkerHost.process`, processor rejection → job failure/retry semantics.
- **AWS SDK for JavaScript v3** — Context7 `/aws/aws-sdk-js-v3`: `S3Client` custom `endpoint` + `forcePathStyle`, `CreateMultipartUpload`, `UploadPart`, `CompleteMultipartUpload`, `AbortMultipartUpload`, `GetObject` Range, `HeadObject`; `@aws-sdk/s3-request-presigner` `getSignedUrl` (default `expiresIn: 900`), `UploadPartCommand` presigning, shared endpoint resolution.
- **Amazon S3 official docs** — Multipart upload limits (max object 48.8 TiB, 10,000 parts, 5 MiB–5 GiB part size except last part; https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html); single `PUT` max 5 GB (https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html); presigned URL expiration up to 7 days SigV4 and host-bound signatures (https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html); `CompleteMultipartUpload` ETag/part-order rules and embedded 200 error behavior (https://docs.aws.amazon.com/AmazonS3/latest/API/API_CompleteMultipartUpload.html); `GetObject` Range/206 behavior and response headers (https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html).
- **MinIO docs** — Context7 `/minio/docs` and `/minio/minio`: S3 API compatibility (multipart upload APIs supported; `PutBucketCors`/`DeleteBucketCors` unsupported and CORS enabled by default for all buckets/verbs), server config `MINIO_API_CORS_ALLOW_ORIGIN` (default `*`), `/minio/health/live` liveness probe, container startup/credentials/volume, presigned URL usage.
- **NestJS** — Context7 `/nestjs/docs.nestjs.com`: `StreamableFile` and runtime response headers via `@Res({ passthrough: true })` (used as reference; streaming Range/206 requires direct response handling with Express `Response`).
- **FFmpeg/ffprobe** — Context7 `/websites/ffmpeg_ffmpeg-all` / `/websites/ffmpeg_documentation`: `-ss` input seeking behavior, `-frames:v` single-frame extraction, `scale` filter (`w:h`, aspect ratio), `pipe:` protocol, extracting images from video.
- **nanoid** — Context7 `/ai/nanoid`: `customAlphabet`, default URL-safe alphabet, ID size/collision guidance, `nanoid` API.
