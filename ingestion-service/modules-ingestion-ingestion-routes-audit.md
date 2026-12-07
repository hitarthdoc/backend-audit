# ingestion.routes.ts — services/ingestion-service audit

```yaml
deploy_unit: "services/ingestion-service"
flow_name: "modules-ingestion-ingestion-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: ingestion-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "services/ingestion-service/src/modules/ingestion/ingestion.routes.ts"
  - "services/ingestion-service/src/config/env.js"
  - "services/ingestion-service/src/config/logger.js"
  - "services/ingestion-service/src/middlewares/auth.middleware.ts"
  - "services/ingestion-service/src/models/accuweatherHourlyForecast.ts"
  - "services/ingestion-service/src/models/accuweatherLocation.ts"
  - "services/ingestion-service/src/services/accuweather/accuweather.client.ts"
  - "services/ingestion-service/src/services/accuweather/request.client.ts"
  - "services/ingestion-service/src/services/cache/atomic-getdel.ts"
  - "services/ingestion-service/src/services/cache/redis.client.js"
  - "services/ingestion-service/src/services/delivery/delivery-store.service.ts"
  - "services/ingestion-service/src/services/ingestion/opta-daily-schedule-sync.service.ts"
  - "services/ingestion-service/src/services/ingestion/opta-fixture-entity-sync.ts"
  - "services/ingestion-service/src/services/ingestion/service-registry.ts"
  - "services/ingestion-service/src/services/ingestion/venue-master-sync.service.ts"
  - "services/ingestion-service/src/services/ingestion/venue-weather-sync.service.ts"
  - "services/ingestion-service/src/services/metrics/ingestion-metrics.ts"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts"
  - "services/ingestion-service/src/services/opta/opta-match-state.ts"
  - "services/ingestion-service/src/services/opta/opta-status-map.ts"
  - "services/ingestion-service/src/services/queue/opta-feed.queue.ts"
  - "services/ingestion-service/src/services/supabase/client.ts"
  - "services/ingestion-service/src/types/auth.ts"
  - "services/ingestion-service/src/utils/keyed-serial-executor.ts"
unattached_dependencies:
  - "services/ingestion-service/src/services/delivery/delivery-store.service.ts:L3 \u2192 ./delivery.types.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/ingestion/opta-daily-schedule-sync.service.ts:L2 \u2192 ../schedule/opta-daily.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/ingestion/opta-daily-schedule-sync.service.ts:L3 \u2192 ../schedule/enrich.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/ingestion/opta-daily-schedule-sync.service.ts:L8 \u2192 ../schedule/types.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/ingestion/opta-daily-schedule-sync.service.ts:L9 \u2192 ../../models/dailySchedule.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/ingestion/opta-fixture-entity-sync.ts:L3 \u2192 ../../data/dto/opta-fixture-entities.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/ingestion/opta-fixture-entity-sync.ts:L13 \u2192 ../../data/dao/opta-fixture-entities.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/ingestion/opta-fixture-entity-sync.ts:L14 \u2192 ../opta/parsers/c1-fixtures-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/ingestion/venue-master-sync.service.ts:L4 \u2192 ../supabase/venues.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/ingestion/venue-weather-sync.service.ts:L6 \u2192 ../supabase/venues.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/ingestion/venue-weather-sync.service.ts:L7 \u2192 ../schedule/enrich.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L2 \u2192 ../ingestion/chart-persistence.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L7 \u2192 ../../types/cricketTimeline.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L13 \u2192 ./scorecard.types.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L14 \u2192 ./parsers/c50-ball-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L15 \u2192 ./parsers/c14-summary-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L16 \u2192 ./parsers/c14-scorecard-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L17 \u2192 ./parsers/c14-lineups-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L21 \u2192 ./parsers/c6-manhattan-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L22 \u2192 ./parsers/c7-wagon-wheel-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L24 \u2192 ./parsers/c40-squads-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L25 \u2192 ./parsers/c30-feed-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L26 \u2192 ./parsers/c2-innings-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L27 \u2192 ./parsers/c1-fixtures-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L32 \u2192 ./parsers/c9-results-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L33 \u2192 ./parsers/c11-standings-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L34 \u2192 ./parsers/c10-rankings-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L35 \u2192 ./parsers/pe6-topperformers-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L36 \u2192 ./parsers/tm4-seasonstats-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L37 \u2192 ./parsers/tm2-standings-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L39 \u2192 ./parsers/c3-commentary-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L40 \u2192 ./parsers/c4-roundup-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L41 \u2192 ./parsers/c5-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L43 \u2192 ./cricket-timeline.transformer.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L48 \u2192 ../../utils/overs.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L49 \u2192 ../schedule/opta-daily.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L50 \u2192 ../schedule/enrich.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L51 \u2192 ../ingestion/team-metadata-sync.service.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L61 \u2192 ../supabase/venues.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L62 \u2192 ../supabase/players.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L67 \u2192 ../supabase/teams.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L68 \u2192 ./lineup.transformer.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L69 \u2192 ../notifications/notification-publisher.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L74 \u2192 ../notifications/live-score-push.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L75 \u2192 ../notifications/notification-event.types.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L76 \u2192 ./team-metrics.service.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L77 \u2192 ./arena-metrics.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L78 \u2192 ./sdapi.client.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L81 \u2192 ./c14-c50-pairing.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-match-state.ts:L6 \u2192 ./cricket-timeline.transformer.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-match-state.ts:L7 \u2192 ../schedule/enrich.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-match-state.ts:L10 \u2192 ./opta.types.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-match-state.ts:L19 \u2192 ../ingestion/match-charts.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-match-state.ts:L24 \u2192 ./scorecard.types.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/opta-match-state.ts:L25 \u2192 ../../types/cricketTimeline.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/queue/opta-feed.queue.ts:L4 \u2192 ./opta-feed-job.js \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [ingestion-service--modules-ingestion-ingestion-routes-audit.txt](../evidence/ingestion-service--modules-ingestion-ingestion-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/ingestion-service/src/modules/ingestion/ingestion.routes.ts | 38 | N | L5 \| const \| ingestionRouter | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/config/env.js | 88 | N | L76 \| const \| env | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/config/logger.js | 10 | N | L3 \| const \| logger | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/middlewares/auth.middleware.ts | 91 | N | L40 \| function \| verifyAccessToken; L52 \| function \| verifyBearerHeader; L57 \| function \| requireApiKey; L69 \| function \| requireAuth | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/models/accuweatherHourlyForecast.ts | 85 | N | L27 \| const \| accuweatherHourlyForecastSchema; L46 \| const \| accuweatherHourlyForecastListSchema; L48 \| type \| AccuweatherHourlyForecast; L52 \| type \| VenueWeatherPayload; L68 \| function \| toVenueWeatherPayload | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/models/accuweatherLocation.ts | 31 | N | L16 \| const \| accuweatherLocationSchema; L28 \| const \| accuweatherLocationListSchema; L30 \| type \| AccuweatherLocation | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/accuweather/accuweather.client.ts | 47 | N | L12 \| class \| AccuweatherClient | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/accuweather/request.client.ts | 65 | N | L10 \| class \| AccuweatherRequestClient | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/cache/atomic-getdel.ts | 27 | N | L9 \| function \| atomicGetDel | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/cache/redis.client.js | 134 | N | L4 \| const \| redis; L15 \| function \| bullMQConnectionOpts; L27 \| const \| pubRedis; L33 \| const \| cacheKey; L127 \| function \| setJson; L130 \| function \| getJson | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/services/delivery/delivery-store.service.ts | 21 | N | L7 \| class \| DeliveryStoreService | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/ingestion/opta-daily-schedule-sync.service.ts | 111 | N | L24 \| class \| OptaDailyScheduleSyncService | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/ingestion/opta-fixture-entity-sync.ts | 203 | N | L16 \| type \| OptaFixtureEntityWriter; L21 \| const \| MAX_C1_MATCH_BATCH_SIZE; L75 \| class \| OptaFixtureEntitySyncService | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/ingestion/service-registry.ts | 133 | N | L26 \| const \| accuweatherClient; L27 \| const \| venueMasterSyncService; L32 \| const \| venueWeatherSyncService; L37 \| const \| optaDailyScheduleSyncService; L44 \| const \| deliveryStoreService; L46 \| const \| optaFixtureEntitySyncService; L49 \| const \| optaIngestionService; L62 \| const \| optaFeedWorker | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/ingestion/venue-master-sync.service.ts | 176 | N | L6 \| class \| VenueMasterSyncService | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/ingestion/venue-weather-sync.service.ts | 208 | N | L19 \| class \| VenueWeatherSyncService | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/metrics/ingestion-metrics.ts | 188 | N | L106 \| function \| normaliseFeedType; L139 \| const \| ingestionMetrics; L187 \| named-export \| QueueSnapshot | 0/0/0/2/0/0 | N |
| services/ingestion-service/src/services/opta/opta-ingestion.service.ts | 2631 | Y | L106 \| class \| OptaIngestionService | 3/0/0/16/0/0 | N |
| services/ingestion-service/src/services/opta/opta-match-state.ts | 852 | Y | L32 \| function \| legalBallsFromOvers; L46 \| function \| legalBallsFromEconomy; L70 \| function \| mergeC14PlayerRow; L163 \| type \| StoredPlayerStats; L167 \| class \| OptaMatchStateService | 0/0/0/4/0/0 | N |
| services/ingestion-service/src/services/opta/opta-status-map.ts | 128 | N | L7 \| type \| SportradarLikeStatus; L29 \| function \| mapOptaStatus; L80 \| function \| mapOptaGameType | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/queue/opta-feed.queue.ts | 47 | N | L6 \| re-export \| ./opta-feed-job.js; L7 \| re-export \| ./opta-feed-job.js; L9 \| type \| OptaFallbackJobData; L18 \| type \| OptaQueueJobData; L20 \| const \| C50_FALLBACK_DELAY_MS; L22 \| function \| isOptaFallbackJob; L26 \| function \| c50FallbackJobId; L31 \| const \| optaFeedQueue; L41 \| function \| scheduleC50Fallback | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/supabase/client.ts | 60 | N | L10 \| function \| validateSupabaseAccessToken; L31 \| function \| getActiveTournamentIds | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/types/auth.ts | 7 | N | L1 \| type \| AuthContext | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/utils/keyed-serial-executor.ts | 41 | N | L9 \| function \| providerMatchSerialKey; L16 \| class \| KeyedSerialExecutor | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 7 | USE | DYNAMIC_OR_MIDDLEWARE | requireAuth |
| 11 | POST | /opta/sync/c30 | inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["ingestion.routes.ts"]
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
 class M4["accuweatherHourlyForecast.ts"]
 class M4 {
  +toVenueWeatherPayload()
 }
 class M5["accuweatherLocation.ts"]
 class M5 {
 }
 class M6["accuweather.client.ts"]
 class M6 {
 }
 class M7["request.client.ts"]
 class M7 {
 }
 class M8["atomic-getdel.ts"]
 class M8 {
  +atomicGetDel()
 }
 class M9["redis.client.js"]
 class M9 {
  <<Outlier>>
  +bullMQConnectionOpts()
  +getJson()
  +setJson()
 }
 class M10["delivery-store.service.ts"]
 class M10 {
 }
 class M11["opta-daily-schedule-sync.service.ts"]
 class M11 {
 }
 class M12["opta-fixture-entity-sync.ts"]
 class M12 {
  <<Outlier>>
  +dedupeFixtures()
  +requireCanonicalId()
  +tournamentForFixture()
  +uniqueByExternalId()
 }
 class M13["service-registry.ts"]
 class M13 {
 }
 class M14["venue-master-sync.service.ts"]
 class M14 {
  <<Outlier>>
  +parseLatLong()
 }
 class M15["venue-weather-sync.service.ts"]
 class M15 {
  <<Outlier>>
 }
 class M16["ingestion-metrics.ts"]
 class M16 {
  <<Outlier>>
  <<Untyped>>
  +normaliseFeedType()
  +labelsKey()
  +labelString()
  +escapeLabel()
 }
 class M17["opta-ingestion.service.ts"]
 class M17 {
  <<Outlier>>
  <<Untyped>>
  +splitPlayerName()
  +cricketBallsFromOversNotation()
 }
 class M18["opta-match-state.ts"]
 class M18 {
  <<Outlier>>
  <<Untyped>>
  +mergeC14PlayerRow() FAT_91_LOC
  +legalBallsFromEconomy()
  +economyRateFrom()
  +legalBallsFromOvers()
 }
 class M19["opta-status-map.ts"]
 class M19 {
  +mapOptaStatus()
  +mapOptaGameType()
 }
 class M20["opta-feed.queue.ts"]
 class M20 {
  +scheduleC50Fallback()
  +c50FallbackJobId()
  +isOptaFallbackJob()
 }
 class M21["client.ts"]
 class M21 {
  +getActiveTournamentIds()
  +validateSupabaseAccessToken()
 }
 class M22["auth.ts"]
 class M22 {
 }
 class M23["keyed-serial-executor.ts"]
 class M23 {
  <<Outlier>>
  +providerMatchSerialKey()
 }
 M0 ..> M3 : import L2
 M0 ..> M13 : import L3
 M2 ..> M1 : import L2
 M3 ..> M1 : import L3
 M3 ..> M21 : import L4
 M3 ..> M22 : import L5
 M6 ..> M5 : import L1
 M6 ..> M4 : import L6
 M6 ..> M7 : import L10
 M7 ..> M1 : import L1
 M7 ..> M2 : import L2
 M9 ..> M1 : import L2
 M9 ..> M2 : import L3
 M10 ..> M9 : import L2
 M11 ..> M2 : import L1
 M11 ..> M9 : import L7
 M13 ..> M6 : import L1
 M13 ..> M7 : import L2
 M13 ..> M9 : import L3
 M13 ..> M18 : import L5
 M13 ..> M17 : import L6
 M13 ..> M20 : import L7
 M13 ..> M11 : import L12
 M13 ..> M14 : import L13
 M13 ..> M15 : import L14
 M13 ..> M12 : import L15
 M13 ..> M1 : import L16
 M13 ..> M2 : import L17
 M13 ..> M10 : import L18
 M13 ..> M23 : import L19
 M13 ..> M16 : import L23
 M14 ..> M1 : import L1
 M14 ..> M2 : import L2
 M14 ..> M6 : import L3
 M15 ..> M1 : import L1
 M15 ..> M2 : import L2
 M15 ..> M4 : import L3
 M15 ..> M6 : import L4
 M15 ..> M9 : import L5
 M17 ..> M10 : import L23
 M17 ..> M19 : import L38
 M17 ..> M18 : import L42
 M17 ..> M2 : import L55
 M17 ..> M9 : import L56
 M17 ..> M1 : import L57
 M17 ..> M20 : import L58
 M17 ..> M14 : import L59
 M17 ..> M12 : import L60
 M17 ..> M20 : import L79
 M17 ..> M16 : import L80
 M18 ..> M8 : import L2
 M18 ..> M9 : import L3
 M18 ..> M2 : import L4
 M18 ..> M19 : import L5
 M20 ..> M9 : import L2
 M20 ..> M1 : import L3
 M21 ..> M1 : import L1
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
 Logic["Inspected orchestration - A039"]:::outlier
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
| `'url is required in request body'` at services/ingestion-service/src/modules/ingestion/ingestion.routes.ts:L15 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `ˋFailed to fetch from Opta: ${response.statusText}ˋ` at services/ingestion-service/src/modules/ingestion/ingestion.routes.ts:L20 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | Y |
| `'C30 feed manually synced'` at services/ingestion-service/src/modules/ingestion/ingestion.routes.ts:L33 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `xml.length` at services/ingestion-service/src/modules/ingestion/ingestion.routes.ts:L33 | Serializer expression; upstream mapping UNKNOWN if not literal | `bytes` | UNKNOWN (FE file not attached) | N | N |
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
 Module["ingestion.routes.ts"]:::outlier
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
| A039-01 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/config/env.js:L1 | env | services/ingestion-service/src/config/env (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A039-02 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/config/logger.js:L1 | logger | services/ingestion-service/src/config/logger (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A039-03 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/services/cache/redis.client.js:L1 | redis.client | services/ingestion-service/src/services/cache/redis.client (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A039-04 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/src/services/ingestion/opta-fixture-entity-sync.ts:L78 | OptaFixtureEntitySyncService.sync | 124 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A039-05 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/src/services/ingestion/venue-master-sync.service.ts:L88 | VenueMasterSyncService.resolveAccuweatherKey | 78 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A039-06 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/src/services/ingestion/venue-weather-sync.service.ts:L100 | VenueWeatherSyncService.tick | 107 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A039-07 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/services/metrics/ingestion-metrics.ts:L86 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A039-08 | STATEFUL_MEMORY_CACHE | MEDIUM | services/ingestion-service/src/services/metrics/ingestion-metrics.ts:L35 | values, values | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A039-09 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L1 | opta-ingestion.service.ts | 2631 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A039-10 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L722 | source type boundary | EXPLICIT_ANY=3; NON_NULL_ASSERT=16 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A039-11 | STATEFUL_MEMORY_CACHE | MEDIUM | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L119 | _synthFixtureStatus | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A039-12 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/src/services/opta/opta-match-state.ts:L1 | opta-match-state.ts | 852 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A039-13 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/services/opta/opta-match-state.ts:L692 | source type boundary | NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A039-14 | STATEFUL_MEMORY_CACHE | MEDIUM | services/ingestion-service/src/utils/keyed-serial-executor.ts:L17 | tails | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |

Diagram outlier parity: Module/Logic maps to A039-01, A039-02, A039-03, A039-04, A039-05, A039-06, A039-07, A039-08, A039-09, A039-10, A039-11, A039-12, A039-13, A039-14. State maps to A039-08, A039-11, A039-14.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/cache/redis.client.js:L128 |
| CACHE | redis.get(key) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/cache/redis.client.js:L131 |
| CACHE | redis.set(cacheKey.venueWeatherUpdatedAt(venue.external_id)) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/ingestion/venue-weather-sync.service.ts:L162 |
| CACHE | this.redis.set(ˋopta:last_push:${matchId}ˋ) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L178 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L700 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L740 |
| CACHE | this.redis.set(altKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L767 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L808 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L844 |
| CACHE | this.redis.set(altKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L859 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L893 |
| CACHE | this.pubRedis.publish(ch) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L1128 |
| CACHE | this.pubRedis.publish(ˋopta:timeline:${id}ˋ) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L1884 |
| CACHE | this.pubRedis.publish(ch) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L2011 |
| CACHE | this.redis.pipeline().set(cacheKey.optaLatestCommentary(gameId)) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L2038 |
| CACHE | this.redis.get(arenaKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L2080 |
| CACHE | this.redis .pipeline().set(arenaKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L2096 |
| CACHE | this.pubRedis.publish(ch) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L2176 |
| CACHE | this.redis .pipeline().set(cacheKey.optaLatestRoundUp(gameId)) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L2197 |
| CACHE | pipeline .set(cacheKey.optaMatchAlias(matchId), JSON.stringify(gameId), 'EX', 7 * 24 * 3600).set(cacheKey.optaMatchAlias(gameId)) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L2240 |
| CACHE | this.pubRedis.publish(ch) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L2255 |
| CACHE | this.pubRedis.publish(channel) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L2321 |
| CACHE | this.pubRedis.publish(channel) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-ingestion.service.ts:L2348 |
| CACHE | this.redis.pipeline().set(contextKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L264 |
| CACHE | pipeline .set(cacheKey.optaMatchAlias(matchId), JSON.stringify(gameUuid), 'EX', finalTTL).set(cacheKey.optaMatchAlias(gameUuid)) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L270 |
| CACHE | this.redis.get(cacheKey.optaMatchContext(matchId)) | READ | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L284 |
| CACHE | this.redis.pipeline().set(statsKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L319 |
| CACHE | this.redis.get(cacheKey.optaPlayerStats(matchId)) | READ | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L337 |
| CACHE | this.redis.get(cacheKey.optaMatchScore(matchId)) | READ | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L350 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L370 |
| CACHE | this.redis.get(cacheKey.optaGameIdMap(gameId)) | READ | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L382 |
| CACHE | this.redis.del(cacheKey.optaMatchContext(matchId)) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L389 |
| EXTERNAL_API | client.get(bbKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L517 |
| EXTERNAL_API | client.get(cacheKey.optaManhattan(matchId)) | READ | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L518 |
| EXTERNAL_API | client.get(cacheKey.optaWorm(matchId)) | READ | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L519 |
| EXTERNAL_API | client.multi().set(bbKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L536 |
| CACHE | multi .set(cacheKey.optaBallByBall(alias), JSON.stringify(bbArr), 'EX', TTL).set(cacheKey.matchBallByBall(alias)) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L542 |
| CACHE | this.redis.get(bbKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L566 |
| CACHE | this.redis.get(cacheKey.optaManhattan(matchId)) | READ | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L567 |
| CACHE | this.redis.get(cacheKey.optaWorm(matchId)) | READ | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L568 |
| CACHE | this.redis.pipeline().set(bbKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L581 |
| CACHE | pipeline .set(cacheKey.optaBallByBall(alias), JSON.stringify(bbArr), 'EX', TTL).set(cacheKey.matchBallByBall(alias)) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L587 |
| CACHE | this.redis.get(cacheKey.matchWorm(matchId)) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L648 |
| CACHE | this.redis.pipeline().set(mKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L650 |
| CACHE | pipeline .set(cacheKey.optaManhattan(alias), JSON.stringify(mMerged), 'EX', TTL).set(cacheKey.optaWorm(alias)) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L654 |
| CACHE | pipeline .set(cacheKey.matchManhattan(matchId), JSON.stringify(mMerged), 'EX', TTL).set(cacheKey.matchWorm(matchId)) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L660 |
| CACHE | pipeline .set(cacheKey.matchManhattan(alias), JSON.stringify(mMerged), 'EX', TTL).set(cacheKey.matchWorm(alias)) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L664 |
| CACHE | this.redis.get(key) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L722 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L726 |
| CACHE | this.redis.pipeline().set(cacheKey.optaScorecard(matchId)) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L739 |
| EXTERNAL_API | client.get(cacheKey.optaMatchAlias(matchId)) | READ | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L747 |
| CACHE | this.redis.get(cacheKey.optaScorecard(matchId)) | READ | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L782 |
| CACHE | this.redis.get(scoreKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L791 |
| CACHE | this.redis.set(scoreKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L813 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/opta-match-state.ts:L827 |
| CACHE | this.redis.set(cacheKey.optaLastBroadcast(matchId)) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L831 |
| CACHE | this.redis.get(cacheKey.optaLastBroadcast(matchId)) | READ | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/opta/opta-match-state.ts:L835 |
| QUEUE | optaFeedQueue.add('C50_FALLBACK') | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/queue/opta-feed.queue.ts:L42 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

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
| services/ingestion-service/src/modules/ingestion/ingestion.routes.ts | a435d25b33490438bae70c930839f88c47716ea169eee5b2888749d390f65013 |
| services/ingestion-service/src/config/env.js | d3976806fed7396860c3b28871578de2e7fce89e221c00780686e05fd4f53a78 |
| services/ingestion-service/src/config/logger.js | a6e0e9efd374563502018af2d79cac671451eff1217cbdd43705568735f7a92f |
| services/ingestion-service/src/middlewares/auth.middleware.ts | 3095649eb1a86c64ceb03ff20943badbdb857c719e53cc425958a205d4c20152 |
| services/ingestion-service/src/models/accuweatherHourlyForecast.ts | ceb8d6c10e5d5021a11283ebe7e6609602725889815cbaedbd2bbeb13feaa4e0 |
| services/ingestion-service/src/models/accuweatherLocation.ts | 06736d53791722ea0c3a4df4f808d206dcac92150d99555e49c37e5253954cd1 |
| services/ingestion-service/src/services/accuweather/accuweather.client.ts | c8412dbdc10f6144c414d2c33a788c8499479615e3c1330c2f3aeb038e6cd7d7 |
| services/ingestion-service/src/services/accuweather/request.client.ts | 592ca4e8abdef8fd4a7e0565107190cdef48a27a6b3058b2ba6144ccfd41e146 |
| services/ingestion-service/src/services/cache/atomic-getdel.ts | 5c622c59817545cf80624213627738bd116f3aa66007d61b8ea6e928535005f0 |
| services/ingestion-service/src/services/cache/redis.client.js | c85522105b4917db40732bb83621f4e0418a06112e4a665e91fb8c766723758a |
| services/ingestion-service/src/services/delivery/delivery-store.service.ts | 1c32a0596833d3a73234a2a8d6ea7b8d69d0743c039a0df71dbaa0dbb22da91c |
| services/ingestion-service/src/services/ingestion/opta-daily-schedule-sync.service.ts | 83a8313c77473aaf80110adfb97e1dad7b6aa612ba4df007b0f4e2824e0c7715 |
| services/ingestion-service/src/services/ingestion/opta-fixture-entity-sync.ts | 9a5037125fc12a237905486cf544d7240e9cb66578649038d07fe8981b61522e |
| services/ingestion-service/src/services/ingestion/service-registry.ts | 53036f9f401238ebff5f98dc82d48d9ecd5efdb99441130b23610f151dd3d955 |
| services/ingestion-service/src/services/ingestion/venue-master-sync.service.ts | 257eac0b04690f2b7960fe4df733274d38b620158c1acdefcfc0ce5af12ae935 |
| services/ingestion-service/src/services/ingestion/venue-weather-sync.service.ts | 3e38f6f485d750d9b5af2ed1803b4664c8672b8b40d002a02186f259296065bf |
| services/ingestion-service/src/services/metrics/ingestion-metrics.ts | a774b6ef917fa6e2b5140808c02a2e484035313366f5d0566d49ef50fb2563f6 |
| services/ingestion-service/src/services/opta/opta-ingestion.service.ts | f7cd086869336c22a23bf3e9cb2126a7400b43b814b805668df70280e1d97e82 |
| services/ingestion-service/src/services/opta/opta-match-state.ts | 519adf2ccbfbdffa0d13a11fd67853c169d86a304f73d5aa009a1e61d2adcf06 |
| services/ingestion-service/src/services/opta/opta-status-map.ts | a599180b5ecfe2954dee0b20bc6bf9abee55525c9774c5e0c03042196772a099 |
| services/ingestion-service/src/services/queue/opta-feed.queue.ts | 118d8aa3f0779ee04e909c1924a2751b9a918076b69cfdb1a877659de5ebc111 |
| services/ingestion-service/src/services/supabase/client.ts | cb4aba326d262a65488a77cb57710d678b6862645fc2b826e5f8394ae4887f8e |
| services/ingestion-service/src/types/auth.ts | 59173b08d5fbdc7230f2f4c6c191d6f715a0ffe8bfb43d433b4f3d8f446fbf5d |
| services/ingestion-service/src/utils/keyed-serial-executor.ts | 5b363e5bcea0d7f0ff879d63862d4a5e12b4e2673fb016e2c19ab8be88e2469d |
