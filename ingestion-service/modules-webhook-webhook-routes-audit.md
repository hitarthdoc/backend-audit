# webhook.routes.ts — services/ingestion-service audit

```yaml
deploy_unit: "services/ingestion-service"
flow_name: "modules-webhook-webhook-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: webhook-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "services/ingestion-service/src/modules/webhook/webhook.routes.ts"
  - "services/ingestion-service/src/config/env.js"
  - "services/ingestion-service/src/config/logger.js"
  - "services/ingestion-service/src/middlewares/auth.middleware.ts"
  - "services/ingestion-service/src/models/opta/opta-feed-metadata.ts"
  - "services/ingestion-service/src/models/opta/opta-s3-key.ts"
  - "services/ingestion-service/src/models/webhookEvent.ts"
  - "services/ingestion-service/src/modules/webhook/f24-staging-forwarder.ts"
  - "services/ingestion-service/src/modules/webhook/football-feed-forwarder.ts"
  - "services/ingestion-service/src/services/archive/opta-raw-archiver.service.ts"
  - "services/ingestion-service/src/services/cache/redis.client.js"
  - "services/ingestion-service/src/services/queue/opta-feed-job.ts"
  - "services/ingestion-service/src/services/queue/opta-feed.queue.ts"
  - "services/ingestion-service/src/services/queue/webhook.queue.ts"
  - "services/ingestion-service/src/services/supabase/client.ts"
  - "services/ingestion-service/src/types/auth.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [ingestion-service--modules-webhook-webhook-routes-audit.txt](../evidence/ingestion-service--modules-webhook-webhook-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/ingestion-service/src/modules/webhook/webhook.routes.ts | 149 | N | L14 \| const \| webhookRouter | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/config/env.js | 88 | N | L76 \| const \| env | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/config/logger.js | 10 | N | L3 \| const \| logger | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/middlewares/auth.middleware.ts | 91 | N | L40 \| function \| verifyAccessToken; L52 \| function \| verifyBearerHeader; L57 \| function \| requireApiKey; L69 \| function \| requireAuth | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/models/opta/opta-feed-metadata.ts | 28 | N | L1 \| type \| OptaFeedMetadata; L19 \| function \| toOptaFeedMetadata | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/models/opta/opta-s3-key.ts | 43 | N | L1 \| type \| OptaSport; L3 \| type \| BuildOptaRawS3KeyParams; L16 \| function \| resolveOptaSport; L28 \| function \| buildOptaRawS3Key | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/models/webhookEvent.ts | 40 | N | L5 \| const \| rawWebhookPayloadSchema; L20 \| const \| matchEventSchema; L32 \| type \| RawWebhookPayload; L33 \| type \| MatchEvent; L37 \| function \| resolveJobPriority | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/modules/webhook/f24-staging-forwarder.ts | 102 | N | L12 \| type \| ForwardF24Input; L18 \| type \| ForwardF24Deps; L24 \| function \| isForwardableF24Feed; L45 \| function \| maybeForwardF24ToStaging | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/modules/webhook/football-feed-forwarder.ts | 78 | N | L10 \| type \| ForwardFootballFeedDependencies; L17 \| function \| isOptaFootballFeed; L21 \| function \| isForwardableF24Feed; L29 \| function \| forwardFootballFeed | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/archive/opta-raw-archiver.service.ts | 113 | N | L12 \| type \| OptaRawArchiveDependencies; L59 \| function \| archiveOptaRawFeed | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/cache/redis.client.js | 134 | N | L4 \| const \| redis; L15 \| function \| bullMQConnectionOpts; L27 \| const \| pubRedis; L33 \| const \| cacheKey; L127 \| function \| setJson; L130 \| function \| getJson | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/services/queue/opta-feed-job.ts | 32 | N | L3 \| type \| OptaFeedJobData; L17 \| function \| buildOptaFeedJobData | 1/0/0/0/0/0 | N |
| services/ingestion-service/src/services/queue/opta-feed.queue.ts | 47 | N | L6 \| re-export \| ./opta-feed-job.js; L7 \| re-export \| ./opta-feed-job.js; L9 \| type \| OptaFallbackJobData; L18 \| type \| OptaQueueJobData; L20 \| const \| C50_FALLBACK_DELAY_MS; L22 \| function \| isOptaFallbackJob; L26 \| function \| c50FallbackJobId; L31 \| const \| optaFeedQueue; L41 \| function \| scheduleC50Fallback | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/queue/webhook.queue.ts | 21 | N | L6 \| type \| WebhookJobData; L12 \| const \| webhookQueue | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/supabase/client.ts | 60 | N | L10 \| function \| validateSupabaseAccessToken; L31 \| function \| getActiveTournamentIds | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/types/auth.ts | 7 | N | L1 \| type \| AuthContext | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/ingestion-service/src/models/webhookEvent.ts:L35 HIGH_PRIORITY_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 33 | POST | /opta | requireApiKey; express.text({ type: ['*/xml', '*/json', 'text/plain'], limit: '50mb' }); inline-handler |
| 116 | POST | /sportradar | requireApiKey; inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["webhook.routes.ts"]
 class M0 {
 }
 class M1["env.js"]
 class M1 {
  <<Outlier>>
 }
 class M2["logger.js"]
 class M2 {
  <<Outlier>>
 }
 class M3["auth.middleware.ts"]
 class M3 {
  +requireAuth()
  +readScopesFromJwtClaims()
  +readRoles()
  +verifyAccessToken()
 }
 class M4["opta-feed-metadata.ts"]
 class M4 {
  +toOptaFeedMetadata()
  +firstNonEmpty()
 }
 class M5["opta-s3-key.ts"]
 class M5 {
  +buildOptaRawS3Key()
  +resolveOptaSport()
  +sanitizePathSegment()
 }
 class M6["webhookEvent.ts"]
 class M6 {
  +resolveJobPriority()
 }
 class M7["f24-staging-forwarder.ts"]
 class M7 {
  <<Outlier>>
  +postF24()
  +maybeForwardF24ToStaging()
  +resolveForwardUrl()
  +contentTypeHeader()
 }
 class M8["football-feed-forwarder.ts"]
 class M8 {
  <<Outlier>>
  +forwardFootballFeed()
  +isOptaFootballFeed()
  +isForwardableF24Feed()
  +firstHeader()
 }
 class M9["opta-raw-archiver.service.ts"]
 class M9 {
  +archiveOptaRawFeed()
  +xMetaHeaders()
  +extension()
  +metadataHeader()
 }
 class M10["redis.client.js"]
 class M10 {
  <<Outlier>>
  +bullMQConnectionOpts()
  +getJson()
  +setJson()
 }
 class M11["opta-feed-job.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
  +buildOptaFeedJobData()
 }
 class M12["opta-feed.queue.ts"]
 class M12 {
  +scheduleC50Fallback()
  +c50FallbackJobId()
  +isOptaFallbackJob()
 }
 class M13["webhook.queue.ts"]
 class M13 {
 }
 class M14["client.ts"]
 class M14 {
  +getActiveTournamentIds()
  +validateSupabaseAccessToken()
 }
 class M15["auth.ts"]
 class M15 {
 }
 M0 ..> M3 : import L3
 M0 ..> M13 : import L4
 M0 ..> M12 : import L5
 M0 ..> M12 : import L6
 M0 ..> M6 : import L7
 M0 ..> M4 : import L8
 M0 ..> M9 : import L9
 M0 ..> M2 : import L10
 M0 ..> M7 : import L11
 M0 ..> M8 : import L12
 M2 ..> M1 : import L2
 M3 ..> M1 : import L3
 M3 ..> M14 : import L4
 M3 ..> M15 : import L5
 M7 ..> M1 : import L3
 M7 ..> M2 : import L4
 M8 ..> M1 : import L4
 M9 ..> M1 : import L6
 M9 ..> M2 : import L7
 M9 ..> M5 : import L8
 M10 ..> M1 : import L2
 M10 ..> M2 : import L3
 M11 ..> M4 : import L1
 M12 ..> M10 : import L2
 M12 ..> M1 : import L3
 M12 ..> M11 : import L4
 M13 ..> M10 : import L2
 M13 ..> M1 : import L3
 M13 ..> M6 : import L4
 M14 ..> M1 : import L1
 class ExternalUnknown {
  <<ExternalUnknown>>
 }
 M0 ..> ExternalUnknown : external or unattached contracts
```

