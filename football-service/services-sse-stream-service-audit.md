# sse-stream.service.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "services-sse-stream-service"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: live-stream
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/services/sse-stream.service.ts"
  - "services/football-service/src/cache/match-feature.keys.ts"
  - "services/football-service/src/config/env.config.ts"
  - "services/football-service/src/config/redis.config.ts"
  - "services/football-service/src/dtos/live-match.dto.ts"
  - "services/football-service/src/dtos/team-sheet-stats.dto.ts"
  - "services/football-service/src/integrations/opta-archive-source.ts"
  - "services/football-service/src/integrations/sdapi-request-context.ts"
  - "services/football-service/src/integrations/sdapi.client.ts"
  - "services/football-service/src/services/football-archived-match-stats.ts"
  - "services/football-service/src/services/football-driver-role.ts"
  - "services/football-service/src/services/football-goalkeeper-match-stats.ts"
  - "services/football-service/src/services/gev-player-metrics.ts"
  - "services/football-service/src/services/live-match.service.ts"
  - "services/football-service/src/services/match-calendar.service.ts"
  - "services/football-service/src/services/opta-archive-fixtures.ts"
  - "services/football-service/src/services/opta-parser.utils.ts"
  - "services/football-service/src/services/sdapi-opta-fixture.service.ts"
  - "services/football-service/src/services/team-sheet-stats.service.ts"
  - "services/football-service/src/utils/football-opta-id.ts"
  - "services/football-service/src/utils/logger.ts"
  - "services/football-service/src/utils/opta-xg.ts"
  - "services/football-service/src/utils/optional-feed.ts"
  - "services/football-service/src/utils/sdapi-contestant.ts"
unattached_dependencies:
  - "services/football-service/src/integrations/opta-archive-source.ts:L7 \u2192 ../services/football-competition-priority \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L3 \u2192 ./sdapi-archive-index.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L8 \u2192 ../cache/compressed-json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-player-metrics.ts:L1 \u2192 ./football-driver-pairs \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-player-metrics.ts:L2 \u2192 ../dtos/opta-archive.dto \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-player-metrics.ts:L3 \u2192 ./opta-archive-motion.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L1 \u2192 ./football-match-venue \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L3 \u2192 ../cache/football-schedule.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L9 \u2192 ../utils/football-competition-name \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L10 \u2192 ../utils/football-placeholder-team \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L16 \u2192 ./football-competition-priority \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L31 \u2192 ./football-motm \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-archive-fixtures.ts:L1 \u2192 ./captured-opta-f24-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/sdapi-opta-fixture.service.ts:L11 \u2192 ./opta-feed-catalog.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/sdapi-opta-fixture.service.ts:L12 \u2192 ./opta-f9-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/sdapi-opta-fixture.service.ts:L13 \u2192 ./opta-schedule-fixture-map \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--services-sse-stream-service-audit.txt](../evidence/football-service--services-sse-stream-service-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/services/sse-stream.service.ts | 161 | N | L5 \| type \| SseClient; L12 \| class \| SseStreamService; L160 \| const \| sseStreamService | 6/0/0/1/0/0 | N |
