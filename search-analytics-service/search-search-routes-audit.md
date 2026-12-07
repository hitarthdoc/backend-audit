# search.routes.ts — services/search-analytics-service audit

```yaml
deploy_unit: "services/search-analytics-service"
flow_name: "search-search-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: search-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/search-analytics-service/src/search/search.routes.ts"
  - "services/search-analytics-service/src/cache/search-cache.ts"
  - "services/search-analytics-service/src/cache/search-memory-cache.ts"
  - "services/search-analytics-service/src/config/env.config.ts"
  - "services/search-analytics-service/src/config/redis.config.ts"
  - "services/search-analytics-service/src/config/supabase.config.ts"
  - "services/search-analytics-service/src/http/api-error.ts"
  - "services/search-analytics-service/src/search/app-search-catalog.client.ts"
  - "services/search-analytics-service/src/search/app-search-catalog.ts"
  - "services/search-analytics-service/src/search/cricket-browse-selection.ts"
  - "services/search-analytics-service/src/search/cricket-player-availability.client.ts"
  - "services/search-analytics-service/src/search/search-football-ids.ts"
  - "services/search-analytics-service/src/search/search-rank.ts"
  - "services/search-analytics-service/src/search/search.schema.ts"
  - "services/search-analytics-service/src/search/search.service.ts"
  - "services/search-analytics-service/src/search/sport-trending.client.ts"
  - "services/search-analytics-service/src/utils/app-schedule-visibility.ts"
  - "services/search-analytics-service/src/utils/asset-url.ts"
  - "services/search-analytics-service/src/utils/logger.ts"
  - "services/search-analytics-service/src/utils/player-portrait.ts"
unattached_dependencies:
  - "services/search-analytics-service/src/utils/player-portrait.ts:L1 \u2192 ../data/verified-player-portraits.json \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [search-analytics-service--search-search-routes-audit.txt](../evidence/search-analytics-service--search-search-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/search-analytics-service/src/search/search.routes.ts | 41 | N | L6 \| const \| searchRoutes | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/cache/search-cache.ts | 80 | N | L11 \| function \| searchCacheKey; L26 \| function \| cachedSearch | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/cache/search-memory-cache.ts | 29 | N | L2 \| class \| SearchMemoryCache | 0/0/0/1/0/0 | N |
| services/search-analytics-service/src/config/env.config.ts | 53 | N | L52 \| const \| env | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/config/redis.config.ts | 16 | N | L5 \| const \| redisClient | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/config/supabase.config.ts | 7 | N | L4 \| const \| supabaseAdmin | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/http/api-error.ts | 11 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/search/app-search-catalog.client.ts | 39 | N | L7 \| function \| fetchAppSearchCatalog | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/search/app-search-catalog.ts | 99 | N | L6 \| type \| AppSearchCatalog; L10 \| function \| catalogFootballPlayerMatches; L13 \| type \| CatalogRequest; L22 \| function \| catalogContains; L41 \| function \| loadAppSearchCatalog | 2/0/0/2/0/0 | N |
| services/search-analytics-service/src/search/cricket-browse-selection.ts | 23 | N | L2 \| function \| cricketBrowseCountry; L9 \| function \| selectCricketBrowsePlayers; L18 \| function \| selectCricketBrowseTeams | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/search/cricket-player-availability.client.ts | 53 | N | L4 \| type \| CricketPlayerAvailability; L8 \| function \| fetchAvailableCricketPlayers | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/search/search-football-ids.ts | 348 | N | L4 \| function \| optaFootballSearchPersonId; L14 \| function \| soccerdataFootballSearchPersonId; L22 \| function \| footballSearchFeedPersonId; L26 \| function \| foldFootballSearchName; L41 \| function \| footballSearchSignificantLastName; L51 \| function \| footballSearchLastNames; L59 \| function \| indexFootballSearchTwins; L91 \| function \| footballSearchTwinNames; L105 \| function \| footballSearchMetricsIds; L136 \| type \| AvailableFootballSearchPlayer; L147 \| function \| retainAvailableFootballSearchRows; L213 \| type \| FootballPlayerAvailability; L221 \| function \| combineFootballSearchRows; L249 \| function \| dedupeFootballSearchRows; L312 \| function \| footballSearchDisplayName; L333 \| function \| footballSearchLogoUrl | 0/0/0/3/0/0 | N |
| services/search-analytics-service/src/search/search-rank.ts | 22 | N | L6 \| function \| rankSearchMatches | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/search/search.schema.ts | 53 | N | L6 \| const \| SPORT_SLUGS; L7 \| type \| SportSlug; L9 \| const \| SPORT_IDS; L14 \| const \| SportSlugSchema; L19 \| function \| sportIdFor; L23 \| const \| SearchQuerySchema; L40 \| type \| SearchQuery; L42 \| const \| TrendingQuerySchema; L52 \| type \| TrendingQuery | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/search/search.service.ts | 593 | Y | L35 \| type \| SearchResult; L62 \| type \| TrendingPlayer; L74 \| type \| TrendingTeam; L83 \| type \| TrendingResult; L172 \| class \| SearchService; L592 \| const \| searchService | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/search/sport-trending.client.ts | 133 | N | L5 \| type \| SportTrendingPlayer; L15 \| type \| SportTrendingTeam; L44 \| function \| fetchSportTrending; L117 \| function \| fillTrendingWithFallback | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/utils/app-schedule-visibility.ts | 176 | N | L117 \| function \| filterSuppressedScheduleMatches; L121 \| function \| filterSuppressedTournaments; L125 \| const \| filterAppVisibleSchedule; L126 \| const \| filterAppVisibleLeagues; L128 \| function \| isAppVisibleScheduleItem; L132 \| function \| filterAppVisiblePlayerStats; L148 \| function \| filterAppVisibleLeagueScreenPayload | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/utils/asset-url.ts | 42 | N | L19 \| function \| buildAssetUrl | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/utils/logger.ts | 10 | N | L3 \| const \| logger | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/utils/player-portrait.ts | 25 | N | L3 \| function \| portraitNameKey; L11 \| function \| resolvePlayerPortrait; L20 \| function \| verifiedPortraitMap | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/search-analytics-service/src/search/search-football-ids.ts:L36 NAME_PARTICLES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/search-analytics-service/src/search/search-football-ids.ts:L39 NAME_SUFFIXES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/search-analytics-service/src/utils/app-schedule-visibility.ts:L9 SUPPRESSED_OPTA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/search-analytics-service/src/utils/asset-url.ts:L4 DEAD_CDN_HOSTS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 8 | GET | /all | inline-handler |
| 26 | GET | /trending | inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["search.routes.ts"]
 class M0 {
 }
 class M1["search-cache.ts"]
 class M1 {
  <<Outlier>>
  +cachedSearch()
  +readCache()
  +searchCacheKey()
  +sleep()
 }
 class M2["search-memory-cache.ts"]
 class M2 {
  <<Outlier>>
  <<Untyped>>
 }
 class M3["env.config.ts"]
 class M3 {
 }
 class M4["redis.config.ts"]
 class M4 {
 }
 class M5["supabase.config.ts"]
 class M5 {
 }
 class M6["api-error.ts"]
 class M6 {
 }
 class M7["app-search-catalog.client.ts"]
 class M7 {
  <<Outlier>>
  +fetchAppSearchCatalog()
 }
 class M8["app-search-catalog.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
  +loadAppSearchCatalog()
  +add()
  +catalogContains()
  +visibleCricketLeague()
 }
 class M9["cricket-browse-selection.ts"]
 class M9 {
  +selectCricketBrowsePlayers()
  +cricketBrowseCountry()
  +selectCricketBrowseTeams()
 }
 class M10["cricket-player-availability.client.ts"]
 class M10 {
  +fetchAvailableCricketPlayers()
 }
 class M11["search-football-ids.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
  +dedupeFootballSearchRows()
  +retainAvailableFootballSearchRows()
  +indexFootballSearchTwins()
  +combineFootballSearchRows()
 }
 class M12["search-rank.ts"]
 class M12 {
  +rankSearchMatches()
 }
 class M13["search.schema.ts"]
 class M13 {
  +sportIdFor()
  +firstValue()
 }
 class M14["search.service.ts"]
 class M14 {
  <<Outlier>>
  +dedupeByName()
  +searchNameKey()
  +scorePlayer()
  +scoreTeam()
 }
 class M15["sport-trending.client.ts"]
 class M15 {
  <<Outlier>>
  +fetchSportTrending() FAT_72_LOC
  +fillTrendingWithFallback()
  +normalizeCards()
 }
 class M16["app-schedule-visibility.ts"]
 class M16 {
  +isWomenOrTestMatch()
  +collectText()
  +filterAppVisibleLeagueScreenPayload()
  +filterAppVisiblePlayerStats()
 }
 class M17["asset-url.ts"]
 class M17 {
  +buildAssetUrl()
  +usableCdnBase()
 }
 class M18["logger.ts"]
 class M18 {
 }
 class M19["player-portrait.ts"]
 class M19 {
  +resolvePlayerPortrait()
  +portraitNameKey()
  +verifiedPortraitMap()
 }
 M0 ..> M1 : import L2
 M0 ..> M13 : import L3
 M0 ..> M14 : import L4
 M1 ..> M2 : import L1
 M1 ..> M3 : import L3
 M1 ..> M4 : import L4
 M1 ..> M18 : import L5
 M4 ..> M3 : import L2
 M4 ..> M18 : import L3
 M5 ..> M3 : import L2
 M7 ..> M3 : import L1
 M7 ..> M6 : import L2
 M7 ..> M13 : import L3
 M7 ..> M8 : import L4
 M8 ..> M12 : import L1
 M8 ..> M16 : import L2
 M8 ..> M13 : import L3
 M10 ..> M3 : import L1
 M10 ..> M18 : import L2
 M13 ..> M3 : import L2
 M14 ..> M9 : import L1
 M14 ..> M7 : import L2
 M14 ..> M8 : import L3
 M14 ..> M19 : import L4
 M14 ..> M3 : import L5
 M14 ..> M12 : import L6
 M14 ..> M5 : import L7
 M14 ..> M6 : import L8
 M14 ..> M17 : import L9
 M14 ..> M18 : import L10
 M14 ..> M13 : import L11
 M14 ..> M15 : import L18
 M14 ..> M16 : import L19
 M14 ..> M11 : import L20
 M14 ..> M10 : import L30
 M15 ..> M3 : import L1
 M15 ..> M18 : import L2
 M15 ..> M13 : import L3
 M17 ..> M3 : import L1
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
 Logic["Inspected orchestration - A068"]:::outlier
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
| `true` at services/search-analytics-service/src/search/search.routes.ts:L20 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `data` at services/search-analytics-service/src/search/search.routes.ts:L20 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["search.routes.ts"]:::outlier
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
| A068-01 | STATEFUL_MEMORY_CACHE | MEDIUM | services/search-analytics-service/src/cache/search-cache.ts:L8 | inflight | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A068-02 | TS_SPEC_VIOLATION | LOW | services/search-analytics-service/src/cache/search-memory-cache.ts:L21 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A068-03 | STATEFUL_MEMORY_CACHE | MEDIUM | services/search-analytics-service/src/cache/search-memory-cache.ts:L3 | entries | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A068-04 | STATEFUL_MEMORY_CACHE | MEDIUM | services/search-analytics-service/src/search/app-search-catalog.client.ts:L5 | cached, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A068-05 | TS_SPEC_VIOLATION | LOW | services/search-analytics-service/src/search/app-search-catalog.ts:L5 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A068-06 | TS_SPEC_VIOLATION | LOW | services/search-analytics-service/src/search/search-football-ids.ts:L45 | source type boundary | NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A068-07 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/search-analytics-service/src/search/search.service.ts:L1 | search.service.ts | 593 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A068-08 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/search-analytics-service/src/search/sport-trending.client.ts:L44 | fetchSportTrending | 72 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |

Diagram outlier parity: Module/Logic maps to A068-01, A068-02, A068-03, A068-04, A068-05, A068-06, A068-07, A068-08. State maps to A068-01, A068-03, A068-04.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.get(key) | READ | UNKNOWN (file not attached) | N | services/search-analytics-service/src/cache/search-cache.ts:L18 |
| CACHE | redisClient.set(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/search-analytics-service/src/cache/search-cache.ts:L43 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/search-analytics-service/src/cache/search-cache.ts:L61 |
| CACHE | redisClient.get(lockKey) | READ | UNKNOWN (file not attached) | N | services/search-analytics-service/src/cache/search-cache.ts:L69 |
| CACHE | redisClient.del(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/search-analytics-service/src/cache/search-cache.ts:L69 |
| CACHE | cached.get(key) | READ | UNKNOWN (file not attached) | N | services/search-analytics-service/src/search/app-search-catalog.client.ts:L10 |
| CACHE | cached.set(key) | WRITE | UNKNOWN (file not attached) | N | services/search-analytics-service/src/search/app-search-catalog.client.ts:L26 |
| RELATIONAL_DB | supabaseAdmin.from('players') | READ | UNKNOWN (file not attached) | N | services/search-analytics-service/src/search/search.service.ts:L180 |
| RELATIONAL_DB | supabaseAdmin.from('players') | READ | UNKNOWN (file not attached) | N | services/search-analytics-service/src/search/search.service.ts:L195 |
| RELATIONAL_DB | supabaseAdmin.from('players') | READ | UNKNOWN (file not attached) | N | services/search-analytics-service/src/search/search.service.ts:L225 |
| RELATIONAL_DB | supabaseAdmin.from('teams') | READ | UNKNOWN (file not attached) | N | services/search-analytics-service/src/search/search.service.ts:L237 |
| RELATIONAL_DB | supabaseAdmin.from('tournaments') | READ | UNKNOWN (file not attached) | N | services/search-analytics-service/src/search/search.service.ts:L258 |
| RELATIONAL_DB | supabaseAdmin.from('players') | READ | UNKNOWN (file not attached) | N | services/search-analytics-service/src/search/search.service.ts:L415 |
| RELATIONAL_DB | supabaseAdmin.from('teams') | READ | UNKNOWN (file not attached) | N | services/search-analytics-service/src/search/search.service.ts:L425 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=21, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/search-analytics-service/src/search/search.routes.ts | fad924eb6508b2022c4de57552b3d7691714986b63b97553ea466182e4867d60 |
| services/search-analytics-service/src/cache/search-cache.ts | 9701906adbc1c63634311a77f6c5bd46608fcbac8bc1c4d4e9e5fd7d723d657a |
| services/search-analytics-service/src/cache/search-memory-cache.ts | b5e6d47c9c2e9a90761c2261b4e823c7b0dc8130be18b820f15c3451a51d9172 |
| services/search-analytics-service/src/config/env.config.ts | 5c98c4bfbc875a9ac16b73421f965b6cdc6b3d79e963a7a5a31dc4bf45f55367 |
| services/search-analytics-service/src/config/redis.config.ts | 4d2ae140d8a220fb04c86cc7a835c74cfc6d0a6c43754cd1bd624d9087fa85d1 |
| services/search-analytics-service/src/config/supabase.config.ts | f265ea10299e455a0bb161c179259eb39f3a01c00990dc7d16f33730a2d92c03 |
| services/search-analytics-service/src/http/api-error.ts | e91ff6e71443cb96399768971b09ad841407f852144ae335bccccdfc8dadc562 |
| services/search-analytics-service/src/search/app-search-catalog.client.ts | 6bb23abe2ab9301606fac23f57b0dfd4daada021bc2b08aaa5ab4e121255b9d6 |
| services/search-analytics-service/src/search/app-search-catalog.ts | b4559cfd56627f88b18f5377585ce3458a4872811e34390b3219cfa1cf3c5e94 |
| services/search-analytics-service/src/search/cricket-browse-selection.ts | ce8fa97aefeb278caada1a242d6946222543a57c18c14f2837f21766d76633ae |
| services/search-analytics-service/src/search/cricket-player-availability.client.ts | bdf4508b9c0d9c09dae9378aa598449f41e2bc7b2d977da480f224f324ec7cda |
| services/search-analytics-service/src/search/search-football-ids.ts | 2f5ae741d241a7a2b162473583d61743be73982d9acd488504b1525223e05ed7 |
| services/search-analytics-service/src/search/search-rank.ts | 4ad83fe7ad1908f2732aa0ce9a2bb2c074209ce9b5876c601c74607658c10f31 |
| services/search-analytics-service/src/search/search.schema.ts | c087e0321405e7d3b65ac494b2ebc2bcfb7df0b9df2c9c8a49d9308b0833f4ce |
| services/search-analytics-service/src/search/search.service.ts | cd013400213de0b621f5dbfd9464aab3f1cfe74c055faad3e5ad3d903857b86a |
| services/search-analytics-service/src/search/sport-trending.client.ts | b3d86f8d794ddac5e660a0ff980a8ca595bd3b8cd272c3610fb38d081fcccef9 |
| services/search-analytics-service/src/utils/app-schedule-visibility.ts | d28e23f2564b911514ea06bbdee80f62759aba196d748790c69ac9c34e719d03 |
| services/search-analytics-service/src/utils/asset-url.ts | 2d4e286b990a202bbdca8d8224b98d1c240a3ae84a5e0aced00811df4b650fbc |
| services/search-analytics-service/src/utils/logger.ts | 30528478467777b4e150d7f94126a9d561ee6c6cf8de17c5e1f0749ff0b8e237 |
| services/search-analytics-service/src/utils/player-portrait.ts | 5fa18ba6479c5084a9f0b644ff0c5356e1c0671098376294c097e6a28e1b4b70 |