Dependency nodes correspond to actual source files. Composition/injection is not inferred from import syntax. Exported methods and source line/LOC ranges are retained verbatim in the isolated prescan.

## 2.2 Diagram 2 — entry and request-to-storage tree

```mermaid
flowchart TD
 Entry["Declared route or timer entry"]
 Guard["Registered guards and validation - see entry table"]
 Logic["Inspected orchestration - A045"]:::outlier
 Reply["Response or background completion"]
 External["Unattached dependency behavior UNKNOWN"]
 Entry --> Guard
 Guard ==> Logic
 Logic --> Reply
 Logic --> External
 Store["Source storage calls - see contract registry"]
 Logic --> Store
classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

No cache hit/miss order is inferred from import order. Handler guards are the exact registrations above; global mount guards must be checked in the application audit and W0.

## 3.1 Diagram 3a — payload and branch boundaries

```mermaid
sequenceDiagram
 participant Trigger as Client or timer
 participant Entry as Entry handler
 participant Logic as Inspected service collaborators
 participant State as Cache or provider boundary
 Trigger->>Entry: Declared route input or timer invocation
 Entry->>Logic: Imported handler or inline logic
 opt Source contains storage calls - branch order not inferred
 Logic->>State: Symbolic call sites from contract registry
 State-->>Logic: Value or failure - return schema UNKNOWN
 end
 Logic-->>Entry: Serializer inputs shown in field trace
 Entry-->>Trigger: Response or completion
 Note over Entry,State: Cache short-circuit and fallback semantics require method-level source branch review
