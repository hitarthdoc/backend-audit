# live-f24-s3-ingest.service.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "services-live-f24-s3-ingest-service"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: live-f24-s3-ingest-service
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/services/live-f24-s3-ingest.service.ts"
  - "services/football-service/src/cache/football-schedule.keys.ts"
  - "services/football-service/src/cache/match-feature.keys.ts"
  - "services/football-service/src/config/env.config.ts"
  - "services/football-service/src/config/redis.config.ts"
  - "services/football-service/src/dtos/opta-archive.dto.ts"
  - "services/football-service/src/integrations/opta-archive-source.ts"
  - "services/football-service/src/integrations/sdapi.client.ts"
  - "services/football-service/src/services/football-competition-priority.ts"
  - "services/football-service/src/services/football-match-venue.ts"
  - "services/football-service/src/services/football-motm.ts"
  - "services/football-service/src/services/live-event-push.service.ts"
  - "services/football-service/src/services/live-f24-event-store.service.ts"
  - "services/football-service/src/services/live-f24-s3-sync.service.ts"
  - "services/football-service/src/services/match-calendar.service.ts"
  - "services/football-service/src/services/opta-archive-fixtures.ts"
  - "services/football-service/src/services/opta-archive-motion.service.ts"
  - "services/football-service/src/services/opta-f24-parser.service.ts"
  - "services/football-service/src/services/sdapi-live-events.parser.ts"
  - "services/football-service/src/services/sdapi-opta-fixture.service.ts"
  - "services/football-service/src/utils/football-competition-name.ts"
  - "services/football-service/src/utils/football-placeholder-team.ts"
  - "services/football-service/src/utils/logger.ts"
  - "services/football-service/src/utils/sdapi-contestant.ts"
unattached_dependencies:
  - "services/football-service/src/integrations/sdapi.client.ts:L1 \u2192 ./sdapi-request-context \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L3 \u2192 ./sdapi-archive-index.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L8 \u2192 ../cache/compressed-json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L11 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-event-push.service.ts:L5 \u2192 ./live-event-push.logic \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-event-push.service.ts:L12 \u2192 ./opta-archive-gev.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L32 \u2192 ./f24-completion \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-s3-sync.service.ts:L8 \u2192 ./opta-feed-catalog.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-fixtures.ts:L1 \u2192 ./captured-opta-f24-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-f24-parser.service.ts:L5 \u2192 ./opta-parser.utils \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/sdapi-live-events.parser.ts:L2 \u2192 ./opta-parser.utils \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/sdapi-opta-fixture.service.ts:L11 \u2192 ./opta-feed-catalog.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/sdapi-opta-fixture.service.ts:L12 \u2192 ./opta-f9-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/sdapi-opta-fixture.service.ts:L13 \u2192 ./opta-schedule-fixture-map \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--services-live-f24-s3-ingest-service-audit.txt](../evidence/football-service--services-live-f24-s3-ingest-service-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/services/live-f24-s3-ingest.service.ts | 209 | N | L14 \| type \| LiveF24HydrateInput; L19 \| type \| LiveF24Hydrator; L24 \| class \| LiveF24S3IngestService; L208 \| const \| liveF24S3Ingest | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/football-schedule.keys.ts | 6 | N | L1 \| const \| FOOTBALL_HOME_ENVELOPE_VERSION; L3 \| function \| footballHomeRecoveryKey | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/match-feature.keys.ts | 45 | N | L4 \| const \| matchFeatureKeys | 0/0/0/0/0/0 | N |
