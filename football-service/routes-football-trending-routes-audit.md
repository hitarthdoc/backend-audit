# football-trending.routes.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "routes-football-trending-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: football-trending-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/routes/football-trending.routes.ts"
  - "services/football-service/src/cache/match-feature.keys.ts"
  - "services/football-service/src/config/env.config.ts"
  - "services/football-service/src/config/redis.config.ts"
  - "services/football-service/src/controllers/football-trending.controller.ts"
  - "services/football-service/src/services/football-home-schedule.service.ts"
  - "services/football-service/src/services/football-player-names.ts"
  - "services/football-service/src/services/football-trending.service.ts"
  - "services/football-service/src/services/match-calendar.service.ts"
  - "services/football-service/src/utils/logger.ts"
  - "services/football-service/src/utils/trending-rank.ts"
unattached_dependencies:
  - "services/football-service/src/services/football-home-schedule.service.ts:L1 \u2192 ../utils/optional-feed \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L2 \u2192 ./football-player-card-value \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L3 \u2192 ./football-transfer-value \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L4 \u2192 ./football-results-scraper \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L5 \u2192 ./football-saved-venues \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L6 \u2192 ./football-public-venue \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L7 \u2192 ./football-match-venue \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L9 \u2192 ./captured-football-result-rows \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L10 \u2192 ../cache/football-schedule.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L11 \u2192 ../cache/cache-registry.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L14 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L15 \u2192 ../utils/sdapi-contestant \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L16 \u2192 ../utils/football-placeholder-team \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L24 \u2192 ./football-competition-priority \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L29 \u2192 ./live-f24-event-store.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L30 \u2192 ./football-team-names \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L31 \u2192 ./opta-archive-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L32 \u2192 ./opta-schedule-fixture-map \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L33 \u2192 ./football-motm.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L38 \u2192 ./football-win-probability.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L43 \u2192 ./football-home-players-watch \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L50 \u2192 ./football-streaming-scrape.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L55 \u2192 ./opta-archive-gev.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L1 \u2192 ./football-match-venue \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L3 \u2192 ../cache/football-schedule.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L5 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L9 \u2192 ../utils/football-competition-name \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L10 \u2192 ../utils/football-placeholder-team \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L16 \u2192 ./football-competition-priority \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L22 \u2192 ../utils/sdapi-contestant \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L31 \u2192 ./football-motm \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--routes-football-trending-routes-audit.txt](../evidence/football-service--routes-football-trending-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/routes/football-trending.routes.ts | 9 | N | L4 \| const \| footballTrendingRouter | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/match-feature.keys.ts | 45 | N | L4 \| const \| matchFeatureKeys | 0/0/0/0/0/0 | N |