```

## 3.2 Diagram 3b — field trace and frontend coupling

| Upstream/Storage Key | Internal Field | Response Key | FE Consumer/Screen Link | Presentation Leak? (Y/N) | Vendor-Coupled? (Y/N) |
|---|---|---|---|---|---|
| `'Only S3 sports data is enabled'` at services/ingestion-service/src/modules/webhook/webhook.routes.ts:L39 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Missing x-meta-feed-type header or body'` at services/ingestion-service/src/modules/webhook/webhook.routes.ts:L46 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `true` at services/ingestion-service/src/modules/webhook/webhook.routes.ts:L61 | Serializer expression; upstream mapping UNKNOWN if not literal | `accepted` | UNKNOWN (FE file not attached) | N | N |
| `Boolean(archive)` at services/ingestion-service/src/modules/webhook/webhook.routes.ts:L61 | Serializer expression; upstream mapping UNKNOWN if not literal | `archived` | UNKNOWN (FE file not attached) | N | N |
| `true` at services/ingestion-service/src/modules/webhook/webhook.routes.ts:L61 | Serializer expression; upstream mapping UNKNOWN if not literal | `forwarded` | UNKNOWN (FE file not attached) | N | N |
| `job.id` at services/ingestion-service/src/modules/webhook/webhook.routes.ts:L92 | Serializer expression; upstream mapping UNKNOWN if not literal | `jobId` | UNKNOWN (FE file not attached) | N | N |
| `'Missing x-meta-game-id for non-squad feed'` at services/ingestion-service/src/modules/webhook/webhook.routes.ts:L100 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Unprocessable payload'` at services/ingestion-service/src/modules/webhook/webhook.routes.ts:L123 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `parseResult.error.flatten().fieldErrors` at services/ingestion-service/src/modules/webhook/webhook.routes.ts:L124 | Serializer expression; upstream mapping UNKNOWN if not literal | `details` | UNKNOWN (FE file not attached) | N | N |
| `payload.event_id` at services/ingestion-service/src/modules/webhook/webhook.routes.ts:L144 | Serializer expression; upstream mapping UNKNOWN if not literal | `eventId` | UNKNOWN (FE file not attached) | N | N |
| `'Internal API key not configured'` at services/ingestion-service/src/middlewares/auth.middleware.ts:L60 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Invalid API key'` at services/ingestion-service/src/middlewares/auth.middleware.ts:L64 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Invalid internal service token'` at services/ingestion-service/src/middlewares/auth.middleware.ts:L82 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Invalid or expired token'` at services/ingestion-service/src/middlewares/auth.middleware.ts:L88 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["webhook.routes.ts"]:::outlier
 end
 subgraph Cache_Queue_State_Layer
 State["Process state or distributed cache - source registry"]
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

