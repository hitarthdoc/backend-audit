# football-home-warmup.service.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "services-football-home-warmup-service"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: match-schedule
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/services/football-home-warmup.service.ts"
  - "services/football-service/src/cache/cache-registry.service.ts"
  - "services/football-service/src/cache/football-schedule.keys.ts"
  - "services/football-service/src/config/env.config.ts"
  - "services/football-service/src/config/redis.config.ts"
  - "services/football-service/src/integrations/sdapi.client.ts"
  - "services/football-service/src/services/captured-football-result-rows.ts"
  - "services/football-service/src/services/football-competition-priority.ts"
  - "services/football-service/src/services/football-home-schedule.service.ts"
  - "services/football-service/src/services/football-leaderboard.service.ts"
  - "services/football-service/src/services/football-match-venue.ts"
  - "services/football-service/src/services/football-metrics.service.ts"
  - "services/football-service/src/services/football-player-card-value.ts"
  - "services/football-service/src/services/football-public-venue.ts"
  - "services/football-service/src/services/football-results-scraper.ts"
  - "services/football-service/src/services/football-saved-venues.ts"
  - "services/football-service/src/services/football-standings.service.ts"
  - "services/football-service/src/services/football-transfer-value.ts"
  - "services/football-service/src/services/live-f24-event-store.service.ts"
  - "services/football-service/src/services/match-calendar.service.ts"
  - "services/football-service/src/utils/football-placeholder-team.ts"
  - "services/football-service/src/utils/logger.ts"
  - "services/football-service/src/utils/optional-feed.ts"
  - "services/football-service/src/utils/sdapi-contestant.ts"
unattached_dependencies:
  - "services/football-service/src/cache/cache-registry.service.ts:L5 \u2192 ./match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/cache/cache-registry.service.ts:L6 \u2192 ./compressed-json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L1 \u2192 ./sdapi-request-context \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L3 \u2192 ./sdapi-archive-index.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L8 \u2192 ../cache/compressed-json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L11 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/captured-football-result-rows.ts:L1 \u2192 ./captured-opta-f24-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L30 \u2192 ./football-team-names \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L31 \u2192 ./opta-archive-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L32 \u2192 ./opta-schedule-fixture-map \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L33 \u2192 ./football-motm.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L38 \u2192 ./football-win-probability.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L43 \u2192 ./football-home-players-watch \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L50 \u2192 ./football-streaming-scrape.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L55 \u2192 ./opta-archive-gev.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L6 \u2192 ../utils/football-competition-name \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L18 \u2192 ./football-leaderboard-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L27 \u2192 ./football-player-match-aggregation \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L28 \u2192 ./football-season-metrics-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L1 \u2192 ./football-driver-card-metrics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L2 \u2192 ./football-team-valuation \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L4 \u2192 ./football-team-default-calendar \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L6 \u2192 ./football-picker-match-form \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L7 \u2192 ./football-cache-readiness \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L12 \u2192 ../cache/compressed-json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L13 \u2192 ./football-player-metrics-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L23 \u2192 ./football-team-metrics-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L33 \u2192 ./football-player-list-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L41 \u2192 ./football-app-players.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L53 \u2192 ./football-player-match-aggregation \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L64 \u2192 ../utils/football-opta-id \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L65 \u2192 ./football-player-relevance \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L66 \u2192 ./football-player-group-metrics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L67 \u2192 ./football-position-group \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L68 \u2192 ./football-player-arena-metrics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L78 \u2192 ./football-season-metrics-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L79 \u2192 ./football-player-enrichment.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L80 \u2192 ./football-player-enrichment.repository \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L84 \u2192 ./football-player-identity \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L97 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L103 \u2192 ./football-match-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L104 \u2192 ./football-player-form \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L105 \u2192 ./football-match-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L106 \u2192 ./football-archive-match-events \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L107 \u2192 ./sdapi-opta-fixture.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-public-venue.ts:L2 \u2192 ./football-team-names \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-standings.service.ts:L2 \u2192 ./football-cache-readiness \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-standings.service.ts:L6 \u2192 ../utils/football-competition-name \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-standings.service.ts:L18 \u2192 ./football-standings-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-transfer-value.ts:L1 \u2192 ./football-players-to-watch \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L1 \u2192 ../dtos/opta-archive.dto \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L3 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L5 \u2192 ./opta-archive-motion.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L6 \u2192 ./opta-f24-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L7 \u2192 ./sdapi-opta-fixture.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L8 \u2192 ./live-event-push.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L9 \u2192 ./opta-archive-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L13 \u2192 ./sdapi-live-events.parser \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-f24-event-store.service.ts:L32 \u2192 ./f24-completion \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L9 \u2192 ../utils/football-competition-name \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L31 \u2192 ./football-motm \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--services-football-home-warmup-service-audit.txt](../evidence/football-service--services-football-home-warmup-service-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/services/football-home-warmup.service.ts | 129 | N | L24 \| function \| footballWarmupWindows; L48 \| function \| warmFootballHomeOnce; L93 \| function \| singleFlightFootballWarmup; L101 \| function \| startFootballHomeWarmup | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/cache-registry.service.ts | 89 | N | L10 \| class \| CacheRegistryService; L88 \| const \| cacheRegistryService | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/football-schedule.keys.ts | 6 | N | L1 \| const \| FOOTBALL_HOME_ENVELOPE_VERSION; L3 \| function \| footballHomeRecoveryKey | 0/0/0/0/0/0 | N |
