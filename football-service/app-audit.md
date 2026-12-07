# app.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "app"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: app
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/app.ts"
  - "services/football-service/src/cache/cache-registry.service.ts"
  - "services/football-service/src/cache/compressed-json.ts"
  - "services/football-service/src/cache/match-feature.keys.ts"
  - "services/football-service/src/config/env.config.ts"
  - "services/football-service/src/config/redis.config.ts"
  - "services/football-service/src/controllers/live-match.controller.ts"
  - "services/football-service/src/dtos/gev-replay.dto.ts"
  - "services/football-service/src/dtos/opta-archive.dto.ts"
  - "services/football-service/src/integrations/sdapi-request-context.ts"
  - "services/football-service/src/middleware/opta-xml-body.ts"
  - "services/football-service/src/services/f24-parser.service.ts"
  - "services/football-service/src/services/football-competition-priority.ts"
  - "services/football-service/src/services/football-f24-match-filter.ts"
  - "services/football-service/src/services/football-live-simulation.service.ts"
  - "services/football-service/src/services/football-player-names.ts"
  - "services/football-service/src/services/football-simulation-team-sheet.ts"
  - "services/football-service/src/services/live-match.service.ts"
  - "services/football-service/src/services/match-calendar.service.ts"
  - "services/football-service/src/services/opta-archive-gev.service.ts"
  - "services/football-service/src/services/sse-stream.service.ts"
  - "services/football-service/src/services/team-sheet-stats.service.ts"
  - "services/football-service/src/utils/logger.ts"
  - "services/football-service/src/utils/opta-football-feed.ts"
unattached_dependencies:
  - "services/football-service/src/app.ts:L9 \u2192 ./routes/pre-match.routes \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/app.ts:L10 \u2192 ./routes/football-metrics.routes \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/app.ts:L11 \u2192 ./routes/football-schedule.routes \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/app.ts:L12 \u2192 ./routes/football-trending.routes \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/app.ts:L13 \u2192 ./routes/live-match.routes \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/app.ts:L15 \u2192 ./routes/gev-replay.routes \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/dtos/opta-archive.dto.ts:L1 \u2192 ../integrations/opta-archive-source \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/f24-parser.service.ts:L5 \u2192 ../dtos/live-match.dto \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/f24-parser.service.ts:L7 \u2192 ./live-f24-event-store.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-f24-match-filter.ts:L1 \u2192 ../integrations/opta-archive-source \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-f24-match-filter.ts:L2 \u2192 ./captured-opta-f24-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-f24-match-filter.ts:L3 \u2192 ./opta-archive-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-f24-match-filter.ts:L4 \u2192 ./live-f24-event-store.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-f24-match-filter.ts:L6 \u2192 ./football-home-schedule.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-live-simulation.service.ts:L6 \u2192 ./opta-archive-motion.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-live-simulation.service.ts:L7 \u2192 ./gev-replay-storage.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-simulation-team-sheet.ts:L2 \u2192 ../dtos/team-sheet-stats.dto \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-simulation-team-sheet.ts:L3 \u2192 ./gev-player-metrics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-simulation-team-sheet.ts:L5 \u2192 ./opta-archive-motion.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-simulation-team-sheet.ts:L6 \u2192 ./opta-parser.utils \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L1 \u2192 ./football-archived-match-stats \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L3 \u2192 ../utils/optional-feed \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L7 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L8 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L9 \u2192 ../dtos/live-match.dto \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L1 \u2192 ./football-match-venue \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L3 \u2192 ../cache/football-schedule.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L5 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L9 \u2192 ../utils/football-competition-name \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L10 \u2192 ../utils/football-placeholder-team \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L22 \u2192 ../utils/sdapi-contestant \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L31 \u2192 ./football-motm \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L1 \u2192 ./prepared-replay-file \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L2 \u2192 ./gev-reference/replay-engine \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L3 \u2192 ./gev-reference/tactical-analysis \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L4 \u2192 ./opta-identity-alignment \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L5 \u2192 ./gev-formation-planner \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L7 \u2192 ./prepared-replay-archive \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L32 \u2192 ./opta-f13-f26-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L33 \u2192 ./opta-archive-motion.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L42 \u2192 ./opta-f24-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L43 \u2192 ./live-f24-event-store.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L44 \u2192 ./opta-f50-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L45 \u2192 ./opta-f9-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L46 \u2192 ./opta-feed-catalog.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L47 \u2192 ./gev-replay-storage.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L48 \u2192 ./gev-overlay-layers \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L49 \u2192 ./gev-player-metrics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L50 \u2192 ./gev-render-timeline \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L51 \u2192 ./gev-engine/replay-tracks \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L52 \u2192 ./opta-parser.utils \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L53 \u2192 ./football-momentum \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L1 \u2192 ../utils/sdapi-contestant \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L2 \u2192 ./football-goalkeeper-match-stats \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L3 \u2192 ./football-archived-match-stats \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L6 \u2192 ../dtos/team-sheet-stats.dto \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L13 \u2192 ./opta-archive-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L14 \u2192 ../utils/football-opta-id \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L15 \u2192 ./football-driver-role \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L20 \u2192 ./gev-player-metrics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L21 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L22 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L23 \u2192 ../utils/optional-feed \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--app-audit.txt](../evidence/football-service--app-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/app.ts | 86 | N | L18 \| const \| app | 0/0/0/1/0/0 | N |
