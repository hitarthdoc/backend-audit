# metrics.routes.ts — services/ingestion-service audit

```yaml
deploy_unit: "services/ingestion-service"
flow_name: "modules-metrics-metrics-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: metrics-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "services/ingestion-service/src/modules/metrics/metrics.routes.ts"
  - "services/ingestion-service/src/config/env.js"
  - "services/ingestion-service/src/config/logger.js"
  - "services/ingestion-service/src/models/opta/opta-feed-metadata.ts"
  - "services/ingestion-service/src/models/webhookEvent.ts"
  - "services/ingestion-service/src/services/cache/redis.client.js"
  - "services/ingestion-service/src/services/metrics/ingestion-metrics.ts"
  - "services/ingestion-service/src/services/queue/opta-feed-job.ts"
  - "services/ingestion-service/src/services/queue/opta-feed.queue.ts"
  - "services/ingestion-service/src/services/queue/webhook.queue.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [ingestion-service--modules-metrics-metrics-routes-audit.txt](../evidence/ingestion-service--modules-metrics-metrics-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/ingestion-service/src/modules/metrics/metrics.routes.ts | 50 | N | L9 \| const \| metricsRouter | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/config/env.js | 88 | N | L76 \| const \| env | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/config/logger.js | 10 | N | L3 \| const \| logger | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/models/opta/opta-feed-metadata.ts | 28 | N | L1 \| type \| OptaFeedMetadata; L19 \| function \| toOptaFeedMetadata | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/models/webhookEvent.ts | 40 | N | L5 \| const \| rawWebhookPayloadSchema; L20 \| const \| matchEventSchema; L32 \| type \| RawWebhookPayload; L33 \| type \| MatchEvent; L37 \| function \| resolveJobPriority | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/cache/redis.client.js | 134 | N | L4 \| const \| redis; L15 \| function \| bullMQConnectionOpts; L27 \| const \| pubRedis; L33 \| const \| cacheKey; L127 \| function \| setJson; L130 \| function \| getJson | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/services/metrics/ingestion-metrics.ts | 188 | N | L106 \| function \| normaliseFeedType; L139 \| const \| ingestionMetrics; L187 \| named-export \| QueueSnapshot | 0/0/0/2/0/0 | N |
| services/ingestion-service/src/services/queue/opta-feed-job.ts | 32 | N | L3 \| type \| OptaFeedJobData; L17 \| function \| buildOptaFeedJobData | 1/0/0/0/0/0 | N |
| services/ingestion-service/src/services/queue/opta-feed.queue.ts | 47 | N | L6 \| re-export \| ./opta-feed-job.js; L7 \| re-export \| ./opta-feed-job.js; L9 \| type \| OptaFallbackJobData; L18 \| type \| OptaQueueJobData; L20 \| const \| C50_FALLBACK_DELAY_MS; L22 \| function \| isOptaFallbackJob; L26 \| function \| c50FallbackJobId; L31 \| const \| optaFeedQueue; L41 \| function \| scheduleC50Fallback | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/queue/webhook.queue.ts | 21 | N | L6 \| type \| WebhookJobData; L12 \| const \| webhookQueue | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/ingestion-service/src/models/webhookEvent.ts:L35 HIGH_PRIORITY_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 32 | GET | / | inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["metrics.routes.ts"]
 class M0 {
  +queueSnapshot()
 }
 class M1["env.js"]
 class M1 {
  <<Outlier>>
 }
 class M2["logger.js"]
 class M2 {
  <<Outlier>>
 }
 class M3["opta-feed-metadata.ts"]
 class M3 {
  +toOptaFeedMetadata()
  +firstNonEmpty()
 }
 class M4["webhookEvent.ts"]
 class M4 {
  +resolveJobPriority()
 }
 class M5["redis.client.js"]
 class M5 {
  <<Outlier>>
  +bullMQConnectionOpts()
  +getJson()
  +setJson()
 }
 class M6["ingestion-metrics.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
  +normaliseFeedType()
  +labelsKey()
  +labelString()
  +escapeLabel()
 }
 class M7["opta-feed-job.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
  +buildOptaFeedJobData()
 }
 class M8["opta-feed.queue.ts"]
 class M8 {
  +scheduleC50Fallback()
  +c50FallbackJobId()
  +isOptaFallbackJob()
 }
 class M9["webhook.queue.ts"]
 class M9 {
 }
 M0 ..> M6 : import L4
 M0 ..> M8 : import L5
 M0 ..> M9 : import L6
 M0 ..> M2 : import L7
 M2 ..> M1 : import L2
 M5 ..> M1 : import L2
 M5 ..> M2 : import L3
 M7 ..> M3 : import L1
 M8 ..> M5 : import L2
 M8 ..> M1 : import L3
 M8 ..> M7 : import L4
 M9 ..> M5 : import L2
 M9 ..> M1 : import L3
 M9 ..> M4 : import L4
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
 Logic["Inspected orchestration - A041"]:::outlier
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
| UNKNOWN (file not attached) | Handler forwards a value or uses an uninspected serializer | Complete return schema UNKNOWN | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["metrics.routes.ts"]:::outlier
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

## 4.2. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A041-01 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/config/env.js:L1 | env | services/ingestion-service/src/config/env (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A041-02 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/config/logger.js:L1 | logger | services/ingestion-service/src/config/logger (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A041-03 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/services/cache/redis.client.js:L1 | redis.client | services/ingestion-service/src/services/cache/redis.client (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A041-04 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/services/metrics/ingestion-metrics.ts:L86 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A041-05 | STATEFUL_MEMORY_CACHE | MEDIUM | services/ingestion-service/src/services/metrics/ingestion-metrics.ts:L35 | values, values | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A041-06 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/services/queue/opta-feed-job.ts:L7 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A041-01, A041-02, A041-03, A041-04, A041-05, A041-06. State maps to A041-05.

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

- [x] Diagram nodes: D1=11, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/ingestion-service/src/modules/metrics/metrics.routes.ts | bafee62f36e16f0a3b80bb3d457a24bc18142de9bf0dccc889d72d279fd8a915 |
| services/ingestion-service/src/config/env.js | d3976806fed7396860c3b28871578de2e7fce89e221c00780686e05fd4f53a78 |
| services/ingestion-service/src/config/logger.js | a6e0e9efd374563502018af2d79cac671451eff1217cbdd43705568735f7a92f |
| services/ingestion-service/src/models/opta/opta-feed-metadata.ts | 0415f5df87fcb8dea45be4b46973c409bca3932a2a09aafd2b237c5d15a6ba0d |
| services/ingestion-service/src/models/webhookEvent.ts | 550497f1c21f1884070aa0db8a345aaca38e2144f4959ee1208b6c39ebb92f09 |
| services/ingestion-service/src/services/cache/redis.client.js | c85522105b4917db40732bb83621f4e0418a06112e4a665e91fb8c766723758a |
| services/ingestion-service/src/services/metrics/ingestion-metrics.ts | a774b6ef917fa6e2b5140808c02a2e484035313366f5d0566d49ef50fb2563f6 |
| services/ingestion-service/src/services/queue/opta-feed-job.ts | 009aea94f0a468c0ac4ff165dfdc4db821a3c38d5e235bb3c93687cd9271f0ad |
| services/ingestion-service/src/services/queue/opta-feed.queue.ts | 118d8aa3f0779ee04e909c1924a2751b9a918076b69cfdb1a877659de5ebc111 |
| services/ingestion-service/src/services/queue/webhook.queue.ts | fe31a81601cd54f0b86056472af3f3c5cd03ed139084ed2016970b1c4316b3e7 |
