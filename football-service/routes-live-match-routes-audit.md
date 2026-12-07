# live-match.routes.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "routes-live-match-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: live-match-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/routes/live-match.routes.ts"
  - "services/football-service/src/config/env.config.ts"
  - "services/football-service/src/controllers/live-match.controller.ts"
  - "services/football-service/src/dtos/gev-replay.dto.ts"
  - "services/football-service/src/dtos/opta-archive.dto.ts"
  - "services/football-service/src/integrations/opta-archive-source.ts"
  - "services/football-service/src/middleware/opta-xml-body.ts"
  - "services/football-service/src/services/captured-opta-f24-fixtures.ts"
  - "services/football-service/src/services/f24-parser.service.ts"
  - "services/football-service/src/services/football-competition-priority.ts"
  - "services/football-service/src/services/football-f24-match-filter.ts"
  - "services/football-service/src/services/football-live-simulation.service.ts"
  - "services/football-service/src/services/football-player-names.ts"
  - "services/football-service/src/services/football-simulation-team-sheet.ts"
  - "services/football-service/src/services/gev-replay-storage.service.ts"
  - "services/football-service/src/services/live-match.service.ts"
  - "services/football-service/src/services/match-calendar.service.ts"
  - "services/football-service/src/services/opta-archive-fixtures.ts"
  - "services/football-service/src/services/opta-archive-gev.service.ts"
  - "services/football-service/src/services/opta-archive-motion.service.ts"
  - "services/football-service/src/services/sse-stream.service.ts"
  - "services/football-service/src/services/team-sheet-stats.service.ts"
  - "services/football-service/src/utils/logger.ts"
  - "services/football-service/src/utils/opta-football-feed.ts"
unattached_dependencies:
  - "services/football-service/src/services/f24-parser.service.ts:L2 \u2192 ../config/redis.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/f24-parser.service.ts:L4 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/f24-parser.service.ts:L5 \u2192 ../dtos/live-match.dto \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/f24-parser.service.ts:L7 \u2192 ./live-f24-event-store.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-f24-match-filter.ts:L4 \u2192 ./live-f24-event-store.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-f24-match-filter.ts:L6 \u2192 ./football-home-schedule.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-simulation-team-sheet.ts:L2 \u2192 ../dtos/team-sheet-stats.dto \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-simulation-team-sheet.ts:L3 \u2192 ./gev-player-metrics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-simulation-team-sheet.ts:L6 \u2192 ./opta-parser.utils \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-replay-storage.service.ts:L12 \u2192 ./ma25-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L1 \u2192 ./football-archived-match-stats \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L3 \u2192 ../utils/optional-feed \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L4 \u2192 ../config/redis.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L6 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L7 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L8 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L9 \u2192 ../dtos/live-match.dto \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L1 \u2192 ./football-match-venue \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L3 \u2192 ../cache/football-schedule.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L5 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L8 \u2192 ../config/redis.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L9 \u2192 ../utils/football-competition-name \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L10 \u2192 ../utils/football-placeholder-team \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L22 \u2192 ../utils/sdapi-contestant \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L31 \u2192 ./football-motm \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-fixtures.ts:L2 \u2192 ./sdapi-opta-fixture.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L1 \u2192 ./prepared-replay-file \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L2 \u2192 ./gev-reference/replay-engine \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L3 \u2192 ./gev-reference/tactical-analysis \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L4 \u2192 ./opta-identity-alignment \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L5 \u2192 ./gev-formation-planner \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L7 \u2192 ./prepared-replay-archive \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L32 \u2192 ./opta-f13-f26-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L42 \u2192 ./opta-f24-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L43 \u2192 ./live-f24-event-store.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L44 \u2192 ./opta-f50-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L45 \u2192 ./opta-f9-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L46 \u2192 ./opta-feed-catalog.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L48 \u2192 ./gev-overlay-layers \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L49 \u2192 ./gev-player-metrics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L50 \u2192 ./gev-render-timeline \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L51 \u2192 ./gev-engine/replay-tracks \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L52 \u2192 ./opta-parser.utils \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L53 \u2192 ./football-momentum \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L1 \u2192 ../utils/sdapi-contestant \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L2 \u2192 ./football-goalkeeper-match-stats \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L3 \u2192 ./football-archived-match-stats \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L4 \u2192 ../config/redis.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L5 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L6 \u2192 ../dtos/team-sheet-stats.dto \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L14 \u2192 ../utils/football-opta-id \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L15 \u2192 ./football-driver-role \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L20 \u2192 ./gev-player-metrics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L21 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L22 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L23 \u2192 ../utils/optional-feed \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--routes-live-match-routes-audit.txt](../evidence/football-service--routes-live-match-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/routes/live-match.routes.ts | 27 | N | L5 \| const \| liveMatchRouter | 0/0/0/0/0/0 | N |
