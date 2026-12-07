# sponsors.routes.ts — services/core-data-service audit

```yaml
deploy_unit: "services/core-data-service"
flow_name: "modules-sponsors-sponsors-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: sponsors-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/core-data-service/src/modules/sponsors/sponsors.routes.ts"
  - "services/core-data-service/src/cache/cache-aside.ts"
  - "services/core-data-service/src/config/env.config.ts"
  - "services/core-data-service/src/config/redis.config.ts"
  - "services/core-data-service/src/config/supabase.config.ts"
  - "services/core-data-service/src/http/api-error.ts"
  - "services/core-data-service/src/http/api-response.ts"
  - "services/core-data-service/src/http/async-handler.ts"
  - "services/core-data-service/src/modules/catalog/catalog-schema-error.ts"
  - "services/core-data-service/src/modules/sponsors/sponsors.service.ts"
  - "services/core-data-service/src/modules/sports/sports.ts"
  - "services/core-data-service/src/utils/logger.ts"
  - "services/core-data-service/src/utils/s3-url.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [core-data-service--modules-sponsors-sponsors-routes-audit.txt](../evidence/core-data-service--modules-sponsors-sponsors-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/core-data-service/src/modules/sponsors/sponsors.routes.ts | 50 | N | L49 \| const \| sponsorsRoutes | 0/0/0/0/0/0 | N |
| services/core-data-service/src/cache/cache-aside.ts | 113 | N | L10 \| function \| coreCacheKey; L16 \| const \| CATALOG_ASSETS_VERSION_KEY; L18 \| function \| getCatalogAssetsVersion; L28 \| function \| bumpCatalogAssetsVersion; L55 \| function \| cachedCoreQuery | 0/0/0/0/0/0 | N |
| services/core-data-service/src/config/env.config.ts | 67 | N | L65 \| const \| env; L66 \| const \| isProdLikeEnv | 0/0/0/0/0/0 | N |
| services/core-data-service/src/config/redis.config.ts | 16 | N | L5 \| const \| redisClient | 0/0/0/0/0/0 | N |
| services/core-data-service/src/config/supabase.config.ts | 28 | N | L12 \| const \| supabaseAdmin; L19 \| const \| supabaseAnon; L26 \| const \| createEphemeralAnonClient | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/api-error.ts | 12 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/api-response.ts | 14 | N | L3 \| function \| sendSuccess; L7 \| function \| sendError; L11 \| function \| sendInternalError | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/async-handler.ts | 9 | N | L5 \| const \| asyncHandler | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/catalog/catalog-schema-error.ts | 49 | N | L6 \| function \| isCatalogSchemaError; L22 \| function \| shouldRetryCatalogRead; L32 \| function \| firstSuccessfulRows | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/sponsors/sponsors.service.ts | 183 | N | L9 \| named-export \| sportQuerySchema; L16 \| const \| sponsorsQuerySchema; L22 \| const \| sponsorsRangeQuerySchema; L37 \| class \| SponsorsService; L182 \| const \| sponsorsService | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/sports/sports.ts | 16 | N | L3 \| const \| SPORT_SLUGS; L4 \| type \| SportSlug; L6 \| const \| sportQuerySchema; L8 \| const \| SPORT_IDS; L13 \| function \| sportIdFor | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/logger.ts | 11 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/s3-url.ts | 94 | N | L3 \| type \| AssetUrlConfig; L36 \| const \| resolvePublicAssetUrlWithConfig; L86 \| const \| resolvePublicAssetUrl; L89 \| const \| buildAvatarUrl; L92 \| const \| buildAssetUrl | 0/0/0/1/0/0 | N |

## 1.2 Pre-flight verification log

- services/core-data-service/src/modules/catalog/catalog-schema-error.ts:L2 SCHEMA_CODES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/core-data-service/src/modules/catalog/catalog-schema-error.ts:L4 FATAL_CODES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/core-data-service/src/utils/s3-url.ts:L11 DEAD_CDN_HOSTS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 14 | GET | / | asyncHandler(async (req, res) => { const query = sponsorsQuerySchema.parse(req.query); const sponsors = await cachedCoreQuery( coreCacheKey('sponsors-active', query), env.CACHE_SPONSORS_TTL_SEC, () => sponsorsService.get |
| 27 | GET | /active-range | asyncHandler(async (req, res) => { const query = sponsorsRangeQuerySchema.parse(req.query); const sponsors = await cachedCoreQuery( coreCacheKey('sponsors-range', query), env.CACHE_SPONSORS_TTL_SEC, () => sponsorsService |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["sponsors.routes.ts"]
 class M0 {
 }
 class M1["cache-aside.ts"]
 class M1 {
  <<Outlier>>
  +cachedCoreQuery()
  +readCached()
  +getCatalogAssetsVersion()
  +bumpCatalogAssetsVersion()
 }
 class M2["env.config.ts"]
 class M2 {
 }
 class M3["redis.config.ts"]
 class M3 {
 }
 class M4["supabase.config.ts"]
 class M4 {
  +createEphemeralAnonClient()
 }
 class M5["api-error.ts"]
 class M5 {
 }
 class M6["api-response.ts"]
 class M6 {
  +sendSuccess()
  +sendError()
  +sendInternalError()
 }
 class M7["async-handler.ts"]
 class M7 {
  +asyncHandler()
 }
 class M8["catalog-schema-error.ts"]
 class M8 {
  +firstSuccessfulRows()
  +isCatalogSchemaError()
  +shouldRetryCatalogRead()
 }
 class M9["sponsors.service.ts"]
 class M9 {
 }
 class M10["sports.ts"]
 class M10 {
  +sportIdFor()
 }
 class M11["logger.ts"]
 class M11 {
 }
 class M12["s3-url.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +resolvePublicAssetUrlWithConfig()
  +isUsableCdnBase()
  +s3HostPatterns()
  +fromEnv()
 }
 M0 ..> M1 : import L2
 M0 ..> M2 : import L3
 M0 ..> M7 : import L4
 M0 ..> M6 : import L5
 M0 ..> M9 : import L6
 M1 ..> M3 : import L2
 M1 ..> M11 : import L3
 M3 ..> M2 : import L2
 M3 ..> M11 : import L3
 M4 ..> M2 : import L2
 M9 ..> M4 : import L2
 M9 ..> M5 : import L3
 M9 ..> M11 : import L4
 M9 ..> M12 : import L5
 M9 ..> M8 : import L6
 M9 ..> M10 : import L7
 M11 ..> M2 : import L2
 M12 ..> M2 : import L1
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
 Logic["Inspected orchestration - A019"]:::outlier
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
| `false` at services/core-data-service/src/http/api-response.ts:L8 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code, message }` at services/core-data-service/src/http/api-response.ts:L8 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["sponsors.routes.ts"]:::outlier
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
| A019-01 | STATEFUL_MEMORY_CACHE | MEDIUM | services/core-data-service/src/cache/cache-aside.ts:L5 | inflight | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A019-02 | TS_SPEC_VIOLATION | LOW | services/core-data-service/src/utils/s3-url.ts:L55 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A019-01, A019-02. State maps to A019-01.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.get(CATALOG_ASSETS_VERSION_KEY) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/cache/cache-aside.ts:L20 |
| CACHE | redisClient.get(key) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/cache/cache-aside.ts:L38 |
| CACHE | redisClient.set(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/core-data-service/src/cache/cache-aside.ts:L74 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/core-data-service/src/cache/cache-aside.ts:L91 |
| CACHE | redisClient.get(lockKey) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/cache/cache-aside.ts:L99 |
| CACHE | redisClient.del(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/core-data-service/src/cache/cache-aside.ts:L100 |
| RELATIONAL_DB | supabaseAdmin.from('sponsor_boards') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/sponsors/sponsors.service.ts:L43 |
| RELATIONAL_DB | supabaseAdmin.from('sponsor_boards') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/sponsors/sponsors.service.ts:L96 |
| RELATIONAL_DB | supabaseAdmin.from('tournaments') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/sponsors/sponsors.service.ts:L165 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=14, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/core-data-service/src/modules/sponsors/sponsors.routes.ts | 63444539b8ed1fe0898f9737486f9b1faf50bc9b26aa8dea17404ef9f9bea3da |
| services/core-data-service/src/cache/cache-aside.ts | 002f5697ecf4a007878c41c28e5c43105ab98696965f56b12ec3a031bb0deb56 |
| services/core-data-service/src/config/env.config.ts | 61f762294c74d44762da0a89756aa25e94aad83865bd2483c806cd76899a4d99 |
| services/core-data-service/src/config/redis.config.ts | 7f75345682aafbc592664fb99cc62607d2b8e38461ca59d333fc94dafdede9b7 |
| services/core-data-service/src/config/supabase.config.ts | f3dcc9e4920e8d0b2389d2ba9fd34566fc76fe0a77f54fc1d8d7b4311b3580ca |
| services/core-data-service/src/http/api-error.ts | 0ccb0ff72e69e7f1d59597160f596b441f6f1791797d8286571540b5a4229426 |
| services/core-data-service/src/http/api-response.ts | 90295bd523d049ab34962c86f3b56e6b3f95063ee4acc98c26b021171a6ba74b |
| services/core-data-service/src/http/async-handler.ts | 842b5caab3f1b8f68304f00a29e4f75658c10778b791570a6d61b40cc4fc4023 |
| services/core-data-service/src/modules/catalog/catalog-schema-error.ts | b3f3b3a7841c8bd5c83b24c0c7e623d2a6b1763a7dc80729c8c4e6153c5589f0 |
| services/core-data-service/src/modules/sponsors/sponsors.service.ts | 469dea3ed5718b7e8cca36984b9ff401119c373b4c41651ab7ed5b92930e8a35 |
| services/core-data-service/src/modules/sports/sports.ts | 9cb4f77ea09822d0b582d0c9fe1435d7a523c08d0cc8bc284e3ffd56abaeee51 |
| services/core-data-service/src/utils/logger.ts | e43f1e53eb94313e299645dae5f7837365f92abf8ceb28020f9a8c59db7f3c64 |
| services/core-data-service/src/utils/s3-url.ts | 4043e2df2d7062ed089f999f3f62d1fab47cf5a3d2db6d36ef5aac1fa8847de4 |
