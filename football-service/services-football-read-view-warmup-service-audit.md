# football-read-view-warmup.service.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "services-football-read-view-warmup-service"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: football-read-view-warmup-service
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/services/football-read-view-warmup.service.ts"
  - "services/football-service/src/cache/football-schedule.keys.ts"
  - "services/football-service/src/config/env.config.ts"
  - "services/football-service/src/config/redis.config.ts"
  - "services/football-service/src/integrations/sdapi.client.ts"
  - "services/football-service/src/services/football-cache-readiness.ts"
  - "services/football-service/src/services/football-competition-priority.ts"
  - "services/football-service/src/services/football-driver-card-metrics.ts"
  - "services/football-service/src/services/football-home-schedule.service.ts"
  - "services/football-service/src/services/football-match-venue.ts"
  - "services/football-service/src/services/football-metrics.service.ts"
  - "services/football-service/src/services/football-motm.ts"
  - "services/football-service/src/services/football-player-card-value.ts"
  - "services/football-service/src/services/football-standings-format.ts"
  - "services/football-service/src/services/football-standings.service.ts"
  - "services/football-service/src/services/football-team-default-calendar.ts"
  - "services/football-service/src/services/football-team-valuation.ts"
  - "services/football-service/src/services/live-match.service.ts"
  - "services/football-service/src/services/match-calendar.service.ts"
  - "services/football-service/src/services/team-sheet-stats.service.ts"
  - "services/football-service/src/utils/football-competition-name.ts"
  - "services/football-service/src/utils/football-placeholder-team.ts"
  - "services/football-service/src/utils/logger.ts"
  - "services/football-service/src/utils/sdapi-contestant.ts"
unattached_dependencies:
  - "services/football-service/src/integrations/sdapi.client.ts:L1 \u2192 ./sdapi-request-context \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L3 \u2192 ./sdapi-archive-index.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L8 \u2192 ../cache/compressed-json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L11 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-cache-readiness.ts:L1 \u2192 ./football-team-metrics-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-driver-card-metrics.ts:L1 \u2192 ./football-driver-pairs \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L1 \u2192 ../utils/optional-feed \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L3 \u2192 ./football-transfer-value \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L4 \u2192 ./football-results-scraper \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L5 \u2192 ./football-saved-venues \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L6 \u2192 ./football-public-venue \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L9 \u2192 ./captured-football-result-rows \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L11 \u2192 ../cache/cache-registry.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L29 \u2192 ./live-f24-event-store.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L30 \u2192 ./football-team-names \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L31 \u2192 ./opta-archive-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L32 \u2192 ./opta-schedule-fixture-map \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L33 \u2192 ./football-motm.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L38 \u2192 ./football-win-probability.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L43 \u2192 ./football-home-players-watch \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L50 \u2192 ./football-streaming-scrape.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L55 \u2192 ./opta-archive-gev.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L6 \u2192 ./football-picker-match-form \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L9 \u2192 ../utils/optional-feed \u2014 UNKNOWN (file not attached)"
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
  - "services/football-service/src/services/football-team-valuation.ts:L1 \u2192 ./football-team-valuation-store \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L2 \u2192 ../data/team-valuations/arsenal.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L3 \u2192 ../data/team-valuations/aston_villa.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L4 \u2192 ../data/team-valuations/afc_bournemouth.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L5 \u2192 ../data/team-valuations/brentford.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L6 \u2192 ../data/team-valuations/brighton_and_hove_albion.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L7 \u2192 ../data/team-valuations/chelsea.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L8 \u2192 ../data/team-valuations/crystal_palace.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L9 \u2192 ../data/team-valuations/everton.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L10 \u2192 ../data/team-valuations/fulham.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L11 \u2192 ../data/team-valuations/ipswich_town.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L12 \u2192 ../data/team-valuations/leicester_city.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L13 \u2192 ../data/team-valuations/liverpool.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L14 \u2192 ../data/team-valuations/manchester_city.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L15 \u2192 ../data/team-valuations/manchester_united.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L16 \u2192 ../data/team-valuations/newcastle_united.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L17 \u2192 ../data/team-valuations/nottingham_forest.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L18 \u2192 ../data/team-valuations/southampton.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L19 \u2192 ../data/team-valuations/tottenham_hotspur.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L20 \u2192 ../data/team-valuations/west_ham_united.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-valuation.ts:L21 \u2192 ../data/team-valuations/wolverhampton_wanderers.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L1 \u2192 ./football-archived-match-stats \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L3 \u2192 ../utils/optional-feed \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L6 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L8 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/live-match.service.ts:L9 \u2192 ../dtos/live-match.dto \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L2 \u2192 ./football-goalkeeper-match-stats \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L3 \u2192 ./football-archived-match-stats \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L5 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L6 \u2192 ../dtos/team-sheet-stats.dto \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L13 \u2192 ./opta-archive-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L14 \u2192 ../utils/football-opta-id \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L15 \u2192 ./football-driver-role \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L20 \u2192 ./gev-player-metrics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L22 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/team-sheet-stats.service.ts:L23 \u2192 ../utils/optional-feed \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--services-football-read-view-warmup-service-audit.txt](../evidence/football-service--services-football-read-view-warmup-service-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/services/football-read-view-warmup.service.ts | 68 | N | L11 \| function \| recentFootballStatsTargets; L33 \| function \| warmFootballReadViewsOnce; L55 \| function \| startFootballReadViewWarmup | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/football-schedule.keys.ts | 6 | N | L1 \| const \| FOOTBALL_HOME_ENVELOPE_VERSION; L3 \| function \| footballHomeRecoveryKey | 0/0/0/0/0/0 | N |