| services/football-service/src/cache/cache-registry.service.ts | 89 | N | L10 \| class \| CacheRegistryService; L88 \| const \| cacheRegistryService | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/compressed-json.ts | 45 | N | L14 \| const \| CACHE_COMPRESS_MIN_BYTES; L17 \| const \| CACHE_MAX_ENCODED_BYTES; L24 \| function \| encodeCacheJson; L38 \| function \| decodeCacheJson | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/match-feature.keys.ts | 45 | N | L4 \| const \| matchFeatureKeys | 0/0/0/0/0/0 | N |
| services/football-service/src/config/env.config.ts | 130 | N | L129 \| const \| env | 0/0/0/0/0/0 | N |
| services/football-service/src/config/redis.config.ts | 44 | N | L8 \| const \| redisClient; L32 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/football-service/src/controllers/live-match.controller.ts | 183 | N | L16 \| class \| LiveMatchController; L182 \| const \| liveMatchController | 2/0/0/0/0/0 | N |
| services/football-service/src/dtos/gev-replay.dto.ts | 122 | N | L1 \| type \| GevEventType; L9 \| type \| TrackingKind; L11 \| type \| GevTrackingObject; L24 \| type \| GevTrackingFrame; L45 \| type \| GevReplayMetadata; L62 \| type \| GevTrackingBufferV2; L72 \| type \| FootballGevSnapshot; L115 \| type \| FootballGevStreamEvent | 0/0/0/0/0/0 | N |
| services/football-service/src/dtos/opta-archive.dto.ts | 235 | N | L3 \| type \| OptaFeedType; L8 \| type \| OptaCatalogEntry; L14 \| type \| OptaPlayer; L27 \| type \| OptaTeam; L34 \| type \| OptaCanonicalEvent; L58 \| type \| OptaDeletion; L65 \| type \| OptaF50Update; L76 \| type \| OptaStatistic; L84 \| type \| OptaF9State; L101 \| type \| OptaCommentary; L111 \| type \| OptaF13State; L118 \| type \| OptaF26State; L126 \| type \| OptaF50Checkpoint; L134 \| type \| OptaReplayPhase; L143 \| type \| OptaMotionPoint; L148 \| type \| OptaMotionSegment; L177 \| type \| OptaMotionKeyframe; L183 \| type \| OptaMotionTimeline; L189 \| type \| OptaPlannedPlayerKnot; L198 \| type \| OptaEngineTrackOwner; L206 \| type \| OptaPlannedPlayerTracks; L208 \| type \| PreparedOptaMatch | 0/0/0/0/0/0 | N |
| services/football-service/src/integrations/sdapi-request-context.ts | 11 | N | L5 \| function \| withInteractiveSdapi; L8 \| function \| isInteractiveSdapi | 0/0/0/0/0/0 | N |
| services/football-service/src/middleware/opta-xml-body.ts | 61 | N | L27 \| const \| stashGzipEncoding; L37 \| function \| decodeOptaXmlBody; L49 \| const \| optaXmlBody | 0/0/0/0/0/0 | N |
| services/football-service/src/services/f24-parser.service.ts | 206 | N | L10 \| type \| F24ParsedResult; L20 \| class \| F24ParserService; L204 \| const \| f24ParserService | 6/0/0/0/0/0 | N |
| services/football-service/src/services/football-competition-priority.ts | 246 | N | L12 \| const \| FOOTBALL_EPL_PRIORITY; L13 \| const \| FOOTBALL_UCL_PRIORITY; L14 \| const \| FOOTBALL_EUROPA_PRIORITY; L15 \| const \| FOOTBALL_CHAMPIONSHIP_PRIORITY; L16 \| const \| FOOTBALL_DEFAULT_PRIORITY; L74 \| type \| FootballCompetitionInput; L96 \| function \| parsePriorityCompetitionIds; L123 \| function \| getFootballCompetitionPriority; L153 \| function \| isPremierLeagueCompetition; L158 \| function \| footballF24CompetitionLabel; L167 \| function \| isFootballPriorityCompetition; L176 \| function \| sameFootballCompetition; L202 \| type \| RankableFootballMatch; L218 \| function \| orderFootballMatchesByLivePriority | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-f24-match-filter.ts | 129 | N | L11 \| function \| footballFixtureIsFuture; L34 \| class \| FootballF24MatchFilter; L92 \| function \| isFootballF24Object; L101 \| const \| footballF24MatchFilter; L117 \| function \| filterFootballF24Schedule | 0/0/0/1/0/0 | N |
| services/football-service/src/services/football-live-simulation.service.ts | 150 | N | L9 \| const \| FOOTBALL_LIVE_SIMULATION_ID; L11 \| const \| FOOTBALL_LIVE_SIMULATION_ORIGIN_MS; L12 \| class \| FootballSimulationUnavailableError; L15 \| function \| footballSimulationClock; L22 \| class \| FootballLiveSimulationService; L149 \| const \| footballLiveSimulationService | 0/0/1/0/0/0 | N |
| services/football-service/src/services/football-player-names.ts | 206 | N | L4 \| type \| NameRow; L12 \| function \| footballNameKey; L23 \| function \| pickFootballShortName; L41 \| function \| footballProfileDisplayName; L51 \| function \| footballCardDisplayName; L67 \| class \| FootballPlayerNames; L136 \| const \| footballPlayerNames; L140 \| function \| attachFootballPlayerNames | 4/0/0/3/0/0 | N |
| services/football-service/src/services/football-simulation-team-sheet.ts | 86 | N | L11 \| function \| simulationTeamSheet | 0/0/0/0/0/0 | N |
| services/football-service/src/services/live-match.service.ts | 789 | Y | L24 \| class \| LiveMatchService; L787 \| const \| liveMatchService | 49/0/0/0/0/0 | N |
| services/football-service/src/services/match-calendar.service.ts | 659 | Y | L33 \| type \| MatchSummaryItem; L119 \| type \| FootballCalendarResult; L127 \| const \| FOOTBALL_CALENDAR_LOOKBACK_DAYS; L128 \| const \| FOOTBALL_CALENDAR_FORWARD_DAYS; L138 \| type \| CalendarMatchFetcher; L143 \| type \| CalendarRedis; L161 \| function \| calendarSlateMissedNearTerm; L174 \| function \| footballCalendarWindow; L185 \| function \| footballRawCalendarKey; L196 \| function \| parseCalendarMatchList; L236 \| function \| optaMatchIsInPlay; L247 \| function \| formatMatchSummary; L391 \| class \| MatchCalendarService; L658 \| const \| matchCalendarService | 2/0/0/2/0/0 | N |
| services/football-service/src/services/opta-archive-gev.service.ts | 3220 | Y | L77 \| const \| PREPARED_PLANNER_VERSION; L104 \| type \| GevStoryMarkerKind; L131 \| type \| GevStoryMarker; L144 \| class \| OptaArchiveGevService; L1493 \| function \| ballHeightMetres; L2100 \| function \| scoreAtClock; L2138 \| function \| winProbFromScore; L2206 \| function \| storySeriesFromEvents; L2349 \| function \| storyMarkersFromEvents; L2460 \| function \| applyWinProbabilityStatistics; L2554 \| function \| matchStatsFromEvents; L2913 \| function \| rosterFromF24Events; L3032 \| function \| keeperPose; L3049 \| function \| lineupCoordsForFormation; L3062 \| function \| ensureLineupCoords; L3199 \| function \| carryFeetOf; L3219 \| const \| optaArchiveGevService | 0/0/0/52/0/0 | N |
| services/football-service/src/services/sse-stream.service.ts | 161 | N | L5 \| type \| SseClient; L12 \| class \| SseStreamService; L160 \| const \| sseStreamService | 6/0/0/1/0/0 | N |
| services/football-service/src/services/team-sheet-stats.service.ts | 669 | Y | L98 \| function \| statsToMap; L113 \| function \| pickStat; L193 \| function \| buildSections; L482 \| function \| applyPlayerExpectedGoals; L523 \| function \| estimatePlayerExpectedGoals; L544 \| class \| MatchStatsUnavailableError; L546 \| function \| teamSheetFromMatchStats; L603 \| function \| matchStatsFeedId; L608 \| class \| TeamSheetStatsService; L668 \| const \| teamSheetStatsService | 17/0/0/0/0/0 | N |
| services/football-service/src/utils/logger.ts | 15 | N | L3 \| const \| logger | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/opta-football-feed.ts | 27 | N | L3 \| function \| optaFeedTypeFromHeaders; L14 \| function \| isOptaFootballFeed; L21 \| function \| isOptaFootballF24Feed | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/football-service/src/services/football-competition-priority.ts:L21 EPL_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L28 UCL_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L36 EUROPA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L44 CHAMPIONSHIP_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-f24-match-filter.ts:L100 captured: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-player-names.ts:L138 SKIP: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/opta-archive-gev.service.ts:L2088 NOTABLE_EVENT_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/opta-archive-gev.service.ts:L2095 POSSESSION_EVENT_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/opta-archive-gev.service.ts:L2523 SHOT_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/opta-archive-gev.service.ts:L2524 ON_TARGET_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/opta-archive-gev.service.ts:L2908 KEEPER_EVENT_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 20 | USE | DYNAMIC_OR_MIDDLEWARE | cors() |
| 21 | USE | DYNAMIC_OR_MIDDLEWARE | express.json() |
| 23 | USE | DYNAMIC_OR_MIDDLEWARE | inline-handler |
| 26 | GET | /health | inline-handler |
| 31 | USE | /api/v1/pre-match | preMatchRouter |
| 32 | USE | /api/v1/football/pre-match | preMatchRouter |
| 33 | USE | /api/v1/football/schedule | footballScheduleRouter |
| 34 | USE | /api/v1/football/gev | gevReplayRouter |
| 35 | USE | /api/v1/football/matches | liveMatchRouter |
| 36 | POST | /api/v1/football/f24-push | ...optaXmlBody; inline-handler |
| 41 | USE | /api/v1/football | footballTrendingRouter |
| 42 | USE | /api/v1/football | footballMetricsRouter |
| 80 | GET | /api/v1/football/matches/:id/:feature | handleMatchFeature |
| 82 | USE | DYNAMIC_OR_MIDDLEWARE | inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["app.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +handleMatchFeature()
 }
 class M1["cache-registry.service.ts"]
 class M1 {
 }
 class M2["compressed-json.ts"]
 class M2 {
  <<Outlier>>
  +encodeCacheJson()
  +decodeCacheJson()
 }
 class M3["match-feature.keys.ts"]
 class M3 {
 }
 class M4["env.config.ts"]
 class M4 {
 }
 class M5["redis.config.ts"]
 class M5 {
  +awaitRedisReady()
 }
 class M6["live-match.controller.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
 }
 class M7["gev-replay.dto.ts"]
 class M7 {
 }
 class M8["opta-archive.dto.ts"]
 class M8 {
 }
 class M9["sdapi-request-context.ts"]
 class M9 {
  +withInteractiveSdapi()
  +isInteractiveSdapi()
 }
 class M10["opta-xml-body.ts"]
 class M10 {
  <<Outlier>>
  +decodeOptaXmlBody()
  +asBuffer()
  +stashGzipEncoding()
  +encodingOf()
 }
 class M11["f24-parser.service.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
 }
 class M12["football-competition-priority.ts"]
 class M12 {
  +getFootballCompetitionPriority()
  +orderFootballMatchesByLivePriority()
  +sameFootballCompetition()
  +parsePriorityCompetitionIds()
 }
 class M13["football-f24-match-filter.ts"]
 class M13 {
  <<Outlier>>
  <<Untyped>>
  +footballFixtureIsFuture()
  +filterFootballF24Schedule()
  +isFootballF24Object()
 }
 class M14["football-live-simulation.service.ts"]
 class M14 {
  <<Outlier>>
  <<Untyped>>
  +footballSimulationClock()
 }
 class M15["football-player-names.ts"]
 class M15 {
  <<Outlier>>
  <<Untyped>>
  +attachFootballPlayerNames() FAT_66_LOC
  +pickFootballShortName()
  +footballCardDisplayName()
  +footballNameKey()
 }
 class M16["football-simulation-team-sheet.ts"]
 class M16 {
  <<Outlier>>
  +simulationTeamSheet() FAT_75_LOC
 }
 class M17["live-match.service.ts"]
 class M17 {
  <<Outlier>>
  <<Untyped>>
 }
 class M18["match-calendar.service.ts"]
 class M18 {
  <<Outlier>>
  <<Untyped>>
  +formatMatchSummary() FAT_91_LOC
  +paginateCalendar()
  +parseCalendarMatchList()
  +calendarSlateMissedNearTerm()
 }
 class M19["opta-archive-gev.service.ts"]
 class M19 {
  <<Outlier>>
  <<Untyped>>
  +matchStatsFromEvents() FAT_147_LOC
  +syntheticFrame() FAT_100_LOC
  +plannedPlayerPosition() FAT_86_LOC
  +placedPosition() FAT_73_LOC
 }
 class M20["sse-stream.service.ts"]
 class M20 {
  <<Outlier>>
  <<Untyped>>
 }
 class M21["team-sheet-stats.service.ts"]
 class M21 {
  <<Outlier>>
  <<Untyped>>
  +playersFrom() FAT_169_LOC
  +derivedValue() FAT_66_LOC
  +teamSheetFromMatchStats()
  +scorersFrom()
 }
 class M22["logger.ts"]
 class M22 {
 }
 class M23["opta-football-feed.ts"]
 class M23 {
  +optaFeedTypeFromHeaders()
  +isOptaFootballFeed()
  +isOptaFootballF24Feed()
 }
 M0 ..> M9 : import L2
 M0 ..> M22 : import L5
 M0 ..> M1 : import L6
 M0 ..> M3 : import L7
 M0 ..> M6 : import L14
 M0 ..> M10 : import L16
 M1 ..> M5 : import L3
 M1 ..> M22 : import L4
 M1 ..> M3 : import L5
 M1 ..> M2 : import L6
 M5 ..> M4 : import L3
 M5 ..> M22 : import L4
 M6 ..> M15 : import L1
 M6 ..> M14 : import L2
 M6 ..> M12 : import L3
 M6 ..> M4 : import L4
 M6 ..> M13 : import L5
 M6 ..> M17 : import L8
 M6 ..> M21 : import L9
 M6 ..> M11 : import L10
 M6 ..> M20 : import L11
 M6 ..> M18 : import L12
 M6 ..> M22 : import L13
 M6 ..> M23 : import L14
 M11 ..> M5 : import L2
 M11 ..> M22 : import L3
 M11 ..> M3 : import L4
 M11 ..> M20 : import L6
 M13 ..> M18 : import L5
 M14 ..> M16 : import L1
 M14 ..> M7 : import L2
 M14 ..> M8 : import L3
 M14 ..> M4 : import L4
 M14 ..> M19 : import L5
 M15 ..> M4 : import L1
 M16 ..> M8 : import L1
 M16 ..> M19 : import L4
 M16 ..> M21 : import L7
 M17 ..> M21 : import L2
 M17 ..> M5 : import L4
 M17 ..> M22 : import L5
 M17 ..> M3 : import L6
 M18 ..> M4 : import L4
 M18 ..> M5 : import L8
 M18 ..> M22 : import L15
 M18 ..> M12 : import L16
 M19 ..> M4 : import L10
 M19 ..> M22 : import L11
 M19 ..> M7 : import L12
 M19 ..> M8 : import L17
 M20 ..> M22 : import L2
 M20 ..> M17 : import L3
 M21 ..> M5 : import L4
 M21 ..> M3 : import L5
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
 Logic["Inspected orchestration - A020"]:::outlier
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
| `'ok'` at services/football-service/src/app.ts:L27 | Serializer expression; upstream mapping UNKNOWN if not literal | `status` | UNKNOWN (FE file not attached) | N | N |
| `'Invalid feature requested'` at services/football-service/src/app.ts:L51 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `cachedData` at services/football-service/src/app.ts:L67 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `'cache'` at services/football-service/src/app.ts:L67 | Serializer expression; upstream mapping UNKNOWN if not literal | `source` | UNKNOWN (FE file not attached) | N | N |
| `mockData` at services/football-service/src/app.ts:L77 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `'db'` at services/football-service/src/app.ts:L77 | Serializer expression; upstream mapping UNKNOWN if not literal | `source` | UNKNOWN (FE file not attached) | N | N |
| `'Internal Server Error'` at services/football-service/src/app.ts:L84 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/football-service/src/controllers/live-match.controller.ts:L46 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to list matches'` at services/football-service/src/controllers/live-match.controller.ts:L46 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to fetch live match overview'` at services/football-service/src/controllers/live-match.controller.ts:L57 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to fetch story in motion'` at services/football-service/src/controllers/live-match.controller.ts:L69 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to fetch driving players'` at services/football-service/src/controllers/live-match.controller.ts:L81 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Match statistics are not available yet'` at services/football-service/src/controllers/live-match.controller.ts:L94 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to fetch team sheet'` at services/football-service/src/controllers/live-match.controller.ts:L98 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to fetch live stats'` at services/football-service/src/controllers/live-match.controller.ts:L113 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to fetch live ball tracking'` at services/football-service/src/controllers/live-match.controller.ts:L124 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to establish live SSE stream'` at services/football-service/src/controllers/live-match.controller.ts:L137 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Only S3 sports data is enabled'` at services/football-service/src/controllers/live-match.controller.ts:L147 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Empty XML payload'` at services/football-service/src/controllers/live-match.controller.ts:L151 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `true` at services/football-service/src/controllers/live-match.controller.ts:L160 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'football feed accepted'` at services/football-service/src/controllers/live-match.controller.ts:L160 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `feedType` at services/football-service/src/controllers/live-match.controller.ts:L160 | Serializer expression; upstream mapping UNKNOWN if not literal | `feedType` | UNKNOWN (FE file not attached) | N | N |
| `'F24 push processed'` at services/football-service/src/controllers/live-match.controller.ts:L170 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `result.matchId` at services/football-service/src/controllers/live-match.controller.ts:L170 | Serializer expression; upstream mapping UNKNOWN if not literal | `matchId` | UNKNOWN (FE file not attached) | N | N |
| `result` at services/football-service/src/controllers/live-match.controller.ts:L170 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `'Unable to parse F24 XML'` at services/football-service/src/controllers/live-match.controller.ts:L172 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Internal error processing F24 webhook'` at services/football-service/src/controllers/live-match.controller.ts:L177 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["app.ts"]:::outlier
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
| A020-01 | TS_SPEC_VIOLATION | LOW | services/football-service/src/app.ts:L63 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A020-02 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | services/football-service/src/cache/compressed-json.ts:L29 | gzipSync | 3 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A020-03 | TS_SPEC_VIOLATION | LOW | services/football-service/src/controllers/live-match.controller.ts:L22 | source type boundary | EXPLICIT_ANY=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A020-04 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | services/football-service/src/middleware/opta-xml-body.ts:L43 | gunzipSync(raw).toString | 2 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A020-05 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/f24-parser.service.ts:L34 | F24ParserService.parseAndProcessF24Xml | 168 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A020-06 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/f24-parser.service.ts:L45 | source type boundary | EXPLICIT_ANY=6 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A020-07 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-f24-match-filter.ts:L83 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A020-08 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-f24-match-filter.ts:L35 | cache, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A020-09 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-live-simulation.service.ts:L130 | source type boundary | DOUBLE_CAST=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A020-10 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-live-simulation.service.ts:L23 | pending, snapshots, bufferEnds, overlays | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A020-11 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-player-names.ts:L140 | attachFootballPlayerNames | 66 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A020-12 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-names.ts:L143 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A020-13 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-player-names.ts:L68 | cache, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A020-14 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-simulation-team-sheet.ts:L11 | simulationTeamSheet | 75 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A020-15 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/live-match.service.ts:L1 | live-match.service.ts | 789 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A020-16 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/live-match.service.ts:L42 | source type boundary | EXPLICIT_ANY=49 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A020-17 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L1 | match-calendar.service.ts | 659 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A020-18 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/match-calendar.service.ts:L212 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A020-19 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L392 | inFlight | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A020-20 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/opta-archive-gev.service.ts:L1 | opta-archive-gev.service.ts | 3220 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A020-21 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/opta-archive-gev.service.ts:L249 | source type boundary | NON_NULL_ASSERT=52 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A020-22 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/opta-archive-gev.service.ts:L145 | cache, preparing, publishedVersions, archiveQueue, archivePending | 5 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A020-23 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/sse-stream.service.ts:L78 | source type boundary | EXPLICIT_ANY=6; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A020-24 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/sse-stream.service.ts:L14 | matchClients | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A020-25 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/team-sheet-stats.service.ts:L1 | team-sheet-stats.service.ts | 669 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A020-26 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/team-sheet-stats.service.ts:L196 | source type boundary | EXPLICIT_ANY=17 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A020-27 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/team-sheet-stats.service.ts:L609 | pending | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |

