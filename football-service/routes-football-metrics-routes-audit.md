# football-metrics.routes.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "routes-football-metrics-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: player-team-metrics
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/routes/football-metrics.routes.ts"
  - "services/football-service/src/cache/cache-registry.service.ts"
  - "services/football-service/src/cache/compressed-json.ts"
  - "services/football-service/src/controllers/football-metrics.controller.ts"
  - "services/football-service/src/integrations/sdapi.client.ts"
  - "services/football-service/src/services/football-app-players.service.ts"
  - "services/football-service/src/services/football-cache-readiness.ts"
  - "services/football-service/src/services/football-competition-priority.ts"
  - "services/football-service/src/services/football-driver-card-metrics.ts"
  - "services/football-service/src/services/football-driver-last-five-store.ts"
  - "services/football-service/src/services/football-driver-last-five.ts"
  - "services/football-service/src/services/football-home-schedule.service.ts"
  - "services/football-service/src/services/football-metrics.service.ts"
  - "services/football-service/src/services/football-picker-match-form.ts"
  - "services/football-service/src/services/football-player-card-value.ts"
  - "services/football-service/src/services/football-player-list-format.ts"
  - "services/football-service/src/services/football-player-match-aggregation.ts"
  - "services/football-service/src/services/football-player-metrics-format.ts"
  - "services/football-service/src/services/football-team-default-calendar.ts"
  - "services/football-service/src/services/football-team-metrics-format.ts"
  - "services/football-service/src/services/football-team-valuation.ts"
  - "services/football-service/src/utils/logger.ts"
  - "services/football-service/src/utils/optional-feed.ts"
  - "services/football-service/src/utils/pre-match-kickoff.ts"