| services/football-service/src/config/env.config.ts | 130 | N | L129 \| const \| env | 0/0/0/0/0/0 | N |
| services/football-service/src/config/redis.config.ts | 44 | N | L8 \| const \| redisClient; L32 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/football-service/src/dtos/opta-archive.dto.ts | 235 | N | L3 \| type \| OptaFeedType; L8 \| type \| OptaCatalogEntry; L14 \| type \| OptaPlayer; L27 \| type \| OptaTeam; L34 \| type \| OptaCanonicalEvent; L58 \| type \| OptaDeletion; L65 \| type \| OptaF50Update; L76 \| type \| OptaStatistic; L84 \| type \| OptaF9State; L101 \| type \| OptaCommentary; L111 \| type \| OptaF13State; L118 \| type \| OptaF26State; L126 \| type \| OptaF50Checkpoint; L134 \| type \| OptaReplayPhase; L143 \| type \| OptaMotionPoint; L148 \| type \| OptaMotionSegment; L177 \| type \| OptaMotionKeyframe; L183 \| type \| OptaMotionTimeline; L189 \| type \| OptaPlannedPlayerKnot; L198 \| type \| OptaEngineTrackOwner; L206 \| type \| OptaPlannedPlayerTracks; L208 \| type \| PreparedOptaMatch | 0/0/0/0/0/0 | N |
| services/football-service/src/integrations/opta-archive-source.ts | 525 | Y | L13 \| type \| OptaArchiveObject; L21 \| type \| OptaArchiveListOptions; L30 \| const \| OPTA_REPLAY_FEED_FOLDERS; L34 \| function \| optaFootballRootPrefix; L40 \| function \| optaFootballSeason; L44 \| function \| optaCompetitionPrefixes; L61 \| function \| optaF40Prefixes; L67 \| function \| optaF1Prefixes; L72 \| function \| fixtureIdFromArchivePrefix; L77 \| function \| competitionArchiveBaseFromKey; L117 \| function \| preferredOptaCompetitionIds; L152 \| function \| preferredCompetitionBases; L174 \| function \| optaCompetitionPrefixesForMatch; L182 \| type \| OptaArchiveSource; L198 \| function \| liveF24Seasons; L204 \| function \| liveF24CompetitionBases; L238 \| function \| archiveObjectOrder; L260 \| function \| archiveObjectOrderWithMtime; L277 \| function \| isOptaArchivePayload; L288 \| class \| LocalOptaArchiveSource; L378 \| class \| S3OptaArchiveSource; L520 \| function \| createOptaArchiveSource | 0/0/0/2/0/0 | N |
| services/football-service/src/integrations/sdapi.client.ts | 1598 | Y | L13 \| class \| SdapiEntitlementError; L23 \| const \| MA21_LIVE_WIN_PROBABILITY_PATH; L25 \| function \| sdapiMa21Url; L29 \| function \| sdapiMa21FxUrl; L34 \| const \| TM1_TEAM_MATCHES_LOOKBACK_DAYS; L36 \| const \| TM1_H2H_LOOKBACK_DAYS; L37 \| const \| MATCH_CALENDAR_LOOKBACK_DAYS; L38 \| const \| MATCH_CALENDAR_LOOKAHEAD_DAYS; L42 \| function \| sdapiSoccerdataBase; L52 \| function \| sdapiInjuriesUrl; L65 \| function \| sdapiTeamMatchesUrl; L93 \| function \| sdapiMatchCalendarUrl; L106 \| function \| collectSdapiMatches; L112 \| const \| SDAPI_MATCHES_PAGE_SIZE; L113 \| const \| SDAPI_MATCHES_MAX_PAGES; L114 \| const \| SDAPI_UNFILTERED_MATCH_SCAN_MAX_PAGE; L117 \| function \| sdapiMatchesDateWindowUrl; L128 \| function \| sdapiMatchesPageUrl; L132 \| function \| sdapiMatchDay; L139 \| function \| sdapiMatchId; L144 \| function \| sdapiShiftUtcDay; L150 \| function \| sdapiMatchesInDateWindow; L166 \| const \| SDAPI_DATE_WINDOW_NEAR_DAYS; L168 \| function \| sdapiDateWindowMissedNearTerm; L228 \| function \| isSdapiRosterCacheKey; L233 \| function \| isSdapiPlayerCareerCacheKey; L267 \| function \| sdapiFinishedMatchCacheTtlSec; L278 \| function \| sdapiFeedCacheTtlSec; L285 \| function \| sdapiMatchesDateRange; L291 \| function \| sdapiDateRangesOverlap; L308 \| type \| SdapiFeedOutcome; L333 \| class \| SdapiClient; L1597 \| const \| sdapiClient | 2/0/0/10/0/0 | N |
| services/football-service/src/services/football-competition-priority.ts | 246 | N | L12 \| const \| FOOTBALL_EPL_PRIORITY; L13 \| const \| FOOTBALL_UCL_PRIORITY; L14 \| const \| FOOTBALL_EUROPA_PRIORITY; L15 \| const \| FOOTBALL_CHAMPIONSHIP_PRIORITY; L16 \| const \| FOOTBALL_DEFAULT_PRIORITY; L74 \| type \| FootballCompetitionInput; L96 \| function \| parsePriorityCompetitionIds; L123 \| function \| getFootballCompetitionPriority; L153 \| function \| isPremierLeagueCompetition; L158 \| function \| footballF24CompetitionLabel; L167 \| function \| isFootballPriorityCompetition; L176 \| function \| sameFootballCompetition; L202 \| type \| RankableFootballMatch; L218 \| function \| orderFootballMatchesByLivePriority | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-match-venue.ts | 44 | N | L3 \| function \| footballMatchVenue; L14 \| class \| FootballMatchVenueReader | 2/0/0/1/0/0 | N |
| services/football-service/src/services/football-motm.ts | 479 | Y | L2 \| type \| FootballManOfTheMatch; L105 \| function \| calculateFootballPlayerRating; L140 \| function \| normalizeFootballRating; L148 \| function \| formatFootballRating; L467 \| function \| pickFootballManOfTheMatch | 0/0/0/0/0/0 | N |
| services/football-service/src/services/live-event-push.service.ts | 128 | N | L16 \| function \| publishFootballLiveEvents | 0/0/0/0/0/0 | N |
| services/football-service/src/services/live-f24-event-store.service.ts | 677 | Y | L17 \| const \| LIVE_F24_LIVE_LEAD_MS; L25 \| function \| liveGevSourceRank; L33 \| re-export \| ./f24-completion; L36 \| function \| isHalfTimeEvents; L50 \| function \| liveCommittedClockMs; L70 \| function \| liveCommittedPeriod; L87 \| type \| LiveF24StoreState; L110 \| class \| LiveF24EventStoreService; L572 \| function \| mergeLiveF24Events; L672 \| const \| liveF24EventStore; L674 \| function \| isLiveF24State | 1/0/0/1/0/0 | N |
| services/football-service/src/services/live-f24-s3-sync.service.ts | 106 | N | L25 \| class \| LiveF24S3SyncService; L105 \| const \| liveF24S3SyncService | 0/0/0/0/0/0 | N |
| services/football-service/src/services/match-calendar.service.ts | 659 | Y | L33 \| type \| MatchSummaryItem; L119 \| type \| FootballCalendarResult; L127 \| const \| FOOTBALL_CALENDAR_LOOKBACK_DAYS; L128 \| const \| FOOTBALL_CALENDAR_FORWARD_DAYS; L138 \| type \| CalendarMatchFetcher; L143 \| type \| CalendarRedis; L161 \| function \| calendarSlateMissedNearTerm; L174 \| function \| footballCalendarWindow; L185 \| function \| footballRawCalendarKey; L196 \| function \| parseCalendarMatchList; L236 \| function \| optaMatchIsInPlay; L247 \| function \| formatMatchSummary; L391 \| class \| MatchCalendarService; L658 \| const \| matchCalendarService | 2/0/0/2/0/0 | N |
| services/football-service/src/services/opta-archive-fixtures.ts | 265 | N | L4 \| type \| OptaArchiveFixtureRecord; L143 \| const \| SCHEDULE_UUID_TO_OPTA_FIXTURE_ID; L202 \| const \| OPTA_ARCHIVE_FIXTURES; L207 \| const \| OPTA_FIXTURE_ID_TO_SCHEDULE_UUID; L212 \| function \| liveF24FolderIds; L224 \| function \| archiveDatesCompatible; L233 \| function \| lookupKnownOptaArchiveFixture | 0/0/0/0/0/0 | N |
| services/football-service/src/services/opta-archive-motion.service.ts | 1243 | Y | L24 \| type \| OptaMotionSample; L35 \| const \| LOOKAHEAD_EVENT_COUNT; L36 \| const \| TRACKING_SAMPLE_MS; L37 \| const \| TRACKING_AHEAD_MS; L39 \| const \| ARCHIVE_SESSION_AHEAD_MS; L40 \| const \| ARCHIVE_SESSION_BEHIND_MS; L41 \| const \| TRACKING_BEHIND_MS; L42 \| const \| TRACKING_MIN_GAP_MS; L68 \| class \| OptaArchiveMotionService; L271 \| function \| eventHorizonClocks; L292 \| function \| eventMatchClockMs; L299 \| function \| mergeMotionEvents; L317 \| function \| commentaryToEvents; L799 \| function \| annotateSegments; L847 \| function \| relocateDeadBalls; L944 \| function \| retimeFastSegments; L1154 \| function \| trackingBufferClocks; L1242 \| const \| optaArchiveMotionService | 0/0/0/33/0/0 | N |
| services/football-service/src/services/opta-f24-parser.service.ts | 203 | N | L12 \| const \| F24_TYPES; L65 \| type \| OptaF24State; L80 \| class \| OptaF24ParserService; L170 \| function \| withSubSecondTiming; L198 \| function \| f24EventType; L202 \| const \| optaF24ParserService | 0/0/0/2/0/0 | N |
| services/football-service/src/services/sdapi-live-events.parser.ts | 215 | N | L5 \| type \| LiveGevEventSource; L7 \| type \| SdapiLiveMatchEvents; L114 \| function \| parseSdapiMatchEvents; L173 \| function \| rosterFromSdapiLineups | 0/0/0/0/0/0 | N |
| services/football-service/src/services/sdapi-opta-fixture.service.ts | 385 | Y | L19 \| type \| SdapiMatchDescriptor; L30 \| function \| normalizeTeamName; L42 \| function \| teamNamesMatch; L54 \| function \| matchDateKey; L61 \| function \| replayDatesCompatible; L70 \| function \| parseF1Matches; L101 \| function \| parseF24Game; L118 \| function \| parseF9Match; L152 \| class \| SdapiOptaFixtureService; L384 \| const \| sdapiOptaFixtureService | 0/0/0/0/0/0 | N |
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
- services/football-service/src/services/opta-archive-motion.service.ts:L46 NON_BALL_EVENTS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/opta-archive-motion.service.ts:L1047 STRUCK_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/football-competition-name.ts:L25 LA_LIGA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/football-placeholder-team.ts:L1 PLACEHOLDER_NAMES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 41 | setInterval | () => void this.ensureFeeds() | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["live-f24-s3-ingest.service.ts"]
 class M0 {
  <<Outlier>>
 }
 class M1["football-schedule.keys.ts"]
 class M1 {
  +footballHomeRecoveryKey()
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
 class M11["live-event-push.service.ts"]
 class M11 {
  +publishFootballLiveEvents()
  +publishLivePush()
  +publishFcm()
  +scoreSignature()
 }
 class M12["live-f24-event-store.service.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +mergeLiveF24Events()
  +emptyState()
  +liveCommittedClockMs()
  +catalogEntryFromXml()
 }
 class M13["live-f24-s3-sync.service.ts"]
 class M13 {
  <<Outlier>>
  +liveF24ObjectFingerprint()
 }
 class M14["match-calendar.service.ts"]
 class M14 {
  <<Outlier>>
  <<Untyped>>
  +formatMatchSummary() FAT_91_LOC
  +paginateCalendar()
  +parseCalendarMatchList()
  +calendarSlateMissedNearTerm()
 }
 class M15["opta-archive-fixtures.ts"]
 class M15 {
  +lookupKnownOptaArchiveFixture()
  +liveF24FolderIds()
  +archiveDatesCompatible()
 }
 class M16["opta-archive-motion.service.ts"]
 class M16 {
  <<Outlier>>
  <<Untyped>>
  +appendSegments() FAT_123_LOC
  +relocateDeadBalls() FAT_88_LOC
  +retimeFastSegments() FAT_75_LOC
  +pushSegment()
 }
 class M17["opta-f24-parser.service.ts"]
 class M17 {
  <<Outlier>>
  <<Untyped>>
  +withSubSecondTiming()
  +f24Period()
  +f24EventType()
 }
 class M18["sdapi-live-events.parser.ts"]
 class M18 {
  +parseSdapiMatchEvents()
  +rosterFromSdapiLineups()
  +contestantSide()
  +playerNameOf()
 }
 class M19["sdapi-opta-fixture.service.ts"]
 class M19 {
  <<Outlier>>
  +parseF9Match()
  +parseF1Matches()
  +parseF24Game()
  +normalizeTeamName()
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
 M0 ..> M3 : import L2
 M0 ..> M22 : import L3
 M0 ..> M14 : import L4
 M0 ..> M12 : import L5
 M0 ..> M8 : import L9
 M0 ..> M13 : import L10
 M0 ..> M6 : import L11
 M0 ..> M15 : import L12
 M4 ..> M3 : import L3
 M4 ..> M22 : import L4
 M5 ..> M6 : import L1
 M6 ..> M3 : import L6
 M6 ..> M8 : import L7
 M7 ..> M3 : import L6
 M7 ..> M4 : import L7
 M7 ..> M22 : import L9
 M7 ..> M23 : import L10
 M9 ..> M14 : import L1
 M11 ..> M3 : import L1
 M11 ..> M4 : import L2
 M11 ..> M22 : import L3
 M11 ..> M5 : import L4
 M12 ..> M5 : import L1
 M12 ..> M4 : import L2
 M12 ..> M2 : import L3
 M12 ..> M22 : import L4
 M12 ..> M16 : import L5
 M12 ..> M17 : import L6
 M12 ..> M19 : import L7
 M12 ..> M11 : import L8
 M12 ..> M15 : import L9
 M12 ..> M18 : import L13
 M13 ..> M6 : import L1
 M13 ..> M22 : import L5
 M13 ..> M12 : import L6
 M13 ..> M15 : import L7
 M14 ..> M9 : import L1
 M14 ..> M1 : import L3
 M14 ..> M3 : import L4
 M14 ..> M7 : import L5
 M14 ..> M4 : import L8
 M14 ..> M20 : import L9
 M14 ..> M21 : import L10
 M14 ..> M22 : import L15
 M14 ..> M8 : import L16
 M14 ..> M23 : import L22
 M14 ..> M10 : import L31
 M15 ..> M19 : import L2
 M16 ..> M5 : import L1
 M17 ..> M5 : import L1
 M18 ..> M5 : import L1
 M18 ..> M17 : import L3
 M19 ..> M4 : import L2
 M19 ..> M6 : import L3
 M19 ..> M22 : import L10
 M19 ..> M15 : import L14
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
 Logic["Inspected orchestration - A034"]:::outlier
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
 Module["live-f24-s3-ingest.service.ts"]:::outlier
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
| A034-01 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/live-f24-s3-ingest.service.ts:L25 | lastIngestedKey | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A034-02 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/opta-archive-source.ts:L1 | opta-archive-source.ts | 525 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A034-03 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/opta-archive-source.ts:L302 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A034-04 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L1 | sdapi.client.ts | 1598 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A034-05 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/sdapi.client.ts:L133 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=10 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A034-06 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L345 | forbiddenFeeds, tokenRequests, tokenRetryAfter, feedRequests | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A034-07 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-match-venue.ts:L5 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A034-08 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-match-venue.ts:L15 | entries, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A034-09 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-motm.ts:L1 | football-motm.ts | 479 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A034-10 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/live-f24-event-store.service.ts:L1 | live-f24-event-store.service.ts | 677 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A034-11 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/live-f24-event-store.service.ts:L674 | source type boundary | EXPLICIT_ANY=1; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A034-12 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/live-f24-event-store.service.ts:L111 | memory, sessions, playheads, lastRedisReadAt, aliases | 5 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A034-13 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/live-f24-s3-sync.service.ts:L32 | LiveF24S3SyncService.sync | 71 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A034-14 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/live-f24-s3-sync.service.ts:L26 | lastFingerprint, lastSyncAt, staleUntil | 3 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A034-15 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L1 | match-calendar.service.ts | 659 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A034-16 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/match-calendar.service.ts:L212 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A034-17 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L392 | inFlight | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A034-18 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/opta-archive-motion.service.ts:L1 | opta-archive-motion.service.ts | 1243 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A034-19 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/opta-archive-motion.service.ts:L295 | source type boundary | NON_NULL_ASSERT=33 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A034-20 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/opta-f24-parser.service.ts:L176 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A034-21 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/sdapi-opta-fixture.service.ts:L1 | sdapi-opta-fixture.service.ts | 385 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A034-22 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/sdapi-opta-fixture.service.ts:L153 | memory, fixtureIdentity | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A034-23 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/football-placeholder-team.ts:L30 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A034-24 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/sdapi-contestant.ts:L67 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A034-01, A034-02, A034-03, A034-04, A034-05, A034-06, A034-07, A034-08, A034-09, A034-10, A034-11, A034-12, A034-13, A034-14, A034-15, A034-16, A034-17, A034-18, A034-19, A034-20, A034-21, A034-22, A034-23, A034-24. State maps to A034-01, A034-06, A034-08, A034-12, A034-14, A034-17, A034-22.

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
| CACHE | redisClient.publish(env.REDIS_PUBSUB_CHANNEL) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-event-push.service.ts:L106 |
| CACHE | redisClient.publish(env.NOTIFICATIONS_EVENTS_CHANNEL) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-event-push.service.ts:L118 |
| CACHE | redisClient.set(matchFeatureKeys.liveF24Alias(alias)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L130 |
| CACHE | redisClient.get(matchFeatureKeys.liveF24Alias(id)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L149 |
| CACHE | redisClient.del(matchFeatureKeys.liveF24Events(id)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L232 |
| CACHE | this.lastRedisReadAt.get(id) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L311 |
| CACHE | this.lastRedisReadAt.set(id) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L316 |
| CACHE | redisClient.get(matchFeatureKeys.liveF24Events(id)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L317 |
| CACHE | this.lastRedisReadAt.set(state.matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L542 |
| CACHE | redisClient.set(matchFeatureKeys.liveF24Events(state.matchId)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/live-f24-event-store.service.ts:L545 |
| CACHE | this.redis.del(ˋ${cacheKey}:recoveredˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L497 |
| CACHE | this.redis.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L600 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L614 |
| CACHE | this.redis.set(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L622 |
| CACHE | this.redis.del(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L631 |
| CACHE | redisClient.get(this.mapKey(matchId)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/sdapi-opta-fixture.service.ts:L368 |
| CACHE | redisClient.set(this.mapKey(matchId)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/sdapi-opta-fixture.service.ts:L377 |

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
| services/football-service/src/services/live-f24-s3-ingest.service.ts | 4724caa00061a38d5b7a29b007359fb9cd66d3f881fd9311b3d83f4a23270569 |
| services/football-service/src/cache/football-schedule.keys.ts | 47b0a0aa30fe4df7367bc5c1f66d5c6bf3eaff3a0a40e61fa41f5bf47e3a79ec |
| services/football-service/src/cache/match-feature.keys.ts | 324acf28a4ad2091d06b0c54a77f18d26e1a2e85df941a6d8c105815d8748cde |
| services/football-service/src/config/env.config.ts | 97e27b6e58d38ebc38bf209c8594097ddfae70ffae252ba288dfcff2a6a78ba3 |
| services/football-service/src/config/redis.config.ts | 4e043a837350ab28104da39c0147972869d0df600dd085acb599ade91be5c24e |
| services/football-service/src/dtos/opta-archive.dto.ts | 6e87439ca6547c1d2e34a68c97be7b9af4db26e4800c4a922a23db8bd9bd89a3 |
| services/football-service/src/integrations/opta-archive-source.ts | fbcce7ceda8811fdf1d95260f027b1b7f5cbec9c485c711d4bf6d2ba9196562b |
| services/football-service/src/integrations/sdapi.client.ts | d7ef45f168559ab95245ede0c64a1ef6941ca0847ca8fcffde454f4da6357d31 |
| services/football-service/src/services/football-competition-priority.ts | c2292d7110f9263abc10fa63a41c2f830e754b69d0506177c64bb01fad5359ab |
| services/football-service/src/services/football-match-venue.ts | dcf0e3d193c8eab912954f432715a793dcb30629440434b6e979a75612b8fa1d |
| services/football-service/src/services/football-motm.ts | cb1814c7b8f9c1140c456703446686fffd5383f4f36755865b30371f3a24021e |
| services/football-service/src/services/live-event-push.service.ts | ea683cf7f627b635d495a89eaddfdcc5a77c7b659d7bc46f67aba095fc96c490 |
| services/football-service/src/services/live-f24-event-store.service.ts | 4519256f652a9e22ee2fde93f4d767f76a0c096f681307051025bc625b09f08a |
| services/football-service/src/services/live-f24-s3-sync.service.ts | f0e84c300f1613951935f72d291a1867942a828f48b5a98397e41ec9b6cda283 |
| services/football-service/src/services/match-calendar.service.ts | 8ee7589c352feb3ef11370cc64c163ef16c935b2ba80e3530a46899858bee510 |
| services/football-service/src/services/opta-archive-fixtures.ts | 735eb0a0580763c27e3e26c07810edd631999f96def8b92ceaecf42b088b0f8d |
| services/football-service/src/services/opta-archive-motion.service.ts | b1c25d312f62b666631d5e6fa04e90c40306d2522e0a6f2434128144fb6030ac |
| services/football-service/src/services/opta-f24-parser.service.ts | d1f22e02584d2100d2a4864109fd619247dee483a07328f4c20d0995b55de26e |
| services/football-service/src/services/sdapi-live-events.parser.ts | a71cb59c0d18a20ddf6e48685bbd1924e6c9ac29aa8bac31adb184ac2c6339b4 |
| services/football-service/src/services/sdapi-opta-fixture.service.ts | 058d70e0fec061bd0c579c8dcd42a2c22eab1bda027c64428c24a9ae0cae0fdb |
| services/football-service/src/utils/football-competition-name.ts | f34cff2dc12d339525760ce352287fb2ab8293679be1fefd10edda502b10594f |
| services/football-service/src/utils/football-placeholder-team.ts | c953e9533fcb84daca991731be8dba26d84383150b05459946eab54adc852bb8 |
| services/football-service/src/utils/logger.ts | a81974224457cfb885e016a668c3e3260611dba6506284f4f23b21bcf5e001b2 |
| services/football-service/src/utils/sdapi-contestant.ts | a7da17661b64925244ec4043315f9603582c6fa01d74c09027109f198cb0d8bf |