| services/football-service/src/config/env.config.ts | 130 | N | L129 \| const \| env | 0/0/0/0/0/0 | N |
| services/football-service/src/config/redis.config.ts | 44 | N | L8 \| const \| redisClient; L32 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/football-service/src/integrations/sdapi.client.ts | 1598 | Y | L13 \| class \| SdapiEntitlementError; L23 \| const \| MA21_LIVE_WIN_PROBABILITY_PATH; L25 \| function \| sdapiMa21Url; L29 \| function \| sdapiMa21FxUrl; L34 \| const \| TM1_TEAM_MATCHES_LOOKBACK_DAYS; L36 \| const \| TM1_H2H_LOOKBACK_DAYS; L37 \| const \| MATCH_CALENDAR_LOOKBACK_DAYS; L38 \| const \| MATCH_CALENDAR_LOOKAHEAD_DAYS; L42 \| function \| sdapiSoccerdataBase; L52 \| function \| sdapiInjuriesUrl; L65 \| function \| sdapiTeamMatchesUrl; L93 \| function \| sdapiMatchCalendarUrl; L106 \| function \| collectSdapiMatches; L112 \| const \| SDAPI_MATCHES_PAGE_SIZE; L113 \| const \| SDAPI_MATCHES_MAX_PAGES; L114 \| const \| SDAPI_UNFILTERED_MATCH_SCAN_MAX_PAGE; L117 \| function \| sdapiMatchesDateWindowUrl; L128 \| function \| sdapiMatchesPageUrl; L132 \| function \| sdapiMatchDay; L139 \| function \| sdapiMatchId; L144 \| function \| sdapiShiftUtcDay; L150 \| function \| sdapiMatchesInDateWindow; L166 \| const \| SDAPI_DATE_WINDOW_NEAR_DAYS; L168 \| function \| sdapiDateWindowMissedNearTerm; L228 \| function \| isSdapiRosterCacheKey; L233 \| function \| isSdapiPlayerCareerCacheKey; L267 \| function \| sdapiFinishedMatchCacheTtlSec; L278 \| function \| sdapiFeedCacheTtlSec; L285 \| function \| sdapiMatchesDateRange; L291 \| function \| sdapiDateRangesOverlap; L308 \| type \| SdapiFeedOutcome; L333 \| class \| SdapiClient; L1597 \| const \| sdapiClient | 2/0/0/10/0/0 | N |
| services/football-service/src/services/captured-football-result-rows.ts | 24 | N | L5 \| function \| capturedFootballResultRows | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-competition-priority.ts | 246 | N | L12 \| const \| FOOTBALL_EPL_PRIORITY; L13 \| const \| FOOTBALL_UCL_PRIORITY; L14 \| const \| FOOTBALL_EUROPA_PRIORITY; L15 \| const \| FOOTBALL_CHAMPIONSHIP_PRIORITY; L16 \| const \| FOOTBALL_DEFAULT_PRIORITY; L74 \| type \| FootballCompetitionInput; L96 \| function \| parsePriorityCompetitionIds; L123 \| function \| getFootballCompetitionPriority; L153 \| function \| isPremierLeagueCompetition; L158 \| function \| footballF24CompetitionLabel; L167 \| function \| isFootballPriorityCompetition; L176 \| function \| sameFootballCompetition; L202 \| type \| RankableFootballMatch; L218 \| function \| orderFootballMatchesByLivePriority | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-home-schedule.service.ts | 1207 | Y | L57 \| type \| FootballHomeSchedule; L71 \| type \| FootballScheduleMode; L73 \| type \| FootballHomeScheduleOptions; L77 \| type \| FootballCalendarReader; L85 \| type \| LiveF24ScheduleOverlay; L89 \| type \| LiveScoreReader; L94 \| function \| hasFootballScore; L101 \| function \| hydrateLiveFootballScores; L152 \| function \| footballMatchKickoffMs; L163 \| function \| footballScheduleRowIsLiveNow; L196 \| function \| footballScheduleDay; L213 \| function \| retainFootballDriverFees; L223 \| const \| DEFAULT_FOOTBALL_SCHEDULE_DAYS; L224 \| const \| MAX_FOOTBALL_SCHEDULE_DAYS; L225 \| const \| LIVE_SCORE_FETCH_CONCURRENCY; L234 \| type \| HomeScheduleCache; L239 \| function \| footballHomeEnvelopeKey; L251 \| function \| footballHomeLastGoodKey; L259 \| function \| homeScheduleHasMatches; L268 \| function \| homeScheduleLooksCurrent; L295 \| const \| FOOTBALL_LEAGUE_LOOKBACK_DAYS; L297 \| function \| footballLeagueScheduleAnchor; L301 \| function \| homeEnvelopeTtlSeconds; L313 \| function \| uniqueScheduleMatches; L329 \| function \| isValidScheduleDate; L335 \| function \| parseScheduleDays; L343 \| function \| parseScheduleMode; L421 \| class \| FootballHomeScheduleService; L1177 \| const \| footballHomeScheduleService | 0/0/0/8/0/0 | N |
| services/football-service/src/services/football-leaderboard.service.ts | 673 | Y | L31 \| type \| FootballLeaderboardLeague; L39 \| type \| FootballLeaderboardScreen; L62 \| function \| footballLeaderboardCacheKey; L71 \| function \| footballLeaderboardLeaguesCacheKey; L110 \| class \| FootballLeaderboardService; L666 \| const \| footballLeaderboardService | 0/0/0/7/0/0 | N |
| services/football-service/src/services/football-match-venue.ts | 44 | N | L3 \| function \| footballMatchVenue; L14 \| class \| FootballMatchVenueReader | 2/0/0/1/0/0 | N |
| services/football-service/src/services/football-metrics.service.ts | 4113 | Y | L260 \| type \| FootballPlayerMetricsQuery; L276 \| type \| FootballTeamMetricsQuery; L312 \| function \| awaitExistingPlayerFeed; L343 \| function \| completePlayerSnapshot; L357 \| function \| footballPlayerDataCoverageTier; L385 \| function \| preservePlayerMetricsSections; L454 \| function \| playerMetricsHasMatchFeeds; L488 \| function \| preserveTeamSpatialSections; L516 \| function \| footballPlayerMetricsCacheKey; L525 \| function \| footballPlayerMetricsPersistKey; L538 \| function \| footballTeamMetricsRetainedKey; L712 \| class \| FootballMetricsService; L3990 \| const \| footballMetricsService | 1/0/2/23/0/0 | N |
| services/football-service/src/services/football-player-card-value.ts | 31 | N | L12 \| type \| FootballPlayerCardValueFacts; L16 \| const \| footballPlayerCardValueKey; L18 \| function \| footballPlayerCardValueFacts | 1/0/0/0/0/0 | N |
| services/football-service/src/services/football-public-venue.ts | 106 | N | L41 \| function \| publicFixtureVenue; L48 \| function \| publicFixtureFinalScore; L60 \| class \| FootballPublicVenueReader | 8/0/0/1/0/0 | N |
| services/football-service/src/services/football-results-scraper.ts | 197 | N | L7 \| const \| FOOTBALL_RESULTS_KEY; L39 \| class \| FootballResultsScraper; L114 \| const \| footballResultsScraper; L122 \| function \| footballResultCheckAt; L131 \| function \| startFootballResultsCron | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-saved-venues.ts | 63 | N | L4 \| const \| FOOTBALL_SAVED_VENUES_KEY; L9 \| class \| FootballSavedVenues; L58 \| function \| createFootballSavedVenues | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-standings.service.ts | 430 | Y | L26 \| type \| FootballStandingsLeague; L34 \| type \| FootballStandingsScreen; L57 \| function \| footballStandingsCacheKey; L66 \| function \| footballStandingsLeaguesCacheKey; L95 \| class \| FootballStandingsService; L424 \| const \| footballStandingsService | 0/0/0/3/0/0 | N |
| services/football-service/src/services/football-transfer-value.ts | 141 | N | L22 \| function \| footballPersonKey; L55 \| function \| formatFootballTransferValue; L99 \| function \| lastKnownTransferValueByPlayer; L129 \| function \| withPlayerTransferValue | 0/0/0/0/0/0 | N |
| services/football-service/src/services/live-f24-event-store.service.ts | 677 | Y | L17 \| const \| LIVE_F24_LIVE_LEAD_MS; L25 \| function \| liveGevSourceRank; L33 \| re-export \| ./f24-completion; L36 \| function \| isHalfTimeEvents; L50 \| function \| liveCommittedClockMs; L70 \| function \| liveCommittedPeriod; L87 \| type \| LiveF24StoreState; L110 \| class \| LiveF24EventStoreService; L572 \| function \| mergeLiveF24Events; L672 \| const \| liveF24EventStore; L674 \| function \| isLiveF24State | 1/0/0/1/0/0 | N |
| services/football-service/src/services/match-calendar.service.ts | 659 | Y | L33 \| type \| MatchSummaryItem; L119 \| type \| FootballCalendarResult; L127 \| const \| FOOTBALL_CALENDAR_LOOKBACK_DAYS; L128 \| const \| FOOTBALL_CALENDAR_FORWARD_DAYS; L138 \| type \| CalendarMatchFetcher; L143 \| type \| CalendarRedis; L161 \| function \| calendarSlateMissedNearTerm; L174 \| function \| footballCalendarWindow; L185 \| function \| footballRawCalendarKey; L196 \| function \| parseCalendarMatchList; L236 \| function \| optaMatchIsInPlay; L247 \| function \| formatMatchSummary; L391 \| class \| MatchCalendarService; L658 \| const \| matchCalendarService | 2/0/0/2/0/0 | N |
| services/football-service/src/utils/football-placeholder-team.ts | 50 | N | L9 \| function \| foldFootballTeamLabel; L18 \| function \| isFootballPlaceholderTeamName; L23 \| function \| footballNamesFromDescription; L35 \| function \| isUnresolvedFootballMatch | 0/0/0/1/0/0 | N |
| services/football-service/src/utils/logger.ts | 15 | N | L3 \| const \| logger | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/optional-feed.ts | 9 | N | L2 \| function \| optionalFeed | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/sdapi-contestant.ts | 183 | N | L3 \| function \| contestantSide; L14 \| function \| contestantList; L26 \| function \| findContestant; L41 \| function \| contestantId; L47 \| function \| contestantName; L55 \| function \| contestantCode; L67 \| function \| teamMatchList; L93 \| function \| isCompletedFootballStatus; L99 \| function \| readOptaMatchScore; L125 \| function \| matchContestantSides; L150 \| function \| contestantKey; L156 \| function \| teamPlayedSide; L175 \| function \| previousMeetingList | 3/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/football-service/src/integrations/sdapi.client.ts:L253 SDAPI_FINISHED_MATCH_STATUSES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L21 EPL_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L28 UCL_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L36 EUROPA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L44 CHAMPIONSHIP_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/football-placeholder-team.ts:L1 PLACEHOLDER_NAMES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 124 | setInterval | () => { void tick(); } | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["football-home-warmup.service.ts"]
 class M0 {
  +warmFootballHomeOnce()
  +startFootballHomeWarmup()
  +footballWarmupWindows()
  +singleFlightFootballWarmup()
 }
 class M1["cache-registry.service.ts"]
 class M1 {
 }
 class M2["football-schedule.keys.ts"]
 class M2 {
  +footballHomeRecoveryKey()
 }
 class M3["env.config.ts"]
 class M3 {
 }
 class M4["redis.config.ts"]
 class M4 {
  +awaitRedisReady()
 }
 class M5["sdapi.client.ts"]
 class M5 {
  <<Outlier>>
  <<Untyped>>
  +sdapiTeamMatchesUrl()
  +sdapiDateWindowMissedNearTerm()
  +sdapiInjuriesUrl()
  +sdapiMatchCalendarUrl()
 }
 class M6["captured-football-result-rows.ts"]
 class M6 {
  +capturedFootballResultRows()
 }
 class M7["football-competition-priority.ts"]
 class M7 {
  +getFootballCompetitionPriority()
  +orderFootballMatchesByLivePriority()
  +sameFootballCompetition()
  +parsePriorityCompetitionIds()
 }
 class M8["football-home-schedule.service.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
  +hydrateLiveFootballScores()
  +summaryFromLiveF24()
  +homeScheduleLooksCurrent()
  +uniqueScheduleMatches()
 }
 class M9["football-leaderboard.service.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +pickFormMatchIds()
  +nearestDistance()
  +contestantIdForLeader()
  +emptyScreen()
 }
 class M10["football-match-venue.ts"]
 class M10 {
  <<Outlier>>
  <<Untyped>>
  +footballMatchVenue()
 }
 class M11["football-metrics.service.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
  +preservePlayerMetricsSections() FAT_68_LOC
  +collectContestants()
  +collectContestantIds()
  +footballPlayerDataCoverageTier()
 }
 class M12["football-player-card-value.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +footballPlayerCardValueFacts()
  +fee()
  +row()
  +footballPlayerCardValueKey()
 }
 class M13["football-public-venue.ts"]
 class M13 {
  <<Outlier>>
  <<Untyped>>
  +matchingPublicFixture()
  +publicFixtureFinalScore()
  +nameKey()
  +publicFixtureVenue()
 }
 class M14["football-results-scraper.ts"]
 class M14 {
  <<Outlier>>
  +startFootballResultsCron() FAT_66_LOC
  +footballResultCheckAt()
  +identity()
  +hasFinalScore()
 }
 class M15["football-saved-venues.ts"]
 class M15 {
  <<Outlier>>
  +createFootballSavedVenues()
  +missingVenue()
 }
 class M16["football-standings.service.ts"]
 class M16 {
  <<Outlier>>
  <<Untyped>>
  +leaguesFromMatches() FAT_63_LOC
  +nearestDistance()
  +emptyScreen()
  +toGroups()
 }
 class M17["football-transfer-value.ts"]
 class M17 {
  +lastKnownTransferValueByPlayer()
  +collectPeople()
  +withPlayerTransferValue()
  +compactAmount()
 }
 class M18["live-f24-event-store.service.ts"]
 class M18 {
  <<Outlier>>
  <<Untyped>>
  +mergeLiveF24Events()
  +emptyState()
  +liveCommittedClockMs()
  +catalogEntryFromXml()
 }
 class M19["match-calendar.service.ts"]
 class M19 {
  <<Outlier>>
  <<Untyped>>
  +formatMatchSummary() FAT_91_LOC
  +paginateCalendar()
  +parseCalendarMatchList()
  +calendarSlateMissedNearTerm()
 }
 class M20["football-placeholder-team.ts"]
 class M20 {
  <<Outlier>>
  <<Untyped>>
  +isUnresolvedFootballMatch()
  +footballNamesFromDescription()
  +foldFootballTeamLabel()
  +isFootballPlaceholderTeamName()
 }
 class M21["logger.ts"]
 class M21 {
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
 M0 ..> M4 : import L1
 M0 ..> M21 : import L2
 M0 ..> M8 : import L3
 M0 ..> M9 : import L7
 M0 ..> M16 : import L8
 M0 ..> M11 : import L9
 M0 ..> M19 : import L10
 M1 ..> M4 : import L3
 M1 ..> M21 : import L4
 M4 ..> M3 : import L3
 M4 ..> M21 : import L4
 M5 ..> M3 : import L6
 M5 ..> M4 : import L7
 M5 ..> M21 : import L9
 M5 ..> M23 : import L10
 M6 ..> M19 : import L2
 M8 ..> M22 : import L1
 M8 ..> M12 : import L2
 M8 ..> M17 : import L3
 M8 ..> M14 : import L4
 M8 ..> M15 : import L5
 M8 ..> M13 : import L6
 M8 ..> M10 : import L7
 M8 ..> M6 : import L9
 M8 ..> M2 : import L10
 M8 ..> M1 : import L11
 M8 ..> M3 : import L12
 M8 ..> M4 : import L13
 M8 ..> M5 : import L14
 M8 ..> M23 : import L15
 M8 ..> M20 : import L16
 M8 ..> M21 : import L17
 M8 ..> M19 : import L18
 M8 ..> M7 : import L24
 M8 ..> M18 : import L29
 M9 ..> M11 : import L2
 M9 ..> M3 : import L3
 M9 ..> M4 : import L4
 M9 ..> M5 : import L5
 M9 ..> M7 : import L7
 M9 ..> M8 : import L11
 M9 ..> M19 : import L29
 M10 ..> M19 : import L1
 M11 ..> M12 : import L3
 M11 ..> M22 : import L9
 M11 ..> M5 : import L10
 M11 ..> M21 : import L11
 M11 ..> M7 : import L32
 M11 ..> M8 : import L46
 M11 ..> M3 : import L95
 M11 ..> M4 : import L96
 M11 ..> M23 : import L108
 M13 ..> M19 : import L1
 M14 ..> M19 : import L3
 M14 ..> M13 : import L4
 M14 ..> M21 : import L5
 M15 ..> M19 : import L2
 M16 ..> M3 : import L3
 M16 ..> M4 : import L4
 M16 ..> M5 : import L5
 M16 ..> M7 : import L7
 M16 ..> M8 : import L11
 M16 ..> M19 : import L24
 M18 ..> M4 : import L2
 M18 ..> M21 : import L4
 M19 ..> M10 : import L1
 M19 ..> M2 : import L3
 M19 ..> M3 : import L4
 M19 ..> M5 : import L5
 M19 ..> M4 : import L8
 M19 ..> M20 : import L10
 M19 ..> M21 : import L15
 M19 ..> M7 : import L16
 M19 ..> M23 : import L22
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
 Logic["Inspected orchestration - A028"]:::outlier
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
 Module["football-home-warmup.service.ts"]:::outlier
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
| A028-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L1 | sdapi.client.ts | 1598 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A028-02 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/sdapi.client.ts:L133 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=10 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A028-03 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L345 | forbiddenFeeds, tokenRequests, tokenRetryAfter, feedRequests | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A028-04 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-home-schedule.service.ts:L1 | football-home-schedule.service.ts | 1207 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A028-05 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-home-schedule.service.ts:L219 | source type boundary | NON_NULL_ASSERT=8 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A028-06 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-home-schedule.service.ts:L422 | inFlight, fixtureCatalogWrites, fixtureCatalogReads, responseEnrichments, cachedRefreshes, cachedRefreshedAt, pendingResultAwards, pendingResultAwardWorkers, recentResultAwardAttempts, watchRefreshAt | 10 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A028-07 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-leaderboard.service.ts:L1 | football-leaderboard.service.ts | 673 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A028-08 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-leaderboard.service.ts:L184 | source type boundary | NON_NULL_ASSERT=7 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A028-09 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-leaderboard.service.ts:L111 | #retainedRefresh, #retainedRefreshAt, #enrichments | 3 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A028-10 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-match-venue.ts:L5 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A028-11 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-match-venue.ts:L15 | entries, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A028-12 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-metrics.service.ts:L1 | football-metrics.service.ts | 4113 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A028-13 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-metrics.service.ts:L1172 | source type boundary | EXPLICIT_ANY=1; DOUBLE_CAST=2; NON_NULL_ASSERT=23 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A028-14 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-metrics.service.ts:L713 | playerCohortCache, teamLandscapeCohortCache, leagueCatalogSnapshots, pickerOrderRequests, pickerOrderRetryAfter, positionEnrichment, inFlightLeaguePlayers, inFlightPlayerMetrics, inFlightTeamMetrics, inFlightTeamFeeds, teamFeedMemoryCache, teamMetricsMemoryCache, playerMetricsMemoryCache, playerCardValuesMemory, cardValueSources, playerRevalidationAfter, playerEventRequests, playerEventMemory, currentClubs | 19 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A028-15 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-card-value.ts:L3 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A028-16 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-public-venue.ts:L21 | source type boundary | EXPLICIT_ANY=8; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A028-17 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-public-venue.ts:L61 | cache, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A028-18 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-results-scraper.ts:L131 | startFootballResultsCron | 66 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A028-19 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-saved-venues.ts:L10 | entries | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A028-20 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-standings.service.ts:L1 | football-standings.service.ts | 430 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A028-21 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-standings.service.ts:L150 | source type boundary | NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A028-22 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-standings.service.ts:L96 | #retainedRefresh, #retainedRefreshAt | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A028-23 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/live-f24-event-store.service.ts:L1 | live-f24-event-store.service.ts | 677 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A028-24 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/live-f24-event-store.service.ts:L674 | source type boundary | EXPLICIT_ANY=1; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A028-25 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/live-f24-event-store.service.ts:L111 | memory, sessions, playheads, lastRedisReadAt, aliases | 5 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A028-26 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L1 | match-calendar.service.ts | 659 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A028-27 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/match-calendar.service.ts:L212 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A028-28 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L392 | inFlight | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A028-29 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/football-placeholder-team.ts:L30 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A028-30 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/sdapi-contestant.ts:L67 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A028-01, A028-02, A028-03, A028-04, A028-05, A028-06, A028-07, A028-08, A028-09, A028-10, A028-11, A028-12, A028-13, A028-14, A028-15, A028-16, A028-17, A028-18, A028-19, A028-20, A028-21, A028-22, A028-23, A028-24, A028-25, A028-26, A028-27, A028-28, A028-29, A028-30. State maps to A028-03, A028-06, A028-09, A028-11, A028-14, A028-17, A028-19, A028-22, A028-25, A028-28.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.get(sourceCacheKey(key)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/cache/cache-registry.service.ts:L22 |
| CACHE | redisClient.set(sourceCacheKey(key)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/cache/cache-registry.service.ts:L63 |
| CACHE | redisClient.del(sourceCacheKey(key)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/cache/cache-registry.service.ts:L74 |
| CACHE | redisClient.get(input.cacheKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L517 |
| CACHE | redisClient.set(input.cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L552 |
| CACHE | redisClient.get(ˋbody:${cacheEtagKey}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L567 |
| CACHE | redisClient.set(ˋbody:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L600 |
| CACHE | redisClient.set(ˋetag:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L601 |
| CACHE | redisClient.set(ˋbody:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L664 |
| CACHE | redisClient.get(ˋetag:${cacheEtagKey}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L681 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L455 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L459 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L466 |
| CACHE | this.cache.get(ˋ${key}:initializedˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L471 |
| CACHE | this.cache.set(ˋ${key}:initializedˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L495 |
| CACHE | this.cachedRefreshedAt.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L525 |
| CACHE | this.cachedRefreshedAt.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L527 |
| CACHE | this.cachedRefreshes.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L543 |
| CACHE | this.cache!.get(footballPlayerCardValueKey(id)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L562 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L1086 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L1105 |
| CACHE | this.cache.set(lastGoodKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L1107 |
| CACHE | this.cache.set(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L1120 |
| CACHE | this.cache.del(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-schedule.service.ts:L1130 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-leaderboard.service.ts:L440 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-leaderboard.service.ts:L455 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-leaderboard.service.ts:L456 |
| CACHE | this.cache.set(sourceCacheKey(ˋfootball:retained:leaderboard:v1:${id}:${value.pagination.page}:${value.pagination.limit}ˋ)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-leaderboard.service.ts:L460 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-leaderboard.service.ts:L471 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-leaderboard.service.ts:L484 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-leaderboard.service.ts:L485 |
| CACHE | cache.get(ˋ${LEAGUE_PLAYERS_CACHE_PREFIX}${tournamentCalendarId}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L624 |
| CACHE | cache.get(ˋ${LEAGUE_PLAYERS_PERSIST_PREFIX}${tournamentCalendarId}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L628 |
| CACHE | cache.set(ˋ${LEAGUE_PLAYERS_CACHE_PREFIX}${tournamentCalendarId}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L647 |
| CACHE | cache.set(ˋ${LEAGUE_PLAYERS_PERSIST_PREFIX}${tournamentCalendarId}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L653 |
| CACHE | cache.get(ˋ${LEAGUE_TM4_COHORT_CACHE_PREFIX}${seasonId}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L680 |
| CACHE | cache.set(ˋ${LEAGUE_TM4_COHORT_CACHE_PREFIX}${seasonId}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L698 |
| CACHE | this.teamCache.set(footballPlayerCardValueKey(id)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L794 |
| CACHE | this.playerMetricsMemoryCache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L810 |
| CACHE | this.playerMetricsMemoryCache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L816 |
| CACHE | this.teamCache.get(footballHomeEnvelopeKey(utcDate(),days,mode)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L837 |
| CACHE | this.teamCache.get(footballHomeLastGoodKey(utcDate(),days,mode)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L838 |
| CACHE | this.teamCache.get(footballPlayerCardValueKey(id)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L869 |
| CACHE | this.teamCache.get(footballHomeEnvelopeKey(utcDate(), days, mode)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L886 |
| CACHE | this.teamCache.get(footballHomeLastGoodKey(utcDate(), days, mode)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L887 |
| CACHE | this.teamCache.get(footballPlayerCardValueKey(id)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L899 |
| CACHE | this.playerMetricsMemoryCache.get(footballPlayerMetricsCacheKey(id, query)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L907 |
| CACHE | this.teamCache.set(footballPlayerCardValueKey(id)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L918 |
| CACHE | this.teamCache.get(cacheKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1112 |
| CACHE | this.playerMetricsMemoryCache.get(footballPlayerMetricsCacheKey(playerId, query)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1437 |
| CACHE | this.teamCache.get(footballPlayerMetricsCacheKey(playerId, query)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1438 |
| CACHE | this.teamCache.get(ˋ${footballPlayerMetricsPersistKey(playerId, query)}:complete-v1ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1443 |
| CACHE | this.playerMetricsMemoryCache.get(footballPlayerMetricsCacheKey(playerId, query)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1450 |
| CACHE | this.playerMetricsMemoryCache.get(footballPlayerMetricsCacheKey(playerId, {})) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1452 |
| CACHE | this.playerMetricsMemoryCache.get(footballPlayerMetricsCacheKey(requested, query)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1467 |
| CACHE | this.teamCache.get(ˋ${PLAYER_ID_ALIAS_PREFIX}${requested}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1495 |
| CACHE | this.teamCache.set(ˋ${PLAYER_ID_ALIAS_PREFIX}${requested}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1557 |
| CACHE | this.playerMetricsMemoryCache.get(payloadKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1575 |
| CACHE | this.teamCache.set(ˋ${PLAYER_ID_ALIAS_PREFIX}${requested}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1630 |
| CACHE | this.playerMetricsMemoryCache.get(snapshotKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1765 |
| CACHE | this.playerMetricsMemoryCache.get(footballPlayerMetricsCacheKey(resolvedId, query)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1778 |
| CACHE | this.teamCache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1966 |
| CACHE | this.teamCache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L1972 |
| CACHE | this.playerCohortCache.get(seasonId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L2492 |
| CACHE | this.playerCohortCache.set(seasonId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L2505 |
| CACHE | this.playerCohortCache.set(seasonId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L2554 |
| CACHE | this.playerCohortCache.set(seasonId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L2557 |
| CACHE | this.teamMetricsMemoryCache.get(payloadKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3112 |
| CACHE | this.teamMetricsMemoryCache.set(payloadKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3131 |
| CACHE | this.teamFeedMemoryCache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3322 |
| CACHE | this.teamCache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3323 |
| CACHE | this.teamMetricsMemoryCache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3340 |
| CACHE | this.teamCache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3472 |
| CACHE | this.teamCache.get(ˋ${teamMetricsPersistKey(key)}:complete-v1ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3474 |
| CACHE | this.teamCache.get(teamMetricsPersistKey(key)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3478 |
| CACHE | this.teamCache.get(footballPlayerMetricsCacheKey(playerId, query)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3493 |
| CACHE | this.teamCache.get(ˋ${footballPlayerMetricsPersistKey(playerId, query)}:complete-v1ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3496 |
| CACHE | this.teamCache.get(footballPlayerMetricsPersistKey(playerId, query)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3500 |
| CACHE | this.teamCache.get(completeKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3521 |
| CACHE | this.teamCache.get(footballPlayerMetricsPersistKey(playerId, query)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3522 |
| CACHE | this.teamCache.set(footballPlayerCardValueKey(payload.player.playerId)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3529 |
| CACHE | this.teamCache.set(completeKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3535 |
| CACHE | this.teamCache.set(footballPlayerMetricsCacheKey(playerId, query)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3537 |
| CACHE | this.teamCache.set(footballPlayerMetricsPersistKey(playerId, query)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3543 |
| CACHE | this.teamFeedMemoryCache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3579 |
| CACHE | this.teamCache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3584 |
| CACHE | this.teamFeedMemoryCache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3586 |
| CACHE | this.teamFeedMemoryCache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3598 |
| CACHE | this.teamCache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3619 |
| CACHE | this.teamCache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3620 |
| CACHE | this.teamLandscapeCohortCache.get(seasonId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3792 |
| CACHE | this.teamLandscapeCohortCache.set(seasonId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-metrics.service.ts:L3835 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-public-venue.ts:L86 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-public-venue.ts:L96 |
| OBJECT_STORE | this.store.read(FOOTBALL_RESULTS_KEY) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-results-scraper.ts:L49 |
| OBJECT_STORE | store.read(FOOTBALL_SAVED_VENUES_KEY) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-saved-venues.ts:L61 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L251 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L267 |
| CACHE | this.cache.set(sourceCacheKey(ˋfootball:retained:standings:v1:${id}:${value.pagination.page}:${value.pagination.limit}ˋ)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L270 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L280 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L293 |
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
| services/football-service/src/services/football-home-warmup.service.ts | eaf9e2c2dfd0868f3ad471dd56e3e56b73e954ca1a1044dfdf52c4dbbffeb03f |
| services/football-service/src/cache/cache-registry.service.ts | 5023daa32895f98a851ab8f7b957e0953cedb99347cdac5e9f538d4f7680c64e |
| services/football-service/src/cache/football-schedule.keys.ts | 47b0a0aa30fe4df7367bc5c1f66d5c6bf3eaff3a0a40e61fa41f5bf47e3a79ec |
| services/football-service/src/config/env.config.ts | 97e27b6e58d38ebc38bf209c8594097ddfae70ffae252ba288dfcff2a6a78ba3 |
| services/football-service/src/config/redis.config.ts | 4e043a837350ab28104da39c0147972869d0df600dd085acb599ade91be5c24e |
| services/football-service/src/integrations/sdapi.client.ts | d7ef45f168559ab95245ede0c64a1ef6941ca0847ca8fcffde454f4da6357d31 |
| services/football-service/src/services/captured-football-result-rows.ts | 9de27f35f175b623af02ff34500d3b8ca3e1f922d09506ee2f8d415e265f4c69 |
| services/football-service/src/services/football-competition-priority.ts | c2292d7110f9263abc10fa63a41c2f830e754b69d0506177c64bb01fad5359ab |
| services/football-service/src/services/football-home-schedule.service.ts | 5d1b06c8b795376686eb8ea2dd891959550c701ad6ffba1c39a4ca7176073842 |
| services/football-service/src/services/football-leaderboard.service.ts | 8c1eb1e97e272e1de296ba6df7afa1734f0bacd4b3c09087142ad191abe54abe |
| services/football-service/src/services/football-match-venue.ts | dcf0e3d193c8eab912954f432715a793dcb30629440434b6e979a75612b8fa1d |
| services/football-service/src/services/football-metrics.service.ts | 3895f9c0ce75bb79b86607ce21795e99e8c682d4b312fc5a654ba44dafeb88c3 |
| services/football-service/src/services/football-player-card-value.ts | 46c8f01ae5a02784b5bff3f4eb2d5239f5d75231cd0213ab02bd53ec10f38bf6 |
| services/football-service/src/services/football-public-venue.ts | cd373995c62606e4764eea792fbdfe270991c529775ec81aebb4eaa34971210f |
| services/football-service/src/services/football-results-scraper.ts | 135c9ed4030b8954d641bd241d39f5d7e88f393168bd5c46f03da2e55c4e51b2 |
| services/football-service/src/services/football-saved-venues.ts | 6be35119c5371b2dd76d26c0ed1fb3a6069905b00629c615f1d0bcbbbfc9a34a |
| services/football-service/src/services/football-standings.service.ts | 1c9fb3972f5fd50e44f1a41ae497e68ce19711c2be3c44e89056e951ccb48942 |
| services/football-service/src/services/football-transfer-value.ts | 10903e099c0f98c79a4cf54150fc894e36a2c4e213dad0f416b5aa0d5be52858 |
| services/football-service/src/services/live-f24-event-store.service.ts | 4519256f652a9e22ee2fde93f4d767f76a0c096f681307051025bc625b09f08a |
| services/football-service/src/services/match-calendar.service.ts | 8ee7589c352feb3ef11370cc64c163ef16c935b2ba80e3530a46899858bee510 |
| services/football-service/src/utils/football-placeholder-team.ts | c953e9533fcb84daca991731be8dba26d84383150b05459946eab54adc852bb8 |
| services/football-service/src/utils/logger.ts | a81974224457cfb885e016a668c3e3260611dba6506284f4f23b21bcf5e001b2 |
| services/football-service/src/utils/optional-feed.ts | fdd999997952532f717f2252e683d410b6bd0c69d01589b265da7f3bd05b125d |
| services/football-service/src/utils/sdapi-contestant.ts | a7da17661b64925244ec4043315f9603582c6fa01d74c09027109f198cb0d8bf |
