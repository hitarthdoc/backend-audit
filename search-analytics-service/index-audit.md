# index.ts — services/search-analytics-service audit

```yaml
deploy_unit: "services/search-analytics-service"
flow_name: "index"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: index
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/search-analytics-service/src/index.ts"
  - "services/search-analytics-service/src/config/env.config.ts"
  - "services/search-analytics-service/src/config/redis.config.ts"
  - "services/search-analytics-service/src/http/api-error.ts"
  - "services/search-analytics-service/src/search/app-search-catalog.client.ts"
  - "services/search-analytics-service/src/search/app-search-catalog.ts"
  - "services/search-analytics-service/src/search/search-rank.ts"
  - "services/search-analytics-service/src/search/search.schema.ts"
  - "services/search-analytics-service/src/utils/app-schedule-visibility.ts"
  - "services/search-analytics-service/src/utils/logger.ts"
unattached_dependencies:
  - "services/search-analytics-service/src/index.ts:L3 \u2192 ./app \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [search-analytics-service--index-audit.txt](../evidence/search-analytics-service--index-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/search-analytics-service/src/index.ts | 38 | N | None | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/config/env.config.ts | 53 | N | L52 \| const \| env | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/config/redis.config.ts | 16 | N | L5 \| const \| redisClient | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/http/api-error.ts | 11 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/search/app-search-catalog.client.ts | 39 | N | L7 \| function \| fetchAppSearchCatalog | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/search/app-search-catalog.ts | 99 | N | L6 \| type \| AppSearchCatalog; L10 \| function \| catalogFootballPlayerMatches; L13 \| type \| CatalogRequest; L22 \| function \| catalogContains; L41 \| function \| loadAppSearchCatalog | 2/0/0/2/0/0 | N |
| services/search-analytics-service/src/search/search-rank.ts | 22 | N | L6 \| function \| rankSearchMatches | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/search/search.schema.ts | 53 | N | L6 \| const \| SPORT_SLUGS; L7 \| type \| SportSlug; L9 \| const \| SPORT_IDS; L14 \| const \| SportSlugSchema; L19 \| function \| sportIdFor; L23 \| const \| SearchQuerySchema; L40 \| type \| SearchQuery; L42 \| const \| TrendingQuerySchema; L52 \| type \| TrendingQuery | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/utils/app-schedule-visibility.ts | 176 | N | L117 \| function \| filterSuppressedScheduleMatches; L121 \| function \| filterSuppressedTournaments; L125 \| const \| filterAppVisibleSchedule; L126 \| const \| filterAppVisibleLeagues; L128 \| function \| isAppVisibleScheduleItem; L132 \| function \| filterAppVisiblePlayerStats; L148 \| function \| filterAppVisibleLeagueScreenPayload | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/utils/logger.ts | 10 | N | L3 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/search-analytics-service/src/utils/app-schedule-visibility.ts:L9 SUPPRESSED_OPTA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 16 | setInterval | warmSearchCatalogs | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["index.ts"]
 class M0 {
  +shutdown()
  +warmSearchCatalogs()
 }
 class M1["env.config.ts"]
 class M1 {
 }
 class M2["redis.config.ts"]
 class M2 {
 }
 class M3["api-error.ts"]
 class M3 {
 }
 class M4["app-search-catalog.client.ts"]
 class M4 {
  <<Outlier>>
  +fetchAppSearchCatalog()
 }
 class M5["app-search-catalog.ts"]
 class M5 {
  <<Outlier>>
  <<Untyped>>
  +loadAppSearchCatalog()
  +add()
  +catalogContains()
  +visibleCricketLeague()
 }
 class M6["search-rank.ts"]
 class M6 {
  +rankSearchMatches()
 }
 class M7["search.schema.ts"]
 class M7 {
  +sportIdFor()
  +firstValue()
 }
 class M8["app-schedule-visibility.ts"]
 class M8 {
  +isWomenOrTestMatch()
  +collectText()
  +filterAppVisibleLeagueScreenPayload()
  +filterAppVisiblePlayerStats()
 }
 class M9["logger.ts"]
 class M9 {
 }
 M0 ..> M4 : import L1
 M0 ..> M1 : import L4
 M0 ..> M2 : import L5
 M0 ..> M9 : import L6
 M2 ..> M1 : import L2
 M2 ..> M9 : import L3
 M4 ..> M1 : import L1
 M4 ..> M3 : import L2
 M4 ..> M7 : import L3
 M4 ..> M5 : import L4
 M5 ..> M6 : import L1
 M5 ..> M8 : import L2
 M5 ..> M7 : import L3
 M7 ..> M1 : import L2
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
 Logic["Inspected orchestration - A067"]:::outlier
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
 Module["index.ts"]:::outlier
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
| A067-01 | STATEFUL_MEMORY_CACHE | MEDIUM | services/search-analytics-service/src/search/app-search-catalog.client.ts:L5 | cached, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A067-02 | TS_SPEC_VIOLATION | LOW | services/search-analytics-service/src/search/app-search-catalog.ts:L5 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A067-01, A067-02. State maps to A067-01.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | cached.get(key) | READ | UNKNOWN (file not attached) | N | services/search-analytics-service/src/search/app-search-catalog.client.ts:L10 |
| CACHE | cached.set(key) | WRITE | UNKNOWN (file not attached) | N | services/search-analytics-service/src/search/app-search-catalog.client.ts:L26 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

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
| services/search-analytics-service/src/index.ts | 221c9ae6f8974dce99ee6c42258c6049a10a2f6605f8a505c1fd919fe278bf0f |
| services/search-analytics-service/src/config/env.config.ts | 5c98c4bfbc875a9ac16b73421f965b6cdc6b3d79e963a7a5a31dc4bf45f55367 |
| services/search-analytics-service/src/config/redis.config.ts | 4d2ae140d8a220fb04c86cc7a835c74cfc6d0a6c43754cd1bd624d9087fa85d1 |
| services/search-analytics-service/src/http/api-error.ts | e91ff6e71443cb96399768971b09ad841407f852144ae335bccccdfc8dadc562 |
| services/search-analytics-service/src/search/app-search-catalog.client.ts | 6bb23abe2ab9301606fac23f57b0dfd4daada021bc2b08aaa5ab4e121255b9d6 |
| services/search-analytics-service/src/search/app-search-catalog.ts | b4559cfd56627f88b18f5377585ce3458a4872811e34390b3219cfa1cf3c5e94 |
| services/search-analytics-service/src/search/search-rank.ts | 4ad83fe7ad1908f2732aa0ce9a2bb2c074209ce9b5876c601c74607658c10f31 |
| services/search-analytics-service/src/search/search.schema.ts | c087e0321405e7d3b65ac494b2ebc2bcfb7df0b9df2c9c8a49d9308b0833f4ce |
| services/search-analytics-service/src/utils/app-schedule-visibility.ts | d28e23f2564b911514ea06bbdee80f62759aba196d748790c69ac9c34e719d03 |
| services/search-analytics-service/src/utils/logger.ts | 30528478467777b4e150d7f94126a9d561ee6c6cf8de17c5e1f0749ff0b8e237 |
