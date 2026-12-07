# football-metrics.service.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "services-football-metrics-service"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: player-team-metrics
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/services/football-metrics.service.ts"
  - "services/football-service/src/cache/compressed-json.ts"
  - "services/football-service/src/integrations/sdapi.client.ts"
  - "services/football-service/src/services/football-app-players.service.ts"
  - "services/football-service/src/services/football-cache-readiness.ts"
  - "services/football-service/src/services/football-competition-priority.ts"
  - "services/football-service/src/services/football-driver-card-metrics.ts"
  - "services/football-service/src/services/football-home-schedule.service.ts"
  - "services/football-service/src/services/football-picker-match-form.ts"
  - "services/football-service/src/services/football-player-arena-metrics.ts"
  - "services/football-service/src/services/football-player-card-value.ts"
  - "services/football-service/src/services/football-player-group-metrics.ts"
  - "services/football-service/src/services/football-player-list-format.ts"
  - "services/football-service/src/services/football-player-match-aggregation.ts"
  - "services/football-service/src/services/football-player-metrics-format.ts"
  - "services/football-service/src/services/football-player-relevance.ts"
  - "services/football-service/src/services/football-position-group.ts"
  - "services/football-service/src/services/football-season-metrics-format.ts"
  - "services/football-service/src/services/football-team-default-calendar.ts"
  - "services/football-service/src/services/football-team-metrics-format.ts"
  - "services/football-service/src/services/football-team-valuation.ts"
  - "services/football-service/src/utils/football-opta-id.ts"
  - "services/football-service/src/utils/logger.ts"
  - "services/football-service/src/utils/optional-feed.ts"
