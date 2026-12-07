# cache-retention.ts — packages/s3-client audit

```yaml
deploy_unit: "packages/s3-client"
flow_name: "s3-client"
unit_type: SHARED_PACKAGE
wave: WAVE_0_FOUNDATION
domain_tag: cache-retention
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "packages/s3-client/src/cache-retention.ts"
  - "packages/s3-client/src/catalog-overlay-runtime.ts"
  - "packages/s3-client/src/client.ts"
  - "packages/s3-client/src/config.ts"
  - "packages/s3-client/src/hydration-worker.ts"
  - "packages/s3-client/src/index.ts"
  - "packages/s3-client/src/json-object-store.ts"
  - "packages/s3-client/src/metrics-chart-readiness.ts"
  - "packages/s3-client/src/metrics-refresh-policy.ts"
  - "packages/s3-client/src/read-priority.ts"
  - "packages/s3-client/src/scrape-catalog.generated.ts"
  - "packages/s3-client/src/scrape-source.ts"
  - "packages/s3-client/src/sdapi-archive.ts"
  - "packages/s3-client/src/shared-metrics-snapshot.ts"
  - "packages/s3-client/src/snapshot-schema.ts"
  - "packages/s3-client/src/tiered-cache.ts"
  - "packages/s3-client/src/types.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [packages--s3-client-audit.txt](../evidence/packages--s3-client-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| packages/s3-client/src/cache-retention.ts | 235 | N | L9 \| function \| retainS3CacheValue; L36 \| function \| retainedS3CommandArgs; L48 \| function \| installS3CacheRetention; L193 \| function \| retainLoadedS3Caches; L210 \| class \| HydrationCapacityError; L219 \| function \| assertS3HydrationCapacity | 17/0/0/1/0/0 | N |
| packages/s3-client/src/catalog-overlay-runtime.ts | 84 | N | L12 \| type \| OverlaySource; L17 \| function \| publishedOverlayEnabled; L21 \| function \| publishedOverlayKeys; L33 \| function \| syncPublishedCatalogOverlay; L61 \| function \| watchPublishedCatalogOverlay | 0/0/0/1/0/0 | N |
| packages/s3-client/src/client.ts | 168 | N | L23 \| class \| ArenaS3Client | 0/0/0/0/0/0 | N |
| packages/s3-client/src/config.ts | 25 | N | L4 \| function \| resolveS3ConfigFromEnv; L20 \| function \| createS3ClientFromEnv | 0/0/0/0/0/0 | N |
| packages/s3-client/src/hydration-worker.ts | 121 | N | L11 \| class \| HydrationBatchComplete; L14 \| class \| HydrationBatch; L66 \| function \| runHydrationWorker; L101 \| function \| startHydrationWorkerLoop | 2/0/0/0/0/0 | N |
| packages/s3-client/src/index.ts | 28 | N | L1 \| re-export \| ./client; L2 \| re-export \| ./config; L3 \| re-export \| ./types; L9 \| re-export \| ./sdapi-archive; L10 \| re-export \| ./sdapi-archive; L12 \| re-export \| ./scrape-source; L13 \| re-export \| ./scrape-source; L14 \| re-export \| ./catalog-overlay-runtime; L15 \| re-export \| ./cache-retention; L16 \| re-export \| ./cache-retention; L17 \| re-export \| ./cache-retention; L18 \| re-export \| ./hydration-worker; L20 \| re-export \| ./read-priority; L22 \| re-export \| ./tiered-cache; L24 \| re-export \| ./snapshot-schema; L25 \| re-export \| ./json-object-store; L26 \| re-export \| ./shared-metrics-snapshot; L27 \| re-export \| ./shared-metrics-snapshot | 0/0/0/0/0/0 | N |
| packages/s3-client/src/json-object-store.ts | 55 | N | L8 \| class \| S3JsonObjectStore | 3/0/0/1/0/0 | N |
| packages/s3-client/src/metrics-chart-readiness.ts | 23 | N | L1 \| function \| metricsChartPending | 1/0/0/0/0/0 | N |
| packages/s3-client/src/metrics-refresh-policy.ts | 30 | N | L3 \| type \| MetricsRefreshPolicy; L11 \| function \| installMetricsRefreshCoordination; L15 \| function \| configuredMetricsRefreshPolicy | 2/0/0/0/0/0 | N |
| packages/s3-client/src/read-priority.ts | 84 | N | L13 \| function \| withInteractiveRead; L18 \| function \| withBackgroundRead; L22 \| function \| isInteractiveRead; L26 \| class \| PriorityLimiter; L80 \| const \| s3ReadLimiter | 0/0/0/2/0/0 | N |
| packages/s3-client/src/scrape-catalog.generated.ts | 10 | N | L4 \| const \| scrapeCatalogRevision; L5 \| const \| scrapeSportRevisions; L6 \| const \| scrapeCatalogGzipBySport | 0/0/0/0/0/0 | N |
| packages/s3-client/src/scrape-source.ts | 410 | Y | L15 \| const \| CRICKET_SCRAPE_CALENDAR_ALIASES; L49 \| function \| s3OnlySource; L59 \| function \| sourceCacheKey; L61 \| const \| CONTINUOUS_SCRAPE_PREFIX; L77 \| function \| scrapeCatalog; L94 \| function \| reloadScrapeCatalog; L99 \| function \| scrapeCatalogBaseRevision; L107 \| function \| scrapeCatalogStamp; L131 \| class \| ScrapeSdapiSource; L398 \| function \| getScrapeSdapiSource | 7/0/1/4/0/0 | N |
| packages/s3-client/src/sdapi-archive.ts | 160 | N | L8 \| type \| SdapiArchiveEntry; L9 \| type \| SdapiArchiveIndex; L11 \| function \| metricsArchiveEnabled; L16 \| function \| selectArchivedSdapiPayload; L43 \| class \| SdapiArchiveReader | 1/0/0/1/0/0 | N |
| packages/s3-client/src/shared-metrics-snapshot.ts | 416 | Y | L3 \| re-export \| ./metrics-chart-readiness; L9 \| type \| MetricsChartScope; L21 \| function \| footballTeamChartScope; L27 \| type \| MetricsChartStore; L107 \| class \| SharedMetricsSnapshots; L399 \| function \| readSharedMetricsCharts; L402 \| function \| sharedMetricsCharts; L411 \| function \| prepareSharedMetricsCharts | 11/0/0/3/0/0 | N |
| packages/s3-client/src/snapshot-schema.ts | 83 | N | L3 \| type \| Sport; L4 \| type \| Snapshot; L22 \| function \| decodeSnapshotValue; L28 \| function \| buildSnapshot; L52 \| function \| validSnapshot; L69 \| function \| selectiveRedisTtl | 1/0/0/0/0/0 | N |
| packages/s3-client/src/tiered-cache.ts | 146 | N | L9 \| re-export \| ./snapshot-schema; L10 \| type \| SnapshotArchive; L15 \| class \| S3SnapshotArchive; L40 \| class \| TieredCache; L129 \| function \| tieredCacheEnabled; L131 \| function \| configuredTieredCache; L143 \| function \| snapshotKey | 1/0/0/1/0/0 | N |
| packages/s3-client/src/types.ts | 27 | N | L3 \| type \| S3ObjectMeta; L10 \| type \| ArenaS3ClientConfig; L17 \| type \| ListPrefixOptions; L24 \| type \| HeadObjectResult | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- packages/s3-client/src/shared-metrics-snapshot.ts:L54 identityKeys: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["cache-retention.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +installS3CacheRetention() FAT_143_LOC
  +retainS3CacheValue()
  +assertS3HydrationCapacity()
  +retainLoadedS3Caches()
 }
 class M1["catalog-overlay-runtime.ts"]
 class M1 {
  <<Outlier>>
  <<Untyped>>
  +syncPublishedCatalogOverlay()
  +watchPublishedCatalogOverlay()
  +publishedOverlayKeys()
  +publishedOverlayEnabled()
 }
 class M2["client.ts"]
 class M2 {
  +normalizePrefix()
  +stripLeadingSlash()
 }
 class M3["config.ts"]
 class M3 {
  +resolveS3ConfigFromEnv()
  +createS3ClientFromEnv()
 }
 class M4["hydration-worker.ts"]
 class M4 {
  <<Outlier>>
  <<Untyped>>
  +runHydrationWorker()
  +startHydrationWorkerLoop()
 }
 class M5["index.ts"]
 class M5 {
 }
 class M6["json-object-store.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
 }
 class M7["metrics-chart-readiness.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
  +metricsChartPending()
 }
 class M8["metrics-refresh-policy.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
  +configuredMetricsRefreshPolicy()
  +installMetricsRefreshCoordination()
 }
 class M9["read-priority.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +number()
  +withInteractiveRead()
  +withBackgroundRead()
  +isInteractiveRead()
 }
 class M10["scrape-catalog.generated.ts"]
 class M10 {
 }
 class M11["scrape-source.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
  +supplementRecorded()
  +scrapeCatalog()
  +getScrapeSdapiSource()
  +s3OnlySource()
 }
 class M12["sdapi-archive.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +selectArchivedSdapiPayload()
  +metricsArchiveEnabled()
  +bare()
  +list()
 }
 class M13["shared-metrics-snapshot.ts"]
 class M13 {
  <<Outlier>>
  <<Untyped>>
  +retainSections()
  +configuredSnapshots()
  +useful()
  +scopeText()
 }
 class M14["snapshot-schema.ts"]
 class M14 {
  <<Outlier>>
  <<Untyped>>
  +buildSnapshot()
  +validSnapshot()
  +selectiveRedisTtl()
  +decodeSnapshotValue()
 }
 class M15["tiered-cache.ts"]
 class M15 {
  <<Outlier>>
  <<Untyped>>
  +configuredTieredCache()
  +snapshotKey()
  +tieredCacheEnabled()
 }
 class M16["types.ts"]
 class M16 {
 }
 M0 ..> M8 : import L2
 M0 ..> M14 : import L4
 M0 ..> M11 : import L5
 M0 ..> M15 : import L6
 M1 ..> M2 : import L4
 M1 ..> M11 : import L5
 M2 ..> M16 : import L8
 M3 ..> M16 : import L1
 M3 ..> M2 : import L2
 M4 ..> M11 : import L2
 M4 ..> M15 : import L3
 M6 ..> M9 : import L1
 M11 ..> M15 : import L5
 M11 ..> M2 : import L6
 M11 ..> M9 : import L7
 M11 ..> M10 : import L8
 M12 ..> M11 : import L1
 M12 ..> M2 : import L5
 M13 ..> M9 : import L1
 M13 ..> M7 : import L2
 M13 ..> M6 : import L5
 M13 ..> M11 : import L6
 M13 ..> M8 : import L7
 M15 ..> M7 : import L1
 M15 ..> M9 : import L2
 M15 ..> M14 : import L8
 class ExternalUnknown {
  <<ExternalUnknown>>
 }
 M0 ..> ExternalUnknown : external or unattached contracts
```