| services/football-service/src/config/env.config.ts | 130 | N | L129 \| const \| env | 0/0/0/0/0/0 | N |
| services/football-service/src/config/redis.config.ts | 44 | N | L8 \| const \| redisClient; L32 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/football-service/src/integrations/sdapi.client.ts | 1598 | Y | L13 \| class \| SdapiEntitlementError; L23 \| const \| MA21_LIVE_WIN_PROBABILITY_PATH; L25 \| function \| sdapiMa21Url; L29 \| function \| sdapiMa21FxUrl; L34 \| const \| TM1_TEAM_MATCHES_LOOKBACK_DAYS; L36 \| const \| TM1_H2H_LOOKBACK_DAYS; L37 \| const \| MATCH_CALENDAR_LOOKBACK_DAYS; L38 \| const \| MATCH_CALENDAR_LOOKAHEAD_DAYS; L42 \| function \| sdapiSoccerdataBase; L52 \| function \| sdapiInjuriesUrl; L65 \| function \| sdapiTeamMatchesUrl; L93 \| function \| sdapiMatchCalendarUrl; L106 \| function \| collectSdapiMatches; L112 \| const \| SDAPI_MATCHES_PAGE_SIZE; L113 \| const \| SDAPI_MATCHES_MAX_PAGES; L114 \| const \| SDAPI_UNFILTERED_MATCH_SCAN_MAX_PAGE; L117 \| function \| sdapiMatchesDateWindowUrl; L128 \| function \| sdapiMatchesPageUrl; L132 \| function \| sdapiMatchDay; L139 \| function \| sdapiMatchId; L144 \| function \| sdapiShiftUtcDay; L150 \| function \| sdapiMatchesInDateWindow; L166 \| const \| SDAPI_DATE_WINDOW_NEAR_DAYS; L168 \| function \| sdapiDateWindowMissedNearTerm; L228 \| function \| isSdapiRosterCacheKey; L233 \| function \| isSdapiPlayerCareerCacheKey; L267 \| function \| sdapiFinishedMatchCacheTtlSec; L278 \| function \| sdapiFeedCacheTtlSec; L285 \| function \| sdapiMatchesDateRange; L291 \| function \| sdapiDateRangesOverlap; L308 \| type \| SdapiFeedOutcome; L333 \| class \| SdapiClient; L1597 \| const \| sdapiClient | 2/0/0/10/0/0 | N |
| services/football-service/src/services/football-cache-readiness.ts | 11 | N | L2 \| function \| hydratedFootballTeam; L8 \| function \| populatedFootballStandings | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-competition-priority.ts | 246 | N | L12 \| const \| FOOTBALL_EPL_PRIORITY; L13 \| const \| FOOTBALL_UCL_PRIORITY; L14 \| const \| FOOTBALL_EUROPA_PRIORITY; L15 \| const \| FOOTBALL_CHAMPIONSHIP_PRIORITY; L16 \| const \| FOOTBALL_DEFAULT_PRIORITY; L74 \| type \| FootballCompetitionInput; L96 \| function \| parsePriorityCompetitionIds; L123 \| function \| getFootballCompetitionPriority; L153 \| function \| isPremierLeagueCompetition; L158 \| function \| footballF24CompetitionLabel; L167 \| function \| isFootballPriorityCompetition; L176 \| function \| sameFootballCompetition; L202 \| type \| RankableFootballMatch; L218 \| function \| orderFootballMatchesByLivePriority | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-driver-card-metrics.ts | 50 | N | L3 \| const \| DRIVER_METRIC_RANGES; L8 \| function \| driverMetricRanges; L16 \| function \| simulatedDriverMetric; L26 \| function \| footballDriverCardMetrics | 1/0/0/1/0/0 | N |
| services/football-service/src/services/football-home-schedule.service.ts | 1207 | Y | L57 \| type \| FootballHomeSchedule; L71 \| type \| FootballScheduleMode; L73 \| type \| FootballHomeScheduleOptions; L77 \| type \| FootballCalendarReader; L85 \| type \| LiveF24ScheduleOverlay; L89 \| type \| LiveScoreReader; L94 \| function \| hasFootballScore; L101 \| function \| hydrateLiveFootballScores; L152 \| function \| footballMatchKickoffMs; L163 \| function \| footballScheduleRowIsLiveNow; L196 \| function \| footballScheduleDay; L213 \| function \| retainFootballDriverFees; L223 \| const \| DEFAULT_FOOTBALL_SCHEDULE_DAYS; L224 \| const \| MAX_FOOTBALL_SCHEDULE_DAYS; L225 \| const \| LIVE_SCORE_FETCH_CONCURRENCY; L234 \| type \| HomeScheduleCache; L239 \| function \| footballHomeEnvelopeKey; L251 \| function \| footballHomeLastGoodKey; L259 \| function \| homeScheduleHasMatches; L268 \| function \| homeScheduleLooksCurrent; L295 \| const \| FOOTBALL_LEAGUE_LOOKBACK_DAYS; L297 \| function \| footballLeagueScheduleAnchor; L301 \| function \| homeEnvelopeTtlSeconds; L313 \| function \| uniqueScheduleMatches; L329 \| function \| isValidScheduleDate; L335 \| function \| parseScheduleDays; L343 \| function \| parseScheduleMode; L421 \| class \| FootballHomeScheduleService; L1177 \| const \| footballHomeScheduleService | 0/0/0/8/0/0 | N |
| services/football-service/src/services/football-match-venue.ts | 44 | N | L3 \| function \| footballMatchVenue; L14 \| class \| FootballMatchVenueReader | 2/0/0/1/0/0 | N |
| services/football-service/src/services/football-metrics.service.ts | 4113 | Y | L260 \| type \| FootballPlayerMetricsQuery; L276 \| type \| FootballTeamMetricsQuery; L312 \| function \| awaitExistingPlayerFeed; L343 \| function \| completePlayerSnapshot; L357 \| function \| footballPlayerDataCoverageTier; L385 \| function \| preservePlayerMetricsSections; L454 \| function \| playerMetricsHasMatchFeeds; L488 \| function \| preserveTeamSpatialSections; L516 \| function \| footballPlayerMetricsCacheKey; L525 \| function \| footballPlayerMetricsPersistKey; L538 \| function \| footballTeamMetricsRetainedKey; L712 \| class \| FootballMetricsService; L3990 \| const \| footballMetricsService | 1/0/2/23/0/0 | N |
| services/football-service/src/services/football-motm.ts | 479 | Y | L2 \| type \| FootballManOfTheMatch; L105 \| function \| calculateFootballPlayerRating; L140 \| function \| normalizeFootballRating; L148 \| function \| formatFootballRating; L467 \| function \| pickFootballManOfTheMatch | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-player-card-value.ts | 31 | N | L12 \| type \| FootballPlayerCardValueFacts; L16 \| const \| footballPlayerCardValueKey; L18 \| function \| footballPlayerCardValueFacts | 1/0/0/0/0/0 | N |
| services/football-service/src/services/football-standings-format.ts | 188 | N | L1 \| type \| FootballStandingRow; L66 \| function \| collectStandingsDivisions; L107 \| function \| formatFootballStandings; L112 \| function \| formatFootballStandingsByType; L144 \| function \| footballStandingsHasRenderableData; L149 \| function \| standingsFromScheduleMatches | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-standings.service.ts | 430 | Y | L26 \| type \| FootballStandingsLeague; L34 \| type \| FootballStandingsScreen; L57 \| function \| footballStandingsCacheKey; L66 \| function \| footballStandingsLeaguesCacheKey; L95 \| class \| FootballStandingsService; L424 \| const \| footballStandingsService | 0/0/0/3/0/0 | N |
| services/football-service/src/services/football-team-default-calendar.ts | 46 | N | L1 \| type \| ScheduleCalendarMatch; L21 \| function \| pickDefaultTeamCalendar | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-team-valuation.ts | 56 | N | L36 \| function \| footballTeamValuation; L50 \| function \| attachFootballTeamValuation | 0/0/0/2/0/0 | N |
| services/football-service/src/services/live-match.service.ts | 789 | Y | L24 \| class \| LiveMatchService; L787 \| const \| liveMatchService | 49/0/0/0/0/0 | N |
| services/football-service/src/services/match-calendar.service.ts | 659 | Y | L33 \| type \| MatchSummaryItem; L119 \| type \| FootballCalendarResult; L127 \| const \| FOOTBALL_CALENDAR_LOOKBACK_DAYS; L128 \| const \| FOOTBALL_CALENDAR_FORWARD_DAYS; L138 \| type \| CalendarMatchFetcher; L143 \| type \| CalendarRedis; L161 \| function \| calendarSlateMissedNearTerm; L174 \| function \| footballCalendarWindow; L185 \| function \| footballRawCalendarKey; L196 \| function \| parseCalendarMatchList; L236 \| function \| optaMatchIsInPlay; L247 \| function \| formatMatchSummary; L391 \| class \| MatchCalendarService; L658 \| const \| matchCalendarService | 2/0/0/2/0/0 | N |
| services/football-service/src/services/team-sheet-stats.service.ts | 669 | Y | L98 \| function \| statsToMap; L113 \| function \| pickStat; L193 \| function \| buildSections; L482 \| function \| applyPlayerExpectedGoals; L523 \| function \| estimatePlayerExpectedGoals; L544 \| class \| MatchStatsUnavailableError; L546 \| function \| teamSheetFromMatchStats; L603 \| function \| matchStatsFeedId; L608 \| class \| TeamSheetStatsService; L668 \| const \| teamSheetStatsService | 17/0/0/0/0/0 | N |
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
- services/football-service/src/utils/football-competition-name.ts:L25 LA_LIGA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/football-placeholder-team.ts:L1 PLACEHOLDER_NAMES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 66 | setInterval | () => void tick() | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["football-read-view-warmup.service.ts"]
 class M0 {
  +warmFootballReadViewsOnce()
  +recentFootballStatsTargets()
  +startFootballReadViewWarmup()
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
 class M4["sdapi.client.ts"]
 class M4 {
  <<Outlier>>
  <<Untyped>>
  +sdapiTeamMatchesUrl()
  +sdapiDateWindowMissedNearTerm()
  +sdapiInjuriesUrl()
  +sdapiMatchCalendarUrl()
 }
 class M5["football-cache-readiness.ts"]
 class M5 {
  +hydratedFootballTeam()
  +populatedFootballStandings()
 }
 class M6["football-competition-priority.ts"]
 class M6 {
  +getFootballCompetitionPriority()
  +orderFootballMatchesByLivePriority()
  +sameFootballCompetition()
  +parsePriorityCompetitionIds()
 }
 class M7["football-driver-card-metrics.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
  +footballDriverCardMetrics()
  +driverMetricRanges()
  +simulatedDriverMetric()
  +numeric()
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
 class M9["football-match-venue.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +footballMatchVenue()
 }
 class M10["football-metrics.service.ts"]
 class M10 {
  <<Outlier>>
  <<Untyped>>
  +preservePlayerMetricsSections() FAT_68_LOC
  +collectContestants()
  +collectContestantIds()
  +footballPlayerDataCoverageTier()
 }
 class M11["football-motm.ts"]
 class M11 {
  <<Outlier>>
  +collectFromPlayer() FAT_101_LOC
  +collectFromGoalEvents()
  +calculateFootballPlayerRating()
  +foldPlayersByIdentity()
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
 class M13["football-standings-format.ts"]
 class M13 {
  +collectStandingsDivisions()
  +standingsFromScheduleMatches()
  +formatFootballStandingsByType()
  +parseRanking()
 }
 class M14["football-standings.service.ts"]
 class M14 {
  <<Outlier>>
  <<Untyped>>
  +leaguesFromMatches() FAT_63_LOC
  +nearestDistance()
  +emptyScreen()
  +toGroups()
 }
 class M15["football-team-default-calendar.ts"]
 class M15 {
  +pickDefaultTeamCalendar()
 }
 class M16["football-team-valuation.ts"]
 class M16 {
  <<Outlier>>
  <<Untyped>>
  +footballTeamValuation()
  +makeIndex()
  +attachFootballTeamValuation()
  +key()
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
 class M19["team-sheet-stats.service.ts"]
 class M19 {
  <<Outlier>>
  <<Untyped>>
  +playersFrom() FAT_169_LOC
  +derivedValue() FAT_66_LOC
  +teamSheetFromMatchStats()
  +scorersFrom()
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
 M0 ..> M3 : import L1
 M0 ..> M18 : import L2
 M0 ..> M6 : import L3
 M0 ..> M14 : import L4
 M0 ..> M10 : import L5
 M0 ..> M19 : import L6
 M0 ..> M17 : import L7
 M0 ..> M22 : import L8
 M3 ..> M2 : import L3
 M3 ..> M22 : import L4
 M4 ..> M2 : import L6
 M4 ..> M3 : import L7
 M4 ..> M22 : import L9
 M4 ..> M23 : import L10
 M8 ..> M12 : import L2
 M8 ..> M9 : import L7
 M8 ..> M1 : import L10
 M8 ..> M2 : import L12
 M8 ..> M3 : import L13
 M8 ..> M4 : import L14
 M8 ..> M23 : import L15
 M8 ..> M21 : import L16
 M8 ..> M22 : import L17
 M8 ..> M18 : import L18
 M8 ..> M6 : import L24
 M9 ..> M18 : import L1
 M10 ..> M7 : import L1
 M10 ..> M16 : import L2
 M10 ..> M12 : import L3
 M10 ..> M15 : import L4
 M10 ..> M5 : import L7
 M10 ..> M4 : import L10
 M10 ..> M22 : import L11
 M10 ..> M6 : import L32
 M10 ..> M8 : import L46
 M10 ..> M2 : import L95
 M10 ..> M3 : import L96
 M10 ..> M23 : import L108
 M14 ..> M5 : import L2
 M14 ..> M2 : import L3
 M14 ..> M3 : import L4
 M14 ..> M4 : import L5
 M14 ..> M20 : import L6
 M14 ..> M6 : import L7
 M14 ..> M8 : import L11
 M14 ..> M13 : import L18
 M14 ..> M18 : import L24
 M17 ..> M19 : import L2
 M17 ..> M3 : import L4
 M17 ..> M22 : import L5
 M17 ..> M4 : import L7
 M18 ..> M9 : import L1
 M18 ..> M1 : import L3
 M18 ..> M2 : import L4
 M18 ..> M4 : import L5
 M18 ..> M3 : import L8
 M18 ..> M20 : import L9
 M18 ..> M21 : import L10
 M18 ..> M22 : import L15
 M18 ..> M6 : import L16
 M18 ..> M23 : import L22
 M18 ..> M11 : import L31
 M19 ..> M23 : import L1
 M19 ..> M3 : import L4
 M19 ..> M4 : import L21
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
 Logic["Inspected orchestration - A031"]:::outlier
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
 Module["football-read-view-warmup.service.ts"]:::outlier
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
| A031-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L1 | sdapi.client.ts | 1598 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A031-02 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/sdapi.client.ts:L133 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=10 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A031-03 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L345 | forbiddenFeeds, tokenRequests, tokenRetryAfter, feedRequests | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A031-04 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-driver-card-metrics.ts:L26 | source type boundary | EXPLICIT_ANY=1; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A031-05 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-home-schedule.service.ts:L1 | football-home-schedule.service.ts | 1207 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A031-06 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-home-schedule.service.ts:L219 | source type boundary | NON_NULL_ASSERT=8 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A031-07 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-home-schedule.service.ts:L422 | inFlight, fixtureCatalogWrites, fixtureCatalogReads, responseEnrichments, cachedRefreshes, cachedRefreshedAt, pendingResultAwards, pendingResultAwardWorkers, recentResultAwardAttempts, watchRefreshAt | 10 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A031-08 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-match-venue.ts:L5 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A031-09 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-match-venue.ts:L15 | entries, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A031-10 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-metrics.service.ts:L1 | football-metrics.service.ts | 4113 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A031-11 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-metrics.service.ts:L1172 | source type boundary | EXPLICIT_ANY=1; DOUBLE_CAST=2; NON_NULL_ASSERT=23 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A031-12 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-metrics.service.ts:L713 | playerCohortCache, teamLandscapeCohortCache, leagueCatalogSnapshots, pickerOrderRequests, pickerOrderRetryAfter, positionEnrichment, inFlightLeaguePlayers, inFlightPlayerMetrics, inFlightTeamMetrics, inFlightTeamFeeds, teamFeedMemoryCache, teamMetricsMemoryCache, playerMetricsMemoryCache, playerCardValuesMemory, cardValueSources, playerRevalidationAfter, playerEventRequests, playerEventMemory, currentClubs | 19 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A031-13 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-motm.ts:L1 | football-motm.ts | 479 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A031-14 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-card-value.ts:L3 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A031-15 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-standings.service.ts:L1 | football-standings.service.ts | 430 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A031-16 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-standings.service.ts:L150 | source type boundary | NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A031-17 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-standings.service.ts:L96 | #retainedRefresh, #retainedRefreshAt | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A031-18 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-team-valuation.ts:L44 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A031-19 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/live-match.service.ts:L1 | live-match.service.ts | 789 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A031-20 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/live-match.service.ts:L42 | source type boundary | EXPLICIT_ANY=49 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A031-21 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L1 | match-calendar.service.ts | 659 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A031-22 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/match-calendar.service.ts:L212 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A031-23 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L392 | inFlight | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A031-24 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/team-sheet-stats.service.ts:L1 | team-sheet-stats.service.ts | 669 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A031-25 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/team-sheet-stats.service.ts:L196 | source type boundary | EXPLICIT_ANY=17 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A031-26 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/team-sheet-stats.service.ts:L609 | pending | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A031-27 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/football-placeholder-team.ts:L30 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A031-28 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/sdapi-contestant.ts:L67 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A031-01, A031-02, A031-03, A031-04, A031-05, A031-06, A031-07, A031-08, A031-09, A031-10, A031-11, A031-12, A031-13, A031-14, A031-15, A031-16, A031-17, A031-18, A031-19, A031-20, A031-21, A031-22, A031-23, A031-24, A031-25, A031-26, A031-27, A031-28. State maps to A031-03, A031-07, A031-09, A031-12, A031-17, A031-23, A031-26.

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
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L251 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L267 |
| CACHE | this.cache.set(sourceCacheKey(ˋfootball:retained:standings:v1:${id}:${value.pagination.page}:${value.pagination.limit}ˋ)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L270 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L280 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L293 |
| OBJECT_STORE | footballTeamValuationStore.get() | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-team-valuation.ts:L50 |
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
| services/football-service/src/services/football-read-view-warmup.service.ts | 8be8fdde9f7be0764d66aa9fcf8f18af40cdca554ebb885128bcd45543cd722a |
| services/football-service/src/cache/football-schedule.keys.ts | 47b0a0aa30fe4df7367bc5c1f66d5c6bf3eaff3a0a40e61fa41f5bf47e3a79ec |
| services/football-service/src/config/env.config.ts | 97e27b6e58d38ebc38bf209c8594097ddfae70ffae252ba288dfcff2a6a78ba3 |
| services/football-service/src/config/redis.config.ts | 4e043a837350ab28104da39c0147972869d0df600dd085acb599ade91be5c24e |
| services/football-service/src/integrations/sdapi.client.ts | d7ef45f168559ab95245ede0c64a1ef6941ca0847ca8fcffde454f4da6357d31 |
| services/football-service/src/services/football-cache-readiness.ts | 8296e508511211f0aaf7635a34e09330f259c3f412747ef4486959d075ec548c |
| services/football-service/src/services/football-competition-priority.ts | c2292d7110f9263abc10fa63a41c2f830e754b69d0506177c64bb01fad5359ab |
| services/football-service/src/services/football-driver-card-metrics.ts | 2da7e808349d47dca6b7350acb50b0bc98b440b72e134f1a237209d2b25858e7 |
| services/football-service/src/services/football-home-schedule.service.ts | 5d1b06c8b795376686eb8ea2dd891959550c701ad6ffba1c39a4ca7176073842 |
| services/football-service/src/services/football-match-venue.ts | dcf0e3d193c8eab912954f432715a793dcb30629440434b6e979a75612b8fa1d |
| services/football-service/src/services/football-metrics.service.ts | 3895f9c0ce75bb79b86607ce21795e99e8c682d4b312fc5a654ba44dafeb88c3 |
| services/football-service/src/services/football-motm.ts | cb1814c7b8f9c1140c456703446686fffd5383f4f36755865b30371f3a24021e |
| services/football-service/src/services/football-player-card-value.ts | 46c8f01ae5a02784b5bff3f4eb2d5239f5d75231cd0213ab02bd53ec10f38bf6 |
| services/football-service/src/services/football-standings-format.ts | ce6dc3cd01ea7b8b1ca443a233b5dec41183000933a6a42d28a109e454c286c6 |
| services/football-service/src/services/football-standings.service.ts | 1c9fb3972f5fd50e44f1a41ae497e68ce19711c2be3c44e89056e951ccb48942 |
| services/football-service/src/services/football-team-default-calendar.ts | 3fdbf7600f9608aec4c426847e4ced702082e0946eca78861b0653e8d0cad815 |
| services/football-service/src/services/football-team-valuation.ts | 16e34e88ed2239ea1b72fd68849385ead66758d1f78c3b866399275f25cac587 |
| services/football-service/src/services/live-match.service.ts | 849879fa7ce00b44f1d57d65eea9c1f90fa539184093033187759af43d0a4857 |
| services/football-service/src/services/match-calendar.service.ts | 8ee7589c352feb3ef11370cc64c163ef16c935b2ba80e3530a46899858bee510 |
| services/football-service/src/services/team-sheet-stats.service.ts | b8649fc4efe80e0510f21f4a33496e5d8831c5c6e85cb6809c47b35e59924c66 |
| services/football-service/src/utils/football-competition-name.ts | f34cff2dc12d339525760ce352287fb2ab8293679be1fefd10edda502b10594f |
| services/football-service/src/utils/football-placeholder-team.ts | c953e9533fcb84daca991731be8dba26d84383150b05459946eab54adc852bb8 |
| services/football-service/src/utils/logger.ts | a81974224457cfb885e016a668c3e3260611dba6506284f4f23b21bcf5e001b2 |
| services/football-service/src/utils/sdapi-contestant.ts | a7da17661b64925244ec4043315f9603582c6fa01d74c09027109f198cb0d8bf |
