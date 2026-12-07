# ingestion.routes.ts — services/ingestion-service-legacy audit

```yaml
deploy_unit: "services/ingestion-service-legacy"
flow_name: "routes-ingestion-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: ingestion-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "services/ingestion-service-legacy/src/routes/ingestion.routes.ts"
  - "services/ingestion-service-legacy/src/adapters/base.adapter.ts"
  - "services/ingestion-service-legacy/src/archive/s3-archiver.service.ts"
  - "services/ingestion-service-legacy/src/cache/match-feature.cache.ts"
  - "services/ingestion-service-legacy/src/cache/match-feature.keys.ts"
  - "services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts"
  - "services/ingestion-service-legacy/src/config/env.config.ts"
  - "services/ingestion-service-legacy/src/config/redis.config.ts"
  - "services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts"
  - "services/ingestion-service-legacy/src/crons/home-data.cron.ts"
  - "services/ingestion-service-legacy/src/crons/pitch-reports.cron.ts"
  - "services/ingestion-service-legacy/src/crons/schedule-merge.ts"
  - "services/ingestion-service-legacy/src/integrations/accuweather.client.ts"
  - "services/ingestion-service-legacy/src/integrations/chat-sync.client.ts"
  - "services/ingestion-service-legacy/src/integrations/sdapi.client.ts"
  - "services/ingestion-service-legacy/src/middleware/opta-security.middleware.ts"
  - "services/ingestion-service-legacy/src/sports/cricket/cricket.adapter.ts"
  - "services/ingestion-service-legacy/src/sports/cricket/parsers/ma1-fixtures.parser.ts"
  - "services/ingestion-service-legacy/src/sports/cricket/parsers/ma2-scorecard.parser.ts"
  - "services/ingestion-service-legacy/src/sports/cricket/parsers/pe6-performers.parser.ts"
  - "services/ingestion-service-legacy/src/sports/cricket/parsers/tm2-standings.parser.ts"
  - "services/ingestion-service-legacy/src/utils/logger.ts"
  - "services/ingestion-service-legacy/src/validation/opta-webhook.schema.ts"
  - "services/ingestion-service-legacy/src/workers/webhook-queue.worker.ts"
unattached_dependencies:
  - "services/ingestion-service-legacy/src/sports/cricket/cricket.adapter.ts:L3 \u2192 ../../stream/redis-stream.publisher \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service-legacy/src/sports/cricket/cricket.adapter.ts:L5 \u2192 ./feeds/cricket-feed.router \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service-legacy/src/sports/cricket/cricket.adapter.ts:L6 \u2192 ./feeds/feed.types \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [ingestion-service-legacy--routes-ingestion-routes-audit.txt](../evidence/ingestion-service-legacy--routes-ingestion-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/ingestion-service-legacy/src/routes/ingestion.routes.ts | 182 | N | L181 \| const \| ingestionRoutes | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/adapters/base.adapter.ts | 52 | N | L1 \| type \| LivePlayerScoreUpdate; L15 \| type \| LiveTeamScoreUpdate; L25 \| type \| LiveMatchEventPayload; L48 \| type \| BaseSportAdapter | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/archive/s3-archiver.service.ts | 74 | N | L7 \| class \| S3ArchiverService; L73 \| const \| s3Archiver | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/cache/match-feature.cache.ts | 92 | N | L9 \| class \| FeatureCacheCorruptError; L16 \| function \| setMatchFeatureJson; L24 \| function \| getMatchFeatureJson; L34 \| function \| cacheLineups; L54 \| function \| cacheLineupsIfNotPlayingXi; L68 \| function \| cacheRoundupLatest; L81 \| function \| invalidateMatchReadCaches | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/cache/match-feature.keys.ts | 45 | N | L7 \| const \| matchFeatureKeys; L31 \| const \| MATCH_FEATURE_TTL; L42 \| const \| COMMENTARY_CAP; L43 \| const \| DELIVERIES_CAP; L44 \| const \| CHART_BALL_CAP | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts | 303 | N | L4 \| type \| ScheduleCardPatch; L171 \| function \| denormalizeScorecardIntoSchedule; L242 \| function \| denormalizeLiveScoresIntoSchedule | 4/0/0/1/0/0 | N |
| services/ingestion-service-legacy/src/config/env.config.ts | 178 | N | L177 \| const \| env | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/config/redis.config.ts | 46 | N | L5 \| const \| redisClient; L26 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts | 322 | N | L19 \| class \| DailyScheduleCron; L321 \| const \| dailyScheduleCron | 6/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/crons/home-data.cron.ts | 201 | N | L46 \| class \| HomeDataCron; L200 \| const \| homeDataCron | 9/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/crons/pitch-reports.cron.ts | 116 | N | L13 \| class \| PitchReportsCron; L115 \| const \| pitchReportsCron | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/crons/schedule-merge.ts | 33 | N | L1 \| function \| mergeScheduleMatchPreservingCardFields | 3/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/integrations/accuweather.client.ts | 65 | N | L5 \| type \| VenueWeatherReport; L15 \| class \| AccuWeatherClient; L64 \| const \| accuWeatherClient | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/integrations/chat-sync.client.ts | 76 | N | L5 \| type \| ChatSyncMatch; L16 \| function \| mapScheduleMatchesForChat; L33 \| function \| notifyChatChannelSync | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/integrations/sdapi.client.ts | 482 | Y | L6 \| class \| SdapiClient; L481 \| const \| sdapiClient | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/middleware/opta-security.middleware.ts | 145 | N | L7 \| type \| OptaWebhookRequest; L11 \| re-export \| ./opta-webhook-auth; L56 \| function \| markOptaWebhookProcessedByKey; L65 \| function \| releaseOptaWebhookReservationByKey; L72 \| function \| markOptaWebhookProcessed; L79 \| function \| releaseOptaWebhookReservation; L89 \| function \| optaWebhookIdempotencyMiddleware | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/sports/cricket/cricket.adapter.ts | 80 | N | L11 \| class \| CricketSportAdapter; L79 \| const \| cricketAdapter | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/sports/cricket/parsers/ma1-fixtures.parser.ts | 188 | N | L1 \| type \| OptaScheduleMatchItem; L77 \| function \| parseMA1ToScheduleMatches; L187 \| const \| parseMA1FixturesJson | 7/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/sports/cricket/parsers/ma2-scorecard.parser.ts | 232 | N | L1 \| type \| DetailedScorecardBattingRow; L16 \| type \| DetailedScorecardBowlingRow; L28 \| type \| DetailedScorecardInnings; L49 \| type \| OptaDetailedMatchScorecard; L78 \| function \| parseMA2ToDetailedScorecard; L231 \| const \| parseMA2ScorecardJson | 6/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/sports/cricket/parsers/pe6-performers.parser.ts | 157 | N | L1 \| type \| OptaPerformerItem; L34 \| function \| parsePE6ToPerformers | 2/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/sports/cricket/parsers/tm2-standings.parser.ts | 98 | N | L1 \| type \| OptaStandingItem; L17 \| function \| parseTM2ToStandings | 1/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/utils/logger.ts | 17 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/validation/opta-webhook.schema.ts | 53 | N | L7 \| const \| optaWebhookHeadersSchema; L33 \| const \| optaWebhookBodySchema; L35 \| type \| OptaWebhookHeaders; L37 \| function \| resolveOptaFeedType; L41 \| function \| resolveOptaGameId; L45 \| function \| resolveOptaCompetitionId; L49 \| function \| isTourLevelFeed | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/workers/webhook-queue.worker.ts | 194 | N | L10 \| const \| WEBHOOK_QUEUE_KEY; L11 \| const \| WEBHOOK_DLQ_KEY; L22 \| class \| WebhookQueueFullError; L29 \| type \| WebhookQueueJob; L50 \| class \| WebhookQueueWorker; L193 \| const \| webhookQueueWorker | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/ingestion-service-legacy/src/config/env.config.ts:L162 | Hardcoded URL Credentials (redis://***:***@...): validation-message syntax example, not an embedded credential.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 39 | POST | /opta/webhook | optaWebhookAuthMiddleware; express.text({ type: ['*/xml', 'application/xml', 'text/xml', '*/json', 'text/plain', 'application/octet-stream'], limit: '50mb' }); optaWebhookIdempotencyMiddleware; inline-handler |
| 142 | GET | /weather/:venueId | internalRouteAuthMiddleware; inline-handler |
| 177 | POST | /cron/daily-schedule | internalRouteAuthMiddleware; runCron('Daily schedule', () => dailyScheduleCron.runSync()) |
| 178 | POST | /cron/home-data | internalRouteAuthMiddleware; runCron('Home data', () => homeDataCron.runSync()) |
| 179 | POST | /cron/pitch-reports | internalRouteAuthMiddleware; runCron('Pitch reports', () => pitchReportsCron.runSync()) |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["ingestion.routes.ts"]
 class M0 {
  +runCron()
 }
 class M1["base.adapter.ts"]
 class M1 {
 }
 class M2["s3-archiver.service.ts"]
 class M2 {
 }
 class M3["match-feature.cache.ts"]
 class M3 {
  +cacheLineupsIfNotPlayingXi()
  +invalidateMatchReadCaches()
  +getMatchFeatureJson()
  +setMatchFeatureJson()
 }
 class M4["match-feature.keys.ts"]
 class M4 {
 }
 class M5["schedule-denormalize.service.ts"]
 class M5 {
  <<Outlier>>
  <<Untyped>>
  +patchScheduleArrayKey() FAT_108_LOC
  +denormalizeScorecardIntoSchedule() FAT_67_LOC
  +denormalizeLiveScoresIntoSchedule() FAT_61_LOC
  +scoreFromInnings()
 }
 class M6["env.config.ts"]
 class M6 {
  +httpsUrl()
  +realSecret()
  +booleanFlag()
  +positiveInt()
 }
 class M7["redis.config.ts"]
 class M7 {
  +awaitRedisReady()
 }
 class M8["daily-schedule.cron.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
 }
 class M9["home-data.cron.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +mapLineupPlayers()
  +utcToday()
  +asArray()
 }
 class M10["pitch-reports.cron.ts"]
 class M10 {
 }
 class M11["schedule-merge.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
  +mergeScheduleMatchPreservingCardFields()
 }
 class M12["accuweather.client.ts"]
 class M12 {
 }
 class M13["chat-sync.client.ts"]
 class M13 {
  +notifyChatChannelSync()
  +mapScheduleMatchesForChat()
 }
 class M14["sdapi.client.ts"]
 class M14 {
  <<Outlier>>
 }
 class M15["opta-security.middleware.ts"]
 class M15 {
  +optaWebhookIdempotencyMiddleware()
  +buildIdempotencyKey()
  +readBodyAsString()
  +markOptaWebhookProcessedByKey()
 }
 class M16["cricket.adapter.ts"]
 class M16 {
 }
 class M17["ma1-fixtures.parser.ts"]
 class M17 {
  <<Outlier>>
  <<Untyped>>
  +parseMA1ToScheduleMatches() FAT_109_LOC
  +resolveGameTypeId()
  +mapGameTypeLabel()
 }
 class M18["ma2-scorecard.parser.ts"]
 class M18 {
  <<Outlier>>
  <<Untyped>>
  +parseMA2ToDetailedScorecard() FAT_141_LOC
  +mapStatus()
 }
 class M19["pe6-performers.parser.ts"]
 class M19 {
  <<Outlier>>
  <<Untyped>>
  +parsePE6ToPerformers() FAT_123_LOC
  +toNum()
 }
 class M20["tm2-standings.parser.ts"]
 class M20 {
  <<Outlier>>
  <<Untyped>>
  +parseTM2ToStandings() FAT_81_LOC
 }
 class M21["logger.ts"]
 class M21 {
 }
 class M22["opta-webhook.schema.ts"]
 class M22 {
  +isTourLevelFeed()
  +resolveOptaFeedType()
  +resolveOptaGameId()
  +resolveOptaCompetitionId()
 }
 class M23["webhook-queue.worker.ts"]
 class M23 {
  +sleep()
 }
 M0 ..> M6 : import L2
 M0 ..> M8 : import L3
 M0 ..> M9 : import L4
 M0 ..> M10 : import L5
 M0 ..> M12 : import L6
 M0 ..> M15 : import L7
 M0 ..> M16 : import L15
 M0 ..> M21 : import L16
 M0 ..> M22 : import L17
 M0 ..> M23 : import L25
 M2 ..> M6 : import L4
 M2 ..> M21 : import L5
 M3 ..> M7 : import L1
 M3 ..> M21 : import L2
 M3 ..> M4 : import L3
 M4 ..> M6 : import L1
 M5 ..> M7 : import L1
 M5 ..> M21 : import L2
 M7 ..> M21 : import L2
 M7 ..> M6 : import L3
 M8 ..> M4 : import L3
 M8 ..> M5 : import L4
 M8 ..> M6 : import L5
 M8 ..> M7 : import L6
 M8 ..> M13 : import L7
 M8 ..> M14 : import L8
 M8 ..> M17 : import L9
 M8 ..> M18 : import L10
 M8 ..> M19 : import L11
 M8 ..> M20 : import L12
 M8 ..> M21 : import L13
 M8 ..> M11 : import L14
 M9 ..> M3 : import L2
 M9 ..> M4 : import L3
 M9 ..> M5 : import L4
 M9 ..> M6 : import L5
 M9 ..> M7 : import L6
 M9 ..> M14 : import L7
 M9 ..> M18 : import L8
 M9 ..> M21 : import L9
 M10 ..> M4 : import L2
 M10 ..> M6 : import L3
 M10 ..> M7 : import L4
 M10 ..> M21 : import L5
 M12 ..> M6 : import L2
 M12 ..> M21 : import L3
 M13 ..> M6 : import L1
 M13 ..> M21 : import L2
 M13 ..> M17 : import L3
 M14 ..> M6 : import L2
 M14 ..> M7 : import L3
 M14 ..> M21 : import L4
 M15 ..> M6 : import L3
 M15 ..> M7 : import L4
 M15 ..> M21 : import L5
 M16 ..> M1 : import L1
 M16 ..> M2 : import L2
 M16 ..> M21 : import L4
 M21 ..> M6 : import L2
 M23 ..> M15 : import L1
 M23 ..> M6 : import L5
 M23 ..> M7 : import L6
 M23 ..> M16 : import L7
 M23 ..> M21 : import L8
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
 Logic["Inspected orchestration - A053"]:::outlier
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
| `false` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L55 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'Invalid Opta webhook headers'` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L56 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | Y |
| `'Invalid Opta webhook body'` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L65 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | Y |
| `'Missing x-meta-game-id for match-level Opta feed'` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L78 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | Y |
| `true` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L97 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'OPTA feed accepted for async processing'` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L98 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | Y |
| `{ matchId, feedType: feedName, competitionId: competitionId \|\| undefined, queued: true }` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L99 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `'OPTA feed ingested successfully'` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L113 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | Y |
| `{ matchId: eventPayload.matchId, eventType: eventPayload.eventType, feedType: feedName, competitionId: competitionId \|\| undefined, archivedPath: eventPayload.rawFeedRef }` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L114 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `'Ingestion queue is temporarily full; retry later'` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L130 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to ingest OPTA feed'` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L136 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | Y |
| `{ code: 'INVALID_LOCATION_KEY', message: 'locationKey must be numeric' }` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L150 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `weather` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L154 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'WEATHER_ERROR', message: 'Failed to fetch weather' }` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L159 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `ˋ${name} cron executed successfullyˋ` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L167 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'CRON_ERROR', message: ˋFailed to execute ${name} cronˋ }` at services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L172 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `true` at services/ingestion-service-legacy/src/middleware/opta-security.middleware.ts:L103 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `true` at services/ingestion-service-legacy/src/middleware/opta-security.middleware.ts:L104 | Serializer expression; upstream mapping UNKNOWN if not literal | `duplicate` | UNKNOWN (FE file not attached) | N | N |
| `'Duplicate OPTA event ignored'` at services/ingestion-service-legacy/src/middleware/opta-security.middleware.ts:L105 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | Y |
| `false` at services/ingestion-service-legacy/src/middleware/opta-security.middleware.ts:L111 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'Webhook event is already being processed'` at services/ingestion-service-legacy/src/middleware/opta-security.middleware.ts:L112 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Webhook security store temporarily unavailable'` at services/ingestion-service-legacy/src/middleware/opta-security.middleware.ts:L139 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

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
| A053-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts:L30 | patchScheduleArrayKey | 108 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A053-02 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts:L44 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A053-03 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L208 | DailyScheduleCron.#syncStandingsAndPerformers | 77 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A053-04 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L139 | source type boundary | EXPLICIT_ANY=6 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A053-05 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/crons/home-data.cron.ts:L111 | HomeDataCron.#warmLineups | 67 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A053-06 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/crons/home-data.cron.ts:L26 | source type boundary | EXPLICIT_ANY=9 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A053-07 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/crons/schedule-merge.ts:L2 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A053-08 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L1 | sdapi.client.ts | 482 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A053-09 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/sports/cricket/parsers/ma1-fixtures.parser.ts:L77 | parseMA1ToScheduleMatches | 109 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A053-10 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/sports/cricket/parsers/ma1-fixtures.parser.ts:L58 | source type boundary | EXPLICIT_ANY=7 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A053-11 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/sports/cricket/parsers/ma2-scorecard.parser.ts:L78 | parseMA2ToDetailedScorecard | 141 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A053-12 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/sports/cricket/parsers/ma2-scorecard.parser.ts:L78 | source type boundary | EXPLICIT_ANY=6 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A053-13 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/sports/cricket/parsers/pe6-performers.parser.ts:L34 | parsePE6ToPerformers | 123 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A053-14 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/sports/cricket/parsers/pe6-performers.parser.ts:L28 | source type boundary | EXPLICIT_ANY=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A053-15 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/sports/cricket/parsers/tm2-standings.parser.ts:L17 | parseTM2ToStandings | 81 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A053-16 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/sports/cricket/parsers/tm2-standings.parser.ts:L17 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A053-01, A053-02, A053-03, A053-04, A053-05, A053-06, A053-07, A053-08, A053-09, A053-10, A053-11, A053-12, A053-13, A053-14, A053-15, A053-16. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| QUEUE | webhookQueueWorker.enqueue({ feedName, matchId, competitionId: competitionId \|\| undefined, rawPayload: typeof rawPayload === 'string' ? rawPayload : JSON.stringify(rawPayload), idempotencyKey: webhookReq.optaIdempotencyKey, enqueuedAt: new Date().) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/routes/ingestion.routes.ts:L85 |
| OBJECT_STORE | this.s3Client.send(new PutObjectCommand({ Bucket: env.S3_RAW_FEED_BUCKET, Key: s3Key, Body: content, ContentType: 'application/json' })) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/archive/s3-archiver.service.ts:L47 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/cache/match-feature.cache.ts:L21 |
| CACHE | redisClient.get(key) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/cache/match-feature.cache.ts:L25 |
| CACHE | redisClient.del(...toDelete) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/cache/match-feature.cache.ts:L85 |
| CACHE | redisClient.get(key) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts:L38 |
| CACHE | redisClient.get(GLOBAL_SCHEDULE_KEY) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts:L188 |
| CACHE | redisClient.get(GLOBAL_SCHEDULE_KEY) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts:L258 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L79 |
| EXTERNAL_API | transactionClient.get('opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L149 |
| CACHE | redisClient.get('opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L218 |
| CACHE | redisClient.set('opta_standings:all') | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L239 |
| CACHE | redisClient.set('opta_performers:all') | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L247 |
| CACHE | redisClient.set(ˋopta_standings:${tournId}ˋ) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L260 |
| CACHE | redisClient.set(ˋopta_standings:${numericId}ˋ) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L262 |
| CACHE | redisClient.set(ˋopta_performers:${tournId}ˋ) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L274 |
| CACHE | redisClient.set(ˋopta_performers:${numericId}ˋ) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L276 |
| CACHE | redisClient.get('opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L287 |
| CACHE | redisClient.get(scorecardKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L297 |
| CACHE | redisClient.set(scorecardKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L310 |
| CACHE | redisClient.get(ˋopta_daily_schedule:${date}ˋ) | READ | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/home-data.cron.ts:L90 |
| CACHE | redisClient.get('opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/home-data.cron.ts:L101 |
| CACHE | redisClient.get(matchFeatureKeys.lineups(matchId)) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/crons/home-data.cron.ts:L113 |
| CACHE | redisClient.get(scorecardKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/crons/home-data.cron.ts:L181 |
| CACHE | redisClient.set(scorecardKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/crons/home-data.cron.ts:L190 |
| CACHE | redisClient.get('opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/pitch-reports.cron.ts:L27 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/crons/pitch-reports.cron.ts:L62 |
| CACHE | redisClient.set(this.tokenCacheKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L81 |
| CACHE | redisClient.get(this.tokenCacheKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L96 |
| CACHE | redisClient.set(this.tokenCacheKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L139 |
| CACHE | pageCache.get(page) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L180 |
| CACHE | pageCache.set(page) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L189 |
| CACHE | pageCache.set(page) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L194 |
| CACHE | pageCache.set(page) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L208 |
| CACHE | redisClient.get(cacheKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L401 |
| CACHE | redisClient.set(cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L417 |
| CACHE | redisClient.get(key) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/middleware/opta-security.middleware.ts:L49 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/middleware/opta-security.middleware.ts:L53 |
| CACHE | redisClient.set(idempotencyKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/middleware/opta-security.middleware.ts:L57 |
| CACHE | redisClient.del(idempotencyKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/middleware/opta-security.middleware.ts:L68 |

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
| services/ingestion-service-legacy/src/routes/ingestion.routes.ts | d76b24be766d6eb4f8e8d376efc284ee5ad140ff272f1fa16eb8527da4816233 |
| services/ingestion-service-legacy/src/adapters/base.adapter.ts | f1df57701e3302c1920a8ca23253a9fd2187efa30971ca04a3343f2f252a5498 |
| services/ingestion-service-legacy/src/archive/s3-archiver.service.ts | cbf1b683e72846d4aae3080d8bdd1d055c9c13557db57b3b20aea7ea8f450759 |
| services/ingestion-service-legacy/src/cache/match-feature.cache.ts | e7044c5c109ccc33e1a8e640ceae1438d8285e9e03b0ba4a4201f7f10ef814b3 |
| services/ingestion-service-legacy/src/cache/match-feature.keys.ts | fab1bc4bb6bf662365a45e6be9bac3aacbf6908f5b8239e6b073802f370f85d4 |
| services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts | c848b36fb75f69fab9604b8119079ec32299117210b095b8cc2efd076a43b268 |
| services/ingestion-service-legacy/src/config/env.config.ts | 3ff49cec3d5ed1ad81021b1d9f48864299a279671e3742894adbaeed0ca55398 |
| services/ingestion-service-legacy/src/config/redis.config.ts | b0012505888e847d9ca108b38287247167d2681a05e16cffd30068789513ffba |
| services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts | c2b4cf50fc8a222b8172e56df64a80133f441649a3f3502f82d9bf764bbca45e |
| services/ingestion-service-legacy/src/crons/home-data.cron.ts | ab9321a67c9e1ee02dd1ed143c841c1184ff2909aa37be3786e92ccf1f92fa67 |
| services/ingestion-service-legacy/src/crons/pitch-reports.cron.ts | ce79f511cce39e6c2e0075310c44b2bc839bdc01505a4c52bbcb06001bb67e96 |
| services/ingestion-service-legacy/src/crons/schedule-merge.ts | 55ed0a3461f1eada4276ca519bc3234052ebc49d1f01f704eb48277d054c1a7f |
| services/ingestion-service-legacy/src/integrations/accuweather.client.ts | 4b66a029c6375b1f9b5ed397f543632ff41502ffb9889fc64e49769db51c1e61 |
| services/ingestion-service-legacy/src/integrations/chat-sync.client.ts | 05818ca14702d931b267e1f71bceac4d0a264ed6beaecafcc466bf7670ba1370 |
| services/ingestion-service-legacy/src/integrations/sdapi.client.ts | a7518459aaa54cedb4af85e69003972da28e5d3278d63328ba81f931c020e613 |
| services/ingestion-service-legacy/src/middleware/opta-security.middleware.ts | 4ce36f305746af9bb426f1bf391a464201e33a947fdb28050d31e0fc0e08677c |
| services/ingestion-service-legacy/src/sports/cricket/cricket.adapter.ts | d07f60881cab9d865c7823cf71a58a477251f17440d7c0aa3798f3a436f680c8 |
| services/ingestion-service-legacy/src/sports/cricket/parsers/ma1-fixtures.parser.ts | d42d5885eb8bc40ad31b658e5139f4d7752cd19b3668f17e17c1a0366430d6c3 |
| services/ingestion-service-legacy/src/sports/cricket/parsers/ma2-scorecard.parser.ts | 6a969906c2ba7f2aa2411d92d8729d50d3c7e72f07c00a69c6fb1c0a6dadbc47 |
| services/ingestion-service-legacy/src/sports/cricket/parsers/pe6-performers.parser.ts | 8b9c124dab3fd01c3f22de20ef5f603a29c685691918ed16c2fb4fef2881ca30 |
| services/ingestion-service-legacy/src/sports/cricket/parsers/tm2-standings.parser.ts | a203752b0e668d981225f017fdd45884c0a4d5046a8af8ae604da70d9c8ebf0d |
| services/ingestion-service-legacy/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
| services/ingestion-service-legacy/src/validation/opta-webhook.schema.ts | 9240ac819cfaac8df3f8bfa6f5c975406d5aad1e6bd2fd21258d316e8d89c96b |
| services/ingestion-service-legacy/src/workers/webhook-queue.worker.ts | 77d3637e3371651d5420f62ea0223c1453ee60c1d5dee0a3ac91f586e777be1c |