| services/football-service/src/cache/match-feature.keys.ts | 45 | N | L4 \| const \| matchFeatureKeys | 0/0/0/0/0/0 | N |
| services/football-service/src/config/env.config.ts | 130 | N | L129 \| const \| env | 0/0/0/0/0/0 | N |
| services/football-service/src/config/redis.config.ts | 44 | N | L8 \| const \| redisClient; L32 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/football-service/src/dtos/live-match.dto.ts | 230 | N | L1 \| type \| LiveMatchOverviewDTO; L35 \| type \| PlayerPitchPosition; L48 \| type \| PassVector; L66 \| type \| PitchActionPoint; L82 \| type \| LiveBallTrackingDTO; L116 \| type \| MomentumDataPoint; L125 \| type \| TimelineEventMarker; L150 \| type \| StoryInMotionDTO; L163 \| type \| PlayerStatHighlight; L168 \| type \| PlayerMovementVector; L178 \| type \| FeaturedPlayerDTO; L204 \| type \| DrivingPlayersDTO; L211 \| type \| StatBarItem; L220 \| type \| LiveStatsDTO | 0/0/0/0/0/0 | N |
| services/football-service/src/dtos/team-sheet-stats.dto.ts | 96 | N | L1 \| type \| TeamSheetStatRow; L9 \| type \| TeamSheetSection; L15 \| type \| TeamSheetScorer; L28 \| type \| TeamSheetPlayer; L76 \| type \| TeamSheetSide; L84 \| type \| TeamSheetStatsDTO | 0/0/0/0/0/0 | N |
| services/football-service/src/integrations/opta-archive-source.ts | 525 | Y | L13 \| type \| OptaArchiveObject; L21 \| type \| OptaArchiveListOptions; L30 \| const \| OPTA_REPLAY_FEED_FOLDERS; L34 \| function \| optaFootballRootPrefix; L40 \| function \| optaFootballSeason; L44 \| function \| optaCompetitionPrefixes; L61 \| function \| optaF40Prefixes; L67 \| function \| optaF1Prefixes; L72 \| function \| fixtureIdFromArchivePrefix; L77 \| function \| competitionArchiveBaseFromKey; L117 \| function \| preferredOptaCompetitionIds; L152 \| function \| preferredCompetitionBases; L174 \| function \| optaCompetitionPrefixesForMatch; L182 \| type \| OptaArchiveSource; L198 \| function \| liveF24Seasons; L204 \| function \| liveF24CompetitionBases; L238 \| function \| archiveObjectOrder; L260 \| function \| archiveObjectOrderWithMtime; L277 \| function \| isOptaArchivePayload; L288 \| class \| LocalOptaArchiveSource; L378 \| class \| S3OptaArchiveSource; L520 \| function \| createOptaArchiveSource | 0/0/0/2/0/0 | N |
| services/football-service/src/integrations/sdapi-request-context.ts | 11 | N | L5 \| function \| withInteractiveSdapi; L8 \| function \| isInteractiveSdapi | 0/0/0/0/0/0 | N |
| services/football-service/src/integrations/sdapi.client.ts | 1598 | Y | L13 \| class \| SdapiEntitlementError; L23 \| const \| MA21_LIVE_WIN_PROBABILITY_PATH; L25 \| function \| sdapiMa21Url; L29 \| function \| sdapiMa21FxUrl; L34 \| const \| TM1_TEAM_MATCHES_LOOKBACK_DAYS; L36 \| const \| TM1_H2H_LOOKBACK_DAYS; L37 \| const \| MATCH_CALENDAR_LOOKBACK_DAYS; L38 \| const \| MATCH_CALENDAR_LOOKAHEAD_DAYS; L42 \| function \| sdapiSoccerdataBase; L52 \| function \| sdapiInjuriesUrl; L65 \| function \| sdapiTeamMatchesUrl; L93 \| function \| sdapiMatchCalendarUrl; L106 \| function \| collectSdapiMatches; L112 \| const \| SDAPI_MATCHES_PAGE_SIZE; L113 \| const \| SDAPI_MATCHES_MAX_PAGES; L114 \| const \| SDAPI_UNFILTERED_MATCH_SCAN_MAX_PAGE; L117 \| function \| sdapiMatchesDateWindowUrl; L128 \| function \| sdapiMatchesPageUrl; L132 \| function \| sdapiMatchDay; L139 \| function \| sdapiMatchId; L144 \| function \| sdapiShiftUtcDay; L150 \| function \| sdapiMatchesInDateWindow; L166 \| const \| SDAPI_DATE_WINDOW_NEAR_DAYS; L168 \| function \| sdapiDateWindowMissedNearTerm; L228 \| function \| isSdapiRosterCacheKey; L233 \| function \| isSdapiPlayerCareerCacheKey; L267 \| function \| sdapiFinishedMatchCacheTtlSec; L278 \| function \| sdapiFeedCacheTtlSec; L285 \| function \| sdapiMatchesDateRange; L291 \| function \| sdapiDateRangesOverlap; L308 \| type \| SdapiFeedOutcome; L333 \| class \| SdapiClient; L1597 \| const \| sdapiClient | 2/0/0/10/0/0 | N |
| services/football-service/src/services/football-archived-match-stats.ts | 190 | N | L16 \| function \| archivedF9MatchStats; L95 \| class \| ArchivedFootballStatsLoader; L121 \| function \| loadArchivedFootballStats; L136 \| function \| usableFootballMatchStats; L154 \| function \| loadFootballMatchStats | 15/0/0/1/0/0 | N |
| services/football-service/src/services/football-driver-role.ts | 189 | N | L11 \| type \| FootballDriverRole; L18 \| const \| FOOTBALL_DRIVER_LABEL_ATTACK; L19 \| const \| FOOTBALL_DRIVER_LABEL_ATTACK_MATCH; L20 \| const \| FOOTBALL_DRIVER_LABEL_DEFENSE; L21 \| const \| FOOTBALL_DRIVER_LABEL_DEFENSE_MATCH; L22 \| const \| FOOTBALL_DRIVER_LABEL_DM; L23 \| const \| FOOTBALL_DRIVER_LABEL_DM_MATCH; L24 \| const \| FOOTBALL_DRIVER_LABEL_AM; L25 \| const \| FOOTBALL_DRIVER_LABEL_AM_MATCH; L26 \| const \| FOOTBALL_DRIVER_LABEL_GK; L27 \| const \| FOOTBALL_DRIVER_LABEL_GK_MATCH; L29 \| function \| footballDriverIsDefensive; L34 \| function \| footballDriverUsesAgainst; L38 \| function \| footballDriverStatLabel; L57 \| function \| classifyFootballDriverRole; L109 \| function \| compactDriverStat; L115 \| function \| footballDriverStatValue; L150 \| function \| footballDriverRankScore | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-goalkeeper-match-stats.ts | 62 | N | L2 \| function \| footballGoalkeeperMatchStats | 0/0/0/0/0/0 | N |
| services/football-service/src/services/gev-player-metrics.ts | 533 | Y | L6 \| const \| PLAYER_WINDOW_MS; L39 \| type \| PlayerMetricRow; L72 \| type \| DrivingSpotlights; L186 \| function \| liveRatingFromTally; L223 \| function \| pitchPosition; L295 \| function \| playerMetricsFromEvents; L386 \| function \| toSpotlight; L454 \| function \| pickDrivingPlayers; L520 \| function \| hasDrivingPlayer | 0/0/0/0/0/0 | N |
| services/football-service/src/services/live-match.service.ts | 789 | Y | L24 \| class \| LiveMatchService; L787 \| const \| liveMatchService | 49/0/0/0/0/0 | N |
| services/football-service/src/services/match-calendar.service.ts | 659 | Y | L33 \| type \| MatchSummaryItem; L119 \| type \| FootballCalendarResult; L127 \| const \| FOOTBALL_CALENDAR_LOOKBACK_DAYS; L128 \| const \| FOOTBALL_CALENDAR_FORWARD_DAYS; L138 \| type \| CalendarMatchFetcher; L143 \| type \| CalendarRedis; L161 \| function \| calendarSlateMissedNearTerm; L174 \| function \| footballCalendarWindow; L185 \| function \| footballRawCalendarKey; L196 \| function \| parseCalendarMatchList; L236 \| function \| optaMatchIsInPlay; L247 \| function \| formatMatchSummary; L391 \| class \| MatchCalendarService; L658 \| const \| matchCalendarService | 2/0/0/2/0/0 | N |
| services/football-service/src/services/opta-archive-fixtures.ts | 265 | N | L4 \| type \| OptaArchiveFixtureRecord; L143 \| const \| SCHEDULE_UUID_TO_OPTA_FIXTURE_ID; L202 \| const \| OPTA_ARCHIVE_FIXTURES; L207 \| const \| OPTA_FIXTURE_ID_TO_SCHEDULE_UUID; L212 \| function \| liveF24FolderIds; L224 \| function \| archiveDatesCompatible; L233 \| function \| lookupKnownOptaArchiveFixture | 0/0/0/0/0/0 | N |
| services/football-service/src/services/opta-parser.utils.ts | 70 | N | L3 \| const \| optaXmlParser; L10 \| const \| asArray; L13 \| const \| asText; L21 \| const \| asNumber; L26 \| const \| stripOptaId; L30 \| const \| optaIdAliases; L37 \| const \| sameOptaId; L42 \| const \| isPlaceholderPlayerName; L52 \| const \| periodNumber; L59 \| const \| clockParts; L68 \| const \| statLabel | 0/0/0/0/0/0 | N |
| services/football-service/src/services/sdapi-opta-fixture.service.ts | 385 | Y | L19 \| type \| SdapiMatchDescriptor; L30 \| function \| normalizeTeamName; L42 \| function \| teamNamesMatch; L54 \| function \| matchDateKey; L61 \| function \| replayDatesCompatible; L70 \| function \| parseF1Matches; L101 \| function \| parseF24Game; L118 \| function \| parseF9Match; L152 \| class \| SdapiOptaFixtureService; L384 \| const \| sdapiOptaFixtureService | 0/0/0/0/0/0 | N |
| services/football-service/src/services/team-sheet-stats.service.ts | 669 | Y | L98 \| function \| statsToMap; L113 \| function \| pickStat; L193 \| function \| buildSections; L482 \| function \| applyPlayerExpectedGoals; L523 \| function \| estimatePlayerExpectedGoals; L544 \| class \| MatchStatsUnavailableError; L546 \| function \| teamSheetFromMatchStats; L603 \| function \| matchStatsFeedId; L608 \| class \| TeamSheetStatsService; L668 \| const \| teamSheetStatsService | 17/0/0/0/0/0 | N |
| services/football-service/src/utils/football-opta-id.ts | 61 | N | L3 \| function \| foldFootballIdentity; L17 \| function \| sameFootballIdentity; L22 \| function \| footballIdentityList; L35 \| function \| matchesFootballIdentity; L39 \| function \| footballPersonIdAlternates; L54 \| function \| stripProviderId | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/logger.ts | 15 | N | L3 \| const \| logger | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/opta-xg.ts | 193 | N | L8 \| const \| XG_ENTITLED_COMPETITION_IDS; L17 \| const \| XG_ENTITLED_CODES; L24 \| type \| CompetitionIdentifier; L31 \| function \| competitionFromMatchInfo; L51 \| function \| isCompetitionXgEntitled; L81 \| type \| ParsedOptaXg; L111 \| function \| parseOptaExpectedGoals; L187 \| function \| calculateEstimatedMatchXg | 3/0/0/0/0/0 | N |
| services/football-service/src/utils/optional-feed.ts | 9 | N | L2 \| function \| optionalFeed | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/sdapi-contestant.ts | 183 | N | L3 \| function \| contestantSide; L14 \| function \| contestantList; L26 \| function \| findContestant; L41 \| function \| contestantId; L47 \| function \| contestantName; L55 \| function \| contestantCode; L67 \| function \| teamMatchList; L93 \| function \| isCompletedFootballStatus; L99 \| function \| readOptaMatchScore; L125 \| function \| matchContestantSides; L150 \| function \| contestantKey; L156 \| function \| teamPlayedSide; L175 \| function \| previousMeetingList | 3/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/football-service/src/integrations/sdapi.client.ts:L253 SDAPI_FINISHED_MATCH_STATUSES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/gev-player-metrics.ts:L8 SHOT_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/gev-player-metrics.ts:L9 ON_TARGET_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/gev-player-metrics.ts:L10 TOUCH_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/gev-player-metrics.ts:L18 NON_TOUCH_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/opta-xg.ts:L8 XG_ENTITLED_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/opta-xg.ts:L17 XG_ENTITLED_CODES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 139 | setInterval | () => { for (const [matchId, clients] of this.matchClients.entries()) { for (const client of clients) { try { client.write(ˋ: ping ${new Date().toISOString()}\n\nˋ); } catch (err) { clients.delete(client); } } } } | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["sse-stream.service.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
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
 class M4["live-match.dto.ts"]
 class M4 {
 }
 class M5["team-sheet-stats.dto.ts"]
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
 class M7["sdapi-request-context.ts"]
 class M7 {
  +withInteractiveSdapi()
  +isInteractiveSdapi()
 }
 class M8["sdapi.client.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
  +sdapiTeamMatchesUrl()
  +sdapiDateWindowMissedNearTerm()
  +sdapiInjuriesUrl()
  +sdapiMatchCalendarUrl()
 }
 class M9["football-archived-match-stats.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +archivedF9MatchStats() FAT_79_LOC
  +loadFootballMatchStats()
  +loadArchivedFootballStats()
  +usableFootballMatchStats()
 }
 class M10["football-driver-role.ts"]
 class M10 {
  +classifyFootballDriverRole()
  +footballDriverRankScore()
  +footballDriverStatValue()
  +footballDriverStatLabel()
 }
 class M11["football-goalkeeper-match-stats.ts"]
 class M11 {
  <<Outlier>>
  +footballGoalkeeperMatchStats() FAT_60_LOC
 }
 class M12["gev-player-metrics.ts"]
 class M12 {
  <<Outlier>>
  +playerMetricsFromEvents() FAT_82_LOC
  +pickDrivingPlayers() FAT_65_LOC
  +toSpotlight()
  +emptyTally()
 }
 class M13["live-match.service.ts"]
 class M13 {
  <<Outlier>>
  <<Untyped>>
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
 class M16["opta-parser.utils.ts"]
 class M16 {
  +isPlaceholderPlayerName()
  +clockParts()
  +asText()
  +periodNumber()
 }
 class M17["sdapi-opta-fixture.service.ts"]
 class M17 {
  <<Outlier>>
  +parseF9Match()
  +parseF1Matches()
  +parseF24Game()
  +normalizeTeamName()
 }
 class M18["team-sheet-stats.service.ts"]
 class M18 {
  <<Outlier>>
  <<Untyped>>
  +playersFrom() FAT_169_LOC
  +derivedValue() FAT_66_LOC
  +teamSheetFromMatchStats()
  +scorersFrom()
 }
 class M19["football-opta-id.ts"]
 class M19 {
  +footballPersonIdAlternates()
  +foldFootballIdentity()
  +footballIdentityList()
  +stripProviderId()
 }
 class M20["logger.ts"]
 class M20 {
 }
 class M21["opta-xg.ts"]
 class M21 {
  <<Outlier>>
  <<Untyped>>
  +parseOptaExpectedGoals() FAT_69_LOC
  +isCompetitionXgEntitled()
  +competitionFromMatchInfo()
  +parseStatFloat()
 }
 class M22["optional-feed.ts"]
 class M22 {
  +optionalFeed()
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
 M0 ..> M20 : import L2
 M0 ..> M13 : import L3
 M3 ..> M2 : import L3
 M3 ..> M20 : import L4
 M6 ..> M2 : import L6
 M8 ..> M7 : import L1
 M8 ..> M2 : import L6
 M8 ..> M3 : import L7
 M8 ..> M20 : import L9
 M8 ..> M23 : import L10
 M8 ..> M21 : import L11
 M9 ..> M23 : import L1
 M9 ..> M8 : import L2
 M9 ..> M14 : import L3
 M9 ..> M20 : import L4
 M9 ..> M15 : import L5
 M9 ..> M2 : import L6
 M9 ..> M6 : import L7
 M9 ..> M17 : import L12
 M9 ..> M16 : import L13
 M12 ..> M16 : import L4
 M13 ..> M9 : import L1
 M13 ..> M18 : import L2
 M13 ..> M22 : import L3
 M13 ..> M3 : import L4
 M13 ..> M20 : import L5
 M13 ..> M1 : import L6
 M13 ..> M8 : import L7
 M13 ..> M21 : import L8
 M13 ..> M4 : import L9
 M14 ..> M2 : import L4
 M14 ..> M8 : import L5
 M14 ..> M3 : import L8
 M14 ..> M20 : import L15
 M14 ..> M23 : import L22
 M15 ..> M17 : import L2
 M17 ..> M3 : import L2
 M17 ..> M6 : import L3
 M17 ..> M20 : import L10
 M17 ..> M15 : import L14
 M18 ..> M23 : import L1
 M18 ..> M11 : import L2
 M18 ..> M9 : import L3
 M18 ..> M3 : import L4
 M18 ..> M1 : import L5
 M18 ..> M5 : import L6
 M18 ..> M15 : import L13
 M18 ..> M19 : import L14
 M18 ..> M10 : import L15
 M18 ..> M12 : import L20
 M18 ..> M8 : import L21
 M18 ..> M21 : import L22
 M18 ..> M22 : import L23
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
 Logic["Inspected orchestration - A036"]:::outlier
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
 Module["sse-stream.service.ts"]:::outlier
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
| A036-01 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/sse-stream.service.ts:L78 | source type boundary | EXPLICIT_ANY=6; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A036-02 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/sse-stream.service.ts:L14 | matchClients | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A036-03 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/opta-archive-source.ts:L1 | opta-archive-source.ts | 525 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A036-04 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/opta-archive-source.ts:L302 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A036-05 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L1 | sdapi.client.ts | 1598 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A036-06 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/sdapi.client.ts:L133 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=10 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A036-07 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L345 | forbiddenFeeds, tokenRequests, tokenRetryAfter, feedRequests | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A036-08 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-archived-match-stats.ts:L16 | archivedF9MatchStats | 79 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A036-09 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-archived-match-stats.ts:L29 | source type boundary | EXPLICIT_ANY=15; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A036-10 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-archived-match-stats.ts:L151 | statsCache, pendingStats | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A036-11 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-goalkeeper-match-stats.ts:L2 | footballGoalkeeperMatchStats | 60 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A036-12 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/gev-player-metrics.ts:L1 | gev-player-metrics.ts | 533 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A036-13 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/live-match.service.ts:L1 | live-match.service.ts | 789 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A036-14 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/live-match.service.ts:L42 | source type boundary | EXPLICIT_ANY=49 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A036-15 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L1 | match-calendar.service.ts | 659 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A036-16 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/match-calendar.service.ts:L212 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A036-17 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L392 | inFlight | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A036-18 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/sdapi-opta-fixture.service.ts:L1 | sdapi-opta-fixture.service.ts | 385 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A036-19 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/sdapi-opta-fixture.service.ts:L153 | memory, fixtureIdentity | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A036-20 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/team-sheet-stats.service.ts:L1 | team-sheet-stats.service.ts | 669 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A036-21 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/team-sheet-stats.service.ts:L196 | source type boundary | EXPLICIT_ANY=17 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A036-22 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/team-sheet-stats.service.ts:L609 | pending | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A036-23 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/utils/opta-xg.ts:L111 | parseOptaExpectedGoals | 69 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A036-24 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/opta-xg.ts:L102 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A036-25 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/sdapi-contestant.ts:L67 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A036-01, A036-02, A036-03, A036-04, A036-05, A036-06, A036-07, A036-08, A036-09, A036-10, A036-11, A036-12, A036-13, A036-14, A036-15, A036-16, A036-17, A036-18, A036-19, A036-20, A036-21, A036-22, A036-23, A036-24, A036-25. State maps to A036-02, A036-07, A036-10, A036-17, A036-19, A036-22.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| EXTERNAL_API | this.matchClients.set(matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/sse-stream.service.ts:L34 |
| EXTERNAL_API | this.matchClients.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/sse-stream.service.ts:L36 |
| EXTERNAL_API | clients.add(res) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/sse-stream.service.ts:L37 |
| EXTERNAL_API | this.matchClients.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/sse-stream.service.ts:L87 |
| EXTERNAL_API | client.write(payload) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/sse-stream.service.ts:L93 |
| EXTERNAL_API | this.matchClients.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/sse-stream.service.ts:L132 |
| EXTERNAL_API | client.write(ˋ: ping ${new Date().toISOString()}\n\nˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/sse-stream.service.ts:L143 |
| CACHE | redisClient.get(input.cacheKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L517 |
| CACHE | redisClient.set(input.cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L552 |
| CACHE | redisClient.get(ˋbody:${cacheEtagKey}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L567 |
| CACHE | redisClient.set(ˋbody:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L600 |
| CACHE | redisClient.set(ˋetag:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L601 |
| CACHE | redisClient.set(ˋbody:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L664 |
| CACHE | redisClient.get(ˋetag:${cacheEtagKey}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L681 |
| CACHE | statsCache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-archived-match-stats.ts:L160 |
| CACHE | statsCache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-archived-match-stats.ts:L183 |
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
| CACHE | redisClient.get(this.mapKey(matchId)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/sdapi-opta-fixture.service.ts:L368 |
| CACHE | redisClient.set(this.mapKey(matchId)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/sdapi-opta-fixture.service.ts:L377 |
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
| services/football-service/src/services/sse-stream.service.ts | 240a950d21134577ad3f146240341d71e8ca4d5c77594f1fc12acfb87f810370 |
| services/football-service/src/cache/match-feature.keys.ts | 324acf28a4ad2091d06b0c54a77f18d26e1a2e85df941a6d8c105815d8748cde |
| services/football-service/src/config/env.config.ts | 97e27b6e58d38ebc38bf209c8594097ddfae70ffae252ba288dfcff2a6a78ba3 |
| services/football-service/src/config/redis.config.ts | 4e043a837350ab28104da39c0147972869d0df600dd085acb599ade91be5c24e |
| services/football-service/src/dtos/live-match.dto.ts | 37df5281c281b303ab053561d7cec5550f71b11ea1bb63ef19c6fb7264de82c0 |
| services/football-service/src/dtos/team-sheet-stats.dto.ts | 53a8e6eae92268f9d38ce0aa217b2a18a3890a4682701c94a01c0ef3a4edebdb |
| services/football-service/src/integrations/opta-archive-source.ts | fbcce7ceda8811fdf1d95260f027b1b7f5cbec9c485c711d4bf6d2ba9196562b |
| services/football-service/src/integrations/sdapi-request-context.ts | 27d83aaaae9a114478c95834c177e80f03bc16f8b414f0d8dcd71f3b775be6ca |
| services/football-service/src/integrations/sdapi.client.ts | d7ef45f168559ab95245ede0c64a1ef6941ca0847ca8fcffde454f4da6357d31 |
| services/football-service/src/services/football-archived-match-stats.ts | b5a986b8bfed3233fe36ae606e6e1b950b950242448a6facd8b4091f85e2b32d |
| services/football-service/src/services/football-driver-role.ts | b8b32f10414b0fe2a81020564c448474a1e1cd65dd557005853259a208b11034 |
| services/football-service/src/services/football-goalkeeper-match-stats.ts | 3116f43674120c7d4c58464612fa3a981f0edd65d8798fb45426abf5f4dd7eef |
| services/football-service/src/services/gev-player-metrics.ts | 1c30de9068f0ab96b3adcae5df5081070c6c202e6bd6f6b2b65d011e69ac88c7 |
| services/football-service/src/services/live-match.service.ts | 849879fa7ce00b44f1d57d65eea9c1f90fa539184093033187759af43d0a4857 |
| services/football-service/src/services/match-calendar.service.ts | 8ee7589c352feb3ef11370cc64c163ef16c935b2ba80e3530a46899858bee510 |
| services/football-service/src/services/opta-archive-fixtures.ts | 735eb0a0580763c27e3e26c07810edd631999f96def8b92ceaecf42b088b0f8d |
| services/football-service/src/services/opta-parser.utils.ts | 5ab829aad2de6df129e6424a03a687a41f72eb8c7527fbcfd16e8d485d44dfdf |
| services/football-service/src/services/sdapi-opta-fixture.service.ts | 058d70e0fec061bd0c579c8dcd42a2c22eab1bda027c64428c24a9ae0cae0fdb |
| services/football-service/src/services/team-sheet-stats.service.ts | b8649fc4efe80e0510f21f4a33496e5d8831c5c6e85cb6809c47b35e59924c66 |
| services/football-service/src/utils/football-opta-id.ts | 9776700e2a14dfa2bd8f7e12c30300baeb76d996d39ca4d93ef81cb96ce22920 |
| services/football-service/src/utils/logger.ts | a81974224457cfb885e016a668c3e3260611dba6506284f4f23b21bcf5e001b2 |
| services/football-service/src/utils/opta-xg.ts | 476d8cab68055b18b25b3dfedb9bc459cb38260e7f080c758edbfb4ef7e29893 |
| services/football-service/src/utils/optional-feed.ts | fdd999997952532f717f2252e683d410b6bd0c69d01589b265da7f3bd05b125d |
| services/football-service/src/utils/sdapi-contestant.ts | a7da17661b64925244ec4043315f9603582c6fa01d74c09027109f198cb0d8bf |