Dependency nodes correspond to actual source files. Composition/injection is not inferred from import syntax. Exported methods and source line/LOC ranges are retained verbatim in the isolated prescan.

## 3. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Shared API or edge invocation"]
 end
 subgraph Service_Logic_Layer
 Module["cache-retention.ts"]:::outlier
 end
 subgraph Cache_Queue_State_Layer
 State["Process state or distributed cache - source registry"]:::outlier
 end
 subgraph Persistent_Storage_External_Layer
 Persist["Inspected call targets - unresolved internals UNKNOWN"]
 end
 Trigger ==> Module
 Module --> State
 Module --> Persist
classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

## 4. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redis.get(key) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/cache-retention.ts:L201 |
| EXTERNAL_API | this.client.send(new ListObjectsV2Command({ Bucket: this.bucket, Prefix: normalizedPrefix, ContinuationToken: continuationToken, })) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/client.ts:L52 |
| EXTERNAL_API | this.client.send(new ListObjectsV2Command({ Bucket: this.bucket, Prefix: normalizedPrefix, Delimiter: '/', ContinuationToken: continuationToken, })) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/client.ts:L84 |
| EXTERNAL_API | this.client.send(new GetObjectCommand({ Bucket: this.bucket, Key: normalizedKey, })) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/client.ts:L101 |
| EXTERNAL_API | this.client.send(new HeadObjectCommand({ Bucket: this.bucket, Key: normalizedKey, })) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/client.ts:L122 |
| CACHE | redis.get(this.cursorKey) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/hydration-worker.ts:L21 |
| CACHE | this.redis.del(this.cursorKey) | WRITE | UNKNOWN (file not attached) | N | packages/s3-client/src/hydration-worker.ts:L24 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | packages/s3-client/src/hydration-worker.ts:L35 |
| CACHE | this.redis.set(this.cursorKey) | WRITE | UNKNOWN (file not attached) | N | packages/s3-client/src/hydration-worker.ts:L37 |
| CACHE | this.redis.set(sourceCacheKey(ˋhydration:progress:v1:${this.sport}ˋ)) | WRITE | UNKNOWN (file not attached) | N | packages/s3-client/src/hydration-worker.ts:L38 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | packages/s3-client/src/hydration-worker.ts:L45 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | packages/s3-client/src/hydration-worker.ts:L50 |
| EXTERNAL_API | this.client.send(new GetObjectCommand({Bucket: this.bucket, Key: this.prefix + key})) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/json-object-store.ts:L17 |
| EXTERNAL_API | this.client.send(new PutObjectCommand({Bucket: this.bucket, Key: this.prefix + key, Body: body, ContentType: 'application/json', ContentEncoding: 'gzip', ServerSideEncryption: 'AES256',...condition})) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/json-object-store.ts:L51 |
| EXTERNAL_API | coordinationClient.set(ˋmetrics-refresh:v1:${key}ˋ) | WRITE | UNKNOWN (file not attached) | N | packages/s3-client/src/metrics-refresh-policy.ts:L23 |
| CACHE | this.cache.get(cacheKey) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/scrape-source.ts:L197 |
| CACHE | this.cache.set(cacheKey) | WRITE | UNKNOWN (file not attached) | N | packages/s3-client/src/scrape-source.ts:L210 |
| CACHE | this.options.cache.get(cacheKey) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/sdapi-archive.ts:L88 |
| CACHE | this.options.cache.set(cacheKey) | WRITE | UNKNOWN (file not attached) | N | packages/s3-client/src/sdapi-archive.ts:L115 |
| OBJECT_STORE | this.store.read(key) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/shared-metrics-snapshot.ts:L163 |
| OBJECT_STORE | this.store.write(key) | WRITE | UNKNOWN (file not attached) | N | packages/s3-client/src/shared-metrics-snapshot.ts:L266 |
| OBJECT_STORE | this.store.read(key) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/shared-metrics-snapshot.ts:L267 |
| OBJECT_STORE | this.store.read(key) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/shared-metrics-snapshot.ts:L370 |
| EXTERNAL_API | this.client.send(new GetObjectCommand({ Bucket: this.bucket, Key: this.prefix + id + '.json' })) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/tiered-cache.ts:L21 |
| EXTERNAL_API | this.client.send(new PutObjectCommand({ Bucket: this.bucket, Key: this.prefix + id + '.json', Body: JSON.stringify(snapshot), ContentType: 'application/json', ServerSideEncryption: 'AES256' })) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/tiered-cache.ts:L31 |
| EXTERNAL_API | this.client.send(new DeleteObjectCommand({ Bucket: this.bucket, Key: this.prefix + id + '.json' })) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/tiered-cache.ts:L35 |
| OBJECT_STORE | this.archive.write(id) | WRITE | UNKNOWN (file not attached) | N | packages/s3-client/src/tiered-cache.ts:L89 |
| OBJECT_STORE | this.archive.read(id) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/tiered-cache.ts:L90 |
| OBJECT_STORE | this.archive.read(id) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/tiered-cache.ts:L101 |
| OBJECT_STORE | this.archive.read(id) | READ | UNKNOWN (file not attached) | N | packages/s3-client/src/tiered-cache.ts:L117 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A002-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | packages/s3-client/src/cache-retention.ts:L48 | installS3CacheRetention | 143 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A002-02 | TS_SPEC_VIOLATION | LOW | packages/s3-client/src/cache-retention.ts:L21 | source type boundary | EXPLICIT_ANY=17; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A002-03 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | packages/s3-client/src/cache-retention.ts:L15 | gunzipSync(Buffer.from(raw.slice(4), 'base64')).toString | 5 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A002-04 | TS_SPEC_VIOLATION | LOW | packages/s3-client/src/catalog-overlay-runtime.ts:L36 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A002-05 | STATEFUL_MEMORY_CACHE | MEDIUM | packages/s3-client/src/catalog-overlay-runtime.ts:L29 | applied | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A002-06 | TS_SPEC_VIOLATION | LOW | packages/s3-client/src/hydration-worker.ts:L8 | source type boundary | EXPLICIT_ANY=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A002-07 | TS_SPEC_VIOLATION | LOW | packages/s3-client/src/json-object-store.ts:L28 | source type boundary | EXPLICIT_ANY=3; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A002-08 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | packages/s3-client/src/json-object-store.ts:L27 | gunzipSync | 2 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A002-09 | TS_SPEC_VIOLATION | LOW | packages/s3-client/src/metrics-chart-readiness.ts:L1 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A002-10 | TS_SPEC_VIOLATION | LOW | packages/s3-client/src/metrics-refresh-policy.ts:L9 | source type boundary | EXPLICIT_ANY=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A002-11 | TS_SPEC_VIOLATION | LOW | packages/s3-client/src/read-priority.ts:L60 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A002-12 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | packages/s3-client/src/scrape-source.ts:L1 | scrape-source.ts | 410 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A002-13 | TS_SPEC_VIOLATION | LOW | packages/s3-client/src/scrape-source.ts:L10 | source type boundary | EXPLICIT_ANY=7; DOUBLE_CAST=1; NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A002-14 | STATEFUL_MEMORY_CACHE | MEDIUM | packages/s3-client/src/scrape-source.ts:L31 | catalogs, sportRevisions, catalogGenerations, feeds, seasons, fixturesByCalendar, fixturesByTeam, pending, memo, standingsMemoUntil | 10 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A002-15 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | packages/s3-client/src/scrape-source.ts:L72 | gunzipSync(readFileSync(file)).toString | 11 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A002-16 | TS_SPEC_VIOLATION | LOW | packages/s3-client/src/sdapi-archive.ts:L7 | source type boundary | EXPLICIT_ANY=1; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A002-17 | STATEFUL_MEMORY_CACHE | MEDIUM | packages/s3-client/src/sdapi-archive.ts:L44 | pending, recent, objectPending | 3 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A002-18 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | packages/s3-client/src/sdapi-archive.ts:L89 | gunzipSync(Buffer.from(saved, 'base64')).toString | 2 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A002-19 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | packages/s3-client/src/shared-metrics-snapshot.ts:L1 | shared-metrics-snapshot.ts | 416 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A002-20 | TS_SPEC_VIOLATION | LOW | packages/s3-client/src/shared-metrics-snapshot.ts:L43 | source type boundary | EXPLICIT_ANY=11; NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A002-21 | STATEFUL_MEMORY_CACHE | MEDIUM | packages/s3-client/src/shared-metrics-snapshot.ts:L108 | memory, loads, availabilityChecks, refreshes, writes, retryAfter | 6 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A002-22 | TS_SPEC_VIOLATION | LOW | packages/s3-client/src/snapshot-schema.ts:L31 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A002-23 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | packages/s3-client/src/snapshot-schema.ts:L23 | gunzipSync(Buffer.from(raw.slice(4), 'base64')).toString | 4 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A002-24 | TS_SPEC_VIOLATION | LOW | packages/s3-client/src/tiered-cache.ts:L24 | source type boundary | EXPLICIT_ANY=1; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A002-01, A002-02, A002-03, A002-04, A002-05, A002-06, A002-07, A002-08, A002-09, A002-10, A002-11, A002-12, A002-13, A002-14, A002-15, A002-16, A002-17, A002-18, A002-19, A002-20, A002-21, A002-22, A002-23, A002-24. State maps to A002-05, A002-14, A002-17, A002-21.

