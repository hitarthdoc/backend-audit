# index.ts — services/schedule-match-service audit

```yaml
deploy_unit: "services/schedule-match-service"
flow_name: "index"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: index
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/schedule-match-service/src/index.ts"
  - "services/schedule-match-service/src/cache/cache-registry.service.ts"
  - "services/schedule-match-service/src/config/env.config.ts"
  - "services/schedule-match-service/src/config/redis.config.ts"
  - "services/schedule-match-service/src/services/cricket-driver-cards.ts"
  - "services/schedule-match-service/src/services/cricket-home-warmup-query.ts"
  - "services/schedule-match-service/src/services/cricket-home-warmup.service.ts"
  - "services/schedule-match-service/src/services/cricket-initial-standings.ts"
  - "services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts"
  - "services/schedule-match-service/src/services/cricket-team-metrics-warmup.service.ts"
  - "services/schedule-match-service/src/services/google-cricket-browser.ts"
  - "services/schedule-match-service/src/services/google-cricket-win-probability.service.ts"
  - "services/schedule-match-service/src/services/match-query.service.ts"
  - "services/schedule-match-service/src/services/official-squad-discovery.ts"
  - "services/schedule-match-service/src/services/official-squad-optional-object.ts"
  - "services/schedule-match-service/src/services/official-squad-scraper.ts"
  - "services/schedule-match-service/src/services/official-squad-sources.ts"
  - "services/schedule-match-service/src/services/official-squad-store.ts"
  - "services/schedule-match-service/src/services/official-squad-worker.ts"
  - "services/schedule-match-service/src/utils/logger.ts"
  - "services/schedule-match-service/src/utils/match-status.ts"
  - "services/schedule-match-service/src/utils/pagination.ts"
  - "services/schedule-match-service/src/utils/persistent-cricket-results.ts"
  - "services/schedule-match-service/src/utils/s3-schedule-fixture.ts"
unattached_dependencies:
  - "services/schedule-match-service/src/index.ts:L6 \u2192 ./app \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/cache/cache-registry.service.ts:L5 \u2192 ./match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-driver-cards.ts:L1 \u2192 ../utils/cricket-performance-points \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-home-warmup-query.ts:L1 \u2192 ../dtos/query-filter.dto \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-initial-standings.ts:L1 \u2192 ./opta-metrics.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts:L3 \u2192 ../utils/cricket-tmcl \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics-warmup.service.ts:L2 \u2192 ../utils/cricket-tmcl \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics-warmup.service.ts:L6 \u2192 ../utils/cricket-team-metrics-ttl \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L7 \u2192 ./match-hydration.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L8 \u2192 ../utils/performers-extractor \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L9 \u2192 ../utils/match-insight \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L10 \u2192 ../utils/match-home-feed \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L11 \u2192 ../utils/scorecard-calculator \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L12 \u2192 ../utils/live-opta-scorecard \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L18 \u2192 ../utils/sdapi-venue \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L20 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L23 \u2192 ../dtos/query-filter.dto \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L24 \u2192 ../utils/date-range \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L30 \u2192 ../utils/league-utils \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L31 \u2192 ../utils/primary-cricket-selectors \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L33 \u2192 ../utils/tournament-id \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L38 \u2192 ../utils/ingestion-schedule-matches \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L39 \u2192 ../utils/fixture-feed-matches \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L40 \u2192 ../utils/schedule-fixture-collapse \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L41 \u2192 ../utils/schedule-scorecard-status \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L42 \u2192 ../utils/app-schedule-visibility \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L51 \u2192 ../utils/sort-matches-near-now \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L52 \u2192 ./competition-priority \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L56 \u2192 ./opta-metrics.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L57 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L58 \u2192 ./cricket-win-probability.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L59 \u2192 ../utils/schedule-catalog-merge \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/official-squad-discovery.ts:L1 \u2192 ./official-match-squad \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/official-squad-discovery.ts:L2 \u2192 ./official-squad-index \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/official-squad-sources.ts:L1 \u2192 ../utils/cricket-official-t20-squads.json \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/official-squad-sources.ts:L2 \u2192 ../utils/cricket-official-odi-squads.json \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/utils/s3-schedule-fixture.ts:L1 \u2192 ./league-utils \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/utils/s3-schedule-fixture.ts:L2 \u2192 ./sdapi-venue \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [schedule-match-service--index-audit.txt](../evidence/schedule-match-service--index-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/schedule-match-service/src/index.ts | 94 | N | None | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/cache/cache-registry.service.ts | 102 | N | L10 \| class \| CacheRegistryService; L101 \| const \| cacheRegistryService | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/config/env.config.ts | 85 | N | L84 \| const \| env | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/config/redis.config.ts | 49 | N | L6 \| const \| redisClient; L29 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-driver-cards.ts | 109 | N | L5 \| type \| DriverCards; L6 \| type \| DriverCardSources; L20 \| function \| buildCricketDriverCards; L73 \| function \| driverCardsScope; L76 \| function \| getCricketDriverCards; L87 \| class \| CricketDriverCardsWarmup | 4/0/0/3/0/0 | N |
| services/schedule-match-service/src/services/cricket-home-warmup-query.ts | 19 | N | L9 \| function \| cricketHomeWarmupQuery | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-home-warmup.service.ts | 77 | N | L14 \| named-export \| cricketHomeWarmupQuery; L23 \| function \| warmCricketHomeOnce; L45 \| function \| startCricketHomeWarmup | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-initial-standings.ts | 25 | N | L4 \| function \| initialBblStandings | 2/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts | 271 | N | L20 \| type \| CricketTeamPrewarmTarget; L27 \| type \| CricketPlayerPrewarmTarget; L38 \| type \| CricketMetricsPrewarmState; L44 \| type \| CricketMetricsPrewarmOptions; L66 \| function \| createCricketMetricsPrewarmState; L82 \| type \| CricketPrewarmFixture; L90 \| function \| cricketPrewarmFixtures; L145 \| function \| runCricketMetricsPrewarm; L247 \| function \| scheduleCricketMetricsPrewarm | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-team-metrics-warmup.service.ts | 231 | N | L15 \| named-export \| CricketTeamMetricsRefresh; L17 \| type \| TeamMetricsWarmer; L28 \| type \| TeamMetricsWarmupState; L37 \| function \| createTeamMetricsWarmupState; L58 \| function \| toTeamMetricsWarmMatches; L112 \| function \| flushTeamMetricsWarmup; L120 \| type \| TeamMetricsWarmupOptions; L190 \| function \| scheduleCricketTeamMetricsWarmup | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/google-cricket-browser.ts | 75 | N | L24 \| function \| closeGoogleCricketBrowser; L30 \| function \| scrapeGoogleCricketProbability | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/google-cricket-win-probability.service.ts | 138 | N | L5 \| type \| GoogleWinProbability; L8 \| type \| GoogleCricketTarget; L13 \| type \| GoogleMatchCard; L14 \| type \| ProbabilityTable; L17 \| function \| parseGoogleProbabilityTable; L31 \| function \| googleCricketSearchUrl; L41 \| function \| selectGoogleMatch; L64 \| class \| GoogleCricketWinProbabilityService; L137 \| const \| googleCricketWinProbability | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/match-query.service.ts | 1456 | Y | L92 \| type \| MatchListItem; L179 \| type \| LeagueSummary; L186 \| class \| MatchQueryService; L1455 \| const \| matchQueryService | 48/0/0/3/1/0 | N |
| services/schedule-match-service/src/services/official-squad-discovery.ts | 113 | N | L5 \| type \| DiscoveryTarget; L15 \| function \| squadDiscoveryQuery; L18 \| function \| officialArticle; L33 \| function \| validateDiscoveredContext; L57 \| function \| extractDiscoveredSquad; L80 \| function \| discoverSquad; L107 \| function \| mergeSquadDocuments | 5/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/official-squad-optional-object.ts | 12 | N | L4 \| function \| readOptionalSquadObject | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/official-squad-scraper.ts | 83 | N | L2 \| type \| SquadSource; L8 \| type \| SquadDocument; L9 \| const \| normalizeName; L10 \| function \| articleText; L16 \| function \| extractSquad; L41 \| function \| selectScrapedSquad; L55 \| function \| dueCalendarIds; L67 \| function \| assertSquadCoverage | 8/0/0/1/0/0 | N |
| services/schedule-match-service/src/services/official-squad-sources.ts | 40 | N | L5 \| function \| seededOfficialSources; L14 \| const \| officialHosts; L24 \| function \| fetchOfficialPage | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/official-squad-store.ts | 41 | N | L7 \| function \| officialSquadStore; L15 \| function \| readScrapedSquads; L37 \| function \| officialSquadRevision | 1/0/0/2/0/0 | N |
| services/schedule-match-service/src/services/official-squad-worker.ts | 131 | N | L18 \| function \| runOfficialSquadSync; L124 \| function \| startOfficialSquadSync | 12/0/0/4/0/0 | N |
| services/schedule-match-service/src/utils/logger.ts | 17 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/match-status.ts | 135 | N | L6 \| type \| MatchStatusBucket; L51 \| const \| STALE_UPCOMING_AFTER_MS; L53 \| function \| normalizeMatchStatusBucket; L65 \| function \| parseStartTimeUtcMs; L89 \| function \| effectiveMatchStatusBucket; L106 \| function \| matchStatusSatisfiesFilter | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/pagination.ts | 21 | N | L1 \| type \| PaginationMeta; L10 \| function \| calculatePagination | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/persistent-cricket-results.ts | 12 | N | L6 \| function \| isPersistentCricketResult | 1/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/s3-schedule-fixture.ts | 156 | N | L5 \| function \| mapS3ScheduleFixture | 6/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts:L64 ODI_GAME_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/services/official-squad-sources.ts:L14 officialHosts: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/utils/match-status.ts:L8 LIVE: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/utils/match-status.ts:L30 UPCOMING: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/utils/match-status.ts:L32 COMPLETED: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/utils/persistent-cricket-results.ts:L4 RETAINED_RESULT_CALENDARS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 82 | setInterval(() => void warmTeams(), 6 * 60 * 60 * 1000).unref |  | Invocation/enablement UNKNOWN |
| 82 | setInterval | () => void warmTeams() | Invocation/enablement UNKNOWN |
| 84 | setInterval(() => void refreshFormIndexes(), 10 * 60 * 1000).unref |  | Invocation/enablement UNKNOWN |
| 84 | setInterval | () => void refreshFormIndexes() | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["index.ts"]
 class M0 {
  +bootstrap()
  +registerShutdownHandlers()
 }
 class M1["cache-registry.service.ts"]
 class M1 {
 }
 class M2["env.config.ts"]
 class M2 {
 }
 class M3["redis.config.ts"]
 class M3 {
  +awaitRedisReady()
 }
 class M4["cricket-driver-cards.ts"]
 class M4 {
  <<Outlier>>
  <<Untyped>>
  +buildCricketDriverCards()
  +getCricketDriverCards()
  +player()
  +driverCardsScope()
 }
 class M5["cricket-home-warmup-query.ts"]
 class M5 {
  +cricketHomeWarmupQuery()
  +shiftUtcDate()
 }
 class M6["cricket-home-warmup.service.ts"]
 class M6 {
  +startCricketHomeWarmup()
  +warmCricketHomeOnce()
 }
 class M7["cricket-initial-standings.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
  +initialBblStandings()
 }
 class M8["cricket-metrics-prewarm.service.ts"]
 class M8 {
  <<Outlier>>
  +runCricketMetricsPrewarm() FAT_97_LOC
  +cricketPrewarmFixtures()
  +scheduleCricketMetricsPrewarm()
  +defaultTargets()
 }
 class M9["cricket-team-metrics-warmup.service.ts"]
 class M9 {
  +scheduleCricketTeamMetricsWarmup()
  +toTeamMetricsWarmMatches()
  +queueTeamRefresh()
  +pump()
 }
 class M10["google-cricket-browser.ts"]
 class M10 {
  +scrapeGoogleCricketProbability()
  +getBrowser()
  +closeGoogleCricketBrowser()
 }
 class M11["google-cricket-win-probability.service.ts"]
 class M11 {
  <<Outlier>>
  +selectGoogleMatch()
  +parseGoogleProbabilityTable()
  +googleCricketSearchUrl()
  +normalize()
 }
 class M12["match-query.service.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +getStaticPlayerName()
 }
 class M13["official-squad-discovery.ts"]
 class M13 {
  <<Outlier>>
  <<Untyped>>
  +discoverSquad()
  +validateDiscoveredContext()
  +extractDiscoveredSquad()
  +officialArticle()
 }
 class M14["official-squad-optional-object.ts"]
 class M14 {
  +readOptionalSquadObject()
 }
 class M15["official-squad-scraper.ts"]
 class M15 {
  <<Outlier>>
  <<Untyped>>
  +extractSquad()
  +assertSquadCoverage()
  +selectScrapedSquad()
  +dueCalendarIds()
 }
 class M16["official-squad-sources.ts"]
 class M16 {
  +fetchOfficialPage()
  +seededOfficialSources()
 }
 class M17["official-squad-store.ts"]
 class M17 {
  <<Outlier>>
  <<Untyped>>
  +readScrapedSquads()
  +officialSquadStore()
  +officialSquadRevision()
 }
 class M18["official-squad-worker.ts"]
 class M18 {
  <<Outlier>>
  <<Untyped>>
  +runOfficialSquadSync() FAT_106_LOC
  +startOfficialSquadSync()
 }
 class M19["logger.ts"]
 class M19 {
 }
 class M20["match-status.ts"]
 class M20 {
  +matchStatusSatisfiesFilter()
  +scoreLooksLikePlay()
  +effectiveMatchStatusBucket()
  +normalizeMatchStatusBucket()
 }
 class M21["pagination.ts"]
 class M21 {
  +calculatePagination()
 }
 class M22["persistent-cricket-results.ts"]
 class M22 {
  <<Outlier>>
  <<Untyped>>
  +isPersistentCricketResult()
 }
 class M23["s3-schedule-fixture.ts"]
 class M23 {
  <<Outlier>>
  <<Untyped>>
  +mapS3ScheduleFixture() FAT_151_LOC
 }
 M0 ..> M18 : import L1
 M0 ..> M11 : import L3
 M0 ..> M10 : import L4
 M0 ..> M2 : import L7
 M0 ..> M3 : import L8
 M0 ..> M6 : import L9
 M0 ..> M19 : import L10
 M0 ..> M12 : import L11
 M1 ..> M3 : import L3
 M1 ..> M19 : import L4
 M3 ..> M19 : import L3
 M3 ..> M2 : import L4
 M6 ..> M4 : import L1
 M6 ..> M1 : import L4
 M6 ..> M2 : import L5
 M6 ..> M3 : import L6
 M6 ..> M12 : import L7
 M6 ..> M5 : import L8
 M6 ..> M19 : import L9
 M6 ..> M21 : import L10
 M6 ..> M9 : import L11
 M6 ..> M8 : import L12
 M8 ..> M19 : import L2
 M9 ..> M19 : import L1
 M10 ..> M11 : import L2
 M11 ..> M19 : import L2
 M11 ..> M20 : import L3
 M12 ..> M7 : import L1
 M12 ..> M22 : import L3
 M12 ..> M23 : import L4
 M12 ..> M1 : import L19
 M12 ..> M2 : import L21
 M12 ..> M3 : import L22
 M12 ..> M19 : import L32
 M12 ..> M20 : import L47
 M13 ..> M15 : import L3
 M13 ..> M16 : import L4
 M16 ..> M15 : import L3
 M17 ..> M15 : import L3
 M18 ..> M14 : import L1
 M18 ..> M13 : import L2
 M18 ..> M3 : import L5
 M18 ..> M19 : import L6
 M18 ..> M16 : import L8
 M18 ..> M15 : import L9
 M18 ..> M17 : import L10
 M19 ..> M2 : import L2
 M22 ..> M20 : import L1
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
 Logic["Inspected orchestration - A059"]:::outlier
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
| A059-01 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-driver-cards.ts:L4 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A059-02 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/cricket-driver-cards.ts:L89 | retryAt | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A059-03 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-initial-standings.ts:L4 | source type boundary | EXPLICIT_ANY=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A059-04 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts:L145 | runCricketMetricsPrewarm | 97 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A059-05 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/google-cricket-win-probability.service.ts:L66 | pending | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A059-06 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/match-query.service.ts:L1 | match-query.service.ts | 1456 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A059-07 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/match-query.service.ts:L77 | source type boundary | EXPLICIT_ANY=48; NON_NULL_ASSERT=3; CJS_IN_TS=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A059-08 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/match-query.service.ts:L189 | backgroundResultCards | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A059-09 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/official-squad-discovery.ts:L23 | source type boundary | EXPLICIT_ANY=5 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A059-10 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/official-squad-scraper.ts:L6 | source type boundary | EXPLICIT_ANY=8; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A059-11 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/official-squad-store.ts:L15 | source type boundary | EXPLICIT_ANY=1; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A059-12 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/official-squad-store.ts:L5 | pending, memory | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A059-13 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/official-squad-worker.ts:L18 | runOfficialSquadSync | 106 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A059-14 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/official-squad-worker.ts:L29 | source type boundary | EXPLICIT_ANY=12; NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A059-15 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/persistent-cricket-results.ts:L6 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A059-16 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/utils/s3-schedule-fixture.ts:L5 | mapS3ScheduleFixture | 151 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A059-17 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/s3-schedule-fixture.ts:L5 | source type boundary | EXPLICIT_ANY=6 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A059-01, A059-02, A059-03, A059-04, A059-05, A059-06, A059-07, A059-08, A059-09, A059-10, A059-11, A059-12, A059-13, A059-14, A059-15, A059-16, A059-17. State maps to A059-02, A059-05, A059-08, A059-12.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.get(sourceCacheKey(key)) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/cache/cache-registry.service.ts:L28 |
| CACHE | redisClient.set(sourceCacheKey(key)) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/cache/cache-registry.service.ts:L76 |
| CACHE | redisClient.del(sourceCacheKey(key)) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/cache/cache-registry.service.ts:L87 |
| CACHE | redis.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/google-cricket-win-probability.service.ts:L97 |
| CACHE | redis.set(ˋ${key}:pollˋ) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/google-cricket-win-probability.service.ts:L110 |
| CACHE | redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/google-cricket-win-probability.service.ts:L128 |
| RELATIONAL_DB | this.supabase.from('matches') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L320 |
| RELATIONAL_DB | this.supabase.from('players') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L437 |
| RELATIONAL_DB | this.supabase.from('matches') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L1144 |
| RELATIONAL_DB | this.supabase.from('player_match_stats') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L1151 |
| CACHE | redisClient.set(snapshotKey) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L1434 |
| OBJECT_STORE | store.read(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/official-squad-optional-object.ts:L5 |
| OBJECT_STORE | store.read(ˋ${id}.json.gzˋ) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/official-squad-store.ts:L23 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/official-squad-worker.ts:L48 |
| OBJECT_STORE | store.write(ˋ${calendar}.json.gzˋ) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/official-squad-worker.ts:L113 |
| OBJECT_STORE | store.write(ˋstatus/${calendar}.json.gzˋ) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/official-squad-worker.ts:L114 |
| OBJECT_STORE | store.write(ˋstatus/${calendar}.json.gzˋ) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/official-squad-worker.ts:L117 |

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
| services/schedule-match-service/src/index.ts | 0c43c552fde6a1effe052be6ecff1a7d10391dbe11f1409293e355b5846c73ef |
| services/schedule-match-service/src/cache/cache-registry.service.ts | 80353ddfeab59679256a9acda72c2bc6c31ed2e85f9ec8f9e89cc3c2a181479c |
| services/schedule-match-service/src/config/env.config.ts | ccb6886d02a75d96b8a1a270ab4b1ec5887dfff937273f4c941c4c0581a895dc |
| services/schedule-match-service/src/config/redis.config.ts | 78412eea36830f19758252a90f190f3b2ee9ea4418e14d8483761f4d276f9d58 |
| services/schedule-match-service/src/services/cricket-driver-cards.ts | 924f86f26cff3d8dd94cca2fdf8db9c65e3f9698f0fbd2a8a2c5e75a3598034d |
| services/schedule-match-service/src/services/cricket-home-warmup-query.ts | 86b0a95ab86c7f7323d0b71716e705357850720fed20b249a6abaf57534445c0 |
| services/schedule-match-service/src/services/cricket-home-warmup.service.ts | 4e67a48b13825253ded6d2377cffb9fed17bc1f335127a25f0b3646cf1f71952 |
| services/schedule-match-service/src/services/cricket-initial-standings.ts | f534891032355d6c390121e91b7eb873b54a3f7420ec8b73ff38ea695622e047 |
| services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts | 7a09ac84e1085903c083b4e8c24b441788a8ceaa38d99a4ea84e9748c26f7ea1 |
| services/schedule-match-service/src/services/cricket-team-metrics-warmup.service.ts | 8a6ebb79590eb0daa703c0e7411c9e30cf604081ebd09c62c71ea69ba9cfe70c |
| services/schedule-match-service/src/services/google-cricket-browser.ts | 02a139da816ced0958a3be92c753acccdbd3a876b0943c227887519c5413e9b1 |
| services/schedule-match-service/src/services/google-cricket-win-probability.service.ts | ac1945badd36763e1593be0c70e6544d8af6856fdcee277395105699a2579fc5 |
| services/schedule-match-service/src/services/match-query.service.ts | 9dc31d0292032d7d623e909e5fc4ea9c77375041a211d2ce858cd7571aaf14d3 |
| services/schedule-match-service/src/services/official-squad-discovery.ts | 7674a940db5012c3594503ef510888d4690cdb3ee40145e460347f6f3f412132 |
| services/schedule-match-service/src/services/official-squad-optional-object.ts | 34dfb52dbadadde77f9e5f9eda55fe8eb3c372be8d396785ca77042a785b5b0f |
| services/schedule-match-service/src/services/official-squad-scraper.ts | e49b9155e1f02ad23d72c017a891d3241fa817ccc692a125c9334d668ea28f72 |
| services/schedule-match-service/src/services/official-squad-sources.ts | fc151fbbc77a0c51840796790bcccb5d270beddf8522598f1fc22671c915717e |
| services/schedule-match-service/src/services/official-squad-store.ts | c9d3c314fd6120df14331d12c941cf636e87658794bceaa95a67792c539d43f5 |
| services/schedule-match-service/src/services/official-squad-worker.ts | 7b4831b22f0ef70e4a49a036d5f67823ed97670f4f14100acc26d8c3e57fde1c |
| services/schedule-match-service/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
| services/schedule-match-service/src/utils/match-status.ts | 167eeba73b372b403af038cb68290bd7ac5d9b98170c7ddbd52e39dfcb1d560d |
| services/schedule-match-service/src/utils/pagination.ts | e249fc564c05397b5528f614a625a45e78686753d055943cfa4374a3914a1404 |
| services/schedule-match-service/src/utils/persistent-cricket-results.ts | 612bbf5d0ecb3fa44e32260642bae7470c9ecbb9bf76930496fc5baa1ce4b1cd |
| services/schedule-match-service/src/utils/s3-schedule-fixture.ts | cec18d4fc4c9124739fc501fd3b7e2d9f4936d7dc8e0b2316d25b4c9221fc12b |