## 4.2. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A045-01 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/config/env.js:L1 | env | services/ingestion-service/src/config/env (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A045-02 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/config/logger.js:L1 | logger | services/ingestion-service/src/config/logger (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A045-03 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | services/ingestion-service/src/modules/webhook/f24-staging-forwarder.ts:L81 | gzipSync | 1 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A045-04 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | services/ingestion-service/src/modules/webhook/football-feed-forwarder.ts:L59 | gzipSync | 1 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A045-05 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/services/cache/redis.client.js:L1 | redis.client | services/ingestion-service/src/services/cache/redis.client (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A045-06 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/services/queue/opta-feed-job.ts:L7 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A045-01, A045-02, A045-03, A045-04, A045-05, A045-06. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| QUEUE | optaFeedQueue.add(feedType) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/modules/webhook/webhook.routes.ts:L78 |
| QUEUE | optaFeedQueue.add(feedType) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/modules/webhook/webhook.routes.ts:L104 |
| QUEUE | webhookQueue.add(ˋevent:${payload.event_id}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/modules/webhook/webhook.routes.ts:L134 |
| OBJECT_STORE | s3Client.send(new PutObjectCommand(input)) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/archive/opta-raw-archiver.service.ts:L55 |
| CACHE | redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/cache/redis.client.js:L128 |
| CACHE | redis.get(key) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/cache/redis.client.js:L131 |
| QUEUE | optaFeedQueue.add('C50_FALLBACK') | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/queue/opta-feed.queue.ts:L42 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=17, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/ingestion-service/src/modules/webhook/webhook.routes.ts | 057bca016841407586010ec607f753b8f1ab9c9e3e982516b25a814ca110c600 |
| services/ingestion-service/src/config/env.js | d3976806fed7396860c3b28871578de2e7fce89e221c00780686e05fd4f53a78 |
| services/ingestion-service/src/config/logger.js | a6e0e9efd374563502018af2d79cac671451eff1217cbdd43705568735f7a92f |
| services/ingestion-service/src/middlewares/auth.middleware.ts | 3095649eb1a86c64ceb03ff20943badbdb857c719e53cc425958a205d4c20152 |
| services/ingestion-service/src/models/opta/opta-feed-metadata.ts | 0415f5df87fcb8dea45be4b46973c409bca3932a2a09aafd2b237c5d15a6ba0d |
| services/ingestion-service/src/models/opta/opta-s3-key.ts | 1813ef36d50a480471fe0bb858ce4586ea6747de5fdb087bdd7183f282e0fb12 |
| services/ingestion-service/src/models/webhookEvent.ts | 550497f1c21f1884070aa0db8a345aaca38e2144f4959ee1208b6c39ebb92f09 |
| services/ingestion-service/src/modules/webhook/f24-staging-forwarder.ts | 10448a448fed19081375988157589dca07e2e40cd3ba4a103dd8b17e3b8c2e5a |
| services/ingestion-service/src/modules/webhook/football-feed-forwarder.ts | a02742fcd581f9148673f4ec81b7e2902078673f99332a30b7edd7eb4f5b46fb |
| services/ingestion-service/src/services/archive/opta-raw-archiver.service.ts | 7aefff95ee84f3e4ca20369f16b2b7d9f2adfd8b11129c52a8f8c6beb58c60c2 |
| services/ingestion-service/src/services/cache/redis.client.js | c85522105b4917db40732bb83621f4e0418a06112e4a665e91fb8c766723758a |
| services/ingestion-service/src/services/queue/opta-feed-job.ts | 009aea94f0a468c0ac4ff165dfdc4db821a3c38d5e235bb3c93687cd9271f0ad |
| services/ingestion-service/src/services/queue/opta-feed.queue.ts | 118d8aa3f0779ee04e909c1924a2751b9a918076b69cfdb1a877659de5ebc111 |
| services/ingestion-service/src/services/queue/webhook.queue.ts | fe31a81601cd54f0b86056472af3f3c5cd03ed139084ed2016970b1c4316b3e7 |
| services/ingestion-service/src/services/supabase/client.ts | cb4aba326d262a65488a77cb57710d678b6862645fc2b826e5f8394ae4887f8e |
| services/ingestion-service/src/types/auth.ts | 59173b08d5fbdc7230f2f4c6c191d6f715a0ffe8bfb43d433b4f3d8f446fbf5d |