| services/football-service/src/config/env.config.ts | 130 | N | L129 \| const \| env | 0/0/0/0/0/0 | N |
| services/football-service/src/config/redis.config.ts | 44 | N | L8 \| const \| redisClient; L32 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/football-service/src/controllers/football-trending.controller.ts | 26 | N | L6 \| class \| FootballTrendingController; L25 \| const \| footballTrendingController | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-home-schedule.service.ts | 1207 | Y | L57 \| type \| FootballHomeSchedule; L71 \| type \| FootballScheduleMode; L73 \| type \| FootballHomeScheduleOptions; L77 \| type \| FootballCalendarReader; L85 \| type \| LiveF24ScheduleOverlay; L89 \| type \| LiveScoreReader; L94 \| function \| hasFootballScore; L101 \| function \| hydrateLiveFootballScores; L152 \| function \| footballMatchKickoffMs; L163 \| function \| footballScheduleRowIsLiveNow; L196 \| function \| footballScheduleDay; L213 \| function \| retainFootballDriverFees; L223 \| const \| DEFAULT_FOOTBALL_SCHEDULE_DAYS; L224 \| const \| MAX_FOOTBALL_SCHEDULE_DAYS; L225 \| const \| LIVE_SCORE_FETCH_CONCURRENCY; L234 \| type \| HomeScheduleCache; L239 \| function \| footballHomeEnvelopeKey; L251 \| function \| footballHomeLastGoodKey; L259 \| function \| homeScheduleHasMatches; L268 \| function \| homeScheduleLooksCurrent; L295 \| const \| FOOTBALL_LEAGUE_LOOKBACK_DAYS; L297 \| function \| footballLeagueScheduleAnchor; L301 \| function \| homeEnvelopeTtlSeconds; L313 \| function \| uniqueScheduleMatches; L329 \| function \| isValidScheduleDate; L335 \| function \| parseScheduleDays; L343 \| function \| parseScheduleMode; L421 \| class \| FootballHomeScheduleService; L1177 \| const \| footballHomeScheduleService | 0/0/0/8/0/0 | N |
| services/football-service/src/services/football-player-names.ts | 206 | N | L4 \| type \| NameRow; L12 \| function \| footballNameKey; L23 \| function \| pickFootballShortName; L41 \| function \| footballProfileDisplayName; L51 \| function \| footballCardDisplayName; L67 \| class \| FootballPlayerNames; L136 \| const \| footballPlayerNames; L140 \| function \| attachFootballPlayerNames | 4/0/0/3/0/0 | N |
| services/football-service/src/services/football-trending.service.ts | 201 | N | L25 \| type \| FootballTrendingResult; L112 \| class \| FootballTrendingService; L200 \| const \| footballTrendingService | 0/0/0/0/0/0 | N |
| services/football-service/src/services/match-calendar.service.ts | 659 | Y | L33 \| type \| MatchSummaryItem; L119 \| type \| FootballCalendarResult; L127 \| const \| FOOTBALL_CALENDAR_LOOKBACK_DAYS; L128 \| const \| FOOTBALL_CALENDAR_FORWARD_DAYS; L138 \| type \| CalendarMatchFetcher; L143 \| type \| CalendarRedis; L161 \| function \| calendarSlateMissedNearTerm; L174 \| function \| footballCalendarWindow; L185 \| function \| footballRawCalendarKey; L196 \| function \| parseCalendarMatchList; L236 \| function \| optaMatchIsInPlay; L247 \| function \| formatMatchSummary; L391 \| class \| MatchCalendarService; L658 \| const \| matchCalendarService | 2/0/0/2/0/0 | N |
| services/football-service/src/utils/logger.ts | 15 | N | L3 \| const \| logger | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/trending-rank.ts | 151 | N | L5 \| type \| FootballTrendingPlayer; L15 \| type \| FootballTrendingTeam; L24 \| type \| ScoredFootballPlayer; L34 \| type \| ScoredFootballTeam; L41 \| function \| scoreLiveFixture; L45 \| function \| scoreUpcomingFixture; L49 \| function \| scoreDrivingPlayer; L63 \| function \| scorePlayersToWatch; L85 \| function \| mergeFootballPlayers; L102 \| function \| mergeFootballTeams; L119 \| function \| toFootballTrendingPlayers; L136 \| function \| toFootballTrendingTeams | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/football-service/src/services/football-player-names.ts:L138 SKIP: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 6 | GET | /trending | inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["football-trending.routes.ts"]
 class M0 {
 }
 class M1["match-feature.keys.ts"]
 class M1 {
 }
 class M2["env.config.ts"]
 class M2 {
 }
 class M3["redis.config.ts"]
 class M3 {
  +awaitRedisReady()
 }
 class M4["football-trending.controller.ts"]
 class M4 {
 }
 class M5["football-home-schedule.service.ts"]
 class M5 {
  <<Outlier>>
  <<Untyped>>
  +hydrateLiveFootballScores()
  +summaryFromLiveF24()
  +homeScheduleLooksCurrent()
  +uniqueScheduleMatches()
 }
 class M6["football-player-names.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
  +attachFootballPlayerNames() FAT_66_LOC
  +pickFootballShortName()
  +footballCardDisplayName()
  +footballNameKey()
 }
 class M7["football-trending.service.ts"]
 class M7 {
  <<Outlier>>
  +selectSlate()
  +readJsonCache()
  +extractPlayersToWatch()
  +teamCode()
 }
 class M8["match-calendar.service.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
  +formatMatchSummary() FAT_91_LOC
  +paginateCalendar()
  +parseCalendarMatchList()
  +calendarSlateMissedNearTerm()
 }
 class M9["logger.ts"]
 class M9 {
 }
 class M10["trending-rank.ts"]
 class M10 {
  +mergeFootballPlayers()
  +mergeFootballTeams()
  +toFootballTrendingPlayers()
  +scorePlayersToWatch()
 }
 M0 ..> M4 : import L2
 M3 ..> M2 : import L3
 M3 ..> M9 : import L4
 M4 ..> M6 : import L1
 M4 ..> M7 : import L3
 M4 ..> M9 : import L4
 M5 ..> M2 : import L12
 M5 ..> M3 : import L13
 M5 ..> M9 : import L17
 M5 ..> M8 : import L18
 M6 ..> M2 : import L1
 M7 ..> M3 : import L2
 M7 ..> M1 : import L3
 M7 ..> M9 : import L4
 M7 ..> M5 : import L5
 M7 ..> M8 : import L9
 M7 ..> M10 : import L10
 M8 ..> M2 : import L4
 M8 ..> M3 : import L8
 M8 ..> M9 : import L15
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
 Logic["Inspected orchestration - A023"]:::outlier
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
| `false` at services/football-service/src/controllers/football-trending.controller.ts:L18 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'TRENDING_UNAVAILABLE', message: 'Trending temporarily unavailable' }` at services/football-service/src/controllers/football-trending.controller.ts:L19 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["football-trending.routes.ts"]:::outlier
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
| A023-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-home-schedule.service.ts:L1 | football-home-schedule.service.ts | 1207 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A023-02 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-home-schedule.service.ts:L219 | source type boundary | NON_NULL_ASSERT=8 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A023-03 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-home-schedule.service.ts:L422 | inFlight, fixtureCatalogWrites, fixtureCatalogReads, responseEnrichments, cachedRefreshes, cachedRefreshedAt, pendingResultAwards, pendingResultAwardWorkers, recentResultAwardAttempts, watchRefreshAt | 10 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A023-04 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-player-names.ts:L140 | attachFootballPlayerNames | 66 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A023-05 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-names.ts:L143 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A023-06 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-player-names.ts:L68 | cache, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A023-07 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-trending.service.ts:L113 | FootballTrendingService.getTrending | 85 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A023-08 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L1 | match-calendar.service.ts | 659 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A023-09 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/match-calendar.service.ts:L212 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A023-10 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L392 | inFlight | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |

Diagram outlier parity: Module/Logic maps to A023-01, A023-02, A023-03, A023-04, A023-05, A023-06, A023-07, A023-08, A023-09, A023-10. State maps to A023-03, A023-06, A023-10.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L455 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L459 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L466 |
| CACHE | this.cache.get(ˋ${key}:initializedˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L471 |
| CACHE | this.cache.set(ˋ${key}:initializedˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L495 |
| CACHE | this.cachedRefreshedAt.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L525 |
| CACHE | this.cachedRefreshedAt.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L527 |
| CACHE | this.cachedRefreshes.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L543 |
| CACHE | this.cache!.get(footballPlayerCardValueKey(id)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L562 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L1086 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L1105 |
| CACHE | this.cache.set(lastGoodKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L1107 |
| CACHE | this.cache.set(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L1120 |
| CACHE | this.cache.del(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L1130 |
| CACHE | this.cache.get(keyOf(key)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L78 |
| CACHE | this.cache.get(k) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L85 |
| CACHE | this.cache.get(keyOf(k)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L104 |
| CACHE | this.cache.set(keyOf(k)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L125 |
| CACHE | redisClient.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-trending.service.ts:L52 |
| CACHE | this.redis.del(ˋ${cacheKey}:recoveredˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L497 |
| CACHE | this.redis.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L600 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L614 |
| CACHE | this.redis.set(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L622 |
| CACHE | this.redis.del(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L631 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=12, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/football-service/src/routes/football-trending.routes.ts | 212c805b905bef7fa9aa7f1271816af6bc94abf2c85a5213b6876e1053b7bea4 |
| services/football-service/src/cache/match-feature.keys.ts | 324acf28a4ad2091d06b0c54a77f18d26e1a2e85df941a6d8c105815d8748cde |
| services/football-service/src/config/env.config.ts | 97e27b6e58d38ebc38bf209c8594097ddfae70ffae252ba288dfcff2a6a78ba3 |
| services/football-service/src/config/redis.config.ts | 4e043a837350ab28104da39c0147972869d0df600dd085acb599ade91be5c24e |
| services/football-service/src/controllers/football-trending.controller.ts | 19fc2a46210524f0869c61ba782c952d40a5bde672c7bd37f2c106cfdb789300 |
| services/football-service/src/services/football-home-schedule.service.ts | 5d1b06c8b795376686eb8ea2dd891959550c701ad6ffba1c39a4ca7176073842 |
| services/football-service/src/services/football-player-names.ts | 90a2f6d5e2bc40247b56c2785bce8fcc69f6cd3afdbe44ec2cf209174b976964 |
| services/football-service/src/services/football-trending.service.ts | 957c015e22c0336cadb4062d0c4ff76484155a496bf4ff5c0c6f2b1bf5f72735 |
| services/football-service/src/services/match-calendar.service.ts | 8ee7589c352feb3ef11370cc64c163ef16c935b2ba80e3530a46899858bee510 |
| services/football-service/src/utils/logger.ts | a81974224457cfb885e016a668c3e3260611dba6506284f4f23b21bcf5e001b2 |
| services/football-service/src/utils/trending-rank.ts | 6b58a41761d9ef5e69d3ede09f863a156931991a68533460e65aac5fe4971fd9 |
