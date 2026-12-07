# live-f24-s3-poller.service.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "services-live-f24-s3-poller-service"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: live-f24-s3-poller-service
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/services/live-f24-s3-poller.service.ts"
  - "services/football-service/src/cache/football-schedule.keys.ts"
  - "services/football-service/src/config/env.config.ts"
  - "services/football-service/src/config/redis.config.ts"
  - "services/football-service/src/dtos/gev-replay.dto.ts"
  - "services/football-service/src/dtos/opta-archive.dto.ts"
  - "services/football-service/src/integrations/opta-archive-source.ts"
  - "services/football-service/src/integrations/sdapi.client.ts"
  - "services/football-service/src/services/football-competition-priority.ts"
  - "services/football-service/src/services/football-match-venue.ts"
  - "services/football-service/src/services/football-motm.ts"
  - "services/football-service/src/services/gev-player-metrics.ts"
  - "services/football-service/src/services/gev-replay-storage.service.ts"
  - "services/football-service/src/services/live-f24-event-store.service.ts"
  - "services/football-service/src/services/live-f24-s3-sync.service.ts"
  - "services/football-service/src/services/live-opta-roster.service.ts"
  - "services/football-service/src/services/live-opta-vision.service.ts"
  - "services/football-service/src/services/live-sdapi-event-sync.service.ts"
  - "services/football-service/src/services/match-calendar.service.ts"
  - "services/football-service/src/services/opta-live-gev.service.ts"
  - "services/football-service/src/utils/football-competition-name.ts"
  - "services/football-service/src/utils/football-placeholder-team.ts"
  - "services/football-service/src/utils/logger.ts"
  - "services/football-service/src/utils/sdapi-contestant.ts"
unattached_dependencies:
  - "services/football-service/src/integrations/sdapi.client.ts:L1 \u2192 ./sdapi-request-context \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L3 \u2192 ./sdapi-archive-index.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L8 \u2192 ../cache/compressed-json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L11 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-player-metrics.ts:L1 \u2192 ./football-driver-pairs \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-player-metrics.ts:L3 \u2192 ./opta-archive-motion.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-player-metrics.ts:L4 \u2192 ./opta-parser.utils \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-replay-storage.service.ts:L12 \u2192 ./ma25-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L3 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L5 \u2192 ./opta-archive-motion.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L6 \u2192 ./opta-f24-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L7 \u2192 ./sdapi-opta-fixture.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L8 \u2192 ./live-event-push.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L9 \u2192 ./opta-archive-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L13 \u2192 ./sdapi-live-events.parser \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L32 \u2192 ./f24-completion \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-s3-sync.service.ts:L7 \u2192 ./opta-archive-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-s3-sync.service.ts:L8 \u2192 ./opta-feed-catalog.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-opta-roster.service.ts:L15 \u2192 ./opta-feed-catalog.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-opta-roster.service.ts:L16 \u2192 ./opta-f40-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-opta-roster.service.ts:L17 \u2192 ./opta-f9-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-opta-roster.service.ts:L18 \u2192 ./opta-parser.utils \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-opta-roster.service.ts:L23 \u2192 ./sdapi-live-events.parser \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-opta-vision.service.ts:L5 \u2192 ./gev-overlay-layers \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-opta-vision.service.ts:L6 \u2192 ./opta-archive-motion.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-opta-vision.service.ts:L7 \u2192 ./opta-parser.utils \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-opta-vision.service.ts:L9 \u2192 ./sdapi-live-events.parser \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-sdapi-event-sync.service.ts:L9 \u2192 ./sdapi-live-events.parser \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-live-gev.service.ts:L29 \u2192 ./opta-archive-gev.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-live-gev.service.ts:L34 \u2192 ./gev-story-predictions.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-live-gev.service.ts:L39 \u2192 ./sdapi-opta-fixture.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-live-gev.service.ts:L43 \u2192 ./opta-live-gev-guide \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-live-gev.service.ts:L44 \u2192 ./opta-parser.utils \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-live-gev.service.ts:L45 \u2192 ./opta-archive-fixtures \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--services-live-f24-s3-poller-service-audit.txt](../evidence/football-service--services-live-f24-s3-poller-service-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/services/live-f24-s3-poller.service.ts | 88 | N | L24 \| class \| LiveF24S3PollerService; L87 \| const \| liveF24S3PollerService | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/football-schedule.keys.ts | 6 | N | L1 \| const \| FOOTBALL_HOME_ENVELOPE_VERSION; L3 \| function \| footballHomeRecoveryKey | 0/0/0/0/0/0 | N |
