# cricket-home-warmup.service.ts — services/schedule-match-service audit

```yaml
deploy_unit: "services/schedule-match-service"
flow_name: "services-cricket-home-warmup-service"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: match-schedule
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/schedule-match-service/src/services/cricket-home-warmup.service.ts"
  - "services/schedule-match-service/src/cache/cache-registry.service.ts"
  - "services/schedule-match-service/src/cache/match-feature.keys.ts"
  - "services/schedule-match-service/src/config/env.config.ts"
  - "services/schedule-match-service/src/config/redis.config.ts"
  - "services/schedule-match-service/src/dtos/query-filter.dto.ts"
  - "services/schedule-match-service/src/services/cricket-driver-cards.ts"
  - "services/schedule-match-service/src/services/cricket-home-warmup-query.ts"
  - "services/schedule-match-service/src/services/cricket-initial-standings.ts"
  - "services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts"
  - "services/schedule-match-service/src/services/cricket-team-metrics-warmup.service.ts"
  - "services/schedule-match-service/src/services/match-hydration.service.ts"
  - "services/schedule-match-service/src/services/match-query.service.ts"
  - "services/schedule-match-service/src/utils/cricket-performance-points.ts"
  - "services/schedule-match-service/src/utils/live-opta-scorecard.ts"
  - "services/schedule-match-service/src/utils/logger.ts"
  - "services/schedule-match-service/src/utils/match-home-feed.ts"
  - "services/schedule-match-service/src/utils/match-insight.ts"
  - "services/schedule-match-service/src/utils/pagination.ts"
  - "services/schedule-match-service/src/utils/performers-extractor.ts"
  - "services/schedule-match-service/src/utils/persistent-cricket-results.ts"
  - "services/schedule-match-service/src/utils/s3-schedule-fixture.ts"
  - "services/schedule-match-service/src/utils/scorecard-calculator.ts"
  - "services/schedule-match-service/src/utils/sdapi-venue.ts"
unattached_dependencies:
  - "services/schedule-match-service/src/dtos/query-filter.dto.ts:L2 \u2192 ../utils/date-range \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-initial-standings.ts:L1 \u2192 ./opta-metrics.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts:L3 \u2192 ../utils/cricket-tmcl \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics-warmup.service.ts:L2 \u2192 ../utils/cricket-tmcl \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics-warmup.service.ts:L6 \u2192 ../utils/cricket-team-metrics-ttl \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-hydration.service.ts:L1 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L24 \u2192 ../utils/date-range \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L30 \u2192 ../utils/league-utils \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L31 \u2192 ../utils/primary-cricket-selectors \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L33 \u2192 ../utils/tournament-id \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L38 \u2192 ../utils/ingestion-schedule-matches \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L39 \u2192 ../utils/fixture-feed-matches \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L40 \u2192 ../utils/schedule-fixture-collapse \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L41 \u2192 ../utils/schedule-scorecard-status \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L42 \u2192 ../utils/app-schedule-visibility \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L47 \u2192 ../utils/match-status \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L51 \u2192 ../utils/sort-matches-near-now \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L52 \u2192 ./competition-priority \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L56 \u2192 ./opta-metrics.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L57 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L58 \u2192 ./cricket-win-probability.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L59 \u2192 ../utils/schedule-catalog-merge \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/utils/live-opta-scorecard.ts:L2 \u2192 ./match-status \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/utils/persistent-cricket-results.ts:L1 \u2192 ./match-status \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/utils/s3-schedule-fixture.ts:L1 \u2192 ./league-utils \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [schedule-match-service--services-cricket-home-warmup-service-audit.txt](../evidence/schedule-match-service--services-cricket-home-warmup-service-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/schedule-match-service/src/services/cricket-home-warmup.service.ts | 77 | N | L14 \| named-export \| cricketHomeWarmupQuery; L23 \| function \| warmCricketHomeOnce; L45 \| function \| startCricketHomeWarmup | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/cache/cache-registry.service.ts | 102 | N | L10 \| class \| CacheRegistryService; L101 \| const \| cacheRegistryService | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/cache/match-feature.keys.ts | 97 | N | L11 \| const \| matchFeatureKeys | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/config/env.config.ts | 85 | N | L84 \| const \| env | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/config/redis.config.ts | 49 | N | L6 \| const \| redisClient; L29 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/dtos/query-filter.dto.ts | 108 | N | L25 \| const \| MatchesQuerySchema; L63 \| const \| StandingsQuerySchema; L88 \| const \| HomeDayQuerySchema; L99 \| const \| LeaguesQuerySchema; L104 \| type \| MatchesQueryDTO; L105 \| type \| StandingsQueryDTO; L106 \| type \| HomeDayQueryDTO; L107 \| type \| LeaguesQueryDTO | 1/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-driver-cards.ts | 109 | N | L5 \| type \| DriverCards; L6 \| type \| DriverCardSources; L20 \| function \| buildCricketDriverCards; L73 \| function \| driverCardsScope; L76 \| function \| getCricketDriverCards; L87 \| class \| CricketDriverCardsWarmup | 4/0/0/3/0/0 | N |
| services/schedule-match-service/src/services/cricket-home-warmup-query.ts | 19 | N | L9 \| function \| cricketHomeWarmupQuery | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-initial-standings.ts | 25 | N | L4 \| function \| initialBblStandings | 2/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts | 271 | N | L20 \| type \| CricketTeamPrewarmTarget; L27 \| type \| CricketPlayerPrewarmTarget; L38 \| type \| CricketMetricsPrewarmState; L44 \| type \| CricketMetricsPrewarmOptions; L66 \| function \| createCricketMetricsPrewarmState; L82 \| type \| CricketPrewarmFixture; L90 \| function \| cricketPrewarmFixtures; L145 \| function \| runCricketMetricsPrewarm; L247 \| function \| scheduleCricketMetricsPrewarm | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-team-metrics-warmup.service.ts | 231 | N | L15 \| named-export \| CricketTeamMetricsRefresh; L17 \| type \| TeamMetricsWarmer; L28 \| type \| TeamMetricsWarmupState; L37 \| function \| createTeamMetricsWarmupState; L58 \| function \| toTeamMetricsWarmMatches; L112 \| function \| flushTeamMetricsWarmup; L120 \| type \| TeamMetricsWarmupOptions; L190 \| function \| scheduleCricketTeamMetricsWarmup | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/match-hydration.service.ts | 79 | N | L7 \| class \| MatchHydrationService; L78 \| const \| matchHydrationService | 5/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/match-query.service.ts | 1456 | Y | L92 \| type \| MatchListItem; L179 \| type \| LeagueSummary; L186 \| class \| MatchQueryService; L1455 \| const \| matchQueryService | 48/0/0/3/1/0 | N |
| services/schedule-match-service/src/utils/cricket-performance-points.ts | 170 | N | L2 \| const \| PERFORMANCE_RULES; L56 \| type \| PointsFormat; L57 \| type \| PointsInnings; L74 \| function \| oversToLegalBalls; L79 \| function \| calculatePerformancePoints; L146 \| function \| eligibleCricketDriver; L153 \| function \| rankTeamPerformers; L167 \| function \| selectTeamPerformers | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/live-opta-scorecard.ts | 281 | N | L4 \| const \| OPTA_C14_SCORECARD_SOURCE; L7 \| function \| needsScorecardDismissalDetails; L16 \| function \| isUsableLiveOptaScorecard; L32 \| function \| readLiveOptaScorecard; L54 \| function \| limitedOversChaseFinished; L76 \| function \| statusFromScorecardPayload; L104 \| function \| detailsFromLiveOptaScorecard; L143 \| function \| shouldReuseMatchDetailHttpCache; L239 \| function \| teamScoresFromScorecard; L257 \| function \| applyScorecardScoresToMatch | 4/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/logger.ts | 17 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/match-home-feed.ts | 242 | N | L1 \| type \| MatchQuote; L9 \| type \| MatchNewsItem; L76 \| function \| buildMatchQuotes; L146 \| function \| buildMatchNews | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/match-insight.ts | 169 | N | L1 \| type \| MatchInsight; L28 \| function \| readCachedPitchReport; L113 \| function \| buildMatchInsight | 0/0/0/1/0/0 | N |
| services/schedule-match-service/src/utils/pagination.ts | 21 | N | L1 \| type \| PaginationMeta; L10 \| function \| calculatePagination | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/performers-extractor.ts | 344 | N | L32 \| function \| contestantIdsEqual; L38 \| function \| collectPlayers; L46 \| function \| peopleFromSquadFeed; L72 \| function \| coerceCachedLineups; L111 \| function \| lineupHasNamedPlayers; L160 \| function \| toClientLineupsPayload; L268 \| function \| extractPreMatchPerformers | 43/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/persistent-cricket-results.ts | 12 | N | L6 \| function \| isPersistentCricketResult | 1/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/s3-schedule-fixture.ts | 156 | N | L5 \| function \| mapS3ScheduleFixture | 6/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/scorecard-calculator.ts | 188 | N | L40 \| function \| calculatePerformanceFromScorecard | 12/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/sdapi-venue.ts | 20 | N | L5 \| type \| ScheduleVenue; L11 \| function \| mapSdapiVenue | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts:L64 ODI_GAME_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/utils/live-opta-scorecard.ts:L69 LIVE_STATUS_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/utils/live-opta-scorecard.ts:L70 COMPLETED_STATUS_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/utils/persistent-cricket-results.ts:L4 RETAINED_RESULT_CALENDARS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 49 | startHydrationWorkerLoop | join(__dirname, '../scripts/hydrate-s3-cache.js') | Invocation/enablement UNKNOWN |
| 72 | setInterval | () => { void tick(); } | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["cricket-home-warmup.service.ts"]
 class M0 {
  +startCricketHomeWarmup()
  +warmCricketHomeOnce()
 }
 class M1["cache-registry.service.ts"]
 class M1 {
 }
 class M2["match-feature.keys.ts"]
 class M2 {
 }
 class M3["env.config.ts"]
 class M3 {
 }
 class M4["redis.config.ts"]
 class M4 {
  +awaitRedisReady()
 }
 class M5["query-filter.dto.ts"]
 class M5 {
  <<Outlier>>
  <<Untyped>>
 }
 class M6["cricket-driver-cards.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
  +buildCricketDriverCards()
  +getCricketDriverCards()
  +player()
  +driverCardsScope()
 }
 class M7["cricket-home-warmup-query.ts"]
 class M7 {
  +cricketHomeWarmupQuery()
  +shiftUtcDate()
 }
 class M8["cricket-initial-standings.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
  +initialBblStandings()
 }
 class M9["cricket-metrics-prewarm.service.ts"]
 class M9 {
  <<Outlier>>
  +runCricketMetricsPrewarm() FAT_97_LOC
  +cricketPrewarmFixtures()
  +scheduleCricketMetricsPrewarm()
  +defaultTargets()
 }
 class M10["cricket-team-metrics-warmup.service.ts"]
 class M10 {
  +scheduleCricketTeamMetricsWarmup()
  +toTeamMetricsWarmMatches()
  +queueTeamRefresh()
  +pump()
 }
 class M11["match-hydration.service.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
 }
 class M12["match-query.service.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +getStaticPlayerName()
 }
 class M13["cricket-performance-points.ts"]
 class M13 {
  <<Outlier>>
  +calculatePerformancePoints() FAT_66_LOC
  +rankTeamPerformers()
  +eligibleCricketDriver()
  +oversToLegalBalls()
 }
 class M14["live-opta-scorecard.ts"]
 class M14 {
  <<Outlier>>
  <<Untyped>>
  +detailsFromLiveOptaScorecard()
  +applyScorecardScoresToMatch()
  +statusFromScorecardPayload()
  +readLiveOptaScorecard()
 }
 class M15["logger.ts"]
 class M15 {
 }
 class M16["match-home-feed.ts"]
 class M16 {
  <<Outlier>>
  +buildMatchNews() FAT_96_LOC
  +buildMatchQuotes() FAT_69_LOC
  +abbr()
  +namedPlayers()
 }
 class M17["match-insight.ts"]
 class M17 {
  <<Outlier>>
  <<Untyped>>
  +buildMatchInsight()
  +upcomingFromTeamsAndPlayers()
  +readCachedPitchReport()
  +namedPlayers()
 }
 class M18["pagination.ts"]
 class M18 {
  +calculatePagination()
 }
 class M19["performers-extractor.ts"]
 class M19 {
  <<Outlier>>
  <<Untyped>>
  +normalizeSides()
  +toClientLineupsPayload()
  +extractPreMatchPerformers()
  +mapLineupPlayer()
 }
 class M20["persistent-cricket-results.ts"]
 class M20 {
  <<Outlier>>
  <<Untyped>>
  +isPersistentCricketResult()
 }
 class M21["s3-schedule-fixture.ts"]
 class M21 {
  <<Outlier>>
  <<Untyped>>
  +mapS3ScheduleFixture() FAT_151_LOC
 }
 class M22["scorecard-calculator.ts"]
 class M22 {
  <<Outlier>>
  <<Untyped>>
  +calculatePerformanceFromScorecard() FAT_148_LOC
  +asArray()
  +inningsList()
  +battingRows()
 }
 class M23["sdapi-venue.ts"]
 class M23 {
  +mapSdapiVenue()
 }
 M0 ..> M6 : import L1
 M0 ..> M1 : import L4
 M0 ..> M3 : import L5
 M0 ..> M4 : import L6
 M0 ..> M12 : import L7
 M0 ..> M7 : import L8
 M0 ..> M15 : import L9
 M0 ..> M18 : import L10
 M0 ..> M10 : import L11
 M0 ..> M9 : import L12
 M1 ..> M4 : import L3
 M1 ..> M15 : import L4
 M1 ..> M2 : import L5
 M4 ..> M15 : import L3
 M4 ..> M3 : import L4
 M6 ..> M13 : import L1
 M7 ..> M5 : import L1
 M9 ..> M15 : import L2
 M10 ..> M15 : import L1
 M11 ..> M1 : import L2
 M11 ..> M2 : import L3
 M11 ..> M3 : import L4
 M11 ..> M15 : import L5
 M12 ..> M8 : import L1
 M12 ..> M20 : import L3
 M12 ..> M21 : import L4
 M12 ..> M11 : import L7
 M12 ..> M19 : import L8
 M12 ..> M17 : import L9
 M12 ..> M16 : import L10
 M12 ..> M22 : import L11
 M12 ..> M14 : import L12
 M12 ..> M23 : import L18
 M12 ..> M1 : import L19
 M12 ..> M2 : import L20
 M12 ..> M3 : import L21
 M12 ..> M4 : import L22
 M12 ..> M5 : import L23
 M12 ..> M15 : import L32
 M14 ..> M2 : import L1
 M15 ..> M3 : import L2
 M21 ..> M23 : import L2
 M22 ..> M12 : import L1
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
 Logic["Inspected orchestration - A063"]:::outlier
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
 Module["cricket-home-warmup.service.ts"]:::outlier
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
| A063-01 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/dtos/query-filter.dto.ts:L64 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A063-02 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-driver-cards.ts:L4 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A063-03 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/cricket-driver-cards.ts:L89 | retryAt | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A063-04 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-initial-standings.ts:L4 | source type boundary | EXPLICIT_ANY=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A063-05 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts:L145 | runCricketMetricsPrewarm | 97 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A063-06 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/match-hydration.service.ts:L16 | source type boundary | EXPLICIT_ANY=5 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A063-07 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/match-query.service.ts:L1 | match-query.service.ts | 1456 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A063-08 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/match-query.service.ts:L77 | source type boundary | EXPLICIT_ANY=48; NON_NULL_ASSERT=3; CJS_IN_TS=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A063-09 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/match-query.service.ts:L189 | backgroundResultCards | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A063-10 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/utils/cricket-performance-points.ts:L79 | calculatePerformancePoints | 66 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A063-11 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/live-opta-scorecard.ts:L7 | source type boundary | EXPLICIT_ANY=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A063-12 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/utils/match-home-feed.ts:L76 | buildMatchQuotes | 69 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A063-13 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/match-insight.ts:L82 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A063-14 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/performers-extractor.ts:L10 | source type boundary | EXPLICIT_ANY=43 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A063-15 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/persistent-cricket-results.ts:L6 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A063-16 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/utils/s3-schedule-fixture.ts:L5 | mapS3ScheduleFixture | 151 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A063-17 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/s3-schedule-fixture.ts:L5 | source type boundary | EXPLICIT_ANY=6 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A063-18 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/utils/scorecard-calculator.ts:L40 | calculatePerformanceFromScorecard | 148 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A063-19 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/scorecard-calculator.ts:L3 | source type boundary | EXPLICIT_ANY=12 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A063-01, A063-02, A063-03, A063-04, A063-05, A063-06, A063-07, A063-08, A063-09, A063-10, A063-11, A063-12, A063-13, A063-14, A063-15, A063-16, A063-17, A063-18, A063-19. State maps to A063-03, A063-09.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.get(sourceCacheKey(key)) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/cache/cache-registry.service.ts:L28 |
| CACHE | redisClient.set(sourceCacheKey(key)) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/cache/cache-registry.service.ts:L76 |
| CACHE | redisClient.del(sourceCacheKey(key)) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/cache/cache-registry.service.ts:L87 |
| RELATIONAL_DB | this.supabase.from('matches') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L320 |
| RELATIONAL_DB | this.supabase.from('players') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L437 |
| RELATIONAL_DB | this.supabase.from('matches') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L1144 |
| RELATIONAL_DB | this.supabase.from('player_match_stats') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L1151 |
| CACHE | redisClient.set(snapshotKey) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L1434 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=25, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/schedule-match-service/src/services/cricket-home-warmup.service.ts | 4e67a48b13825253ded6d2377cffb9fed17bc1f335127a25f0b3646cf1f71952 |
| services/schedule-match-service/src/cache/cache-registry.service.ts | 80353ddfeab59679256a9acda72c2bc6c31ed2e85f9ec8f9e89cc3c2a181479c |
| services/schedule-match-service/src/cache/match-feature.keys.ts | 31835b8752c1638dc566b6f9e1515514ac02f1de1f92422ac5c547270f12a5f1 |
| services/schedule-match-service/src/config/env.config.ts | ccb6886d02a75d96b8a1a270ab4b1ec5887dfff937273f4c941c4c0581a895dc |
| services/schedule-match-service/src/config/redis.config.ts | 78412eea36830f19758252a90f190f3b2ee9ea4418e14d8483761f4d276f9d58 |
| services/schedule-match-service/src/dtos/query-filter.dto.ts | b7463e0afa7005a976205e64dce92fc03a542f418fab56dde400c321559130f8 |
| services/schedule-match-service/src/services/cricket-driver-cards.ts | 924f86f26cff3d8dd94cca2fdf8db9c65e3f9698f0fbd2a8a2c5e75a3598034d |
| services/schedule-match-service/src/services/cricket-home-warmup-query.ts | 86b0a95ab86c7f7323d0b71716e705357850720fed20b249a6abaf57534445c0 |
| services/schedule-match-service/src/services/cricket-initial-standings.ts | f534891032355d6c390121e91b7eb873b54a3f7420ec8b73ff38ea695622e047 |
| services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts | 7a09ac84e1085903c083b4e8c24b441788a8ceaa38d99a4ea84e9748c26f7ea1 |
| services/schedule-match-service/src/services/cricket-team-metrics-warmup.service.ts | 8a6ebb79590eb0daa703c0e7411c9e30cf604081ebd09c62c71ea69ba9cfe70c |
| services/schedule-match-service/src/services/match-hydration.service.ts | 4cfda112b2c03b34486c8f2cfddf041ae65c082f78b4bcfb6f4a6cae2c0170f3 |
| services/schedule-match-service/src/services/match-query.service.ts | 9dc31d0292032d7d623e909e5fc4ea9c77375041a211d2ce858cd7571aaf14d3 |
| services/schedule-match-service/src/utils/cricket-performance-points.ts | 627d471ae5b9c237f9f180a4794577d635c5b4178f8a6b79ff9f46083c51f02c |
| services/schedule-match-service/src/utils/live-opta-scorecard.ts | d6b21b559e80c754064aef3219a28b6bfc3cbcbcd12cbda87e69e17168b6aadc |
| services/schedule-match-service/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
| services/schedule-match-service/src/utils/match-home-feed.ts | 381fac2aec4ad71466099bb8c8e9a4c8ad0a8804d1a663bf86f1665c4dff6968 |
| services/schedule-match-service/src/utils/match-insight.ts | 31d382b5055b7e54cdb416d22623a2bc1d05d7eefb8a879a2c9d39b1688b3325 |
| services/schedule-match-service/src/utils/pagination.ts | e249fc564c05397b5528f614a625a45e78686753d055943cfa4374a3914a1404 |
| services/schedule-match-service/src/utils/performers-extractor.ts | fefdca240b56e27a4e2ab25257d99461718dabf823a9a0cfd34211c701b7f777 |
| services/schedule-match-service/src/utils/persistent-cricket-results.ts | 612bbf5d0ecb3fa44e32260642bae7470c9ecbb9bf76930496fc5baa1ce4b1cd |
| services/schedule-match-service/src/utils/s3-schedule-fixture.ts | cec18d4fc4c9124739fc501fd3b7e2d9f4936d7dc8e0b2316d25b4c9221fc12b |
| services/schedule-match-service/src/utils/scorecard-calculator.ts | cced30a57b4ab3a346572897891ae9ef9660f83187eb34b5575d044cdd4fae66 |
| services/schedule-match-service/src/utils/sdapi-venue.ts | 381219460d7dc2be9902a1cf545eea131afae165344022613b741c287c0b55a9 |
