# gev-replay-sse.service.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "services-gev-replay-sse-service"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: gev-playback
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/services/gev-replay-sse.service.ts"
  - "services/football-service/src/config/env.config.ts"
  - "services/football-service/src/dtos/gev-replay.dto.ts"
  - "services/football-service/src/dtos/opta-archive.dto.ts"
  - "services/football-service/src/services/captured-opta-f24-fixtures.ts"
  - "services/football-service/src/services/football-ads/conditions.ts"
  - "services/football-service/src/services/football-ads/engine.ts"
  - "services/football-service/src/services/football-ads/repository.ts"
  - "services/football-service/src/services/football-ads/runtime.ts"
  - "services/football-service/src/services/football-ads/source.ts"
  - "services/football-service/src/services/football-complete-story.ts"
  - "services/football-service/src/services/football-live-simulation.service.ts"
  - "services/football-service/src/services/gev-replay-metrics.service.ts"
  - "services/football-service/src/services/gev-replay-storage.service.ts"
  - "services/football-service/src/services/gev-replay.service.ts"
  - "services/football-service/src/services/gev-tracking-tick-cache.ts"
  - "services/football-service/src/services/match-calendar.service.ts"
  - "services/football-service/src/services/opta-archive-gev.service.ts"
  - "services/football-service/src/services/opta-archive-motion.service.ts"
  - "services/football-service/src/services/prepared-replay-archive.ts"
  - "services/football-service/src/services/replay-availability-index.ts"
  - "services/football-service/src/services/replay-overlay-revision.ts"
  - "services/football-service/src/utils/ad-popup-destinations.ts"
  - "services/football-service/src/utils/logger.ts"
unattached_dependencies:
  - "services/football-service/src/dtos/opta-archive.dto.ts:L1 \u2192 ../integrations/opta-archive-source \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-ads/source.ts:L2 \u2192 ../live-f24-event-store.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-live-simulation.service.ts:L1 \u2192 ./football-simulation-team-sheet \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-replay-storage.service.ts:L12 \u2192 ./ma25-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-replay.service.ts:L26 \u2192 ./gev-replay-clock.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-replay.service.ts:L31 \u2192 ./gev-player-metrics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-replay.service.ts:L33 \u2192 ./opta-live-gev.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-replay.service.ts:L34 \u2192 ./gev-story-predictions.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-replay.service.ts:L35 \u2192 ./football-competition-priority \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-replay.service.ts:L39 \u2192 ./live-f24-s3-ingest.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-replay.service.ts:L44 \u2192 ./sdapi-opta-fixture.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-replay.service.ts:L50 \u2192 ./opta-feed-catalog.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-replay.service.ts:L51 \u2192 ./opta-archive-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L1 \u2192 ./football-match-venue \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L3 \u2192 ../cache/football-schedule.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L5 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L8 \u2192 ../config/redis.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L9 \u2192 ../utils/football-competition-name \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L10 \u2192 ../utils/football-placeholder-team \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L16 \u2192 ./football-competition-priority \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L22 \u2192 ../utils/sdapi-contestant \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L31 \u2192 ./football-motm \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L1 \u2192 ./prepared-replay-file \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L2 \u2192 ./gev-reference/replay-engine \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L3 \u2192 ./gev-reference/tactical-analysis \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L4 \u2192 ./opta-identity-alignment \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-gev.service.ts:L5 \u2192 ./gev-formation-planner \u2014 UNKNOWN (file not attached)"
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
  - "services/football-service/src/services/prepared-replay-archive.ts:L3 \u2192 ./f24-completion \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--services-gev-replay-sse-service-audit.txt](../evidence/football-service--services-gev-replay-sse-service-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/services/gev-replay-sse.service.ts | 178 | N | L11 \| class \| GevReplaySseService; L177 \| const \| gevReplaySseService | 0/0/0/0/0/0 | N |