| services/football-service/src/config/env.config.ts | 130 | N | L129 \| const \| env | 0/0/0/0/0/0 | N |
| services/football-service/src/controllers/live-match.controller.ts | 183 | N | L16 \| class \| LiveMatchController; L182 \| const \| liveMatchController | 2/0/0/0/0/0 | N |
| services/football-service/src/dtos/gev-replay.dto.ts | 122 | N | L1 \| type \| GevEventType; L9 \| type \| TrackingKind; L11 \| type \| GevTrackingObject; L24 \| type \| GevTrackingFrame; L45 \| type \| GevReplayMetadata; L62 \| type \| GevTrackingBufferV2; L72 \| type \| FootballGevSnapshot; L115 \| type \| FootballGevStreamEvent | 0/0/0/0/0/0 | N |
| services/football-service/src/dtos/opta-archive.dto.ts | 235 | N | L3 \| type \| OptaFeedType; L8 \| type \| OptaCatalogEntry; L14 \| type \| OptaPlayer; L27 \| type \| OptaTeam; L34 \| type \| OptaCanonicalEvent; L58 \| type \| OptaDeletion; L65 \| type \| OptaF50Update; L76 \| type \| OptaStatistic; L84 \| type \| OptaF9State; L101 \| type \| OptaCommentary; L111 \| type \| OptaF13State; L118 \| type \| OptaF26State; L126 \| type \| OptaF50Checkpoint; L134 \| type \| OptaReplayPhase; L143 \| type \| OptaMotionPoint; L148 \| type \| OptaMotionSegment; L177 \| type \| OptaMotionKeyframe; L183 \| type \| OptaMotionTimeline; L189 \| type \| OptaPlannedPlayerKnot; L198 \| type \| OptaEngineTrackOwner; L206 \| type \| OptaPlannedPlayerTracks; L208 \| type \| PreparedOptaMatch | 0/0/0/0/0/0 | N |
| services/football-service/src/integrations/opta-archive-source.ts | 525 | Y | L13 \| type \| OptaArchiveObject; L21 \| type \| OptaArchiveListOptions; L30 \| const \| OPTA_REPLAY_FEED_FOLDERS; L34 \| function \| optaFootballRootPrefix; L40 \| function \| optaFootballSeason; L44 \| function \| optaCompetitionPrefixes; L61 \| function \| optaF40Prefixes; L67 \| function \| optaF1Prefixes; L72 \| function \| fixtureIdFromArchivePrefix; L77 \| function \| competitionArchiveBaseFromKey; L117 \| function \| preferredOptaCompetitionIds; L152 \| function \| preferredCompetitionBases; L174 \| function \| optaCompetitionPrefixesForMatch; L182 \| type \| OptaArchiveSource; L198 \| function \| liveF24Seasons; L204 \| function \| liveF24CompetitionBases; L238 \| function \| archiveObjectOrder; L260 \| function \| archiveObjectOrderWithMtime; L277 \| function \| isOptaArchivePayload; L288 \| class \| LocalOptaArchiveSource; L378 \| class \| S3OptaArchiveSource; L520 \| function \| createOptaArchiveSource | 0/0/0/2/0/0 | N |
| services/football-service/src/middleware/opta-xml-body.ts | 61 | N | L27 \| const \| stashGzipEncoding; L37 \| function \| decodeOptaXmlBody; L49 \| const \| optaXmlBody | 0/0/0/0/0/0 | N |
| services/football-service/src/services/captured-opta-f24-fixtures.ts | 881 | Y | L3 \| const \| CAPTURED_OPTA_F24_FIXTURES; L879 \| const \| CAPTURED_SCHEDULE_UUID_TO_OPTA_FIXTURE_ID | 0/0/0/0/0/0 | N |
| services/football-service/src/services/f24-parser.service.ts | 206 | N | L10 \| type \| F24ParsedResult; L20 \| class \| F24ParserService; L204 \| const \| f24ParserService | 6/0/0/0/0/0 | N |
| services/football-service/src/services/football-competition-priority.ts | 246 | N | L12 \| const \| FOOTBALL_EPL_PRIORITY; L13 \| const \| FOOTBALL_UCL_PRIORITY; L14 \| const \| FOOTBALL_EUROPA_PRIORITY; L15 \| const \| FOOTBALL_CHAMPIONSHIP_PRIORITY; L16 \| const \| FOOTBALL_DEFAULT_PRIORITY; L74 \| type \| FootballCompetitionInput; L96 \| function \| parsePriorityCompetitionIds; L123 \| function \| getFootballCompetitionPriority; L153 \| function \| isPremierLeagueCompetition; L158 \| function \| footballF24CompetitionLabel; L167 \| function \| isFootballPriorityCompetition; L176 \| function \| sameFootballCompetition; L202 \| type \| RankableFootballMatch; L218 \| function \| orderFootballMatchesByLivePriority | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-f24-match-filter.ts | 129 | N | L11 \| function \| footballFixtureIsFuture; L34 \| class \| FootballF24MatchFilter; L92 \| function \| isFootballF24Object; L101 \| const \| footballF24MatchFilter; L117 \| function \| filterFootballF24Schedule | 0/0/0/1/0/0 | N |
| services/football-service/src/services/football-live-simulation.service.ts | 150 | N | L9 \| const \| FOOTBALL_LIVE_SIMULATION_ID; L11 \| const \| FOOTBALL_LIVE_SIMULATION_ORIGIN_MS; L12 \| class \| FootballSimulationUnavailableError; L15 \| function \| footballSimulationClock; L22 \| class \| FootballLiveSimulationService; L149 \| const \| footballLiveSimulationService | 0/0/1/0/0/0 | N |
| services/football-service/src/services/football-player-names.ts | 206 | N | L4 \| type \| NameRow; L12 \| function \| footballNameKey; L23 \| function \| pickFootballShortName; L41 \| function \| footballProfileDisplayName; L51 \| function \| footballCardDisplayName; L67 \| class \| FootballPlayerNames; L136 \| const \| footballPlayerNames; L140 \| function \| attachFootballPlayerNames | 4/0/0/3/0/0 | N |
| services/football-service/src/services/football-simulation-team-sheet.ts | 86 | N | L11 \| function \| simulationTeamSheet | 0/0/0/0/0/0 | N |
| services/football-service/src/services/gev-replay-storage.service.ts | 461 | Y | L14 \| type \| ReplayQuality; L15 \| type \| ReplayReadiness; L17 \| type \| ReplaySourceManifest; L31 \| type \| ReplayManifest; L59 \| type \| TrackingDownloadClient; L68 \| class \| ReplayNotReadyError; L75 \| class \| ReplayEntitlementError; L84 \| class \| GevReplayStorageService; L460 \| const \| gevReplayStorageService | 0/0/0/0/0/0 | N |
| services/football-service/src/services/live-match.service.ts | 789 | Y | L24 \| class \| LiveMatchService; L787 \| const \| liveMatchService | 49/0/0/0/0/0 | N |
| services/football-service/src/services/match-calendar.service.ts | 659 | Y | L33 \| type \| MatchSummaryItem; L119 \| type \| FootballCalendarResult; L127 \| const \| FOOTBALL_CALENDAR_LOOKBACK_DAYS; L128 \| const \| FOOTBALL_CALENDAR_FORWARD_DAYS; L138 \| type \| CalendarMatchFetcher; L143 \| type \| CalendarRedis; L161 \| function \| calendarSlateMissedNearTerm; L174 \| function \| footballCalendarWindow; L185 \| function \| footballRawCalendarKey; L196 \| function \| parseCalendarMatchList; L236 \| function \| optaMatchIsInPlay; L247 \| function \| formatMatchSummary; L391 \| class \| MatchCalendarService; L658 \| const \| matchCalendarService | 2/0/0/2/0/0 | N |
| services/football-service/src/services/opta-archive-fixtures.ts | 265 | N | L4 \| type \| OptaArchiveFixtureRecord; L143 \| const \| SCHEDULE_UUID_TO_OPTA_FIXTURE_ID; L202 \| const \| OPTA_ARCHIVE_FIXTURES; L207 \| const \| OPTA_FIXTURE_ID_TO_SCHEDULE_UUID; L212 \| function \| liveF24FolderIds; L224 \| function \| archiveDatesCompatible; L233 \| function \| lookupKnownOptaArchiveFixture | 0/0/0/0/0/0 | N |
| services/football-service/src/services/opta-archive-gev.service.ts | 3220 | Y | L77 \| const \| PREPARED_PLANNER_VERSION; L104 \| type \| GevStoryMarkerKind; L131 \| type \| GevStoryMarker; L144 \| class \| OptaArchiveGevService; L1493 \| function \| ballHeightMetres; L2100 \| function \| scoreAtClock; L2138 \| function \| winProbFromScore; L2206 \| function \| storySeriesFromEvents; L2349 \| function \| storyMarkersFromEvents; L2460 \| function \| applyWinProbabilityStatistics; L2554 \| function \| matchStatsFromEvents; L2913 \| function \| rosterFromF24Events; L3032 \| function \| keeperPose; L3049 \| function \| lineupCoordsForFormation; L3062 \| function \| ensureLineupCoords; L3199 \| function \| carryFeetOf; L3219 \| const \| optaArchiveGevService | 0/0/0/52/0/0 | N |
| services/football-service/src/services/opta-archive-motion.service.ts | 1243 | Y | L24 \| type \| OptaMotionSample; L35 \| const \| LOOKAHEAD_EVENT_COUNT; L36 \| const \| TRACKING_SAMPLE_MS; L37 \| const \| TRACKING_AHEAD_MS; L39 \| const \| ARCHIVE_SESSION_AHEAD_MS; L40 \| const \| ARCHIVE_SESSION_BEHIND_MS; L41 \| const \| TRACKING_BEHIND_MS; L42 \| const \| TRACKING_MIN_GAP_MS; L68 \| class \| OptaArchiveMotionService; L271 \| function \| eventHorizonClocks; L292 \| function \| eventMatchClockMs; L299 \| function \| mergeMotionEvents; L317 \| function \| commentaryToEvents; L799 \| function \| annotateSegments; L847 \| function \| relocateDeadBalls; L944 \| function \| retimeFastSegments; L1154 \| function \| trackingBufferClocks; L1242 \| const \| optaArchiveMotionService | 0/0/0/33/0/0 | N |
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
- services/football-service/src/services/opta-archive-motion.service.ts:L46 NON_BALL_EVENTS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/opta-archive-motion.service.ts:L1047 STRUCK_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 8 | GET | / | inline-handler |
| 9 | GET | /list | inline-handler |
| 12 | GET | /:id/overview | inline-handler |
| 14 | GET | /:id/story-in-motion | inline-handler |
| 15 | GET | /:id/driving-players | inline-handler |
| 16 | GET | /:id/stats | inline-handler |
| 17 | GET | /:id/team-sheet | inline-handler |
| 18 | GET | /:id/ball-tracking | inline-handler |
| 21 | GET | /:id/stream | inline-handler |
| 22 | GET | /:id/sse | inline-handler |
| 26 | POST | /f24-push | ...optaXmlBody; inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["live-match.routes.ts"]
 class M0 {
 }
 class M1["env.config.ts"]
 class M1 {
 }
 class M2["live-match.controller.ts"]
 class M2 {
  <<Outlier>>
  <<Untyped>>
 }
 class M3["gev-replay.dto.ts"]
 class M3 {
 }
 class M4["opta-archive.dto.ts"]
 class M4 {
 }
 class M5["opta-archive-source.ts"]
 class M5 {
  <<Outlier>>
  <<Untyped>>
  +liveF24CompetitionBases()
  +relatedPremiumCompetitionIds()
  +preferredOptaCompetitionIds()
  +archiveObjectOrder()
 }
 class M6["opta-xml-body.ts"]
 class M6 {
  <<Outlier>>
  +decodeOptaXmlBody()
  +asBuffer()
  +stashGzipEncoding()
  +encodingOf()
 }
 class M7["captured-opta-f24-fixtures.ts"]
 class M7 {
  <<Outlier>>
 }
 class M8["f24-parser.service.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
 }
 class M9["football-competition-priority.ts"]
 class M9 {
  +getFootballCompetitionPriority()
  +orderFootballMatchesByLivePriority()
  +sameFootballCompetition()
  +parsePriorityCompetitionIds()
 }
 class M10["football-f24-match-filter.ts"]
 class M10 {
  <<Outlier>>
  <<Untyped>>
  +footballFixtureIsFuture()
  +filterFootballF24Schedule()
  +isFootballF24Object()
 }
 class M11["football-live-simulation.service.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
  +footballSimulationClock()
 }
 class M12["football-player-names.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +attachFootballPlayerNames() FAT_66_LOC
  +pickFootballShortName()
  +footballCardDisplayName()
  +footballNameKey()
 }
 class M13["football-simulation-team-sheet.ts"]
 class M13 {
  <<Outlier>>
  +simulationTeamSheet() FAT_75_LOC
 }
 class M14["gev-replay-storage.service.ts"]
 class M14 {
  <<Outlier>>
  +extractTrackingUrls()
  +writeJsonAtomic()
  +isGzip()
  +inferQuality()
 }
 class M15["live-match.service.ts"]
 class M15 {
  <<Outlier>>
  <<Untyped>>
 }
 class M16["match-calendar.service.ts"]
 class M16 {
  <<Outlier>>
  <<Untyped>>
  +formatMatchSummary() FAT_91_LOC
  +paginateCalendar()
  +parseCalendarMatchList()
  +calendarSlateMissedNearTerm()
 }
 class M17["opta-archive-fixtures.ts"]
 class M17 {
  +lookupKnownOptaArchiveFixture()
  +liveF24FolderIds()
  +archiveDatesCompatible()
 }
 class M18["opta-archive-gev.service.ts"]
 class M18 {
  <<Outlier>>
  <<Untyped>>
  +matchStatsFromEvents() FAT_147_LOC
  +syntheticFrame() FAT_100_LOC
  +plannedPlayerPosition() FAT_86_LOC
  +placedPosition() FAT_73_LOC
 }
 class M19["opta-archive-motion.service.ts"]
 class M19 {
  <<Outlier>>
  <<Untyped>>
  +appendSegments() FAT_123_LOC
  +relocateDeadBalls() FAT_88_LOC
  +retimeFastSegments() FAT_75_LOC
  +pushSegment()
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
 M0 ..> M2 : import L2
 M0 ..> M6 : import L3
 M2 ..> M12 : import L1
 M2 ..> M11 : import L2
 M2 ..> M9 : import L3
 M2 ..> M1 : import L4
 M2 ..> M10 : import L5
 M2 ..> M15 : import L8
 M2 ..> M21 : import L9
 M2 ..> M8 : import L10
 M2 ..> M20 : import L11
 M2 ..> M16 : import L12
 M2 ..> M22 : import L13
 M2 ..> M23 : import L14
 M4 ..> M5 : import L1
 M5 ..> M1 : import L6
 M5 ..> M9 : import L7
 M8 ..> M22 : import L3
 M8 ..> M20 : import L6
 M10 ..> M5 : import L1
 M10 ..> M7 : import L2
 M10 ..> M17 : import L3
 M10 ..> M16 : import L5
 M11 ..> M13 : import L1
 M11 ..> M3 : import L2
 M11 ..> M4 : import L3
 M11 ..> M1 : import L4
 M11 ..> M18 : import L5
 M11 ..> M19 : import L6
 M11 ..> M14 : import L7
 M12 ..> M1 : import L1
 M13 ..> M4 : import L1
 M13 ..> M18 : import L4
 M13 ..> M19 : import L5
 M13 ..> M21 : import L7
 M14 ..> M1 : import L10
 M14 ..> M3 : import L11
 M15 ..> M21 : import L2
 M15 ..> M22 : import L5
 M16 ..> M1 : import L4
 M16 ..> M22 : import L15
 M16 ..> M9 : import L16
 M17 ..> M7 : import L1
 M18 ..> M1 : import L10
 M18 ..> M22 : import L11
 M18 ..> M3 : import L12
 M18 ..> M4 : import L17
 M18 ..> M19 : import L33
 M18 ..> M14 : import L47
 M19 ..> M4 : import L1
 M20 ..> M22 : import L2
 M20 ..> M15 : import L3
 M21 ..> M17 : import L13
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
 Logic["Inspected orchestration - A025"]:::outlier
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
 Module["live-match.routes.ts"]:::outlier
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
| A025-01 | TS_SPEC_VIOLATION | LOW | services/football-service/src/controllers/live-match.controller.ts:L22 | source type boundary | EXPLICIT_ANY=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A025-02 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/opta-archive-source.ts:L1 | opta-archive-source.ts | 525 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A025-03 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/opta-archive-source.ts:L302 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A025-04 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | services/football-service/src/middleware/opta-xml-body.ts:L43 | gunzipSync(raw).toString | 2 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A025-05 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/captured-opta-f24-fixtures.ts:L1 | captured-opta-f24-fixtures.ts | 881 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A025-06 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/f24-parser.service.ts:L34 | F24ParserService.parseAndProcessF24Xml | 168 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A025-07 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/f24-parser.service.ts:L45 | source type boundary | EXPLICIT_ANY=6 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A025-08 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-f24-match-filter.ts:L83 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A025-09 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-f24-match-filter.ts:L35 | cache, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A025-10 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-live-simulation.service.ts:L130 | source type boundary | DOUBLE_CAST=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A025-11 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-live-simulation.service.ts:L23 | pending, snapshots, bufferEnds, overlays | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A025-12 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-player-names.ts:L140 | attachFootballPlayerNames | 66 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A025-13 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-names.ts:L143 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A025-14 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-player-names.ts:L68 | cache, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A025-15 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-simulation-team-sheet.ts:L11 | simulationTeamSheet | 75 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A025-16 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/gev-replay-storage.service.ts:L1 | gev-replay-storage.service.ts | 461 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A025-17 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/gev-replay-storage.service.ts:L85 | inFlight, manifestCache, indexCache, chunkCache | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A025-18 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/live-match.service.ts:L1 | live-match.service.ts | 789 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A025-19 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/live-match.service.ts:L42 | source type boundary | EXPLICIT_ANY=49 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A025-20 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L1 | match-calendar.service.ts | 659 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A025-21 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/match-calendar.service.ts:L212 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A025-22 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L392 | inFlight | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A025-23 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/opta-archive-gev.service.ts:L1 | opta-archive-gev.service.ts | 3220 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A025-24 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/opta-archive-gev.service.ts:L249 | source type boundary | NON_NULL_ASSERT=52 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A025-25 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/opta-archive-gev.service.ts:L145 | cache, preparing, publishedVersions, archiveQueue, archivePending | 5 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A025-26 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/opta-archive-motion.service.ts:L1 | opta-archive-motion.service.ts | 1243 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A025-27 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/opta-archive-motion.service.ts:L295 | source type boundary | NON_NULL_ASSERT=33 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A025-28 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/sse-stream.service.ts:L78 | source type boundary | EXPLICIT_ANY=6; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A025-29 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/sse-stream.service.ts:L14 | matchClients | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A025-30 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/team-sheet-stats.service.ts:L1 | team-sheet-stats.service.ts | 669 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A025-31 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/team-sheet-stats.service.ts:L196 | source type boundary | EXPLICIT_ANY=17 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A025-32 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/team-sheet-stats.service.ts:L609 | pending | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |

Diagram outlier parity: Module/Logic maps to A025-01, A025-02, A025-03, A025-04, A025-05, A025-06, A025-07, A025-08, A025-09, A025-10, A025-11, A025-12, A025-13, A025-14, A025-15, A025-16, A025-17, A025-18, A025-19, A025-20, A025-21, A025-22, A025-23, A025-24, A025-25, A025-26, A025-27, A025-28, A025-29, A025-30, A025-31, A025-32. State maps to A025-09, A025-11, A025-14, A025-17, A025-22, A025-25, A025-29, A025-32.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.get(ballTrackingKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/f24-parser.service.ts:L73 |
| CACHE | redisClient.set(ballTrackingKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/f24-parser.service.ts:L155 |
| CACHE | this.cache.get(this.key(match)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-f24-match-filter.ts:L49 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-f24-match-filter.ts:L78 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-f24-match-filter.ts:L84 |
| CACHE | this.cache.get(keyOf(key)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L78 |
| CACHE | this.cache.get(k) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L85 |
| CACHE | this.cache.get(keyOf(k)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L104 |
| CACHE | this.cache.set(keyOf(k)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L125 |
| CACHE | this.manifestCache.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L124 |
| CACHE | this.manifestCache.set(matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L128 |
| CACHE | this.indexCache.set(indexPath) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L329 |
| CACHE | this.indexCache.get(indexPath) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L343 |
| CACHE | this.indexCache.set(indexPath) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L346 |
| CACHE | this.chunkCache.get(chunkPath) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L351 |
| CACHE | this.chunkCache.set(chunkPath) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L357 |
| CACHE | this.manifestCache.set(manifest.matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L387 |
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
| services/football-service/src/routes/live-match.routes.ts | c8d8f77d48185cdc809acf47eb56058019605dd85e1f6dcd566b9471c8c6058c |
| services/football-service/src/config/env.config.ts | 97e27b6e58d38ebc38bf209c8594097ddfae70ffae252ba288dfcff2a6a78ba3 |
| services/football-service/src/controllers/live-match.controller.ts | 248e68b6c5c537297a23d730e189e0cf2fdacefe9282fd95c5eac332a39685de |
| services/football-service/src/dtos/gev-replay.dto.ts | b8cc7acba42f485e9153c3bb2593d7200a13552b6db22c38ca17a95eda52f005 |
| services/football-service/src/dtos/opta-archive.dto.ts | 6e87439ca6547c1d2e34a68c97be7b9af4db26e4800c4a922a23db8bd9bd89a3 |
| services/football-service/src/integrations/opta-archive-source.ts | fbcce7ceda8811fdf1d95260f027b1b7f5cbec9c485c711d4bf6d2ba9196562b |
| services/football-service/src/middleware/opta-xml-body.ts | 21502b4d2d838e96c195dd3a06ebddc35b0277c7640f92f9076ea0b0da790ba9 |
| services/football-service/src/services/captured-opta-f24-fixtures.ts | 0ad42e572b63c8fd00fd6f8efad809035e6d14231ea3da30d77983625c6d93c7 |
| services/football-service/src/services/f24-parser.service.ts | ac6be15e746ac527062fe5ccfcc93a96bfd106f10aa8606fc0fe7ba90dd5cbed |
| services/football-service/src/services/football-competition-priority.ts | c2292d7110f9263abc10fa63a41c2f830e754b69d0506177c64bb01fad5359ab |
| services/football-service/src/services/football-f24-match-filter.ts | 11555b1a7c40ef24f8e0173227d7d04d9b51082b5fbcbe430de8863ef1a829a1 |
| services/football-service/src/services/football-live-simulation.service.ts | e8603e47d5236edb27731a9aa3cd6fed0e836f3fe9f7fcc3d0c71aaca450bad4 |
| services/football-service/src/services/football-player-names.ts | 90a2f6d5e2bc40247b56c2785bce8fcc69f6cd3afdbe44ec2cf209174b976964 |
| services/football-service/src/services/football-simulation-team-sheet.ts | e7d79340e76105170ea42da15ae5382188e983c692635f390b9f30a25f92bd92 |
| services/football-service/src/services/gev-replay-storage.service.ts | bc3c05048c53cd027850dc13eaa01c1f96c41a73fb0dd685ac24bb2c82e5b02c |
| services/football-service/src/services/live-match.service.ts | 849879fa7ce00b44f1d57d65eea9c1f90fa539184093033187759af43d0a4857 |
| services/football-service/src/services/match-calendar.service.ts | 8ee7589c352feb3ef11370cc64c163ef16c935b2ba80e3530a46899858bee510 |
| services/football-service/src/services/opta-archive-fixtures.ts | 735eb0a0580763c27e3e26c07810edd631999f96def8b92ceaecf42b088b0f8d |
| services/football-service/src/services/opta-archive-gev.service.ts | 50e0c0c5aa11ede65af3ca987cb9f82216c430316c2bb3184944cd7c19ae4fef |
| services/football-service/src/services/opta-archive-motion.service.ts | b1c25d312f62b666631d5e6fa04e90c40306d2522e0a6f2434128144fb6030ac |
| services/football-service/src/services/sse-stream.service.ts | 240a950d21134577ad3f146240341d71e8ca4d5c77594f1fc12acfb87f810370 |
| services/football-service/src/services/team-sheet-stats.service.ts | b8649fc4efe80e0510f21f4a33496e5d8831c5c6e85cb6809c47b35e59924c66 |
| services/football-service/src/utils/logger.ts | a81974224457cfb885e016a668c3e3260611dba6506284f4f23b21bcf5e001b2 |
| services/football-service/src/utils/opta-football-feed.ts | de31e6470a96b0f4bb68ba8ffac5dc94b08d03359f41f115a050f2b6065913d4 |