unattached_dependencies:
  - "services/football-service/src/cache/cache-registry.service.ts:L3 \u2192 ../config/redis.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/cache/cache-registry.service.ts:L5 \u2192 ./match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/controllers/football-metrics.controller.ts:L1 \u2192 ../services/football-player-names \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/controllers/football-metrics.controller.ts:L3 \u2192 ../services/football-player-comparison-view \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/controllers/football-metrics.controller.ts:L4 \u2192 ../services/football-club-founded \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/controllers/football-metrics.controller.ts:L5 \u2192 ../services/football-player-default-scope \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/controllers/football-metrics.controller.ts:L7 \u2192 ../utils/football-team-metrics-slim \u2014 UNKNOWN (file not attached)"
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
  - "services/football-service/src/services/football-metrics.service.ts:L64 \u2192 ../utils/football-opta-id \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L65 \u2192 ./football-player-relevance \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L66 \u2192 ./football-player-group-metrics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L67 \u2192 ./football-position-group \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L68 \u2192 ./football-player-arena-metrics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-metrics.service.ts:L78 \u2192 ./football-season-metrics-format \u2014 UNKNOWN (file not attached)"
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
  - "services/football-service/src/services/football-picker-match-form.ts:L1 \u2192 ./football-player-form \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-picker-match-form.ts:L2 \u2192 ../utils/football-opta-id \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-list-format.ts:L1 \u2192 ./football-season-metrics-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L1 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L2 \u2192 ../utils/football-competition-name \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L3 \u2192 ../utils/football-opta-id \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L9 \u2192 ../utils/sdapi-contestant \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L10 \u2192 ./football-match-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L11 \u2192 ./football-player-form \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L12 \u2192 ./football-player-identity \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L13 \u2192 ./sdapi-opta-fixture.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-match-aggregation.ts:L15 \u2192 ./football-archive-match-events \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-metrics-format.ts:L2 \u2192 ./football-season-metrics-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-metrics-format.ts:L6 \u2192 ./football-player-arena-metrics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-metrics-format.ts:L7 \u2192 ./football-match-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-metrics-format.ts:L8 \u2192 ../utils/football-competition-name \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-metrics-format.ts:L9 \u2192 ../utils/football-opta-id \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-metrics-format.ts:L14 \u2192 ./football-player-relevance \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L1 \u2192 ./football-xpoints \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L2 \u2192 ./football-standings-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L14 \u2192 ../utils/pre-match-squad \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L15 \u2192 ./football-season-metrics-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L20 \u2192 ./football-match-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L22 \u2192 ./football-transfer-value \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L26 \u2192 ../utils/sdapi-contestant \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L35 \u2192 ../utils/football-opta-id \u2014 UNKNOWN (file not attached)"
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

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--routes-football-metrics-routes-audit.txt](../evidence/football-service--routes-football-metrics-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/routes/football-metrics.routes.ts | 45 | N | L6 \| const \| footballMetricsRouter | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/cache-registry.service.ts | 89 | N | L10 \| class \| CacheRegistryService; L88 \| const \| cacheRegistryService | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/compressed-json.ts | 45 | N | L14 \| const \| CACHE_COMPRESS_MIN_BYTES; L17 \| const \| CACHE_MAX_ENCODED_BYTES; L24 \| function \| encodeCacheJson; L38 \| function \| decodeCacheJson | 0/0/0/0/0/0 | N |
| services/football-service/src/controllers/football-metrics.controller.ts | 194 | N | L16 \| class \| FootballMetricsController; L193 \| const \| footballMetricsController | 0/0/0/0/0/0 | N |
| services/football-service/src/integrations/sdapi.client.ts | 1598 | Y | L13 \| class \| SdapiEntitlementError; L23 \| const \| MA21_LIVE_WIN_PROBABILITY_PATH; L25 \| function \| sdapiMa21Url; L29 \| function \| sdapiMa21FxUrl; L34 \| const \| TM1_TEAM_MATCHES_LOOKBACK_DAYS; L36 \| const \| TM1_H2H_LOOKBACK_DAYS; L37 \| const \| MATCH_CALENDAR_LOOKBACK_DAYS; L38 \| const \| MATCH_CALENDAR_LOOKAHEAD_DAYS; L42 \| function \| sdapiSoccerdataBase; L52 \| function \| sdapiInjuriesUrl; L65 \| function \| sdapiTeamMatchesUrl; L93 \| function \| sdapiMatchCalendarUrl; L106 \| function \| collectSdapiMatches; L112 \| const \| SDAPI_MATCHES_PAGE_SIZE; L113 \| const \| SDAPI_MATCHES_MAX_PAGES; L114 \| const \| SDAPI_UNFILTERED_MATCH_SCAN_MAX_PAGE; L117 \| function \| sdapiMatchesDateWindowUrl; L128 \| function \| sdapiMatchesPageUrl; L132 \| function \| sdapiMatchDay; L139 \| function \| sdapiMatchId; L144 \| function \| sdapiShiftUtcDay; L150 \| function \| sdapiMatchesInDateWindow; L166 \| const \| SDAPI_DATE_WINDOW_NEAR_DAYS; L168 \| function \| sdapiDateWindowMissedNearTerm; L228 \| function \| isSdapiRosterCacheKey; L233 \| function \| isSdapiPlayerCareerCacheKey; L267 \| function \| sdapiFinishedMatchCacheTtlSec; L278 \| function \| sdapiFeedCacheTtlSec; L285 \| function \| sdapiMatchesDateRange; L291 \| function \| sdapiDateRangesOverlap; L308 \| type \| SdapiFeedOutcome; L333 \| class \| SdapiClient; L1597 \| const \| sdapiClient | 2/0/0/10/0/0 | N |
| services/football-service/src/services/football-app-players.service.ts | 506 | Y | L33 \| type \| FootballAppPlayer; L55 \| type \| FootballAppManager; L83 \| function \| homeTeamsFromSchedule; L186 \| function \| parseSquadPersons; L224 \| function \| parseSquadPersonIdentities; L268 \| function \| parseLoanedOutPlayers; L291 \| function \| parseSquadManagers; L333 \| class \| FootballAppPlayersService; L505 \| const \| footballAppPlayersService | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-cache-readiness.ts | 11 | N | L2 \| function \| hydratedFootballTeam; L8 \| function \| populatedFootballStandings | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-competition-priority.ts | 246 | N | L12 \| const \| FOOTBALL_EPL_PRIORITY; L13 \| const \| FOOTBALL_UCL_PRIORITY; L14 \| const \| FOOTBALL_EUROPA_PRIORITY; L15 \| const \| FOOTBALL_CHAMPIONSHIP_PRIORITY; L16 \| const \| FOOTBALL_DEFAULT_PRIORITY; L74 \| type \| FootballCompetitionInput; L96 \| function \| parsePriorityCompetitionIds; L123 \| function \| getFootballCompetitionPriority; L153 \| function \| isPremierLeagueCompetition; L158 \| function \| footballF24CompetitionLabel; L167 \| function \| isFootballPriorityCompetition; L176 \| function \| sameFootballCompetition; L202 \| type \| RankableFootballMatch; L218 \| function \| orderFootballMatchesByLivePriority | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-driver-card-metrics.ts | 50 | N | L3 \| const \| DRIVER_METRIC_RANGES; L8 \| function \| driverMetricRanges; L16 \| function \| simulatedDriverMetric; L26 \| function \| footballDriverCardMetrics | 1/0/0/1/0/0 | N |
| services/football-service/src/services/football-driver-last-five-store.ts | 46 | N | L8 \| function \| teamDriverLastFive | 1/0/0/0/0/0 | N |
| services/football-service/src/services/football-driver-last-five.ts | 69 | N | L3 \| type \| DriverLastFive; L7 \| function \| footballDriverStatsRoot; L38 \| function \| footballDriverLastFive | 4/0/0/2/0/0 | N |
| services/football-service/src/services/football-home-schedule.service.ts | 1207 | Y | L57 \| type \| FootballHomeSchedule; L71 \| type \| FootballScheduleMode; L73 \| type \| FootballHomeScheduleOptions; L77 \| type \| FootballCalendarReader; L85 \| type \| LiveF24ScheduleOverlay; L89 \| type \| LiveScoreReader; L94 \| function \| hasFootballScore; L101 \| function \| hydrateLiveFootballScores; L152 \| function \| footballMatchKickoffMs; L163 \| function \| footballScheduleRowIsLiveNow; L196 \| function \| footballScheduleDay; L213 \| function \| retainFootballDriverFees; L223 \| const \| DEFAULT_FOOTBALL_SCHEDULE_DAYS; L224 \| const \| MAX_FOOTBALL_SCHEDULE_DAYS; L225 \| const \| LIVE_SCORE_FETCH_CONCURRENCY; L234 \| type \| HomeScheduleCache; L239 \| function \| footballHomeEnvelopeKey; L251 \| function \| footballHomeLastGoodKey; L259 \| function \| homeScheduleHasMatches; L268 \| function \| homeScheduleLooksCurrent; L295 \| const \| FOOTBALL_LEAGUE_LOOKBACK_DAYS; L297 \| function \| footballLeagueScheduleAnchor; L301 \| function \| homeEnvelopeTtlSeconds; L313 \| function \| uniqueScheduleMatches; L329 \| function \| isValidScheduleDate; L335 \| function \| parseScheduleDays; L343 \| function \| parseScheduleMode; L421 \| class \| FootballHomeScheduleService; L1177 \| const \| footballHomeScheduleService | 0/0/0/8/0/0 | N |
| services/football-service/src/services/football-metrics.service.ts | 4113 | Y | L260 \| type \| FootballPlayerMetricsQuery; L276 \| type \| FootballTeamMetricsQuery; L312 \| function \| awaitExistingPlayerFeed; L343 \| function \| completePlayerSnapshot; L357 \| function \| footballPlayerDataCoverageTier; L385 \| function \| preservePlayerMetricsSections; L454 \| function \| playerMetricsHasMatchFeeds; L488 \| function \| preserveTeamSpatialSections; L516 \| function \| footballPlayerMetricsCacheKey; L525 \| function \| footballPlayerMetricsPersistKey; L538 \| function \| footballTeamMetricsRetainedKey; L712 \| class \| FootballMetricsService; L3990 \| const \| footballMetricsService | 1/0/2/23/0/0 | N |
| services/football-service/src/services/football-picker-match-form.ts | 26 | N | L3 \| type \| PickerFormFixture; L5 \| function \| loadPickerMatchForm | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-player-card-value.ts | 31 | N | L12 \| type \| FootballPlayerCardValueFacts; L16 \| const \| footballPlayerCardValueKey; L18 \| function \| footballPlayerCardValueFacts | 1/0/0/0/0/0 | N |
| services/football-service/src/services/football-player-list-format.ts | 223 | N | L3 \| type \| FootballLeaguePlayer; L48 \| function \| usableFootballPosition; L53 \| function \| footballLeaguePlayersNeedPositions; L80 \| function \| parseFootballLeaguePlayers; L154 \| function \| mergeFootballLeaguePlayers; L175 \| function \| leaguePlayersFromSeasonStats; L196 \| function \| leaguePlayersFromAppRoster | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-player-match-aggregation.ts | 1092 | Y | L19 \| type \| PlayerMatchRef; L32 \| type \| PlayerMatchScope; L38 \| type \| PlayerRecentMatch; L75 \| type \| PlayerPitchPoint; L94 \| type \| PlayerMatchFeed; L227 \| function \| mergeTeamMatchPayloads; L242 \| function \| completedPlayerMatchRefs; L299 \| type \| PlayerRecordTally; L307 \| type \| PlayerClubRecord; L332 \| function \| buildPlayerClubRecord; L349 \| type \| MatchPlayerAppearance; L371 \| function \| matchPlayerAppearances; L392 \| function \| lineupPlayerIdentities; L420 \| function \| playerMatchDescriptor; L437 \| function \| hasMatchEventPayload; L567 \| type \| FootballPitchVisualisations; L622 \| function \| collectPitchPointsFromEvents; L705 \| type \| PlayerPassingNetworkNode; L720 \| type \| PlayerPassingCombination; L728 \| type \| PlayerPassingNetwork; L743 \| const \| PASSING_NETWORK_MIN_COMBINATIONS; L773 \| function \| buildPlayerPassingNetwork; L957 \| function \| collectPassingCombinationsFromFeeds; L968 \| function \| aggregatePlayerMatchFeeds; L1008 \| function \| aggregateTeamMatchEvents | 0/0/0/4/0/0 | N |
| services/football-service/src/services/football-player-metrics-format.ts | 1014 | Y | L19 \| type \| FootballPlayerSeasonStat; L43 \| type \| FootballPlayerTotals; L58 \| type \| FootballPlayerProfile; L74 \| type \| FootballMetricProvenance; L86 \| type \| FootballPlayerMetricsPayload; L287 \| type \| FootballPlayerBio; L294 \| function \| footballPlayerBioFromPerson; L318 \| function \| footballPlayerBioFromSquad; L329 \| function \| footballPlayerActiveClub; L355 \| function \| footballPlayerCurrentClub; L380 \| function \| footballPlayerTeamIds; L394 \| function \| mergeFootballPlayerBio; L408 \| function \| footballPlayerShirtFromCareer; L447 \| function \| emptyPlayerTotals; L464 \| function \| sameFootballCompetition; L478 \| function \| seasonsForCompetition; L490 \| function \| competitionSeasonTeamRows; L517 \| function \| aggregatePlayerSeasons; L546 \| function \| sumPlayerSeasons; L612 \| function \| isFootballCareerLeagueSeason; L636 \| function \| parseFootballPlayerCareer; L768 \| function \| parsePlayerTransfers; L837 \| function \| formatFootballPlayerMetrics | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-team-default-calendar.ts | 46 | N | L1 \| type \| ScheduleCalendarMatch; L21 \| function \| pickDefaultTeamCalendar | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-team-metrics-format.ts | 1522 | Y | L41 \| type \| FootballTeamFormMatch; L63 \| type \| FootballTeamSeasonRow; L86 \| type \| FootballTeamAttackRow; L93 \| type \| FootballTransfer; L108 \| type \| FootballTeamTrophies; L121 \| type \| FootballTeamCompetitionChoice; L128 \| type \| FootballTeamAchievement; L133 \| type \| FootballTeamMetricFeed; L148 \| type \| FootballTeamMatchFeeds; L153 \| type \| FootballTeamProviderReferences; L160 \| type \| FootballTeamMetricsPayload; L617 \| function \| applyHomeAwayFormSplits; L679 \| function \| extractTeamAttackStats; L711 \| function \| parseTeamFormMatches; L799 \| function \| rollingFormFromGoalMatches; L909 \| function \| parseFootballTransfers; L957 \| function \| parseFootballTrophies; L1039 \| function \| tournamentCalendarIdForCompetition; L1069 \| function \| parseTeamCompetitionChoices; L1186 \| function \| formatFootballTeamMetrics | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-team-valuation.ts | 56 | N | L36 \| function \| footballTeamValuation; L50 \| function \| attachFootballTeamValuation | 0/0/0/2/0/0 | N |
| services/football-service/src/utils/logger.ts | 15 | N | L3 \| const \| logger | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/optional-feed.ts | 9 | N | L2 \| function \| optionalFeed | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/pre-match-kickoff.ts | 41 | N | L19 \| function \| formatMatchKickoff | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/football-service/src/integrations/sdapi.client.ts:L253 SDAPI_FINISHED_MATCH_STATUSES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L21 EPL_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L28 UCL_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L36 EUROPA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L44 CHAMPIONSHIP_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-player-match-aggregation.ts:L560 SHOT_TYPE_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-player-match-aggregation.ts:L561 TOUCH_TYPE_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-player-match-aggregation.ts:L563 DEFENSIVE_ACTION_TYPE_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-player-match-aggregation.ts:L565 GOALKEEPER_ACTION_TYPE_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 8 | POST | /players/driver-card-metrics | inline-handler |
| 14 | POST | /players/card-values | inline-handler |
| 27 | GET | /players/available | inline-handler |
| 30 | GET | /players | inline-handler |
| 33 | GET | /players/:playerId/metrics | inline-handler |
| 36 | GET | /teams/:teamId/driver-last-five | inline-handler |
| 42 | GET | /teams/:teamId/metrics | inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["football-metrics.routes.ts"]
 class M0 {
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
 class M3["football-metrics.controller.ts"]
 class M3 {
  <<Outlier>>
  +isValidScheduleDate()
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
 class M5["football-app-players.service.ts"]
 class M5 {
  <<Outlier>>
  +collectNamedPeople()
  +parseSquadPersons()
  +parseSquadManagers()
  +parseSquadPersonIdentities()
 }
 class M6["football-cache-readiness.ts"]
 class M6 {
  +hydratedFootballTeam()
  +populatedFootballStandings()
 }
 class M7["football-competition-priority.ts"]
 class M7 {
  +getFootballCompetitionPriority()
  +orderFootballMatchesByLivePriority()
  +sameFootballCompetition()
  +parsePriorityCompetitionIds()
 }
 class M8["football-driver-card-metrics.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
  +footballDriverCardMetrics()
  +driverMetricRanges()
  +simulatedDriverMetric()
  +numeric()
 }
 class M9["football-driver-last-five-store.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +teamDriverLastFive()
 }
 class M10["football-driver-last-five.ts"]
 class M10 {
  <<Outlier>>
  <<Untyped>>
  +footballDriverLastFive()
  +counters()
  +players()
  +footballDriverStatsRoot()
 }
 class M11["football-home-schedule.service.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
  +hydrateLiveFootballScores()
  +summaryFromLiveF24()
  +homeScheduleLooksCurrent()
  +uniqueScheduleMatches()
 }
 class M12["football-metrics.service.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +preservePlayerMetricsSections() FAT_68_LOC
  +collectContestants()
  +collectContestantIds()
  +footballPlayerDataCoverageTier()
 }
 class M13["football-picker-match-form.ts"]
 class M13 {
  +loadPickerMatchForm()
 }
 class M14["football-player-card-value.ts"]
 class M14 {
  <<Outlier>>
  <<Untyped>>
  +footballPlayerCardValueFacts()
  +fee()
  +row()
  +footballPlayerCardValueKey()
 }
 class M15["football-player-list-format.ts"]
 class M15 {
  <<Outlier>>
  +parseFootballLeaguePlayers() FAT_73_LOC
  +leaguePlayersFromAppRoster()
  +mergeFootballLeaguePlayers()
  +leaguePlayersFromSeasonStats()
 }
 class M16["football-player-match-aggregation.ts"]
 class M16 {
  <<Outlier>>
  <<Untyped>>
  +buildPlayerPassingNetwork() FAT_182_LOC
  +playerMatchStats() FAT_118_LOC
  +aggregateTeamMatchEvents() FAT_84_LOC
  +completedPlayerMatchRefs()
 }
 class M17["football-player-metrics-format.ts"]
 class M17 {
  <<Outlier>>
  +formatFootballPlayerMetrics() FAT_177_LOC
  +parsePlayerTransfers()
  +parseFootballPlayerCareer()
  +parseSeason()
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
 class M21["logger.ts"]
 class M21 {
 }
 class M22["optional-feed.ts"]
 class M22 {
  +optionalFeed()
 }
 class M23["pre-match-kickoff.ts"]
 class M23 {
  +formatMatchKickoff()
  +timePart()
  +datePart()
  +asRecord()
 }
 M0 ..> M9 : import L1
 M0 ..> M12 : import L3
 M0 ..> M3 : import L4
 M1 ..> M21 : import L4
 M1 ..> M2 : import L6
 M3 ..> M20 : import L2
 M3 ..> M12 : import L9
 M3 ..> M21 : import L10
 M4 ..> M2 : import L8
 M4 ..> M21 : import L9
 M5 ..> M4 : import L4
 M5 ..> M21 : import L5
 M5 ..> M7 : import L20
 M5 ..> M11 : import L25
 M6 ..> M19 : import L1
 M9 ..> M22 : import L1
 M9 ..> M4 : import L2
 M9 ..> M1 : import L3
 M9 ..> M19 : import L4
 M9 ..> M23 : import L5
 M9 ..> M10 : import L6
 M11 ..> M22 : import L1
 M11 ..> M14 : import L2
 M11 ..> M1 : import L11
 M11 ..> M4 : import L14
 M11 ..> M21 : import L17
 M11 ..> M7 : import L24
 M12 ..> M8 : import L1
 M12 ..> M20 : import L2
 M12 ..> M14 : import L3
 M12 ..> M18 : import L4
 M12 ..> M13 : import L6
 M12 ..> M6 : import L7
 M12 ..> M22 : import L9
 M12 ..> M4 : import L10
 M12 ..> M21 : import L11
 M12 ..> M2 : import L12
 M12 ..> M17 : import L13
 M12 ..> M19 : import L23
 M12 ..> M7 : import L32
 M12 ..> M15 : import L33
 M12 ..> M5 : import L41
 M12 ..> M11 : import L46
 M12 ..> M16 : import L53
 M17 ..> M16 : import L1
 M19 ..> M5 : import L8
 M19 ..> M16 : import L21
 M19 ..> M7 : import L36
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
 Logic["Inspected orchestration - A021"]:::outlier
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
| `'Provide up to 32 valid players'` at services/football-service/src/routes/football-metrics.routes.ts:L10 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{players:await footballMetricsService.getDriverCardMetrics(players)}` at services/football-service/src/routes/football-metrics.routes.ts:L11 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/football-service/src/routes/football-metrics.routes.ts:L18 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'Provide between 1 and 32 player IDs'` at services/football-service/src/routes/football-metrics.routes.ts:L18 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `true` at services/football-service/src/routes/football-metrics.routes.ts:L23 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{values}` at services/football-service/src/routes/football-metrics.routes.ts:L23 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `'Invalid team or fixture'` at services/football-service/src/routes/football-metrics.routes.ts:L38 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{players:await teamDriverLastFive(teamId,before)}` at services/football-service/src/routes/football-metrics.routes.ts:L39 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/football-service/src/controllers/football-metrics.controller.ts:L20 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'q must contain at least 2 characters'` at services/football-service/src/controllers/football-metrics.controller.ts:L20 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to search available football players'` at services/football-service/src/controllers/football-metrics.controller.ts:L31 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'date must be YYYY-MM-DD'` at services/football-service/src/controllers/football-metrics.controller.ts:L38 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to load football league players'` at services/football-service/src/controllers/football-metrics.controller.ts:L61 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'playerId is required'` at services/football-service/src/controllers/football-metrics.controller.ts:L68 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'PLAYER_METRICS_NOT_FOUND'` at services/football-service/src/controllers/football-metrics.controller.ts:L102 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to load football player metrics'` at services/football-service/src/controllers/football-metrics.controller.ts:L108 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'teamId is required'` at services/football-service/src/controllers/football-metrics.controller.ts:L115 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'TEAM_METRICS_NOT_FOUND'` at services/football-service/src/controllers/football-metrics.controller.ts:L181 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to load football team metrics'` at services/football-service/src/controllers/football-metrics.controller.ts:L188 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["football-metrics.routes.ts"]:::outlier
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
| A021-01 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | services/football-service/src/cache/compressed-json.ts:L29 | gzipSync | 3 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A021-02 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/controllers/football-metrics.controller.ts:L112 | FootballMetricsController.getTeamMetrics | 79 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A021-03 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L1 | sdapi.client.ts | 1598 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A021-04 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/sdapi.client.ts:L133 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=10 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A021-05 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L345 | forbiddenFeeds, tokenRequests, tokenRetryAfter, feedRequests | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A021-06 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-app-players.service.ts:L1 | football-app-players.service.ts | 506 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A021-07 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-app-players.service.ts:L334 | inFlightRoster, inFlightManagers | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A021-08 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-driver-card-metrics.ts:L26 | source type boundary | EXPLICIT_ANY=1; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A021-09 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-driver-last-five-store.ts:L19 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A021-10 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-driver-last-five-store.ts:L7 | pending | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A021-11 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-driver-last-five.ts:L2 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A021-12 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-home-schedule.service.ts:L1 | football-home-schedule.service.ts | 1207 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A021-13 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-home-schedule.service.ts:L219 | source type boundary | NON_NULL_ASSERT=8 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A021-14 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-home-schedule.service.ts:L422 | inFlight, fixtureCatalogWrites, fixtureCatalogReads, responseEnrichments, cachedRefreshes, cachedRefreshedAt, pendingResultAwards, pendingResultAwardWorkers, recentResultAwardAttempts, watchRefreshAt | 10 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A021-15 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-metrics.service.ts:L1 | football-metrics.service.ts | 4113 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A021-16 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-metrics.service.ts:L1172 | source type boundary | EXPLICIT_ANY=1; DOUBLE_CAST=2; NON_NULL_ASSERT=23 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A021-17 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-metrics.service.ts:L713 | playerCohortCache, teamLandscapeCohortCache, leagueCatalogSnapshots, pickerOrderRequests, pickerOrderRetryAfter, positionEnrichment, inFlightLeaguePlayers, inFlightPlayerMetrics, inFlightTeamMetrics, inFlightTeamFeeds, teamFeedMemoryCache, teamMetricsMemoryCache, playerMetricsMemoryCache, playerCardValuesMemory, cardValueSources, playerRevalidationAfter, playerEventRequests, playerEventMemory, currentClubs | 19 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A021-18 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-card-value.ts:L3 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A021-19 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-player-list-format.ts:L80 | parseFootballLeaguePlayers | 73 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A021-20 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-player-match-aggregation.ts:L1 | football-player-match-aggregation.ts | 1092 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A021-21 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-match-aggregation.ts:L702 | source type boundary | NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A021-22 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-player-metrics-format.ts:L1 | football-player-metrics-format.ts | 1014 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A021-23 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-team-metrics-format.ts:L1 | football-team-metrics-format.ts | 1522 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A021-24 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-team-valuation.ts:L44 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A021-01, A021-02, A021-03, A021-04, A021-05, A021-06, A021-07, A021-08, A021-09, A021-10, A021-11, A021-12, A021-13, A021-14, A021-15, A021-16, A021-17, A021-18, A021-19, A021-20, A021-21, A021-22, A021-23, A021-24. State maps to A021-05, A021-07, A021-10, A021-14, A021-17.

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
| services/football-service/src/routes/football-metrics.routes.ts | 980c4e250105eccd3a6211c27b7ce1e4ca8c6db6e6930f9a0d705919292c337a |
| services/football-service/src/cache/cache-registry.service.ts | 5023daa32895f98a851ab8f7b957e0953cedb99347cdac5e9f538d4f7680c64e |
| services/football-service/src/cache/compressed-json.ts | ae02cc0e3592e5942f57974e5435569ae04dcef8178714c518ee4c1002539662 |
| services/football-service/src/controllers/football-metrics.controller.ts | 512974e5fc4059d048ff150de383c5aa280758986b9364ac5fcc4fbd03f41a10 |
| services/football-service/src/integrations/sdapi.client.ts | d7ef45f168559ab95245ede0c64a1ef6941ca0847ca8fcffde454f4da6357d31 |
| services/football-service/src/services/football-app-players.service.ts | b31ef7efcac265506e1ec96296d00a069b3d499b152d84ad9cdcccb1a25593dc |
| services/football-service/src/services/football-cache-readiness.ts | 8296e508511211f0aaf7635a34e09330f259c3f412747ef4486959d075ec548c |
| services/football-service/src/services/football-competition-priority.ts | c2292d7110f9263abc10fa63a41c2f830e754b69d0506177c64bb01fad5359ab |
| services/football-service/src/services/football-driver-card-metrics.ts | 2da7e808349d47dca6b7350acb50b0bc98b440b72e134f1a237209d2b25858e7 |
| services/football-service/src/services/football-driver-last-five-store.ts | add8e9ef5f45bc682b75de2b71a34ef8e01674d875831165b676bc6626f84189 |
| services/football-service/src/services/football-driver-last-five.ts | d21b4e1b132d7dd3b4cbf7818403c0eee9bb80f4ef672a0ee47a22ff8b897330 |
| services/football-service/src/services/football-home-schedule.service.ts | 5d1b06c8b795376686eb8ea2dd891959550c701ad6ffba1c39a4ca7176073842 |
| services/football-service/src/services/football-metrics.service.ts | 3895f9c0ce75bb79b86607ce21795e99e8c682d4b312fc5a654ba44dafeb88c3 |
| services/football-service/src/services/football-picker-match-form.ts | 9a3ad1639c61f0e3d9bf1158f55d6d13ef53ba8a039838e4ad3b06a9b5e054a6 |
| services/football-service/src/services/football-player-card-value.ts | 46c8f01ae5a02784b5bff3f4eb2d5239f5d75231cd0213ab02bd53ec10f38bf6 |
| services/football-service/src/services/football-player-list-format.ts | 899d3bf65541c72e63417c4fbee60aa16d5a3743befed2386bab52d3dc1f4251 |
| services/football-service/src/services/football-player-match-aggregation.ts | 2ad3c3eb36f54d891d5ec2dac124540b32f9d2f1a6cdbfe95074e9bd30d29d4a |
| services/football-service/src/services/football-player-metrics-format.ts | 9e6ec3a1e0f26eb33e52332cc0f9926c2b1851db46e5ef6dede29db93a430750 |
| services/football-service/src/services/football-team-default-calendar.ts | 3fdbf7600f9608aec4c426847e4ced702082e0946eca78861b0653e8d0cad815 |
| services/football-service/src/services/football-team-metrics-format.ts | b1f734e0bcac574371efe4e81b1d718b65c84bcbd854b6d0e8111555cbb1b283 |
| services/football-service/src/services/football-team-valuation.ts | 16e34e88ed2239ea1b72fd68849385ead66758d1f78c3b866399275f25cac587 |
| services/football-service/src/utils/logger.ts | a81974224457cfb885e016a668c3e3260611dba6506284f4f23b21bcf5e001b2 |
| services/football-service/src/utils/optional-feed.ts | fdd999997952532f717f2252e683d410b6bd0c69d01589b265da7f3bd05b125d |
| services/football-service/src/utils/pre-match-kickoff.ts | ac7cca8cfc321f5dc5d87cee3e414786ac19b76303ca9885a09e582292f02f85 |