| services/football-service/src/config/env.config.ts | 130 | N | L129 \| const \| env | 0/0/0/0/0/0 | N |
| services/football-service/src/config/redis.config.ts | 44 | N | L8 \| const \| redisClient; L32 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/football-service/src/dtos/gev-replay.dto.ts | 122 | N | L1 \| type \| GevEventType; L9 \| type \| TrackingKind; L11 \| type \| GevTrackingObject; L24 \| type \| GevTrackingFrame; L45 \| type \| GevReplayMetadata; L62 \| type \| GevTrackingBufferV2; L72 \| type \| FootballGevSnapshot; L115 \| type \| FootballGevStreamEvent | 0/0/0/0/0/0 | N |
| services/football-service/src/dtos/opta-archive.dto.ts | 235 | N | L3 \| type \| OptaFeedType; L8 \| type \| OptaCatalogEntry; L14 \| type \| OptaPlayer; L27 \| type \| OptaTeam; L34 \| type \| OptaCanonicalEvent; L58 \| type \| OptaDeletion; L65 \| type \| OptaF50Update; L76 \| type \| OptaStatistic; L84 \| type \| OptaF9State; L101 \| type \| OptaCommentary; L111 \| type \| OptaF13State; L118 \| type \| OptaF26State; L126 \| type \| OptaF50Checkpoint; L134 \| type \| OptaReplayPhase; L143 \| type \| OptaMotionPoint; L148 \| type \| OptaMotionSegment; L177 \| type \| OptaMotionKeyframe; L183 \| type \| OptaMotionTimeline; L189 \| type \| OptaPlannedPlayerKnot; L198 \| type \| OptaEngineTrackOwner; L206 \| type \| OptaPlannedPlayerTracks; L208 \| type \| PreparedOptaMatch | 0/0/0/0/0/0 | N |
| services/football-service/src/integrations/opta-archive-source.ts | 525 | Y | L13 \| type \| OptaArchiveObject; L21 \| type \| OptaArchiveListOptions; L30 \| const \| OPTA_REPLAY_FEED_FOLDERS; L34 \| function \| optaFootballRootPrefix; L40 \| function \| optaFootballSeason; L44 \| function \| optaCompetitionPrefixes; L61 \| function \| optaF40Prefixes; L67 \| function \| optaF1Prefixes; L72 \| function \| fixtureIdFromArchivePrefix; L77 \| function \| competitionArchiveBaseFromKey; L117 \| function \| preferredOptaCompetitionIds; L152 \| function \| preferredCompetitionBases; L174 \| function \| optaCompetitionPrefixesForMatch; L182 \| type \| OptaArchiveSource; L198 \| function \| liveF24Seasons; L204 \| function \| liveF24CompetitionBases; L238 \| function \| archiveObjectOrder; L260 \| function \| archiveObjectOrderWithMtime; L277 \| function \| isOptaArchivePayload; L288 \| class \| LocalOptaArchiveSource; L378 \| class \| S3OptaArchiveSource; L520 \| function \| createOptaArchiveSource | 0/0/0/2/0/0 | N |
| services/football-service/src/integrations/sdapi.client.ts | 1598 | Y | L13 \| class \| SdapiEntitlementError; L23 \| const \| MA21_LIVE_WIN_PROBABILITY_PATH; L25 \| function \| sdapiMa21Url; L29 \| function \| sdapiMa21FxUrl; L34 \| const \| TM1_TEAM_MATCHES_LOOKBACK_DAYS; L36 \| const \| TM1_H2H_LOOKBACK_DAYS; L37 \| const \| MATCH_CALENDAR_LOOKBACK_DAYS; L38 \| const \| MATCH_CALENDAR_LOOKAHEAD_DAYS; L42 \| function \| sdapiSoccerdataBase; L52 \| function \| sdapiInjuriesUrl; L65 \| function \| sdapiTeamMatchesUrl; L93 \| function \| sdapiMatchCalendarUrl; L106 \| function \| collectSdapiMatches; L112 \| const \| SDAPI_MATCHES_PAGE_SIZE; L113 \| const \| SDAPI_MATCHES_MAX_PAGES; L114 \| const \| SDAPI_UNFILTERED_MATCH_SCAN_MAX_PAGE; L117 \| function \| sdapiMatchesDateWindowUrl; L128 \| function \| sdapiMatchesPageUrl; L132 \| function \| sdapiMatchDay; L139 \| function \| sdapiMatchId; L144 \| function \| sdapiShiftUtcDay; L150 \| function \| sdapiMatchesInDateWindow; L166 \| const \| SDAPI_DATE_WINDOW_NEAR_DAYS; L168 \| function \| sdapiDateWindowMissedNearTerm; L228 \| function \| isSdapiRosterCacheKey; L233 \| function \| isSdapiPlayerCareerCacheKey; L267 \| function \| sdapiFinishedMatchCacheTtlSec; L278 \| function \| sdapiFeedCacheTtlSec; L285 \| function \| sdapiMatchesDateRange; L291 \| function \| sdapiDateRangesOverlap; L308 \| type \| SdapiFeedOutcome; L333 \| class \| SdapiClient; L1597 \| const \| sdapiClient | 2/0/0/10/0/0 | N |
| services/football-service/src/services/football-competition-priority.ts | 246 | N | L12 \| const \| FOOTBALL_EPL_PRIORITY; L13 \| const \| FOOTBALL_UCL_PRIORITY; L14 \| const \| FOOTBALL_EUROPA_PRIORITY; L15 \| const \| FOOTBALL_CHAMPIONSHIP_PRIORITY; L16 \| const \| FOOTBALL_DEFAULT_PRIORITY; L74 \| type \| FootballCompetitionInput; L96 \| function \| parsePriorityCompetitionIds; L123 \| function \| getFootballCompetitionPriority; L153 \| function \| isPremierLeagueCompetition; L158 \| function \| footballF24CompetitionLabel; L167 \| function \| isFootballPriorityCompetition; L176 \| function \| sameFootballCompetition; L202 \| type \| RankableFootballMatch; L218 \| function \| orderFootballMatchesByLivePriority | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-match-venue.ts | 44 | N | L3 \| function \| footballMatchVenue; L14 \| class \| FootballMatchVenueReader | 2/0/0/1/0/0 | N |
| services/football-service/src/services/football-motm.ts | 479 | Y | L2 \| type \| FootballManOfTheMatch; L105 \| function \| calculateFootballPlayerRating; L140 \| function \| normalizeFootballRating; L148 \| function \| formatFootballRating; L467 \| function \| pickFootballManOfTheMatch | 0/0/0/0/0/0 | N |
| services/football-service/src/services/gev-player-metrics.ts | 533 | Y | L6 \| const \| PLAYER_WINDOW_MS; L39 \| type \| PlayerMetricRow; L72 \| type \| DrivingSpotlights; L186 \| function \| liveRatingFromTally; L223 \| function \| pitchPosition; L295 \| function \| playerMetricsFromEvents; L386 \| function \| toSpotlight; L454 \| function \| pickDrivingPlayers; L520 \| function \| hasDrivingPlayer | 0/0/0/0/0/0 | N |
| services/football-service/src/services/gev-replay-storage.service.ts | 461 | Y | L14 \| type \| ReplayQuality; L15 \| type \| ReplayReadiness; L17 \| type \| ReplaySourceManifest; L31 \| type \| ReplayManifest; L59 \| type \| TrackingDownloadClient; L68 \| class \| ReplayNotReadyError; L75 \| class \| ReplayEntitlementError; L84 \| class \| GevReplayStorageService; L460 \| const \| gevReplayStorageService | 0/0/0/0/0/0 | N |
| services/football-service/src/services/live-f24-event-store.service.ts | 677 | Y | L17 \| const \| LIVE_F24_LIVE_LEAD_MS; L25 \| function \| liveGevSourceRank; L33 \| re-export \| ./f24-completion; L36 \| function \| isHalfTimeEvents; L50 \| function \| liveCommittedClockMs; L70 \| function \| liveCommittedPeriod; L87 \| type \| LiveF24StoreState; L110 \| class \| LiveF24EventStoreService; L572 \| function \| mergeLiveF24Events; L672 \| const \| liveF24EventStore; L674 \| function \| isLiveF24State | 1/0/0/1/0/0 | N |
| services/football-service/src/services/live-f24-s3-sync.service.ts | 106 | N | L25 \| class \| LiveF24S3SyncService; L105 \| const \| liveF24S3SyncService | 0/0/0/0/0/0 | N |
| services/football-service/src/services/live-opta-roster.service.ts | 235 | N | L27 \| type \| LiveRosterLoadContext; L34 \| type \| LiveOptaRosterLoader; L43 \| class \| LiveOptaRosterService; L174 \| function \| mergeNamedPlayers; L212 \| function \| f40BasesFor; L234 \| const \| liveOptaRosterService | 0/0/0/0/0/0 | N |
| services/football-service/src/services/live-opta-vision.service.ts | 1165 | Y | L12 \| const \| VISION_SHAPE_POLL_MS; L14 \| const \| VISION_ANALYTICS_POLL_MS; L21 \| type \| VisionRun; L29 \| type \| VisionPressurePoint; L36 \| type \| VisionPhase; L44 \| type \| VisionSlot; L52 \| type \| VisionRunTotal; L57 \| type \| VisionPlayerStat; L63 \| type \| VisionOverlay; L99 \| type \| LiveOptaVisionLoader; L153 \| function \| parseVisionPlayers; L185 \| function \| parseVisionRuns; L215 \| function \| parseVisionEvents; L219 \| function \| parseVisionPressure; L274 \| function \| parseVisionPhases; L305 \| function \| parseVisionSlots; L344 \| function \| parseVisionRunTotals; L365 \| function \| parseVisionPhaseSummary; L371 \| function \| parseVisionPlayerStats; L400 \| function \| applyVisionOverlayToFrames; L475 \| function \| applyVisionOverlayToView; L531 \| class \| LiveOptaVisionService; L626 \| const \| liveOptaVisionService | 0/0/0/7/0/0 | N |
| services/football-service/src/services/live-sdapi-event-sync.service.ts | 108 | N | L14 \| type \| LiveSdapiEventSync; L22 \| class \| LiveSdapiEventSyncService; L107 \| const \| liveSdapiEventSyncService | 0/0/0/0/0/0 | N |
| services/football-service/src/services/match-calendar.service.ts | 659 | Y | L33 \| type \| MatchSummaryItem; L119 \| type \| FootballCalendarResult; L127 \| const \| FOOTBALL_CALENDAR_LOOKBACK_DAYS; L128 \| const \| FOOTBALL_CALENDAR_FORWARD_DAYS; L138 \| type \| CalendarMatchFetcher; L143 \| type \| CalendarRedis; L161 \| function \| calendarSlateMissedNearTerm; L174 \| function \| footballCalendarWindow; L185 \| function \| footballRawCalendarKey; L196 \| function \| parseCalendarMatchList; L236 \| function \| optaMatchIsInPlay; L247 \| function \| formatMatchSummary; L391 \| class \| MatchCalendarService; L658 \| const \| matchCalendarService | 2/0/0/2/0/0 | N |
| services/football-service/src/services/opta-live-gev.service.ts | 629 | Y | L47 \| type \| LiveGevView; L61 \| class \| OptaLiveGevService; L628 \| const \| optaLiveGevService | 0/0/1/2/0/0 | N |
| services/football-service/src/utils/football-competition-name.ts | 89 | N | L44 \| function \| normalizeFootballCompetitionName; L77 \| function \| foldFootballCompetitionKey | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/football-placeholder-team.ts | 50 | N | L9 \| function \| foldFootballTeamLabel; L18 \| function \| isFootballPlaceholderTeamName; L23 \| function \| footballNamesFromDescription; L35 \| function \| isUnresolvedFootballMatch | 0/0/0/1/0/0 | N |
| services/football-service/src/utils/logger.ts | 15 | N | L3 \| const \| logger | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/sdapi-contestant.ts | 183 | N | L3 \| function \| contestantSide; L14 \| function \| contestantList; L26 \| function \| findContestant; L41 \| function \| contestantId; L47 \| function \| contestantName; L55 \| function \| contestantCode; L67 \| function \| teamMatchList; L93 \| function \| isCompletedFootballStatus; L99 \| function \| readOptaMatchScore; L125 \| function \| matchContestantSides; L150 \| function \| contestantKey; L156 \| function \| teamPlayedSide; L175 \| function \| previousMeetingList | 3/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/football-service/src/integrations/sdapi.client.ts:L253 SDAPI_FINISHED_MATCH_STATUSES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L21 EPL_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L28 UCL_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L36 EUROPA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L44 CHAMPIONSHIP_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/gev-player-metrics.ts:L8 SHOT_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/gev-player-metrics.ts:L9 ON_TARGET_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/gev-player-metrics.ts:L10 TOUCH_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/gev-player-metrics.ts:L18 NON_TOUCH_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/football-competition-name.ts:L25 LA_LIGA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/football-placeholder-team.ts:L1 PLACEHOLDER_NAMES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 36 | setInterval | () => void this.runOnce() | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["live-f24-s3-poller.service.ts"]
 class M0 {
 }
 class M1["football-schedule.keys.ts"]
 class M1 {
  +footballHomeRecoveryKey()
 }
 class M2["env.config.ts"]
 class M2 {
 }
 class M3["redis.config.ts"]
 class M3 {
  +awaitRedisReady()
 }
 class M4["gev-replay.dto.ts"]
 class M4 {
 }
 class M5["opta-archive.dto.ts"]
 class M5 {
 }
 class M6["opta-archive-source.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
  +liveF24CompetitionBases()
  +relatedPremiumCompetitionIds()
  +preferredOptaCompetitionIds()
  +archiveObjectOrder()
 }
 class M7["sdapi.client.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
  +sdapiTeamMatchesUrl()
  +sdapiDateWindowMissedNearTerm()
  +sdapiInjuriesUrl()
  +sdapiMatchCalendarUrl()
 }
 class M8["football-competition-priority.ts"]
 class M8 {
  +getFootballCompetitionPriority()
  +orderFootballMatchesByLivePriority()
  +sameFootballCompetition()
  +parsePriorityCompetitionIds()
 }
 class M9["football-match-venue.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +footballMatchVenue()
 }
 class M10["football-motm.ts"]
 class M10 {
  <<Outlier>>
  +collectFromPlayer() FAT_101_LOC
  +collectFromGoalEvents()
  +calculateFootballPlayerRating()
  +foldPlayersByIdentity()
 }
 class M11["gev-player-metrics.ts"]
 class M11 {
  <<Outlier>>
  +playerMetricsFromEvents() FAT_82_LOC
  +pickDrivingPlayers() FAT_65_LOC
  +toSpotlight()
  +emptyTally()
 }
 class M12["gev-replay-storage.service.ts"]
 class M12 {
  <<Outlier>>
  +extractTrackingUrls()
  +writeJsonAtomic()
  +isGzip()
  +inferQuality()
 }
 class M13["live-f24-event-store.service.ts"]
 class M13 {
  <<Outlier>>
  <<Untyped>>
  +mergeLiveF24Events()
  +emptyState()
  +liveCommittedClockMs()
  +catalogEntryFromXml()
 }
 class M14["live-f24-s3-sync.service.ts"]
 class M14 {
  <<Outlier>>
  +liveF24ObjectFingerprint()
 }
 class M15["live-opta-roster.service.ts"]
 class M15 {
  <<Outlier>>
  +mergeNamedPlayers()
  +f40BasesFor()
  +competitionBasesForFixture()
 }
 class M16["live-opta-vision.service.ts"]
 class M16 {
  <<Outlier>>
  <<Untyped>>
  +applyVisionOverlayToFrames() FAT_74_LOC
  +applyVisionOverlayToView()
  +parseVisionPressure()
  +parseVisionSlots()
 }
 class M17["live-sdapi-event-sync.service.ts"]
 class M17 {
  <<Outlier>>
  +sdapiUuid()
  +preferVisionFrom()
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
 class M19["opta-live-gev.service.ts"]
 class M19 {
  <<Outlier>>
  <<Untyped>>
  +optaFixtureIdForRoster()
  +rosterContext()
  +liveSides()
  +liveTeamId()
 }
 class M20["football-competition-name.ts"]
 class M20 {
  +normalizeFootballCompetitionName()
  +foldFootballCompetitionKey()
  +fold()
  +stripCompetitionId()
 }
 class M21["football-placeholder-team.ts"]
 class M21 {
  <<Outlier>>
  <<Untyped>>
  +isUnresolvedFootballMatch()
  +footballNamesFromDescription()
  +foldFootballTeamLabel()
  +isFootballPlaceholderTeamName()
 }
 class M22["logger.ts"]
 class M22 {
 }
 class M23["sdapi-contestant.ts"]
 class M23 {
  <<Outlier>>
  <<Untyped>>
  +readOptaMatchScore()
  +matchContestantSides()
  +teamMatchList()
  +teamPlayedSide()
 }
 M0 ..> M2 : import L1
 M0 ..> M22 : import L2
 M0 ..> M18 : import L3
 M0 ..> M19 : import L4
 M3 ..> M2 : import L3
 M3 ..> M22 : import L4
 M5 ..> M6 : import L1
 M6 ..> M2 : import L6
 M6 ..> M8 : import L7
 M7 ..> M2 : import L6
 M7 ..> M3 : import L7
 M7 ..> M22 : import L9
 M7 ..> M23 : import L10
 M9 ..> M18 : import L1
 M11 ..> M5 : import L2
 M12 ..> M2 : import L10
 M12 ..> M4 : import L11
 M13 ..> M5 : import L1
 M13 ..> M3 : import L2
 M13 ..> M22 : import L4
 M14 ..> M6 : import L1
 M14 ..> M22 : import L5
 M14 ..> M13 : import L6
 M15 ..> M5 : import L1
 M15 ..> M6 : import L2
 M15 ..> M7 : import L12
 M15 ..> M7 : import L13
 M15 ..> M22 : import L14
 M16 ..> M4 : import L1
 M16 ..> M5 : import L2
 M16 ..> M7 : import L3
 M16 ..> M7 : import L4
 M16 ..> M11 : import L8
 M17 ..> M7 : import L1
 M17 ..> M7 : import L2
 M17 ..> M22 : import L3
 M17 ..> M18 : import L4
 M17 ..> M13 : import L5
 M18 ..> M9 : import L1
 M18 ..> M1 : import L3
 M18 ..> M2 : import L4
 M18 ..> M7 : import L5
 M18 ..> M3 : import L8
 M18 ..> M20 : import L9
 M18 ..> M21 : import L10
 M18 ..> M22 : import L15
 M18 ..> M8 : import L16
 M18 ..> M23 : import L22
 M18 ..> M10 : import L31
 M19 ..> M11 : import L1
 M19 ..> M2 : import L2
 M19 ..> M4 : import L3
 M19 ..> M5 : import L4
 M19 ..> M18 : import L5
 M19 ..> M12 : import L6
 M19 ..> M6 : import L7
 M19 ..> M13 : import L8
 M19 ..> M14 : import L14
 M19 ..> M15 : import L15
 M19 ..> M17 : import L21
 M19 ..> M16 : import L25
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
 Logic["Inspected orchestration - A035"]:::outlier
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
 Module["live-f24-s3-poller.service.ts"]:::outlier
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
| A035-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/opta-archive-source.ts:L1 | opta-archive-source.ts | 525 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A035-02 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/opta-archive-source.ts:L302 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A035-03 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L1 | sdapi.client.ts | 1598 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A035-04 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/sdapi.client.ts:L133 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=10 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A035-05 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L345 | forbiddenFeeds, tokenRequests, tokenRetryAfter, feedRequests | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A035-06 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-match-venue.ts:L5 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A035-07 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-match-venue.ts:L15 | entries, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A035-08 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-motm.ts:L1 | football-motm.ts | 479 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A035-09 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/gev-player-metrics.ts:L1 | gev-player-metrics.ts | 533 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A035-10 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/gev-replay-storage.service.ts:L1 | gev-replay-storage.service.ts | 461 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A035-11 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/gev-replay-storage.service.ts:L85 | inFlight, manifestCache, indexCache, chunkCache | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A035-12 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/live-f24-event-store.service.ts:L1 | live-f24-event-store.service.ts | 677 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A035-13 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/live-f24-event-store.service.ts:L674 | source type boundary | EXPLICIT_ANY=1; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A035-14 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/live-f24-event-store.service.ts:L111 | memory, sessions, playheads, lastRedisReadAt, aliases | 5 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A035-15 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/live-f24-s3-sync.service.ts:L32 | LiveF24S3SyncService.sync | 71 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A035-16 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/live-f24-s3-sync.service.ts:L26 | lastFingerprint, lastSyncAt, staleUntil | 3 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A035-17 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/live-opta-roster.service.ts:L44 | cache | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A035-18 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/live-opta-vision.service.ts:L1 | live-opta-vision.service.ts | 1165 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A035-19 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/live-opta-vision.service.ts:L813 | source type boundary | NON_NULL_ASSERT=7 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A035-20 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/live-opta-vision.service.ts:L532 | cache, lastShapeSyncAt, lastAnalyticsSyncAt | 3 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A035-21 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/live-sdapi-event-sync.service.ts:L30 | LiveSdapiEventSyncService.sync | 60 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A035-22 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/live-sdapi-event-sync.service.ts:L23 | lastSyncAt | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A035-23 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L1 | match-calendar.service.ts | 659 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A035-24 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/match-calendar.service.ts:L212 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A035-25 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L392 | inFlight | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A035-26 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/opta-live-gev.service.ts:L1 | opta-live-gev.service.ts | 629 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A035-27 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/opta-live-gev.service.ts:L530 | source type boundary | DOUBLE_CAST=1; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A035-28 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/opta-live-gev.service.ts:L62 | preparedCache, rebuilds | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A035-29 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/football-placeholder-team.ts:L30 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A035-30 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/sdapi-contestant.ts:L67 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A035-01, A035-02, A035-03, A035-04, A035-05, A035-06, A035-07, A035-08, A035-09, A035-10, A035-11, A035-12, A035-13, A035-14, A035-15, A035-16, A035-17, A035-18, A035-19, A035-20, A035-21, A035-22, A035-23, A035-24, A035-25, A035-26, A035-27, A035-28, A035-29, A035-30. State maps to A035-05, A035-07, A035-11, A035-14, A035-16, A035-17, A035-20, A035-22, A035-25, A035-28.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.get(input.cacheKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L517 |
| CACHE | redisClient.set(input.cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L552 |
| CACHE | redisClient.get(ˋbody:${cacheEtagKey}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L567 |
| CACHE | redisClient.set(ˋbody:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L600 |
| CACHE | redisClient.set(ˋetag:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L601 |
| CACHE | redisClient.set(ˋbody:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L664 |
| CACHE | redisClient.get(ˋetag:${cacheEtagKey}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L681 |
| CACHE | this.manifestCache.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L124 |
| CACHE | this.manifestCache.set(matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L128 |
| CACHE | this.indexCache.set(indexPath) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L329 |
| CACHE | this.indexCache.get(indexPath) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L343 |
| CACHE | this.indexCache.set(indexPath) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L346 |
| CACHE | this.chunkCache.get(chunkPath) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L351 |
| CACHE | this.chunkCache.set(chunkPath) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L357 |
| CACHE | this.manifestCache.set(manifest.matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L387 |
| CACHE | redisClient.set(matchFeatureKeys.liveF24Alias(alias)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L130 |
| CACHE | redisClient.get(matchFeatureKeys.liveF24Alias(id)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L149 |
| CACHE | redisClient.del(matchFeatureKeys.liveF24Events(id)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L232 |
| CACHE | this.lastRedisReadAt.get(id) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L311 |
| CACHE | this.lastRedisReadAt.set(id) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L316 |
| CACHE | redisClient.get(matchFeatureKeys.liveF24Events(id)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L317 |
| CACHE | this.lastRedisReadAt.set(state.matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L542 |
| CACHE | redisClient.set(matchFeatureKeys.liveF24Events(state.matchId)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L545 |
| CACHE | this.cache.get(id) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/live-opta-roster.service.ts:L62 |
| CACHE | this.cache.set(id) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-opta-roster.service.ts:L76 |
| CACHE | this.cache.set(id) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-opta-roster.service.ts:L82 |
| CACHE | this.cache.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/live-opta-roster.service.ts:L100 |
| CACHE | this.cache.set(matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-opta-roster.service.ts:L107 |
| CACHE | this.cache.get(matchId.trim()) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/live-opta-vision.service.ts:L542 |
| CACHE | this.cache.set(id) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-opta-vision.service.ts:L614 |
| CACHE | this.redis.del(ˋ${cacheKey}:recoveredˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L497 |
| CACHE | this.redis.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L600 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L614 |
| CACHE | this.redis.set(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L622 |
| CACHE | this.redis.del(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L631 |
| CACHE | this.preparedCache.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/opta-live-gev.service.ts:L298 |
| CACHE | this.preparedCache.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/opta-live-gev.service.ts:L357 |
| CACHE | this.preparedCache.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/opta-live-gev.service.ts:L406 |
| CACHE | this.preparedCache.set(matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/opta-live-gev.service.ts:L433 |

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
| services/football-service/src/services/live-f24-s3-poller.service.ts | fcc38cb7f54adba883bee2c57a5f5a53812148698afa3522f0e2ba0fc165613a |
| services/football-service/src/cache/football-schedule.keys.ts | 47b0a0aa30fe4df7367bc5c1f66d5c6bf3eaff3a0a40e61fa41f5bf47e3a79ec |
| services/football-service/src/config/env.config.ts | 97e27b6e58d38ebc38bf209c8594097ddfae70ffae252ba288dfcff2a6a78ba3 |
| services/football-service/src/config/redis.config.ts | 4e043a837350ab28104da39c0147972869d0df600dd085acb599ade91be5c24e |
| services/football-service/src/dtos/gev-replay.dto.ts | b8cc7acba42f485e9153c3bb2593d7200a13552b6db22c38ca17a95eda52f005 |
| services/football-service/src/dtos/opta-archive.dto.ts | 6e87439ca6547c1d2e34a68c97be7b9af4db26e4800c4a922a23db8bd9bd89a3 |
| services/football-service/src/integrations/opta-archive-source.ts | fbcce7ceda8811fdf1d95260f027b1b7f5cbec9c485c711d4bf6d2ba9196562b |
| services/football-service/src/integrations/sdapi.client.ts | d7ef45f168559ab95245ede0c64a1ef6941ca0847ca8fcffde454f4da6357d31 |
| services/football-service/src/services/football-competition-priority.ts | c2292d7110f9263abc10fa63a41c2f830e754b69d0506177c64bb01fad5359ab |
| services/football-service/src/services/football-match-venue.ts | dcf0e3d193c8eab912954f432715a793dcb30629440434b6e979a75612b8fa1d |
| services/football-service/src/services/football-motm.ts | cb1814c7b8f9c1140c456703446686fffd5383f4f36755865b30371f3a24021e |
| services/football-service/src/services/gev-player-metrics.ts | 1c30de9068f0ab96b3adcae5df5081070c6c202e6bd6f6b2b65d011e69ac88c7 |
| services/football-service/src/services/gev-replay-storage.service.ts | bc3c05048c53cd027850dc13eaa01c1f96c41a73fb0dd685ac24bb2c82e5b02c |
| services/football-service/src/services/live-f24-event-store.service.ts | 4519256f652a9e22ee2fde93f4d767f76a0c096f681307051025bc625b09f08a |
| services/football-service/src/services/live-f24-s3-sync.service.ts | f0e84c300f1613951935f72d291a1867942a828f48b5a98397e41ec9b6cda283 |
| services/football-service/src/services/live-opta-roster.service.ts | a54e387b105ded8435c1ebee084a9bf56f96e270ca1917e015abbbf6cc04f180 |
| services/football-service/src/services/live-opta-vision.service.ts | 91c34643a95ba6dc2f2581ad6c21b098cb389dfb1e1c148b7df63d0654514727 |
| services/football-service/src/services/live-sdapi-event-sync.service.ts | f81b13068baa17771b2efad8e280fde8da3ea68dedd623c8329129a9fd78eadc |
| services/football-service/src/services/match-calendar.service.ts | 8ee7589c352feb3ef11370cc64c163ef16c935b2ba80e3530a46899858bee510 |
| services/football-service/src/services/opta-live-gev.service.ts | c98f43ee97b7fc4e9aa7a056702d2c3a7154ee0bc41ea98816c6c83a53a707a1 |
| services/football-service/src/utils/football-competition-name.ts | f34cff2dc12d339525760ce352287fb2ab8293679be1fefd10edda502b10594f |
| services/football-service/src/utils/football-placeholder-team.ts | c953e9533fcb84daca991731be8dba26d84383150b05459946eab54adc852bb8 |
| services/football-service/src/utils/logger.ts | a81974224457cfb885e016a668c3e3260611dba6506284f4f23b21bcf5e001b2 |
| services/football-service/src/utils/sdapi-contestant.ts | a7da17661b64925244ec4043315f9603582c6fa01d74c09027109f198cb0d8bf |
