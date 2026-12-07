# asset-teams.routes.ts — services/core-data-service audit

```yaml
deploy_unit: "services/core-data-service"
flow_name: "modules-catalog-asset-teams-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: catalog-assets
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/core-data-service/src/modules/catalog/asset-teams.routes.ts"
  - "services/core-data-service/src/config/env.config.ts"
  - "services/core-data-service/src/config/supabase.config.ts"
  - "services/core-data-service/src/http/api-error.ts"
  - "services/core-data-service/src/http/api-response.ts"
  - "services/core-data-service/src/http/async-handler.ts"
  - "services/core-data-service/src/middleware/require-user.ts"
  - "services/core-data-service/src/modules/catalog/asset-teams-page.ts"
  - "services/core-data-service/src/modules/catalog/catalog-query.ts"
  - "services/core-data-service/src/modules/catalog/catalog-schema-error.ts"
  - "services/core-data-service/src/modules/catalog/catalog.service.ts"
  - "services/core-data-service/src/modules/sports/sports.ts"
  - "services/core-data-service/src/utils/app-schedule-visibility.ts"
  - "services/core-data-service/src/utils/cursor-pagination.ts"
  - "services/core-data-service/src/utils/gateway-identity.ts"
  - "services/core-data-service/src/utils/logger.ts"
  - "services/core-data-service/src/utils/player-portrait.ts"
  - "services/core-data-service/src/utils/s3-url.ts"
unattached_dependencies:
  - "services/core-data-service/src/utils/player-portrait.ts:L1 \u2192 ../data/verified-player-portraits.json \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [core-data-service--modules-catalog-asset-teams-routes-audit.txt](../evidence/core-data-service--modules-catalog-asset-teams-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/core-data-service/src/modules/catalog/asset-teams.routes.ts | 27 | N | L19 \| const \| assetTeamsRoutes | 0/0/0/0/0/0 | N |
| services/core-data-service/src/config/env.config.ts | 67 | N | L65 \| const \| env; L66 \| const \| isProdLikeEnv | 0/0/0/0/0/0 | N |
| services/core-data-service/src/config/supabase.config.ts | 28 | N | L12 \| const \| supabaseAdmin; L19 \| const \| supabaseAnon; L26 \| const \| createEphemeralAnonClient | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/api-error.ts | 12 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/api-response.ts | 14 | N | L3 \| function \| sendSuccess; L7 \| function \| sendError; L11 \| function \| sendInternalError | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/async-handler.ts | 9 | N | L5 \| const \| asyncHandler | 0/0/0/0/0/0 | N |
| services/core-data-service/src/middleware/require-user.ts | 23 | N | L15 \| const \| requireGatewayUser | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/catalog/asset-teams-page.ts | 21 | N | L5 \| function \| loadAssetTeamsPage | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/catalog/catalog-query.ts | 75 | N | L5 \| function \| playerStatsCompetitionOrFilter; L12 \| function \| stripCompetitionQueryId; L18 \| function \| isOptaCompetitionId; L27 \| const \| OPTA_ONLY_COMPETITION_IDS; L36 \| function \| normalizeCompetitionLookupKey; L44 \| function \| optaOnlyCompetitionIdForName; L50 \| function \| playerStatsIdentityOrFilter | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/catalog/catalog-schema-error.ts | 49 | N | L6 \| function \| isCatalogSchemaError; L22 \| function \| shouldRetryCatalogRead; L32 \| function \| firstSuccessfulRows | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/catalog/catalog.service.ts | 527 | Y | L27 \| type \| CatalogListOptions; L82 \| class \| CatalogService; L526 \| const \| catalogService | 0/0/1/1/0/0 | N |
| services/core-data-service/src/modules/sports/sports.ts | 16 | N | L3 \| const \| SPORT_SLUGS; L4 \| type \| SportSlug; L6 \| const \| sportQuerySchema; L8 \| const \| SPORT_IDS; L13 \| function \| sportIdFor | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/app-schedule-visibility.ts | 175 | N | L116 \| function \| filterSuppressedScheduleMatches; L120 \| function \| filterSuppressedTournaments; L124 \| const \| filterAppVisibleSchedule; L125 \| const \| filterAppVisibleLeagues; L127 \| function \| isAppVisibleScheduleItem; L131 \| function \| filterAppVisiblePlayerStats; L147 \| function \| filterAppVisibleLeagueScreenPayload | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/cursor-pagination.ts | 63 | N | L4 \| const \| DEFAULT_PAGE_LIMIT; L5 \| const \| MAX_PAGE_LIMIT; L7 \| type \| PageInfo; L13 \| type \| CursorPage; L19 \| const \| encodeCursor; L22 \| const \| decodeCursor; L38 \| const \| cursorPaginationSchema; L46 \| const \| paginateByCursor | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/gateway-identity.ts | 9 | N | L3 \| const \| resolveGatewayUserId | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/logger.ts | 11 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/player-portrait.ts | 25 | N | L3 \| function \| portraitNameKey; L11 \| function \| resolvePlayerPortrait; L20 \| function \| verifiedPortraitMap | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/s3-url.ts | 94 | N | L3 \| type \| AssetUrlConfig; L36 \| const \| resolvePublicAssetUrlWithConfig; L86 \| const \| resolvePublicAssetUrl; L89 \| const \| buildAvatarUrl; L92 \| const \| buildAssetUrl | 0/0/0/1/0/0 | N |

## 1.2 Pre-flight verification log

- services/core-data-service/src/modules/catalog/catalog-schema-error.ts:L2 SCHEMA_CODES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/core-data-service/src/modules/catalog/catalog-schema-error.ts:L4 FATAL_CODES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/core-data-service/src/utils/app-schedule-visibility.ts:L9 SUPPRESSED_OPTA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/core-data-service/src/utils/s3-url.ts:L11 DEAD_CDN_HOSTS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 20 | USE | DYNAMIC_OR_MIDDLEWARE | requireGatewayUser |
| 21 | GET | / | asyncHandler(async (req, res) => { const {page, limit, perPage, ...options} = querySchema.parse(req.query); const data = await loadAssetTeamsPage(page, perPage ?? limit, options, (size, cursor, filters) => catalogService |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["asset-teams.routes.ts"]
 class M0 {
 }
 class M1["env.config.ts"]
 class M1 {
 }
 class M2["supabase.config.ts"]
 class M2 {
  +createEphemeralAnonClient()
 }
 class M3["api-error.ts"]
 class M3 {
 }
 class M4["api-response.ts"]
 class M4 {
  +sendSuccess()
  +sendError()
  +sendInternalError()
 }
 class M5["async-handler.ts"]
 class M5 {
  +asyncHandler()
 }
 class M6["require-user.ts"]
 class M6 {
  +requireGatewayUser()
 }
 class M7["asset-teams-page.ts"]
 class M7 {
  +loadAssetTeamsPage()
 }
 class M8["catalog-query.ts"]
 class M8 {
  +playerStatsIdentityOrFilter()
  +normalizeCompetitionLookupKey()
  +playerStatsCompetitionOrFilter()
  +stripCompetitionQueryId()
 }
 class M9["catalog-schema-error.ts"]
 class M9 {
  +firstSuccessfulRows()
  +isCatalogSchemaError()
  +shouldRetryCatalogRead()
 }
 class M10["catalog.service.ts"]
 class M10 {
  <<Outlier>>
  <<Untyped>>
  +collectVisibleCatalogPage()
  +applyNameAscCursor()
  +uniquePlayerIds()
  +assertNameCursor()
 }
 class M11["sports.ts"]
 class M11 {
  +sportIdFor()
 }
 class M12["app-schedule-visibility.ts"]
 class M12 {
  +isWomenOrTestMatch()
  +collectText()
  +filterAppVisibleLeagueScreenPayload()
  +filterAppVisiblePlayerStats()
 }
 class M13["cursor-pagination.ts"]
 class M13 {
  +paginateByCursor()
  +decodeCursor()
  +encodeCursor()
 }
 class M14["gateway-identity.ts"]
 class M14 {
  +resolveGatewayUserId()
 }
 class M15["logger.ts"]
 class M15 {
 }
 class M16["player-portrait.ts"]
 class M16 {
  +resolvePlayerPortrait()
  +portraitNameKey()
  +verifiedPortraitMap()
 }
 class M17["s3-url.ts"]
 class M17 {
  <<Outlier>>
  <<Untyped>>
  +resolvePublicAssetUrlWithConfig()
  +isUsableCdnBase()
  +s3HostPatterns()
  +fromEnv()
 }
 M0 ..> M5 : import L3
 M0 ..> M4 : import L4
 M0 ..> M6 : import L5
 M0 ..> M11 : import L6
 M0 ..> M10 : import L7
 M0 ..> M7 : import L8
 M2 ..> M1 : import L2
 M6 ..> M3 : import L2
 M6 ..> M14 : import L3
 M7 ..> M10 : import L1
 M7 ..> M13 : import L2
 M10 ..> M16 : import L1
 M10 ..> M1 : import L3
 M10 ..> M2 : import L4
 M10 ..> M3 : import L5
 M10 ..> M13 : import L6
 M10 ..> M15 : import L12
 M10 ..> M17 : import L13
 M10 ..> M11 : import L14
 M10 ..> M8 : import L15
 M10 ..> M9 : import L21
 M10 ..> M12 : import L22
 M13 ..> M3 : import L2
 M15 ..> M1 : import L2
 M17 ..> M1 : import L1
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
 Logic["Inspected orchestration - A014"]:::outlier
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
 Module["asset-teams.routes.ts"]:::outlier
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
| A014-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/core-data-service/src/modules/catalog/catalog.service.ts:L1 | catalog.service.ts | 527 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A014-02 | TS_SPEC_VIOLATION | LOW | services/core-data-service/src/modules/catalog/catalog.service.ts:L276 | source type boundary | DOUBLE_CAST=1; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A014-03 | TS_SPEC_VIOLATION | LOW | services/core-data-service/src/utils/s3-url.ts:L55 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A014-01, A014-02, A014-03. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | this.client.from('teams') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/catalog/catalog.service.ts:L111 |
| RELATIONAL_DB | this.client.from('players') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/catalog/catalog.service.ts:L263 |
| RELATIONAL_DB | this.client.from('players') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/catalog/catalog.service.ts:L304 |
| RELATIONAL_DB | this.client.from('tournaments') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/catalog/catalog.service.ts:L381 |
| RELATIONAL_DB | this.client.from('player_stats') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/catalog/catalog.service.ts:L415 |
| RELATIONAL_DB | this.client.from('players') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/catalog/catalog.service.ts:L446 |
| RELATIONAL_DB | this.client.from('seasons') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/catalog/catalog.service.ts:L462 |
| RELATIONAL_DB | this.client.from('tournament_squads') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/catalog/catalog.service.ts:L473 |
| RELATIONAL_DB | this.client.from('matches') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/catalog/catalog.service.ts:L483 |
| RELATIONAL_DB | this.client.from('tournament_squads') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/catalog/catalog.service.ts:L498 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=19, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/core-data-service/src/modules/catalog/asset-teams.routes.ts | 774ed225251b142425162e4f904750aaefaeac0701f27a6700dd4d80e78ee802 |
| services/core-data-service/src/config/env.config.ts | 61f762294c74d44762da0a89756aa25e94aad83865bd2483c806cd76899a4d99 |
| services/core-data-service/src/config/supabase.config.ts | f3dcc9e4920e8d0b2389d2ba9fd34566fc76fe0a77f54fc1d8d7b4311b3580ca |
| services/core-data-service/src/http/api-error.ts | 0ccb0ff72e69e7f1d59597160f596b441f6f1791797d8286571540b5a4229426 |
| services/core-data-service/src/http/api-response.ts | 90295bd523d049ab34962c86f3b56e6b3f95063ee4acc98c26b021171a6ba74b |
| services/core-data-service/src/http/async-handler.ts | 842b5caab3f1b8f68304f00a29e4f75658c10778b791570a6d61b40cc4fc4023 |
| services/core-data-service/src/middleware/require-user.ts | 2346b0631cd255cbb2b0efea32dd25114cad5c7ae251ebf2be800ce597bff78c |
| services/core-data-service/src/modules/catalog/asset-teams-page.ts | 72948e67774f626406ce5f5c741a9ccd7ee144981000de665e8df7f47b311a48 |
| services/core-data-service/src/modules/catalog/catalog-query.ts | 7870e3b0fd33be86c86a60229d2b85d9aff05a100007b75e4b0c401233ab29e6 |
| services/core-data-service/src/modules/catalog/catalog-schema-error.ts | b3f3b3a7841c8bd5c83b24c0c7e623d2a6b1763a7dc80729c8c4e6153c5589f0 |
| services/core-data-service/src/modules/catalog/catalog.service.ts | 9d232ce1e0bf8f36958a9be3482ac95fb2b9e9ac95dd78686e000f99f99c6566 |
| services/core-data-service/src/modules/sports/sports.ts | 9cb4f77ea09822d0b582d0c9fe1435d7a523c08d0cc8bc284e3ffd56abaeee51 |
| services/core-data-service/src/utils/app-schedule-visibility.ts | 305f58fd8f82e101dd36ab79ad6e72365df2cbdc00b84a212945071f5c148c77 |
| services/core-data-service/src/utils/cursor-pagination.ts | 8ccfdaa22cacad75da507d8bcd95443c98b689c6a6400fde7f65e7dabf5e681c |
| services/core-data-service/src/utils/gateway-identity.ts | 95f2e4937a55f1036dd005fb40a6774a12bd9315c2fb04c5b6df7432ac428140 |
| services/core-data-service/src/utils/logger.ts | e43f1e53eb94313e299645dae5f7837365f92abf8ceb28020f9a8c59db7f3c64 |
| services/core-data-service/src/utils/player-portrait.ts | 5fa18ba6479c5084a9f0b644ff0c5356e1c0671098376294c097e6a28e1b4b70 |
| services/core-data-service/src/utils/s3-url.ts | 4043e2df2d7062ed089f999f3f62d1fab47cf5a3d2db6d36ef5aac1fa8847de4 |
