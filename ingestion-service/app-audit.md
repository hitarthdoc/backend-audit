# app.ts — services/ingestion-service audit

```yaml
deploy_unit: "services/ingestion-service"
flow_name: "app"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: app
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "services/ingestion-service/src/app.ts"
  - "services/ingestion-service/src/config/env.js"
  - "services/ingestion-service/src/config/logger.js"
  - "services/ingestion-service/src/config/swagger.ts"
  - "services/ingestion-service/src/middlewares/auth.middleware.ts"
  - "services/ingestion-service/src/middlewares/error.middleware.ts"
  - "services/ingestion-service/src/middlewares/http-logger.middleware.ts"
  - "services/ingestion-service/src/middlewares/not-found.middleware.ts"
  - "services/ingestion-service/src/middlewares/request-context.middleware.ts"
  - "services/ingestion-service/src/models/opta/opta-feed-metadata.ts"
  - "services/ingestion-service/src/models/webhookEvent.ts"
  - "services/ingestion-service/src/services/cache/redis.client.js"
  - "services/ingestion-service/src/services/queue/opta-feed-job.ts"
  - "services/ingestion-service/src/services/queue/opta-feed.queue.ts"
  - "services/ingestion-service/src/services/queue/webhook.queue.ts"
  - "services/ingestion-service/src/services/supabase/client.ts"
  - "services/ingestion-service/src/types/auth.ts"
unattached_dependencies:
  - "services/ingestion-service/src/app.ts:L7 \u2192 ./constants/app.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/app.ts:L14 \u2192 ./routes/index.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/app.ts:L18 \u2192 ./modules/metrics/metrics.routes.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/config/swagger.ts:L1 \u2192 ../constants/app.js \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [ingestion-service--app-audit.txt](../evidence/ingestion-service--app-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/ingestion-service/src/app.ts | 73 | N | L20 \| function \| createApp | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/config/env.js | 88 | N | L76 \| const \| env | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/config/logger.js | 10 | N | L3 \| const \| logger | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/config/swagger.ts | 240 | N | L4 \| function \| buildOpenApiSpec; L212 \| function \| getSwaggerUiHtml | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/middlewares/auth.middleware.ts | 91 | N | L40 \| function \| verifyAccessToken; L52 \| function \| verifyBearerHeader; L57 \| function \| requireApiKey; L69 \| function \| requireAuth | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/middlewares/error.middleware.ts | 9 | N | L4 \| function \| errorMiddleware | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/middlewares/http-logger.middleware.ts | 24 | N | L4 \| function \| httpLoggerMiddleware | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/middlewares/not-found.middleware.ts | 6 | N | L3 \| function \| notFoundMiddleware | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/middlewares/request-context.middleware.ts | 8 | N | L4 \| function \| requestContextMiddleware | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/models/opta/opta-feed-metadata.ts | 28 | N | L1 \| type \| OptaFeedMetadata; L19 \| function \| toOptaFeedMetadata | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/models/webhookEvent.ts | 40 | N | L5 \| const \| rawWebhookPayloadSchema; L20 \| const \| matchEventSchema; L32 \| type \| RawWebhookPayload; L33 \| type \| MatchEvent; L37 \| function \| resolveJobPriority | 0/0/0/0/0/0 | N |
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
| 33 | USE | DYNAMIC_OR_MIDDLEWARE | helmet({ contentSecurityPolicy: { directives: { ...helmet.contentSecurityPolicy.getDefaultDirectives(), 'script-src': ["'self'", "'unsafe-inline'", 'https://cdn.jsdelivr.net'], 'style-src': ["'self'", "'unsafe-inline'",  |
| 45 | USE | DYNAMIC_OR_MIDDLEWARE | cors({ origin: env.corsOrigins.length ? env.corsOrigins : false, credentials: true }) |
| 51 | USE | DYNAMIC_OR_MIDDLEWARE | express.json({ limit: '2mb' }) |
| 52 | USE | DYNAMIC_OR_MIDDLEWARE | requestContextMiddleware |
| 53 | USE | DYNAMIC_OR_MIDDLEWARE | httpLoggerMiddleware |
| 55 | GET | DYNAMIC_OR_MIDDLEWARE | ˋ${APP_CONSTANTS.DOCS_PATH}/openapi.jsonˋ; inline-handler |
| 58 | GET | DYNAMIC_OR_MIDDLEWARE | APP_CONSTANTS.DOCS_PATH; inline-handler |
| 62 | USE | DYNAMIC_OR_MIDDLEWARE | APP_CONSTANTS.API_BASE; apiRouter |
| 63 | USE | DYNAMIC_OR_MIDDLEWARE | ˋ/${APP_CONSTANTS.API_VERSION}ˋ; apiRouter |
| 64 | USE | /health | apiRouter |
| 65 | USE | /metrics | metricsRouter |
| 66 | USE | /queues | requireApiKey; boardAdapter.getRouter() |
| 68 | USE | DYNAMIC_OR_MIDDLEWARE | notFoundMiddleware |
| 69 | USE | DYNAMIC_OR_MIDDLEWARE | errorMiddleware |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["app.ts"]
 class M0 {
  +createApp()
 }
 class M1["env.js"]
 class M1 {
  <<Outlier>>
 }
 class M2["logger.js"]
 class M2 {
  <<Outlier>>
 }
 class M3["swagger.ts"]
 class M3 {
  <<Outlier>>
  +buildOpenApiSpec() FAT_207_LOC
  +getSwaggerUiHtml()
 }
 class M4["auth.middleware.ts"]
 class M4 {
  +requireAuth()
  +readScopesFromJwtClaims()
  +readRoles()
  +verifyAccessToken()
 }
 class M5["error.middleware.ts"]
 class M5 {
  +errorMiddleware()
 }
 class M6["http-logger.middleware.ts"]
 class M6 {
  +httpLoggerMiddleware()
 }
 class M7["not-found.middleware.ts"]
 class M7 {
  +notFoundMiddleware()
 }
 class M8["request-context.middleware.ts"]
 class M8 {
  +requestContextMiddleware()
 }
 class M9["opta-feed-metadata.ts"]
 class M9 {
  +toOptaFeedMetadata()
  +firstNonEmpty()
 }
 class M10["webhookEvent.ts"]
 class M10 {
  +resolveJobPriority()
 }
 class M11["redis.client.js"]
 class M11 {
  <<Outlier>>
  +bullMQConnectionOpts()
  +getJson()
  +setJson()
 }
 class M12["opta-feed-job.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +buildOptaFeedJobData()
 }
 class M13["opta-feed.queue.ts"]
 class M13 {
  +scheduleC50Fallback()
  +c50FallbackJobId()
  +isOptaFallbackJob()
 }
 class M14["webhook.queue.ts"]
 class M14 {
 }
 class M15["client.ts"]
 class M15 {
  +getActiveTournamentIds()
  +validateSupabaseAccessToken()
 }
 class M16["auth.ts"]
 class M16 {
 }
 M0 ..> M1 : import L8
 M0 ..> M3 : import L9
 M0 ..> M6 : import L10
 M0 ..> M8 : import L11
 M0 ..> M7 : import L12
 M0 ..> M5 : import L13
 M0 ..> M14 : import L15
 M0 ..> M13 : import L16
 M0 ..> M4 : import L17
 M2 ..> M1 : import L2
 M3 ..> M1 : import L2
 M4 ..> M1 : import L3
 M4 ..> M15 : import L4
 M4 ..> M16 : import L5
 M5 ..> M2 : import L2
 M6 ..> M2 : import L2
 M11 ..> M1 : import L2
 M11 ..> M2 : import L3
 M12 ..> M9 : import L1
 M13 ..> M11 : import L2
 M13 ..> M1 : import L3
 M13 ..> M12 : import L4
 M14 ..> M11 : import L2
 M14 ..> M1 : import L3
 M14 ..> M10 : import L4
 M15 ..> M1 : import L1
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
 Logic["Inspected orchestration - A037"]:::outlier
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
| `'2mb'` at services/ingestion-service/src/app.ts:L51 | Serializer expression; upstream mapping UNKNOWN if not literal | `limit` | UNKNOWN (FE file not attached) | N | N |
| `'Internal API key not configured'` at services/ingestion-service/src/middlewares/auth.middleware.ts:L60 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Invalid API key'` at services/ingestion-service/src/middlewares/auth.middleware.ts:L64 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Invalid internal service token'` at services/ingestion-service/src/middlewares/auth.middleware.ts:L82 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Invalid or expired token'` at services/ingestion-service/src/middlewares/auth.middleware.ts:L88 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Internal server error'` at services/ingestion-service/src/middlewares/error.middleware.ts:L7 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Not found'` at services/ingestion-service/src/middlewares/not-found.middleware.ts:L4 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["app.ts"]:::outlier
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
| A037-01 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/config/env.js:L1 | env | services/ingestion-service/src/config/env (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A037-02 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/config/logger.js:L1 | logger | services/ingestion-service/src/config/logger (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A037-03 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/src/config/swagger.ts:L4 | buildOpenApiSpec | 207 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A037-04 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/services/cache/redis.client.js:L1 | redis.client | services/ingestion-service/src/services/cache/redis.client (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A037-05 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/services/queue/opta-feed-job.ts:L7 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A037-01, A037-02, A037-03, A037-04, A037-05. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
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

- [x] Diagram nodes: D1=18, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/ingestion-service/src/app.ts | 95d5b936342abb69af634dcddd74df7c995de0a57963ae4fbfbeb804fa73b6eb |
| services/ingestion-service/src/config/env.js | d3976806fed7396860c3b28871578de2e7fce89e221c00780686e05fd4f53a78 |
| services/ingestion-service/src/config/logger.js | a6e0e9efd374563502018af2d79cac671451eff1217cbdd43705568735f7a92f |
| services/ingestion-service/src/config/swagger.ts | e6305452a46beccb706aec49f4bda993a711d0395cc3140b64bfc5440f487954 |
| services/ingestion-service/src/middlewares/auth.middleware.ts | 3095649eb1a86c64ceb03ff20943badbdb857c719e53cc425958a205d4c20152 |
| services/ingestion-service/src/middlewares/error.middleware.ts | 1213abc9fa6a2153c700c5add2fb79d14ef1adce5efbebca89906eea2d4ea869 |
| services/ingestion-service/src/middlewares/http-logger.middleware.ts | 13223b24ee05b2977a3c75c3fa31a30fee21286419e98e7b0fb2838c5444fece |
| services/ingestion-service/src/middlewares/not-found.middleware.ts | 0becc4ffd494c0851a966f9f32b34383c54ed1a5ad503845cae57532b23d655e |
| services/ingestion-service/src/middlewares/request-context.middleware.ts | 170e02f0695a5fd25fc26e05319115a4b9a2facaa4372a832816d813cd979afc |
| services/ingestion-service/src/models/opta/opta-feed-metadata.ts | 0415f5df87fcb8dea45be4b46973c409bca3932a2a09aafd2b237c5d15a6ba0d |
| services/ingestion-service/src/models/webhookEvent.ts | 550497f1c21f1884070aa0db8a345aaca38e2144f4959ee1208b6c39ebb92f09 |
| services/ingestion-service/src/services/cache/redis.client.js | c85522105b4917db40732bb83621f4e0418a06112e4a665e91fb8c766723758a |
| services/ingestion-service/src/services/queue/opta-feed-job.ts | 009aea94f0a468c0ac4ff165dfdc4db821a3c38d5e235bb3c93687cd9271f0ad |
| services/ingestion-service/src/services/queue/opta-feed.queue.ts | 118d8aa3f0779ee04e909c1924a2751b9a918076b69cfdb1a877659de5ebc111 |
| services/ingestion-service/src/services/queue/webhook.queue.ts | fe31a81601cd54f0b86056472af3f3c5cd03ed139084ed2016970b1c4316b3e7 |
| services/ingestion-service/src/services/supabase/client.ts | cb4aba326d262a65488a77cb57710d678b6862645fc2b826e5f8394ae4887f8e |
| services/ingestion-service/src/types/auth.ts | 59173b08d5fbdc7230f2f4c6c191d6f715a0ffe8bfb43d433b4f3d8f446fbf5d |