| services/football-service/src/config/env.config.ts | 130 | N | L129 \| const \| env | 0/0/0/0/0/0 | N |
| services/football-service/src/dtos/gev-replay.dto.ts | 122 | N | L1 \| type \| GevEventType; L9 \| type \| TrackingKind; L11 \| type \| GevTrackingObject; L24 \| type \| GevTrackingFrame; L45 \| type \| GevReplayMetadata; L62 \| type \| GevTrackingBufferV2; L72 \| type \| FootballGevSnapshot; L115 \| type \| FootballGevStreamEvent | 0/0/0/0/0/0 | N |
| services/football-service/src/dtos/opta-archive.dto.ts | 235 | N | L3 \| type \| OptaFeedType; L8 \| type \| OptaCatalogEntry; L14 \| type \| OptaPlayer; L27 \| type \| OptaTeam; L34 \| type \| OptaCanonicalEvent; L58 \| type \| OptaDeletion; L65 \| type \| OptaF50Update; L76 \| type \| OptaStatistic; L84 \| type \| OptaF9State; L101 \| type \| OptaCommentary; L111 \| type \| OptaF13State; L118 \| type \| OptaF26State; L126 \| type \| OptaF50Checkpoint; L134 \| type \| OptaReplayPhase; L143 \| type \| OptaMotionPoint; L148 \| type \| OptaMotionSegment; L177 \| type \| OptaMotionKeyframe; L183 \| type \| OptaMotionTimeline; L189 \| type \| OptaPlannedPlayerKnot; L198 \| type \| OptaEngineTrackOwner; L206 \| type \| OptaPlannedPlayerTracks; L208 \| type \| PreparedOptaMatch | 0/0/0/0/0/0 | N |
| services/football-service/src/services/captured-opta-f24-fixtures.ts | 881 | Y | L3 \| const \| CAPTURED_OPTA_F24_FIXTURES; L879 \| const \| CAPTURED_SCHEDULE_UUID_TO_OPTA_FIXTURE_ID | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-ads/conditions.ts | 44 | N | L4 \| function \| footballAdConditions | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-ads/engine.ts | 87 | N | L7 \| type \| FootballAdFrame; L10 \| type \| FootballAdTrigger; L23 \| function \| footballEventPopupId; L41 \| class \| FootballAdEngine | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-ads/repository.ts | 42 | N | L13 \| type \| FootballAdRule; L14 \| function \| parseFootballAdRows; L19 \| class \| FootballAdRepository | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-ads/runtime.ts | 78 | N | L14 \| class \| FootballAdRuntime; L77 \| const \| footballAdRuntime | 0/0/0/3/0/0 | N |
| services/football-service/src/services/football-ads/source.ts | 20 | N | L7 \| function \| footballAdFrame | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-complete-story.ts | 58 | N | L4 \| function \| reconcileCompleteStory | 5/0/0/0/0/0 | N |
| services/football-service/src/services/football-live-simulation.service.ts | 150 | N | L9 \| const \| FOOTBALL_LIVE_SIMULATION_ID; L11 \| const \| FOOTBALL_LIVE_SIMULATION_ORIGIN_MS; L12 \| class \| FootballSimulationUnavailableError; L15 \| function \| footballSimulationClock; L22 \| class \| FootballLiveSimulationService; L149 \| const \| footballLiveSimulationService | 0/0/1/0/0/0 | N |
| services/football-service/src/services/gev-replay-metrics.service.ts | 88 | N | L1 \| type \| GevTickMetrics; L10 \| class \| GevReplayMetricsService; L87 \| const \| gevReplayMetricsService | 0/0/0/0/0/0 | N |
| services/football-service/src/services/gev-replay-storage.service.ts | 461 | Y | L14 \| type \| ReplayQuality; L15 \| type \| ReplayReadiness; L17 \| type \| ReplaySourceManifest; L31 \| type \| ReplayManifest; L59 \| type \| TrackingDownloadClient; L68 \| class \| ReplayNotReadyError; L75 \| class \| ReplayEntitlementError; L84 \| class \| GevReplayStorageService; L460 \| const \| gevReplayStorageService | 0/0/0/0/0/0 | N |
| services/football-service/src/services/gev-replay.service.ts | 1913 | Y | L81 \| type \| ReplayAvailability; L104 \| class \| LiveReplayConflictError; L115 \| class \| ReplayUnavailableError; L124 \| function \| archiveSdapiUuid; L132 \| type \| GevReplayCollaborators; L146 \| function \| lookupScheduleArchiveFixture; L185 \| class \| GevReplayService; L1464 \| function \| selectDeltaFrames; L1900 \| const \| gevReplayService; L1903 \| function \| boundedReplayEnrichment | 31/0/1/7/0/0 | N |
| services/football-service/src/services/gev-tracking-tick-cache.ts | 30 | N | L5 \| class \| GevTrackingTickCache | 0/0/1/1/0/0 | N |
| services/football-service/src/services/match-calendar.service.ts | 659 | Y | L33 \| type \| MatchSummaryItem; L119 \| type \| FootballCalendarResult; L127 \| const \| FOOTBALL_CALENDAR_LOOKBACK_DAYS; L128 \| const \| FOOTBALL_CALENDAR_FORWARD_DAYS; L138 \| type \| CalendarMatchFetcher; L143 \| type \| CalendarRedis; L161 \| function \| calendarSlateMissedNearTerm; L174 \| function \| footballCalendarWindow; L185 \| function \| footballRawCalendarKey; L196 \| function \| parseCalendarMatchList; L236 \| function \| optaMatchIsInPlay; L247 \| function \| formatMatchSummary; L391 \| class \| MatchCalendarService; L658 \| const \| matchCalendarService | 2/0/0/2/0/0 | N |
| services/football-service/src/services/opta-archive-gev.service.ts | 3220 | Y | L77 \| const \| PREPARED_PLANNER_VERSION; L104 \| type \| GevStoryMarkerKind; L131 \| type \| GevStoryMarker; L144 \| class \| OptaArchiveGevService; L1493 \| function \| ballHeightMetres; L2100 \| function \| scoreAtClock; L2138 \| function \| winProbFromScore; L2206 \| function \| storySeriesFromEvents; L2349 \| function \| storyMarkersFromEvents; L2460 \| function \| applyWinProbabilityStatistics; L2554 \| function \| matchStatsFromEvents; L2913 \| function \| rosterFromF24Events; L3032 \| function \| keeperPose; L3049 \| function \| lineupCoordsForFormation; L3062 \| function \| ensureLineupCoords; L3199 \| function \| carryFeetOf; L3219 \| const \| optaArchiveGevService | 0/0/0/52/0/0 | N |
| services/football-service/src/services/opta-archive-motion.service.ts | 1243 | Y | L24 \| type \| OptaMotionSample; L35 \| const \| LOOKAHEAD_EVENT_COUNT; L36 \| const \| TRACKING_SAMPLE_MS; L37 \| const \| TRACKING_AHEAD_MS; L39 \| const \| ARCHIVE_SESSION_AHEAD_MS; L40 \| const \| ARCHIVE_SESSION_BEHIND_MS; L41 \| const \| TRACKING_BEHIND_MS; L42 \| const \| TRACKING_MIN_GAP_MS; L68 \| class \| OptaArchiveMotionService; L271 \| function \| eventHorizonClocks; L292 \| function \| eventMatchClockMs; L299 \| function \| mergeMotionEvents; L317 \| function \| commentaryToEvents; L799 \| function \| annotateSegments; L847 \| function \| relocateDeadBalls; L944 \| function \| retimeFastSegments; L1154 \| function \| trackingBufferClocks; L1242 \| const \| optaArchiveMotionService | 0/0/0/33/0/0 | N |
| services/football-service/src/services/prepared-replay-archive.ts | 288 | N | L6 \| type \| ReplayObjectStore; L14 \| function \| completedPreparedReplay; L19 \| function \| validPreparedReplay; L32 \| class \| PreparedReplayArchive; L111 \| type \| PreparedReplayStore; L136 \| class \| SectionedReplayArchive; L280 \| function \| configuredPreparedReplayArchive | 9/0/0/0/0/0 | N |
| services/football-service/src/services/replay-availability-index.ts | 121 | N | L11 \| class \| ReplayAvailabilityIndex; L109 \| function \| configuredReplayAvailabilityIndex | 3/0/0/0/0/0 | N |
| services/football-service/src/services/replay-overlay-revision.ts | 11 | N | L4 \| function \| replayOverlayRevision | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/ad-popup-destinations.ts | 29 | N | L2 \| const \| popupDestinations; L23 \| function \| applyPopupDestination | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/logger.ts | 15 | N | L3 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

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
| 104 | setInterval | () => { void tick(); } | Invocation/enablement UNKNOWN |
| 160 | setInterval | () => { if (closed \|\| blocked) return; if (!res.write(ˋ: heartbeat ${new Date().toISOString()}\n\nˋ)) markBlocked(); } | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["gev-replay-sse.service.ts"]
 class M0 {
  <<Outlier>>
 }
 class M1["env.config.ts"]
 class M1 {
 }
 class M2["gev-replay.dto.ts"]
 class M2 {
 }
 class M3["opta-archive.dto.ts"]
 class M3 {
 }
 class M4["captured-opta-f24-fixtures.ts"]
 class M4 {
  <<Outlier>>
 }
 class M5["conditions.ts"]
 class M5 {
  +footballAdConditions()
 }
 class M6["engine.ts"]
 class M6 {
  <<Outlier>>
  +footballEventPopupId()
 }
 class M7["repository.ts"]
 class M7 {
  +parseFootballAdRows()
 }
 class M8["runtime.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
 }
 class M9["source.ts"]
 class M9 {
  +footballAdFrame()
 }
 class M10["football-complete-story.ts"]
 class M10 {
  <<Outlier>>
  <<Untyped>>
  +reconcileCompleteStory()
 }
 class M11["football-live-simulation.service.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
  +footballSimulationClock()
 }
 class M12["gev-replay-metrics.service.ts"]
 class M12 {
  +percentile()
 }
 class M13["gev-replay-storage.service.ts"]
 class M13 {
  <<Outlier>>
  +extractTrackingUrls()
  +writeJsonAtomic()
  +isGzip()
  +inferQuality()
 }
 class M14["gev-replay.service.ts"]
 class M14 {
  <<Outlier>>
  <<Untyped>>
  +buildSnapshot() FAT_192_LOC
  +lookupScheduleArchiveFixture()
  +statsOnlyManifest()
  +storyMarkerKind()
 }
 class M15["gev-tracking-tick-cache.ts"]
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
 class M17["opta-archive-gev.service.ts"]
 class M17 {
  <<Outlier>>
  <<Untyped>>
  +matchStatsFromEvents() FAT_147_LOC
  +syntheticFrame() FAT_100_LOC
  +plannedPlayerPosition() FAT_86_LOC
  +placedPosition() FAT_73_LOC
 }
 class M18["opta-archive-motion.service.ts"]
 class M18 {
  <<Outlier>>
  <<Untyped>>
  +appendSegments() FAT_123_LOC
  +relocateDeadBalls() FAT_88_LOC
  +retimeFastSegments() FAT_75_LOC
  +pushSegment()
 }
 class M19["prepared-replay-archive.ts"]
 class M19 {
  <<Outlier>>
  <<Untyped>>
  +validPreparedReplay()
  +configuredPreparedReplayArchive()
  +completedPreparedReplay()
  +digest()
 }
 class M20["replay-availability-index.ts"]
 class M20 {
  <<Outlier>>
  <<Untyped>>
  +configuredReplayAvailabilityIndex()
  +hash()
 }
 class M21["replay-overlay-revision.ts"]
 class M21 {
  +replayOverlayRevision()
 }
 class M22["ad-popup-destinations.ts"]
 class M22 {
  +applyPopupDestination()
 }
 class M23["logger.ts"]
 class M23 {
 }
 M0 ..> M8 : import L1
 M0 ..> M6 : import L2
 M0 ..> M1 : import L4
 M0 ..> M2 : import L5
 M0 ..> M23 : import L6
 M0 ..> M12 : import L7
 M0 ..> M14 : import L8
 M0 ..> M13 : import L9
 M5 ..> M3 : import L1
 M6 ..> M22 : import L1
 M6 ..> M3 : import L3
 M6 ..> M18 : import L4
 M6 ..> M5 : import L5
 M6 ..> M7 : import L6
 M7 ..> M1 : import L2
 M8 ..> M22 : import L1
 M8 ..> M7 : import L3
 M8 ..> M6 : import L4
 M8 ..> M18 : import L5
 M9 ..> M17 : import L1
 M9 ..> M11 : import L3
 M9 ..> M6 : import L4
 M10 ..> M2 : import L1
 M11 ..> M2 : import L2
 M11 ..> M3 : import L3
 M11 ..> M1 : import L4
 M11 ..> M17 : import L5
 M11 ..> M18 : import L6
 M11 ..> M13 : import L7
 M13 ..> M1 : import L10
 M13 ..> M2 : import L11
 M14 ..> M9 : import L1
 M14 ..> M8 : import L2
 M14 ..> M15 : import L3
 M14 ..> M11 : import L4
 M14 ..> M20 : import L5
 M14 ..> M19 : import L7
 M14 ..> M17 : import L8
 M14 ..> M21 : import L9
 M14 ..> M10 : import L10
 M14 ..> M4 : import L11
 M14 ..> M2 : import L12
 M14 ..> M16 : import L18
 M14 ..> M13 : import L19
 M14 ..> M1 : import L30
 M14 ..> M17 : import L32
 M14 ..> M23 : import L43
 M14 ..> M18 : import L56
 M16 ..> M1 : import L4
 M16 ..> M23 : import L15
 M17 ..> M19 : import L7
 M17 ..> M1 : import L10
 M17 ..> M23 : import L11
 M17 ..> M2 : import L12
 M17 ..> M3 : import L17
 M17 ..> M18 : import L33
 M17 ..> M13 : import L47
 M18 ..> M3 : import L1
 M19 ..> M3 : import L4
 M20 ..> M14 : import L3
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
 Logic["Inspected orchestration - A033"]:::outlier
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
 Module["gev-replay-sse.service.ts"]:::outlier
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
| A033-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/gev-replay-sse.service.ts:L15 | GevReplaySseService.registerClient | 160 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A033-02 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/captured-opta-f24-fixtures.ts:L1 | captured-opta-f24-fixtures.ts | 881 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A033-03 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-ads/engine.ts:L42 | seen | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A033-04 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-ads/runtime.ts:L26 | source type boundary | NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A033-05 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-ads/runtime.ts:L15 | sessions, listeners, progress | 3 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A033-06 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-complete-story.ts:L4 | source type boundary | EXPLICIT_ANY=5 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A033-07 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-live-simulation.service.ts:L130 | source type boundary | DOUBLE_CAST=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A033-08 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-live-simulation.service.ts:L23 | pending, snapshots, bufferEnds, overlays | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A033-09 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/gev-replay-storage.service.ts:L1 | gev-replay-storage.service.ts | 461 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A033-10 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/gev-replay-storage.service.ts:L85 | inFlight, manifestCache, indexCache, chunkCache | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A033-11 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/gev-replay.service.ts:L1 | gev-replay.service.ts | 1913 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A033-12 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/gev-replay.service.ts:L97 | source type boundary | EXPLICIT_ANY=31; DOUBLE_CAST=1; NON_NULL_ASSERT=7 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A033-13 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/gev-replay.service.ts:L187 | teamIds, lastArchivePositionMs, lastBufferEndMs, lastSemanticKey, lastReplayOverlayKey, lastLiveOverlay, emitSequence, pendingSeek, seekHoldUntil, liveStatsSessions, preparedAvailability, preparedChecks, discoveredAvailability, availabilityDiscoveryMissUntil, archivePrefetchUntil, completeStories, completeStoryRequests | 17 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A033-14 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/gev-tracking-tick-cache.ts:L13 | source type boundary | DOUBLE_CAST=1; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A033-15 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/gev-tracking-tick-cache.ts:L6 | entries | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A033-16 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L1 | match-calendar.service.ts | 659 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A033-17 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/match-calendar.service.ts:L212 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A033-18 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L392 | inFlight | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A033-19 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/opta-archive-gev.service.ts:L1 | opta-archive-gev.service.ts | 3220 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A033-20 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/opta-archive-gev.service.ts:L249 | source type boundary | NON_NULL_ASSERT=52 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A033-21 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/opta-archive-gev.service.ts:L145 | cache, preparing, publishedVersions, archiveQueue, archivePending | 5 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A033-22 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/opta-archive-motion.service.ts:L1 | opta-archive-motion.service.ts | 1243 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A033-23 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/opta-archive-motion.service.ts:L295 | source type boundary | NON_NULL_ASSERT=33 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A033-24 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/prepared-replay-archive.ts:L19 | source type boundary | EXPLICIT_ANY=9 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A033-25 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/prepared-replay-archive.ts:L33 | invalid, invalid | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A033-26 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/replay-availability-index.ts:L24 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A033-01, A033-02, A033-03, A033-04, A033-05, A033-06, A033-07, A033-08, A033-09, A033-10, A033-11, A033-12, A033-13, A033-14, A033-15, A033-16, A033-17, A033-18, A033-19, A033-20, A033-21, A033-22, A033-23, A033-24, A033-25, A033-26. State maps to A033-03, A033-05, A033-08, A033-10, A033-13, A033-15, A033-18, A033-21, A033-25.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | this.manifestCache.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L124 |
| CACHE | this.manifestCache.set(matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L128 |
| CACHE | this.indexCache.set(indexPath) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L329 |
| CACHE | this.indexCache.get(indexPath) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L343 |
| CACHE | this.indexCache.set(indexPath) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L346 |
| CACHE | this.chunkCache.get(chunkPath) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L351 |
| CACHE | this.chunkCache.set(chunkPath) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L357 |
| CACHE | this.manifestCache.set(manifest.matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L387 |
| OBJECT_STORE | this.archivePrefetchUntil.get(id) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay.service.ts:L445 |
| OBJECT_STORE | this.archivePrefetchUntil.set(id) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay.service.ts:L449 |
| OBJECT_STORE | this.lastArchivePositionMs.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay.service.ts:L1102 |
| OBJECT_STORE | this.lastArchivePositionMs.set(matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay.service.ts:L1122 |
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
| OBJECT_STORE | this.store.read(root + 'manifest.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L49 |
| OBJECT_STORE | this.store.read(ˋ${root}${m.sha256}/${index}.jsonˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L59 |
| OBJECT_STORE | this.store.read(root + 'manifest.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L81 |
| OBJECT_STORE | this.store.write(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L94 |
| OBJECT_STORE | this.store.read(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L95 |
| OBJECT_STORE | this.store.write(root + 'manifest.json') | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L102 |
| OBJECT_STORE | this.store.read(root + 'manifest.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L103 |
| OBJECT_STORE | this.store.read(this.root(id) + 'manifest.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L147 |
| OBJECT_STORE | this.store.read(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L156 |
| OBJECT_STORE | this.store.read(root + 'manifest.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L169 |
| OBJECT_STORE | this.store.read(root + 'manifest.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L239 |
| OBJECT_STORE | this.store.write(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L244 |
| OBJECT_STORE | this.store.write(root + 'manifest.json') | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L274 |
| OBJECT_STORE | this.store.read(root + 'manifest.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L275 |
| OBJECT_STORE | this.store.read(this.key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/replay-availability-index.ts:L47 |
| OBJECT_STORE | this.store.read(this.key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/replay-availability-index.ts:L93 |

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
| services/football-service/src/services/gev-replay-sse.service.ts | 3d9ee348831ad34b1d67d2eeafd02b702d752edb74ddabc1b9e67769cd4c3da8 |
| services/football-service/src/config/env.config.ts | 97e27b6e58d38ebc38bf209c8594097ddfae70ffae252ba288dfcff2a6a78ba3 |
| services/football-service/src/dtos/gev-replay.dto.ts | b8cc7acba42f485e9153c3bb2593d7200a13552b6db22c38ca17a95eda52f005 |
| services/football-service/src/dtos/opta-archive.dto.ts | 6e87439ca6547c1d2e34a68c97be7b9af4db26e4800c4a922a23db8bd9bd89a3 |
| services/football-service/src/services/captured-opta-f24-fixtures.ts | 0ad42e572b63c8fd00fd6f8efad809035e6d14231ea3da30d77983625c6d93c7 |
| services/football-service/src/services/football-ads/conditions.ts | 8fef5cbe57d2611c25ca3f604bcaa2510c63e8b070aa761356a77f5769adb88d |
| services/football-service/src/services/football-ads/engine.ts | e4dd394f1aa8b66de356668437920979286149b9fb635d328d155d983dfda337 |
| services/football-service/src/services/football-ads/repository.ts | 43f6a71bbeac36a393130f449e1ae2d644c305e82ea5078c0b09329f77bd77ca |
| services/football-service/src/services/football-ads/runtime.ts | 75e09ce3bec3a11dde74a972ac35428bd2060476c9f11f581489d44f928ac444 |
| services/football-service/src/services/football-ads/source.ts | c3b23f86e3de45ccf26220015afff5cbe4b3c43f01a573105464b10a63c605d1 |
| services/football-service/src/services/football-complete-story.ts | e217df2da194706bb6198b320de1ba9bc8594b9d88367e1eb471aa499693f3bb |
| services/football-service/src/services/football-live-simulation.service.ts | e8603e47d5236edb27731a9aa3cd6fed0e836f3fe9f7fcc3d0c71aaca450bad4 |
| services/football-service/src/services/gev-replay-metrics.service.ts | b41cca8219a1061e66b235c50f509afd732915e54636b60c64ec84709b7e580c |
| services/football-service/src/services/gev-replay-storage.service.ts | bc3c05048c53cd027850dc13eaa01c1f96c41a73fb0dd685ac24bb2c82e5b02c |
| services/football-service/src/services/gev-replay.service.ts | 9ca8498933bdd20c76ba226ec06c920da6976b30f8e5b3c42e6dcdc8c28e7708 |
| services/football-service/src/services/gev-tracking-tick-cache.ts | fdf5a79abd18eb4b5bceba4b408849aabd1add18841085db4abac223e2c667ff |
| services/football-service/src/services/match-calendar.service.ts | 8ee7589c352feb3ef11370cc64c163ef16c935b2ba80e3530a46899858bee510 |
| services/football-service/src/services/opta-archive-gev.service.ts | 50e0c0c5aa11ede65af3ca987cb9f82216c430316c2bb3184944cd7c19ae4fef |
| services/football-service/src/services/opta-archive-motion.service.ts | b1c25d312f62b666631d5e6fa04e90c40306d2522e0a6f2434128144fb6030ac |
| services/football-service/src/services/prepared-replay-archive.ts | a1c10e7b22f4a7ee6091359fb1cd73fd3927f387a12bf8e14624a729590a2cae |
| services/football-service/src/services/replay-availability-index.ts | 183a82798fcdd7486851f355161b64a9c9c21933461f8e95869d3f74fe357700 |
| services/football-service/src/services/replay-overlay-revision.ts | 0f5f1386889475275bbb678210ed60ee73460db886199f0b0029c4eebb5cc289 |
| services/football-service/src/utils/ad-popup-destinations.ts | b52739dfebcdb5bed6190a10d6f333a9ae64a82ae24421a1c666ddf2d730e2a1 |
| services/football-service/src/utils/logger.ts | a81974224457cfb885e016a668c3e3260611dba6506284f4f23b21bcf5e001b2 |