## 5.1. Reuse and refactoring verdict

REUSE_VERDICT: `N/A`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 6. Reconciliation

- [x] Diagram nodes: D1=18, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| packages/s3-client/src/cache-retention.ts | 4dee19cabd99ce0f3b126e69eaa4ffbe9b7622eef746235653d4f650904b8a38 |
| packages/s3-client/src/catalog-overlay-runtime.ts | 1842c7ad7711b2b9da6b1312bf93ee1bfaf80a61d02e7d7d817ad1954049c3c8 |
| packages/s3-client/src/client.ts | 53448bda8c76a2a2b78b5c0ff015b7d25e0cf156f2b4bc5d952f35bd5ae94641 |
| packages/s3-client/src/config.ts | 30ebc3ca40447e61171ce6f0e3cca31fa479f7b95348fd9b7bebcf4bbc67c061 |
| packages/s3-client/src/hydration-worker.ts | 1b9c99bf9fda02c63fd86df8569b137b76c210b3ce2c3e3cf0fa3fa1f2b60f61 |
| packages/s3-client/src/index.ts | 4710725e5534f27a3ee7a69df7626b6b9cfe0cb0949fcc999edb26ec4d42c0ad |
| packages/s3-client/src/json-object-store.ts | 48184cb2189c0b0528fb75c89c469b6077d5b2ba7ea71d5da160ddd58c3d9771 |
| packages/s3-client/src/metrics-chart-readiness.ts | 65ec9a12b45c1828520e1fb553a1b22c546ed4f2748c6958990169553670ba88 |
| packages/s3-client/src/metrics-refresh-policy.ts | ace18df4daad8da49e3ca90f15460145a3f6e814c40d4a72a0615bec0b1ff185 |
| packages/s3-client/src/read-priority.ts | 80ad1e9ccdfd60feaebd2a1f7ac54926c307914b827754c20ba8620a8d425426 |
| packages/s3-client/src/scrape-catalog.generated.ts | 7918f46ae5b5e09991cc546a615356c4e83db0c75076b5e3c47f7934435332fc |
| packages/s3-client/src/scrape-source.ts | 7768c62c893f6fd41824bd6e95c5f9810bc14627678768ed092f8a50c3732282 |
| packages/s3-client/src/sdapi-archive.ts | 8e01bb798e2fd69b498d4e5fa0b9773c192bb4485e3a59ca50f6d40f40afbe32 |
| packages/s3-client/src/shared-metrics-snapshot.ts | c71ca34f094b4b905fd3665ef2e45efa6beffc399893f4a100eea9042a14433c |
| packages/s3-client/src/snapshot-schema.ts | bfdacf16e86ae9d24812bc8439b61db9dac1337b99138c9257175c4f95b07c27 |
| packages/s3-client/src/tiered-cache.ts | 05933025c2000ea16c55328bbb1f6c8eddaa8864a4d94dc0f58dcbf4e8d518fc |
| packages/s3-client/src/types.ts | 9d7ca36d7acf7aac755a13a85c28e1c0bee9efcd4a5391d8194bd8edef8c6405 |