unattached_dependencies:
  - "services/football-service/src/services/football-metrics.service.ts:L79 \u2192 ./football-player-enrichment.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L80 \u2192 ./football-player-enrichment.repository \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L84 \u2192 ./football-player-identity \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L95 \u2192 ../config/env.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L96 \u2192 ../config/redis.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L97 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L103 \u2192 ./football-match-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L104 \u2192 ./football-player-form \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L105 \u2192 ./football-match-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L106 \u2192 ./football-archive-match-events \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L107 \u2192 ./sdapi-opta-fixture.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L108 \u2192 ../utils/sdapi-contestant \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L1 \u2192 ./sdapi-request-context \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L3 \u2192 ./sdapi-archive-index.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L6 \u2192 ../config/env.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L7 \u2192 ../config/redis.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L10 \u2192 ../utils/sdapi-contestant \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L11 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-app-players.service.ts:L2 \u2192 ../config/env.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-app-players.service.ts:L3 \u2192 ../config/redis.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-app-players.service.ts:L6 \u2192 ../utils/pre-match-squad \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-driver-card-metrics.ts:L1 \u2192 ./football-driver-pairs \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L3 \u2192 ./football-transfer-value \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L4 \u2192 ./football-results-scraper \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L5 \u2192 ./football-saved-venues \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L6 \u2192 ./football-public-venue \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L7 \u2192 ./football-match-venue \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L9 \u2192 ./captured-football-result-rows \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L10 \u2192 ../cache/football-schedule.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L11 \u2192 ../cache/cache-registry.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L12 \u2192 ../config/env.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L13 \u2192 ../config/redis.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L15 \u2192 ../utils/sdapi-contestant \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L16 \u2192 ../utils/football-placeholder-team \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L18 \u2192 ./match-calendar.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L29 \u2192 ./live-f24-event-store.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L30 \u2192 ./football-team-names \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L31 \u2192 ./opta-archive-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L32 \u2192 ./opta-schedule-fixture-map \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L33 \u2192 ./football-motm.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L38 \u2192 ./football-win-probability.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L43 \u2192 ./football-home-players-watch \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L50 \u2192 ./football-streaming-scrape.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L55 \u2192 ./opta-archive-gev.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-picker-match-form.ts:L1 \u2192 ./football-player-form \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L1 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L2 \u2192 ../utils/football-competition-name \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L9 \u2192 ../utils/sdapi-contestant \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L10 \u2192 ./football-match-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L11 \u2192 ./football-player-form \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L12 \u2192 ./football-player-identity \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L13 \u2192 ./sdapi-opta-fixture.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L15 \u2192 ./football-archive-match-events \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-metrics-format.ts:L7 \u2192 ./football-match-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-metrics-format.ts:L8 \u2192 ../utils/football-competition-name \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-relevance.ts:L1 \u2192 ./football-player-form \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L1 \u2192 ./football-xpoints \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L2 \u2192 ./football-standings-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L14 \u2192 ../utils/pre-match-squad \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L20 \u2192 ./football-match-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L22 \u2192 ./football-transfer-value \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L26 \u2192 ../utils/sdapi-contestant \u2014 UNKNOWN (file not attached)"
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
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--services-football-metrics-service-audit.txt](../evidence/football-service--services-football-metrics-service-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/services/football-metrics.service.ts | 4113 | Y | L260 \| type \| FootballPlayerMetricsQuery; L276 \| type \| FootballTeamMetricsQuery; L312 \| function \| awaitExistingPlayerFeed; L343 \| function \| completePlayerSnapshot; L357 \| function \| footballPlayerDataCoverageTier; L385 \| function \| preservePlayerMetricsSections; L454 \| function \| playerMetricsHasMatchFeeds; L488 \| function \| preserveTeamSpatialSections; L516 \| function \| footballPlayerMetricsCacheKey; L525 \| function \| footballPlayerMetricsPersistKey; L538 \| function \| footballTeamMetricsRetainedKey; L712 \| class \| FootballMetricsService; L3990 \| const \| footballMetricsService | 1/0/2/23/0/0 | N |
| services/football-service/src/cache/compressed-json.ts | 45 | N | L14 \| const \| CACHE_COMPRESS_MIN_BYTES; L17 \| const \| CACHE_MAX_ENCODED_BYTES; L24 \| function \| encodeCacheJson; L38 \| function \| decodeCacheJson | 0/0/0/0/0/0 | N |
| services/football-service/src/integrations/sdapi.client.ts | 1598 | Y | L13 \| class \| SdapiEntitlementError; L23 \| const \| MA21_LIVE_WIN_PROBABILITY_PATH; L25 \| function \| sdapiMa21Url; L29 \| function \| sdapiMa21FxUrl; L34 \| const \| TM1_TEAM_MATCHES_LOOKBACK_DAYS; L36 \| const \| TM1_H2H_LOOKBACK_DAYS; L37 \| const \| MATCH_CALENDAR_LOOKBACK_DAYS; L38 \| const \| MATCH_CALENDAR_LOOKAHEAD_DAYS; L42 \| function \| sdapiSoccerdataBase; L52 \| function \| sdapiInjuriesUrl; L65 \| function \| sdapiTeamMatchesUrl; L93 \| function \| sdapiMatchCalendarUrl; L106 \| function \| collectSdapiMatches; L112 \| const \| SDAPI_MATCHES_PAGE_SIZE; L113 \| const \| SDAPI_MATCHES_MAX_PAGES; L114 \| const \| SDAPI_UNFILTERED_MATCH_SCAN_MAX_PAGE; L117 \| function \| sdapiMatchesDateWindowUrl; L128 \| function \| sdapiMatchesPageUrl; L132 \| function \| sdapiMatchDay; L139 \| function \| sdapiMatchId; L144 \| function \| sdapiShiftUtcDay; L150 \| function \| sdapiMatchesInDateWindow; L166 \| const \| SDAPI_DATE_WINDOW_NEAR_DAYS; L168 \| function \| sdapiDateWindowMissedNearTerm; L228 \| function \| isSdapiRosterCacheKey; L233 \| function \| isSdapiPlayerCareerCacheKey; L267 \| function \| sdapiFinishedMatchCacheTtlSec; L278 \| function \| sdapiFeedCacheTtlSec; L285 \| function \| sdapiMatchesDateRange; L291 \| function \| sdapiDateRangesOverlap; L308 \| type \| SdapiFeedOutcome; L333 \| class \| SdapiClient; L1597 \| const \| sdapiClient | 2/0/0/10/0/0 | N |
| services/football-service/src/services/football-app-players.service.ts | 506 | Y | L33 \| type \| FootballAppPlayer; L55 \| type \| FootballAppManager; L83 \| function \| homeTeamsFromSchedule; L186 \| function \| parseSquadPersons; L224 \| function \| parseSquadPersonIdentities; L268 \| function \| parseLoanedOutPlayers; L291 \| function \| parseSquadManagers; L333 \| class \| FootballAppPlayersService; L505 \| const \| footballAppPlayersService | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-cache-readiness.ts | 11 | N | L2 \| function \| hydratedFootballTeam; L8 \| function \| populatedFootballStandings | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-competition-priority.ts | 246 | N | L12 \| const \| FOOTBALL_EPL_PRIORITY; L13 \| const \| FOOTBALL_UCL_PRIORITY; L14 \| const \| FOOTBALL_EUROPA_PRIORITY; L15 \| const \| FOOTBALL_CHAMPIONSHIP_PRIORITY; L16 \| const \| FOOTBALL_DEFAULT_PRIORITY; L74 \| type \| FootballCompetitionInput; L96 \| function \| parsePriorityCompetitionIds; L123 \| function \| getFootballCompetitionPriority; L153 \| function \| isPremierLeagueCompetition; L158 \| function \| footballF24CompetitionLabel; L167 \| function \| isFootballPriorityCompetition; L176 \| function \| sameFootballCompetition; L202 \| type \| RankableFootballMatch; L218 \| function \| orderFootballMatchesByLivePriority | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-driver-card-metrics.ts | 50 | N | L3 \| const \| DRIVER_METRIC_RANGES; L8 \| function \| driverMetricRanges; L16 \| function \| simulatedDriverMetric; L26 \| function \| footballDriverCardMetrics | 1/0/0/1/0/0 | N |
| services/football-service/src/services/football-home-schedule.service.ts | 1207 | Y | L57 \| type \| FootballHomeSchedule; L71 \| type \| FootballScheduleMode; L73 \| type \| FootballHomeScheduleOptions; L77 \| type \| FootballCalendarReader; L85 \| type \| LiveF24ScheduleOverlay; L89 \| type \| LiveScoreReader; L94 \| function \| hasFootballScore; L101 \| function \| hydrateLiveFootballScores; L152 \| function \| footballMatchKickoffMs; L163 \| function \| footballScheduleRowIsLiveNow; L196 \| function \| footballScheduleDay; L213 \| function \| retainFootballDriverFees; L223 \| const \| DEFAULT_FOOTBALL_SCHEDULE_DAYS; L224 \| const \| MAX_FOOTBALL_SCHEDULE_DAYS; L225 \| const \| LIVE_SCORE_FETCH_CONCURRENCY; L234 \| type \| HomeScheduleCache; L239 \| function \| footballHomeEnvelopeKey; L251 \| function \| footballHomeLastGoodKey; L259 \| function \| homeScheduleHasMatches; L268 \| function \| homeScheduleLooksCurrent; L295 \| const \| FOOTBALL_LEAGUE_LOOKBACK_DAYS; L297 \| function \| footballLeagueScheduleAnchor; L301 \| function \| homeEnvelopeTtlSeconds; L313 \| function \| uniqueScheduleMatches; L329 \| function \| isValidScheduleDate; L335 \| function \| parseScheduleDays; L343 \| function \| parseScheduleMode; L421 \| class \| FootballHomeScheduleService; L1177 \| const \| footballHomeScheduleService | 0/0/0/8/0/0 | N |
| services/football-service/src/services/football-picker-match-form.ts | 26 | N | L3 \| type \| PickerFormFixture; L5 \| function \| loadPickerMatchForm | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-player-arena-metrics.ts | 1155 | Y | L4 \| const \| ARENA_PLAYER_MODEL_VERSION; L5 \| const \| ARENA_PLAYER_MINIMUM_MINUTES; L17 \| type \| ArenaLandscapePoint; L28 \| type \| ArenaThreatRow; L40 \| type \| ArenaDnaScores; L47 \| type \| LastFiveMatchInput; L67 \| type \| LastFivePitchPoint; L73 \| type \| FootballPlayerArenaMetrics; L204 \| function \| conversion; L214 \| function \| percentRank; L224 \| function \| primaryZoneFromPoints; L369 \| function \| progressiveActions90; L378 \| function \| threat90; L398 \| function \| threatSplit; L468 \| function \| scoreLastFiveDna; L638 \| function \| buildClubThreatRanking; L688 \| function \| buildClubLandscape; L829 \| type \| FootballCountingStats; L844 \| function \| countingStatsToSeasonMetrics; L990 \| function \| resolveArenaPlayerSource; L1008 \| function \| calculateFootballPlayerArenaMetrics; L1144 \| function \| applyArenaGroupOverrides | 0/0/0/5/0/0 | N |
| services/football-service/src/services/football-player-card-value.ts | 31 | N | L12 \| type \| FootballPlayerCardValueFacts; L16 \| const \| footballPlayerCardValueKey; L18 \| function \| footballPlayerCardValueFacts | 1/0/0/0/0/0 | N |
| services/football-service/src/services/football-player-group-metrics.ts | 1116 | Y | L28 \| type \| ArenaMetricStatus; L29 \| type \| ArenaMetricUnit; L30 \| type \| ArenaMetricPeriod; L32 \| type \| ArenaGroupMetric; L43 \| type \| ArenaGroupDnaDimension; L54 \| type \| ArenaGroupDna; L64 \| type \| ArenaGroupProfile; L71 \| type \| ArenaGroupRankingRow; L80 \| type \| ArenaGroupRanking; L94 \| type \| ArenaGroupLandscape; L116 \| type \| ArenaGroupVerdictClaim; L123 \| type \| ArenaGroupVerdict; L131 \| type \| ArenaGroupStrategy; L136 \| type \| ArenaGroupMetrics; L157 \| const \| ARENA_GROUP_MIN_COHORT; L159 \| const \| ARENA_GROUP_MIN_SAMPLE_MINUTES; L195 \| const \| ARENA_METRIC_CATALOGUE; L455 \| function \| evaluateArenaMetric; L489 \| const \| ARENA_GROUP_DNA; L530 \| const \| ARENA_GROUP_PROFILE; L678 \| function \| buildArenaGroupDna; L702 \| function \| buildArenaGroupProfile; L722 \| function \| buildArenaGroupKpis; L729 \| function \| buildArenaGroupRanking; L783 \| function \| buildArenaGroupLandscape; L869 \| function \| buildArenaGroupStrategy; L907 \| function \| buildArenaGroupVerdict; L942 \| type \| LastFiveGroupMatch; L971 \| function \| seasonMetricsFromMatches; L1043 \| function \| reportedStatNames; L1051 \| function \| withReportedZeros; L1077 \| function \| buildArenaGroupMetrics; L1115 \| named-export \| ARENA_POSITION_GROUP_LABELS | 0/0/0/18/0/0 | N |
| services/football-service/src/services/football-player-list-format.ts | 223 | N | L3 \| type \| FootballLeaguePlayer; L48 \| function \| usableFootballPosition; L53 \| function \| footballLeaguePlayersNeedPositions; L80 \| function \| parseFootballLeaguePlayers; L154 \| function \| mergeFootballLeaguePlayers; L175 \| function \| leaguePlayersFromSeasonStats; L196 \| function \| leaguePlayersFromAppRoster | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-player-match-aggregation.ts | 1092 | Y | L19 \| type \| PlayerMatchRef; L32 \| type \| PlayerMatchScope; L38 \| type \| PlayerRecentMatch; L75 \| type \| PlayerPitchPoint; L94 \| type \| PlayerMatchFeed; L227 \| function \| mergeTeamMatchPayloads; L242 \| function \| completedPlayerMatchRefs; L299 \| type \| PlayerRecordTally; L307 \| type \| PlayerClubRecord; L332 \| function \| buildPlayerClubRecord; L349 \| type \| MatchPlayerAppearance; L371 \| function \| matchPlayerAppearances; L392 \| function \| lineupPlayerIdentities; L420 \| function \| playerMatchDescriptor; L437 \| function \| hasMatchEventPayload; L567 \| type \| FootballPitchVisualisations; L622 \| function \| collectPitchPointsFromEvents; L705 \| type \| PlayerPassingNetworkNode; L720 \| type \| PlayerPassingCombination; L728 \| type \| PlayerPassingNetwork; L743 \| const \| PASSING_NETWORK_MIN_COMBINATIONS; L773 \| function \| buildPlayerPassingNetwork; L957 \| function \| collectPassingCombinationsFromFeeds; L968 \| function \| aggregatePlayerMatchFeeds; L1008 \| function \| aggregateTeamMatchEvents | 0/0/0/4/0/0 | N |
| services/football-service/src/services/football-player-metrics-format.ts | 1014 | Y | L19 \| type \| FootballPlayerSeasonStat; L43 \| type \| FootballPlayerTotals; L58 \| type \| FootballPlayerProfile; L74 \| type \| FootballMetricProvenance; L86 \| type \| FootballPlayerMetricsPayload; L287 \| type \| FootballPlayerBio; L294 \| function \| footballPlayerBioFromPerson; L318 \| function \| footballPlayerBioFromSquad; L329 \| function \| footballPlayerActiveClub; L355 \| function \| footballPlayerCurrentClub; L380 \| function \| footballPlayerTeamIds; L394 \| function \| mergeFootballPlayerBio; L408 \| function \| footballPlayerShirtFromCareer; L447 \| function \| emptyPlayerTotals; L464 \| function \| sameFootballCompetition; L478 \| function \| seasonsForCompetition; L490 \| function \| competitionSeasonTeamRows; L517 \| function \| aggregatePlayerSeasons; L546 \| function \| sumPlayerSeasons; L612 \| function \| isFootballCareerLeagueSeason; L636 \| function \| parseFootballPlayerCareer; L768 \| function \| parsePlayerTransfers; L837 \| function \| formatFootballPlayerMetrics | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-player-relevance.ts | 285 | N | L5 \| type \| FootballPlayerRelevanceForm; L13 \| type \| FootballPlayerRelevance; L37 \| const \| RELEVANCE_MIN_RATED_MATCHES; L41 \| type \| RelevanceMatchInput; L79 \| function \| officialMatchRating; L85 \| function \| matchDisplayRating; L109 \| function \| opponentCode; L119 \| function \| competitionAbbrev; L154 \| function \| threatDensityScope; L196 \| const \| emptyPlayerRelevance; L217 \| function \| buildPlayerRelevance; L260 \| function \| presentRelevanceMatch; L274 \| function \| attachPlayerMetricsPresentation | 0/0/0/2/0/0 | N |
| services/football-service/src/services/football-position-group.ts | 149 | N | L11 \| type \| ArenaPositionGroup; L19 \| const \| ARENA_POSITION_GROUP_LABELS; L31 \| const \| ARENA_POSITION_CODE_LOOKUP; L56 \| const \| ARENA_WIDE_MIDFIELDER_GROUP; L58 \| type \| ArenaPositionCodeMapping; L73 \| function \| mapProviderPositionCode; L86 \| type \| ArenaPositionMatchInput; L93 \| type \| ArenaPositionGroupResult; L108 \| function \| resolveArenaPositionGroup | 0/0/0/1/0/0 | N |
| services/football-service/src/services/football-season-metrics-format.ts | 1190 | Y | L3 \| type \| MetricNumber; L4 \| type \| FootballProviderStatMap; L6 \| type \| FootballPlayerSeasonMetrics; L143 \| type \| FootballTeamSeasonMetrics; L391 \| function \| findPlayerSeasonMetrics; L403 \| function \| listPlayerSeasonMetrics; L430 \| function \| formatPlayerSeasonMetrics; L664 \| function \| mergePlayerSeasonMetrics; L977 \| function \| findTeamSeasonMetrics | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-team-default-calendar.ts | 46 | N | L1 \| type \| ScheduleCalendarMatch; L21 \| function \| pickDefaultTeamCalendar | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-team-metrics-format.ts | 1522 | Y | L41 \| type \| FootballTeamFormMatch; L63 \| type \| FootballTeamSeasonRow; L86 \| type \| FootballTeamAttackRow; L93 \| type \| FootballTransfer; L108 \| type \| FootballTeamTrophies; L121 \| type \| FootballTeamCompetitionChoice; L128 \| type \| FootballTeamAchievement; L133 \| type \| FootballTeamMetricFeed; L148 \| type \| FootballTeamMatchFeeds; L153 \| type \| FootballTeamProviderReferences; L160 \| type \| FootballTeamMetricsPayload; L617 \| function \| applyHomeAwayFormSplits; L679 \| function \| extractTeamAttackStats; L711 \| function \| parseTeamFormMatches; L799 \| function \| rollingFormFromGoalMatches; L909 \| function \| parseFootballTransfers; L957 \| function \| parseFootballTrophies; L1039 \| function \| tournamentCalendarIdForCompetition; L1069 \| function \| parseTeamCompetitionChoices; L1186 \| function \| formatFootballTeamMetrics | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-team-valuation.ts | 56 | N | L36 \| function \| footballTeamValuation; L50 \| function \| attachFootballTeamValuation | 0/0/0/2/0/0 | N |
| services/football-service/src/utils/football-opta-id.ts | 61 | N | L3 \| function \| foldFootballIdentity; L17 \| function \| sameFootballIdentity; L22 \| function \| footballIdentityList; L35 \| function \| matchesFootballIdentity; L39 \| function \| footballPersonIdAlternates; L54 \| function \| stripProviderId | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/logger.ts | 15 | N | L3 \| const \| logger | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/optional-feed.ts | 9 | N | L2 \| function \| optionalFeed | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/football-service/src/integrations/sdapi.client.ts:L253 SDAPI_FINISHED_MATCH_STATUSES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L21 EPL_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L28 UCL_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L36 EUROPA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L44 CHAMPIONSHIP_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-player-arena-metrics.ts:L186 PERCENT_KEYS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-player-match-aggregation.ts:L560 SHOT_TYPE_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-player-match-aggregation.ts:L561 TOUCH_TYPE_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-player-match-aggregation.ts:L563 DEFENSIVE_ACTION_TYPE_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-player-match-aggregation.ts:L565 GOALKEEPER_ACTION_TYPE_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-season-metrics-format.ts:L628 RATE_FIELDS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 1764 | setInterval | () => { const latest = this.playerMetricsMemoryCache.get(snapshotKey)?.value; if (latest && latest !== payload) resolve(latest); } | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["football-metrics.service.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +preservePlayerMetricsSections() FAT_68_LOC
  +collectContestants()
  +collectContestantIds()
  +footballPlayerDataCoverageTier()
 }
 class M1["compressed-json.ts"]
 class M1 {
  <<Outlier>>
  +encodeCacheJson()
  +decodeCacheJson()
 }
 class M2["sdapi.client.ts"]
 class M2 {
  <<Outlier>>
  <<Untyped>>
  +sdapiTeamMatchesUrl()
  +sdapiDateWindowMissedNearTerm()
  +sdapiInjuriesUrl()
  +sdapiMatchCalendarUrl()
 }
 class M3["football-app-players.service.ts"]
 class M3 {
  <<Outlier>>
  +collectNamedPeople()
  +parseSquadPersons()
  +parseSquadManagers()
  +parseSquadPersonIdentities()
 }
 class M4["football-cache-readiness.ts"]
 class M4 {
  +hydratedFootballTeam()
  +populatedFootballStandings()
 }
 class M5["football-competition-priority.ts"]
 class M5 {
  +getFootballCompetitionPriority()
  +orderFootballMatchesByLivePriority()
  +sameFootballCompetition()
  +parsePriorityCompetitionIds()
 }
 class M6["football-driver-card-metrics.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
  +footballDriverCardMetrics()
  +driverMetricRanges()
  +simulatedDriverMetric()
  +numeric()
 }
 class M7["football-home-schedule.service.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
  +hydrateLiveFootballScores()
  +summaryFromLiveF24()
  +homeScheduleLooksCurrent()
  +uniqueScheduleMatches()
 }
 class M8["football-picker-match-form.ts"]
 class M8 {
  +loadPickerMatchForm()
 }
 class M9["football-player-arena-metrics.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +countingStatsToSeasonMetrics() FAT_145_LOC
  +calculateFootballPlayerArenaMetrics() FAT_129_LOC
  +scoreLastFiveDna() FAT_95_LOC
  +extraDna() FAT_73_LOC
 }
 class M10["football-player-card-value.ts"]
 class M10 {
  <<Outlier>>
  <<Untyped>>
  +footballPlayerCardValueFacts()
  +fee()
  +row()
  +footballPlayerCardValueKey()
 }
 class M11["football-player-group-metrics.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
  +seasonMetricsFromMatches() FAT_65_LOC
  +buildArenaGroupLandscape()
  +buildArenaGroupRanking()
  +scoreDimension()
 }
 class M12["football-player-list-format.ts"]
 class M12 {
  <<Outlier>>
  +parseFootballLeaguePlayers() FAT_73_LOC
  +leaguePlayersFromAppRoster()
  +mergeFootballLeaguePlayers()
  +leaguePlayersFromSeasonStats()
 }
 class M13["football-player-match-aggregation.ts"]
 class M13 {
  <<Outlier>>
  <<Untyped>>
  +buildPlayerPassingNetwork() FAT_182_LOC
  +playerMatchStats() FAT_118_LOC
  +aggregateTeamMatchEvents() FAT_84_LOC
  +completedPlayerMatchRefs()
 }
 class M14["football-player-metrics-format.ts"]
 class M14 {
  <<Outlier>>
  +formatFootballPlayerMetrics() FAT_177_LOC
  +parsePlayerTransfers()
  +parseFootballPlayerCareer()
  +parseSeason()
 }
 class M15["football-player-relevance.ts"]
 class M15 {
  <<Outlier>>
  <<Untyped>>
  +buildPlayerRelevance()
  +matchDisplayRating()
  +competitionAbbrev()
  +emptyPlayerRelevance()
 }
 class M16["football-position-group.ts"]
 class M16 {
  <<Outlier>>
  <<Untyped>>
  +resolveArenaPositionGroup()
  +mapProviderPositionCode()
  +isWideSide()
  +fold()
 }
 class M17["football-season-metrics-format.ts"]
 class M17 {
  <<Outlier>>
  +findTeamSeasonMetrics() FAT_213_LOC
  +formatPlayerSeasonMetrics() FAT_197_LOC
  +aggregateTeamSeasonMetricsFromPlayers() FAT_171_LOC
  +mergePlayerSeasonMetrics() FAT_98_LOC
 }
 class M18["football-team-default-calendar.ts"]
 class M18 {
  +pickDefaultTeamCalendar()
 }
 class M19["football-team-metrics-format.ts"]
 class M19 {
  <<Outlier>>
  +formatFootballTeamMetrics() FAT_336_LOC
  +parseTeamCompetitionChoices() FAT_116_LOC
  +parseTeamFormMatches() FAT_87_LOC
  +applyHomeAwayFormSplits() FAT_61_LOC
 }
 class M20["football-team-valuation.ts"]
 class M20 {
  <<Outlier>>
  <<Untyped>>
  +footballTeamValuation()
  +makeIndex()
  +attachFootballTeamValuation()
  +key()
 }
 class M21["football-opta-id.ts"]
 class M21 {
  +footballPersonIdAlternates()
  +foldFootballIdentity()
  +footballIdentityList()
  +stripProviderId()
 }
 class M22["logger.ts"]
 class M22 {
 }
 class M23["optional-feed.ts"]
 class M23 {
  +optionalFeed()
 }
 M0 ..> M6 : import L1
 M0 ..> M20 : import L2
 M0 ..> M10 : import L3
 M0 ..> M18 : import L4
 M0 ..> M8 : import L6
 M0 ..> M4 : import L7
 M0 ..> M23 : import L9
 M0 ..> M2 : import L10
 M0 ..> M22 : import L11
 M0 ..> M1 : import L12
 M0 ..> M14 : import L13
 M0 ..> M19 : import L23
 M0 ..> M5 : import L32
 M0 ..> M12 : import L33
 M0 ..> M3 : import L41
 M0 ..> M7 : import L46
 M0 ..> M13 : import L53
 M0 ..> M21 : import L64
 M0 ..> M15 : import L65
 M0 ..> M11 : import L66
 M0 ..> M16 : import L67
 M0 ..> M9 : import L68
 M0 ..> M17 : import L78
 M2 ..> M1 : import L8
 M2 ..> M22 : import L9
 M3 ..> M2 : import L4
 M3 ..> M22 : import L5
 M3 ..> M5 : import L20
 M3 ..> M7 : import L25
 M4 ..> M19 : import L1
 M7 ..> M23 : import L1
 M7 ..> M10 : import L2
 M7 ..> M2 : import L14
 M7 ..> M22 : import L17
 M7 ..> M5 : import L24
 M8 ..> M21 : import L2
 M9 ..> M17 : import L1
 M9 ..> M11 : import L2
 M11 ..> M16 : import L10
 M11 ..> M9 : import L16
 M11 ..> M17 : import L22
 M12 ..> M17 : import L1
 M13 ..> M21 : import L3
 M14 ..> M13 : import L1
 M14 ..> M17 : import L2
 M14 ..> M9 : import L6
 M14 ..> M21 : import L9
 M14 ..> M15 : import L14
 M17 ..> M21 : import L1
 M19 ..> M3 : import L8
 M19 ..> M17 : import L15
 M19 ..> M13 : import L21
 M19 ..> M21 : import L35
 M19 ..> M5 : import L36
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
 Logic["Inspected orchestration - A030"]:::outlier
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
 Module["football-metrics.service.ts"]:::outlier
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
| A030-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-metrics.service.ts:L1 | football-metrics.service.ts | 4113 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A030-02 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-metrics.service.ts:L1172 | source type boundary | EXPLICIT_ANY=1; DOUBLE_CAST=2; NON_NULL_ASSERT=23 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A030-03 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-metrics.service.ts:L713 | playerCohortCache, teamLandscapeCohortCache, leagueCatalogSnapshots, pickerOrderRequests, pickerOrderRetryAfter, positionEnrichment, inFlightLeaguePlayers, inFlightPlayerMetrics, inFlightTeamMetrics, inFlightTeamFeeds, teamFeedMemoryCache, teamMetricsMemoryCache, playerMetricsMemoryCache, playerCardValuesMemory, cardValueSources, playerRevalidationAfter, playerEventRequests, playerEventMemory, currentClubs | 19 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A030-04 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | services/football-service/src/cache/compressed-json.ts:L29 | gzipSync | 3 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A030-05 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L1 | sdapi.client.ts | 1598 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A030-06 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/sdapi.client.ts:L133 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=10 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A030-07 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L345 | forbiddenFeeds, tokenRequests, tokenRetryAfter, feedRequests | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A030-08 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-app-players.service.ts:L1 | football-app-players.service.ts | 506 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A030-09 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-app-players.service.ts:L334 | inFlightRoster, inFlightManagers | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A030-10 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-driver-card-metrics.ts:L26 | source type boundary | EXPLICIT_ANY=1; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A030-11 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-home-schedule.service.ts:L1 | football-home-schedule.service.ts | 1207 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A030-12 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-home-schedule.service.ts:L219 | source type boundary | NON_NULL_ASSERT=8 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A030-13 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-home-schedule.service.ts:L422 | inFlight, fixtureCatalogWrites, fixtureCatalogReads, responseEnrichments, cachedRefreshes, cachedRefreshedAt, pendingResultAwards, pendingResultAwardWorkers, recentResultAwardAttempts, watchRefreshAt | 10 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A030-14 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-player-arena-metrics.ts:L1 | football-player-arena-metrics.ts | 1155 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A030-15 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-arena-metrics.ts:L297 | source type boundary | NON_NULL_ASSERT=5 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A030-16 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-card-value.ts:L3 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A030-17 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-player-group-metrics.ts:L1 | football-player-group-metrics.ts | 1116 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A030-18 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-group-metrics.ts:L663 | source type boundary | NON_NULL_ASSERT=18 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A030-19 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-player-list-format.ts:L80 | parseFootballLeaguePlayers | 73 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A030-20 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-player-match-aggregation.ts:L1 | football-player-match-aggregation.ts | 1092 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A030-21 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-match-aggregation.ts:L702 | source type boundary | NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A030-22 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-player-metrics-format.ts:L1 | football-player-metrics-format.ts | 1014 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A030-23 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-relevance.ts:L139 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A030-24 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-position-group.ts:L126 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A030-25 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-season-metrics-format.ts:L1 | football-season-metrics-format.ts | 1190 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A030-26 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-season-metrics-format.ts:L329 | byName, used | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A030-27 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-team-metrics-format.ts:L1 | football-team-metrics-format.ts | 1522 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A030-28 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-team-valuation.ts:L44 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A030-01, A030-02, A030-03, A030-04, A030-05, A030-06, A030-07, A030-08, A030-09, A030-10, A030-11, A030-12, A030-13, A030-14, A030-15, A030-16, A030-17, A030-18, A030-19, A030-20, A030-21, A030-22, A030-23, A030-24, A030-25, A030-26, A030-27, A030-28. State maps to A030-03, A030-07, A030-09, A030-13, A030-26.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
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
| CACHE | redisClient.get(input.cacheKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L517 |
| CACHE | redisClient.set(input.cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L552 |
| CACHE | redisClient.get(ˋbody:${cacheEtagKey}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L567 |
| CACHE | redisClient.set(ˋbody:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L600 |
| CACHE | redisClient.set(ˋetag:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L601 |
| CACHE | redisClient.set(ˋbody:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L664 |
| CACHE | redisClient.get(ˋetag:${cacheEtagKey}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L681 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-app-players.service.ts:L357 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-app-players.service.ts:L360 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-app-players.service.ts:L362 |
| CACHE | redisClient.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-app-players.service.ts:L419 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-app-players.service.ts:L428 |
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
| OBJECT_STORE | footballTeamValuationStore.get() | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-team-valuation.ts:L50 |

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
| services/football-service/src/services/football-metrics.service.ts | 3895f9c0ce75bb79b86607ce21795e99e8c682d4b312fc5a654ba44dafeb88c3 |
| services/football-service/src/cache/compressed-json.ts | ae02cc0e3592e5942f57974e5435569ae04dcef8178714c518ee4c1002539662 |
| services/football-service/src/integrations/sdapi.client.ts | d7ef45f168559ab95245ede0c64a1ef6941ca0847ca8fcffde454f4da6357d31 |
| services/football-service/src/services/football-app-players.service.ts | b31ef7efcac265506e1ec96296d00a069b3d499b152d84ad9cdcccb1a25593dc |
| services/football-service/src/services/football-cache-readiness.ts | 8296e508511211f0aaf7635a34e09330f259c3f412747ef4486959d075ec548c |
| services/football-service/src/services/football-competition-priority.ts | c2292d7110f9263abc10fa63a41c2f830e754b69d0506177c64bb01fad5359ab |
| services/football-service/src/services/football-driver-card-metrics.ts | 2da7e808349d47dca6b7350acb50b0bc98b440b72e134f1a237209d2b25858e7 |
| services/football-service/src/services/football-home-schedule.service.ts | 5d1b06c8b795376686eb8ea2dd891959550c701ad6ffba1c39a4ca7176073842 |
| services/football-service/src/services/football-picker-match-form.ts | 9a3ad1639c61f0e3d9bf1158f55d6d13ef53ba8a039838e4ad3b06a9b5e054a6 |
| services/football-service/src/services/football-player-arena-metrics.ts | 66234d7bf51e5bd0a8299c1811aef13326a863a4dce7c0ad7816de204fedbb02 |
| services/football-service/src/services/football-player-card-value.ts | 46c8f01ae5a02784b5bff3f4eb2d5239f5d75231cd0213ab02bd53ec10f38bf6 |
| services/football-service/src/services/football-player-group-metrics.ts | c45d6e4e9ab80e656d2abe4a7a3af1c274fe99e056f0f3a7e40dfe2717f14399 |
| services/football-service/src/services/football-player-list-format.ts | 899d3bf65541c72e63417c4fbee60aa16d5a3743befed2386bab52d3dc1f4251 |
| services/football-service/src/services/football-player-match-aggregation.ts | 2ad3c3eb36f54d891d5ec2dac124540b32f9d2f1a6cdbfe95074e9bd30d29d4a |
| services/football-service/src/services/football-player-metrics-format.ts | 9e6ec3a1e0f26eb33e52332cc0f9926c2b1851db46e5ef6dede29db93a430750 |
| services/football-service/src/services/football-player-relevance.ts | 624dcdc7631f082a21805c6f606e5b2d128add3a3c5895df8d5865b1274c3886 |
| services/football-service/src/services/football-position-group.ts | 0a0f52ef6a016114929438ad4595ca880711aaee36769292a881c049b4696d96 |
| services/football-service/src/services/football-season-metrics-format.ts | 0b29dd231d58d9cfb667d6735d2e85993a57a52ad371d43663627dc4ad23a668 |
| services/football-service/src/services/football-team-default-calendar.ts | 3fdbf7600f9608aec4c426847e4ced702082e0946eca78861b0653e8d0cad815 |
| services/football-service/src/services/football-team-metrics-format.ts | b1f734e0bcac574371efe4e81b1d718b65c84bcbd854b6d0e8111555cbb1b283 |
| services/football-service/src/services/football-team-valuation.ts | 16e34e88ed2239ea1b72fd68849385ead66758d1f78c3b866399275f25cac587 |
| services/football-service/src/utils/football-opta-id.ts | 9776700e2a14dfa2bd8f7e12c30300baeb76d996d39ca4d93ef81cb96ce22920 |
| services/football-service/src/utils/logger.ts | a81974224457cfb885e016a668c3e3260611dba6506284f4f23b21bcf5e001b2 |
| services/football-service/src/utils/optional-feed.ts | fdd999997952532f717f2252e683d410b6bd0c69d01589b265da7f3bd05b125d |