Diagram outlier parity: Module/Logic maps to A020-01, A020-02, A020-03, A020-04, A020-05, A020-06, A020-07, A020-08, A020-09, A020-10, A020-11, A020-12, A020-13, A020-14, A020-15, A020-16, A020-17, A020-18, A020-19, A020-20, A020-21, A020-22, A020-23, A020-24, A020-25, A020-26, A020-27. State maps to A020-08, A020-10, A020-13, A020-19, A020-22, A020-24, A020-27.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.get(sourceCacheKey(key)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/cache/cache-registry.service.ts:L22 |
| CACHE | redisClient.set(sourceCacheKey(key)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/cache/cache-registry.service.ts:L63 |
| CACHE | redisClient.del(sourceCacheKey(key)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/cache/cache-registry.service.ts:L74 |
| CACHE | redisClient.get(ballTrackingKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/f24-parser.service.ts:L73 |
| CACHE | redisClient.set(ballTrackingKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/f24-parser.service.ts:L155 |
| CACHE | this.cache.get(this.key(match)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-f24-match-filter.ts:L49 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-f24-match-filter.ts:L78 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-f24-match-filter.ts:L84 |
| CACHE | this.cache.get(keyOf(key)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L78 |
| CACHE | this.cache.get(k) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L85 |
| CACHE | this.cache.get(keyOf(k)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L104 |
| CACHE | this.cache.set(keyOf(k)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L125 |
| CACHE | redisClient.get(cacheKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/live-match.service.ts:L30 |
| CACHE | redisClient.set(cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-match.service.ts:L151 |
| CACHE | redisClient.get(cacheKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/live-match.service.ts:L160 |
| CACHE | redisClient.set(cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-match.service.ts:L270 |
| CACHE | redisClient.get(cacheKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/live-match.service.ts:L279 |
| CACHE | redisClient.set(cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-match.service.ts:L419 |
| CACHE | redisClient.get(cacheKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/live-match.service.ts:L428 |
| CACHE | redisClient.set(cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-match.service.ts:L594 |
| CACHE | redisClient.get(cacheKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/live-match.service.ts:L603 |
| CACHE | redisClient.set(cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-match.service.ts:L782 |
| CACHE | this.redis.del(ˋ${cacheKey}:recoveredˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L497 |
| CACHE | this.redis.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L600 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L614 |
| CACHE | this.redis.set(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L622 |
| CACHE | this.redis.del(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L631 |
| CACHE | this.cache.get(fixtureId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/opta-archive-gev.service.ts:L183 |
| CACHE | this.cache.set(fixtureId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/opta-archive-gev.service.ts:L192 |
| CACHE | this.cache.set(fixtureId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/opta-archive-gev.service.ts:L209 |
| CACHE | this.cache.get(fixtureId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/opta-archive-gev.service.ts:L215 |
| OBJECT_STORE | this.archivePending.add(fixtureId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/opta-archive-gev.service.ts:L239 |
| OBJECT_STORE | this.preparedArchive.read(fixtureId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/opta-archive-gev.service.ts:L318 |
| CACHE | winCache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/opta-archive-gev.service.ts:L2229 |
| CACHE | winCache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/opta-archive-gev.service.ts:L2239 |
| EXTERNAL_API | this.matchClients.set(matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/sse-stream.service.ts:L34 |
| EXTERNAL_API | this.matchClients.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/sse-stream.service.ts:L36 |
| EXTERNAL_API | clients.add(res) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/sse-stream.service.ts:L37 |
| EXTERNAL_API | this.matchClients.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/sse-stream.service.ts:L87 |
| EXTERNAL_API | client.write(payload) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/sse-stream.service.ts:L93 |
| EXTERNAL_API | this.matchClients.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/sse-stream.service.ts:L132 |
| EXTERNAL_API | client.write(ˋ: ping ${new Date().toISOString()}\n\nˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/sse-stream.service.ts:L143 |
| CACHE | redisClient.get(cacheKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/team-sheet-stats.service.ts:L632 |
| CACHE | redisClient.set(cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/team-sheet-stats.service.ts:L661 |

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
| services/football-service/src/app.ts | 101dd77556ad1783b0f7ba5d556cc6b29de2ec24a0b9aa2713da869b399d91e5 |
| services/football-service/src/cache/cache-registry.service.ts | 5023daa32895f98a851ab8f7b957e0953cedb99347cdac5e9f538d4f7680c64e |
| services/football-service/src/cache/compressed-json.ts | ae02cc0e3592e5942f57974e5435569ae04dcef8178714c518ee4c1002539662 |
| services/football-service/src/cache/match-feature.keys.ts | 324acf28a4ad2091d06b0c54a77f18d26e1a2e85df941a6d8c105815d8748cde |
| services/football-service/src/config/env.config.ts | 97e27b6e58d38ebc38bf209c8594097ddfae70ffae252ba288dfcff2a6a78ba3 |
| services/football-service/src/config/redis.config.ts | 4e043a837350ab28104da39c0147972869d0df600dd085acb599ade91be5c24e |
| services/football-service/src/controllers/live-match.controller.ts | 248e68b6c5c537297a23d730e189e0cf2fdacefe9282fd95c5eac332a39685de |
| services/football-service/src/dtos/gev-replay.dto.ts | b8cc7acba42f485e9153c3bb2593d7200a13552b6db22c38ca17a95eda52f005 |
| services/football-service/src/dtos/opta-archive.dto.ts | 6e87439ca6547c1d2e34a68c97be7b9af4db26e4800c4a922a23db8bd9bd89a3 |
| services/football-service/src/integrations/sdapi-request-context.ts | 27d83aaaae9a114478c95834c177e80f03bc16f8b414f0d8dcd71f3b775be6ca |
| services/football-service/src/middleware/opta-xml-body.ts | 21502b4d2d838e96c195dd3a06ebddc35b0277c7640f92f9076ea0b0da790ba9 |
| services/football-service/src/services/f24-parser.service.ts | ac6be15e746ac527062fe5ccfcc93a96bfd106f10aa8606fc0fe7ba90dd5cbed |
| services/football-service/src/services/football-competition-priority.ts | c2292d7110f9263abc10fa63a41c2f830e754b69d0506177c64bb01fad5359ab |
| services/football-service/src/services/football-f24-match-filter.ts | 11555b1a7c40ef24f8e0173227d7d04d9b51082b5fbcbe430de8863ef1a829a1 |
| services/football-service/src/services/football-live-simulation.service.ts | e8603e47d5236edb27731a9aa3cd6fed0e836f3fe9f7fcc3d0c71aaca450bad4 |
| services/football-service/src/services/football-player-names.ts | 90a2f6d5e2bc40247b56c2785bce8fcc69f6cd3afdbe44ec2cf209174b976964 |
| services/football-service/src/services/football-simulation-team-sheet.ts | e7d79340e76105170ea42da15ae5382188e983c692635f390b9f30a25f92bd92 |
| services/football-service/src/services/live-match.service.ts | 849879fa7ce00b44f1d57d65eea9c1f90fa539184093033187759af43d0a4857 |
| services/football-service/src/services/match-calendar.service.ts | 8ee7589c352feb3ef11370cc64c163ef16c935b2ba80e3530a46899858bee510 |
| services/football-service/src/services/opta-archive-gev.service.ts | 50e0c0c5aa11ede65af3ca987cb9f82216c430316c2bb3184944cd7c19ae4fef |
| services/football-service/src/services/sse-stream.service.ts | 240a950d21134577ad3f146240341d71e8ca4d5c77594f1fc12acfb87f810370 |
| services/football-service/src/services/team-sheet-stats.service.ts | b8649fc4efe80e0510f21f4a33496e5d8831c5c6e85cb6809c47b35e59924c66 |
| services/football-service/src/utils/logger.ts | a81974224457cfb885e016a668c3e3260611dba6506284f4f23b21bcf5e001b2 |
| services/football-service/src/utils/opta-football-feed.ts | de31e6470a96b0f4bb68ba8ffac5dc94b08d03359f41f115a050f2b6065913d4 |
