# hydrate-s3-cache.ts — services/schedule-match-service audit

```yaml
deploy_unit: "services/schedule-match-service"
flow_name: "scripts-hydrate-s3-cache"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: hydrate-s3-cache
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/schedule-match-service/src/scripts/hydrate-s3-cache.ts"
  - "services/schedule-match-service/src/cache/cache-registry.service.ts"
  - "services/schedule-match-service/src/cache/match-feature.keys.ts"
  - "services/schedule-match-service/src/config/env.config.ts"
  - "services/schedule-match-service/src/config/redis.config.ts"
  - "services/schedule-match-service/src/dtos/query-filter.dto.ts"
  - "services/schedule-match-service/src/services/cricket-home-warmup.service.ts"
  - "services/schedule-match-service/src/services/cricket-initial-standings.ts"
  - "services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts"
  - "services/schedule-match-service/src/services/match-hydration.service.ts"
  - "services/schedule-match-service/src/services/match-query.service.ts"
  - "services/schedule-match-service/src/utils/date-range.ts"
  - "services/schedule-match-service/src/utils/league-utils.ts"
  - "services/schedule-match-service/src/utils/live-opta-scorecard.ts"
  - "services/schedule-match-service/src/utils/logger.ts"
  - "services/schedule-match-service/src/utils/match-home-feed.ts"
  - "services/schedule-match-service/src/utils/match-insight.ts"
  - "services/schedule-match-service/src/utils/performers-extractor.ts"
  - "services/schedule-match-service/src/utils/persistent-cricket-results.ts"
  - "services/schedule-match-service/src/utils/s3-schedule-fixture.ts"
  - "services/schedule-match-service/src/utils/scorecard-calculator.ts"
  - "services/schedule-match-service/src/utils/sdapi-venue.ts"
unattached_dependencies:
  - "services/schedule-match-service/src/services/cricket-home-warmup.service.ts:L1 \u2192 ./cricket-driver-cards \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-home-warmup.service.ts:L8 \u2192 ./cricket-home-warmup-query \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-home-warmup.service.ts:L10 \u2192 ../utils/pagination \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-home-warmup.service.ts:L11 \u2192 ./cricket-team-metrics-warmup.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-initial-standings.ts:L1 \u2192 ./opta-metrics.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts:L3 \u2192 ../utils/cricket-tmcl \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1 \u2192 ./cricket-provisional-roster \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L2 \u2192 ../utils/cricket-s3-person-identity \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L3 \u2192 ./cricket-player-form-history-worker \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L4 \u2192 ./cricket-player-form-history \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L5 \u2192 ../utils/bounded-response-cache \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L6 \u2192 ./official-squad-store \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L9 \u2192 ../utils/cricket-delivery-metrics \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L10 \u2192 ./cricket-replay-archive.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L11 \u2192 ../utils/cricket-recent-ranking \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L12 \u2192 ../utils/cricket-player-metrics-format.js \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L13 \u2192 ../utils/cricket-backfill-queue \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L14 \u2192 ../utils/cricket-career-dismissals \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L15 \u2192 ../utils/cricket-pre-gev \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L16 \u2192 ../utils/cricket-tmcl \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L19 \u2192 ../utils/cricket-player-registry \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L22 \u2192 ../utils/cricket-tmcl \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L28 \u2192 ../utils/cricket-player-list-format \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L34 \u2192 ../utils/cricket-player-metrics-format \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L44 \u2192 ../utils/cricket-player-recent-form \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L52 \u2192 ../utils/tournament-id \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L1 \u2192 ./official-squad-store \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L4 \u2192 ../utils/cricket-standings-scope \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L5 \u2192 ../utils/cricket-rolling-form \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L6 \u2192 ../utils/cricket-team-format-sample \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L7 \u2192 ../utils/cricket-pre-gev \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L10 \u2192 ../utils/cricket-tmcl \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L15 \u2192 ../utils/cricket-team-metrics-format \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L21 \u2192 ../utils/cricket-team-metrics-ttl \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-hydration.service.ts:L1 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L31 \u2192 ../utils/primary-cricket-selectors \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L33 \u2192 ../utils/tournament-id \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L38 \u2192 ../utils/ingestion-schedule-matches \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L39 \u2192 ../utils/fixture-feed-matches \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L40 \u2192 ../utils/schedule-fixture-collapse \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L41 \u2192 ../utils/schedule-scorecard-status \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L42 \u2192 ../utils/app-schedule-visibility \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L47 \u2192 ../utils/match-status \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L51 \u2192 ../utils/sort-matches-near-now \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L52 \u2192 ./competition-priority \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L56 \u2192 ./opta-metrics.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L57 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L58 \u2192 ./cricket-win-probability.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/match-query.service.ts:L59 \u2192 ../utils/schedule-catalog-merge \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/utils/live-opta-scorecard.ts:L2 \u2192 ./match-status \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/utils/persistent-cricket-results.ts:L1 \u2192 ./match-status \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [schedule-match-service--scripts-hydrate-s3-cache-audit.txt](../evidence/schedule-match-service--scripts-hydrate-s3-cache-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/schedule-match-service/src/scripts/hydrate-s3-cache.ts | 69 | N | L11 \| function \| hydrateCricket | 2/0/0/0/0/0 | N |
| services/schedule-match-service/src/cache/cache-registry.service.ts | 102 | N | L10 \| class \| CacheRegistryService; L101 \| const \| cacheRegistryService | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/cache/match-feature.keys.ts | 97 | N | L11 \| const \| matchFeatureKeys | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/config/env.config.ts | 85 | N | L84 \| const \| env | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/config/redis.config.ts | 49 | N | L6 \| const \| redisClient; L29 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/dtos/query-filter.dto.ts | 108 | N | L25 \| const \| MatchesQuerySchema; L63 \| const \| StandingsQuerySchema; L88 \| const \| HomeDayQuerySchema; L99 \| const \| LeaguesQuerySchema; L104 \| type \| MatchesQueryDTO; L105 \| type \| StandingsQueryDTO; L106 \| type \| HomeDayQueryDTO; L107 \| type \| LeaguesQueryDTO | 1/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-home-warmup.service.ts | 77 | N | L14 \| named-export \| cricketHomeWarmupQuery; L23 \| function \| warmCricketHomeOnce; L45 \| function \| startCricketHomeWarmup | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-initial-standings.ts | 25 | N | L4 \| function \| initialBblStandings | 2/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts | 271 | N | L20 \| type \| CricketTeamPrewarmTarget; L27 \| type \| CricketPlayerPrewarmTarget; L38 \| type \| CricketMetricsPrewarmState; L44 \| type \| CricketMetricsPrewarmOptions; L66 \| function \| createCricketMetricsPrewarmState; L82 \| type \| CricketPrewarmFixture; L90 \| function \| cricketPrewarmFixtures; L145 \| function \| runCricketMetricsPrewarm; L247 \| function \| scheduleCricketMetricsPrewarm | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-player-metrics.service.ts | 1509 | Y | L338 \| class \| CricketPlayerMetricsService; L1474 \| const \| cricketPlayerMetricsService | 10/0/0/2/0/0 | N |
| services/schedule-match-service/src/services/cricket-team-metrics.service.ts | 1124 | Y | L233 \| class \| CricketTeamMetricsService; L1123 \| const \| cricketTeamMetricsService | 0/0/0/23/0/0 | N |
| services/schedule-match-service/src/services/match-hydration.service.ts | 79 | N | L7 \| class \| MatchHydrationService; L78 \| const \| matchHydrationService | 5/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/match-query.service.ts | 1456 | Y | L92 \| type \| MatchListItem; L179 \| type \| LeagueSummary; L186 \| class \| MatchQueryService; L1455 \| const \| matchQueryService | 48/0/0/3/1/0 | N |
| services/schedule-match-service/src/utils/date-range.ts | 83 | N | L2 \| function \| enumerateDays; L17 \| function \| daySpanInclusive; L22 \| function \| isDateWithinFixtureSpan; L48 \| const \| MAX_SCHEDULE_RANGE_DAYS; L49 \| const \| MAX_SCHEDULE_QUERY_RANGE_DAYS; L52 \| const \| ACTIVE_LEAGUE_LOOKBACK_DAYS; L55 \| const \| ACTIVE_LEAGUE_FORWARD_DAYS; L61 \| function \| getActiveLeagueWindow; L77 \| function \| activeLeaguesCacheKey | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/league-utils.ts | 74 | N | L1 \| function \| normalizeLeagueName | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/live-opta-scorecard.ts | 281 | N | L4 \| const \| OPTA_C14_SCORECARD_SOURCE; L7 \| function \| needsScorecardDismissalDetails; L16 \| function \| isUsableLiveOptaScorecard; L32 \| function \| readLiveOptaScorecard; L54 \| function \| limitedOversChaseFinished; L76 \| function \| statusFromScorecardPayload; L104 \| function \| detailsFromLiveOptaScorecard; L143 \| function \| shouldReuseMatchDetailHttpCache; L239 \| function \| teamScoresFromScorecard; L257 \| function \| applyScorecardScoresToMatch | 4/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/logger.ts | 17 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/match-home-feed.ts | 242 | N | L1 \| type \| MatchQuote; L9 \| type \| MatchNewsItem; L76 \| function \| buildMatchQuotes; L146 \| function \| buildMatchNews | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/match-insight.ts | 169 | N | L1 \| type \| MatchInsight; L28 \| function \| readCachedPitchReport; L113 \| function \| buildMatchInsight | 0/0/0/1/0/0 | N |
| services/schedule-match-service/src/utils/performers-extractor.ts | 344 | N | L32 \| function \| contestantIdsEqual; L38 \| function \| collectPlayers; L46 \| function \| peopleFromSquadFeed; L72 \| function \| coerceCachedLineups; L111 \| function \| lineupHasNamedPlayers; L160 \| function \| toClientLineupsPayload; L268 \| function \| extractPreMatchPerformers | 43/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/persistent-cricket-results.ts | 12 | N | L6 \| function \| isPersistentCricketResult | 1/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/s3-schedule-fixture.ts | 156 | N | L5 \| function \| mapS3ScheduleFixture | 6/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/scorecard-calculator.ts | 188 | N | L40 \| function \| calculatePerformanceFromScorecard | 12/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/sdapi-venue.ts | 20 | N | L5 \| type \| ScheduleVenue; L11 \| function \| mapSdapiVenue | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts:L64 ODI_GAME_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/utils/live-opta-scorecard.ts:L69 LIVE_STATUS_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/utils/live-opta-scorecard.ts:L70 COMPLETED_STATUS_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/utils/persistent-cricket-results.ts:L4 RETAINED_RESULT_CALENDARS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 20 | setInterval | ()=>{void redisClient.eval('if redis.call("get",KEYS[1])==ARGV[1] then return redis.call("expire",KEYS[1],120) else return 0 end',1,key,lease).then(v=>{if(v!==1)lost=true;},()=>{lost=true;});} | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["hydrate-s3-cache.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +hydrateCricket()
 }
 class M1["cache-registry.service.ts"]
 class M1 {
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
 class M5["query-filter.dto.ts"]
 class M5 {
  <<Outlier>>
  <<Untyped>>
 }
 class M6["cricket-home-warmup.service.ts"]
 class M6 {
  +startCricketHomeWarmup()
  +warmCricketHomeOnce()
 }
 class M7["cricket-initial-standings.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
  +initialBblStandings()
 }
 class M8["cricket-metrics-prewarm.service.ts"]
 class M8 {
  <<Outlier>>
  +runCricketMetricsPrewarm() FAT_97_LOC
  +cricketPrewarmFixtures()
  +scheduleCricketMetricsPrewarm()
  +defaultTargets()
 }
 class M9["cricket-player-metrics.service.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +normalizeScheduleFixtures()
  +resolveSquadPlayerAliases()
  +loadSupabasePlayerImages()
  +resolveSquadPlayerIds()
 }
 class M10["cricket-team-metrics.service.ts"]
 class M10 {
  <<Outlier>>
  <<Untyped>>
  +fixturesFrom()
  +selectContext()
  +teamMatches()
  +parseJson()
 }
 class M11["match-hydration.service.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
 }
 class M12["match-query.service.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +getStaticPlayerName()
 }
 class M13["date-range.ts"]
 class M13 {
  +isDateWithinFixtureSpan()
  +enumerateDays()
  +getActiveLeagueWindow()
  +activeLeaguesCacheKey()
 }
 class M14["league-utils.ts"]
 class M14 {
  <<Outlier>>
  +normalizeLeagueName() FAT_73_LOC
 }
 class M15["live-opta-scorecard.ts"]
 class M15 {
  <<Outlier>>
  <<Untyped>>
  +detailsFromLiveOptaScorecard()
  +applyScorecardScoresToMatch()
  +statusFromScorecardPayload()
  +readLiveOptaScorecard()
 }
 class M16["logger.ts"]
 class M16 {
 }
 class M17["match-home-feed.ts"]
 class M17 {
  <<Outlier>>
  +buildMatchNews() FAT_96_LOC
  +buildMatchQuotes() FAT_69_LOC
  +abbr()
  +namedPlayers()
 }
 class M18["match-insight.ts"]
 class M18 {
  <<Outlier>>
  <<Untyped>>
  +buildMatchInsight()
  +upcomingFromTeamsAndPlayers()
  +readCachedPitchReport()
  +namedPlayers()
 }
 class M19["performers-extractor.ts"]
 class M19 {
  <<Outlier>>
  <<Untyped>>
  +normalizeSides()
  +toClientLineupsPayload()
  +extractPreMatchPerformers()
  +mapLineupPlayer()
 }
 class M20["persistent-cricket-results.ts"]
 class M20 {
  <<Outlier>>
  <<Untyped>>
  +isPersistentCricketResult()
 }
 class M21["s3-schedule-fixture.ts"]
 class M21 {
  <<Outlier>>
  <<Untyped>>
  +mapS3ScheduleFixture() FAT_151_LOC
 }
 class M22["scorecard-calculator.ts"]
 class M22 {
  <<Outlier>>
  <<Untyped>>
  +calculatePerformanceFromScorecard() FAT_148_LOC
  +asArray()
  +inningsList()
  +battingRows()
 }
 class M23["sdapi-venue.ts"]
 class M23 {
  +mapSdapiVenue()
 }
 M0 ..> M4 : import L4
 M0 ..> M12 : import L5
 M0 ..> M6 : import L6
 M0 ..> M10 : import L7
 M0 ..> M9 : import L8
 M0 ..> M8 : import L9
 M1 ..> M4 : import L3
 M1 ..> M16 : import L4
 M1 ..> M2 : import L5
 M4 ..> M16 : import L3
 M4 ..> M3 : import L4
 M5 ..> M13 : import L2
 M6 ..> M1 : import L4
 M6 ..> M3 : import L5
 M6 ..> M4 : import L6
 M6 ..> M12 : import L7
 M6 ..> M16 : import L9
 M6 ..> M8 : import L12
 M8 ..> M16 : import L2
 M9 ..> M3 : import L18
 M9 ..> M16 : import L20
 M9 ..> M14 : import L21
 M9 ..> M2 : import L43
 M10 ..> M2 : import L8
 M10 ..> M16 : import L9
 M11 ..> M1 : import L2
 M11 ..> M2 : import L3
 M11 ..> M3 : import L4
 M11 ..> M16 : import L5
 M12 ..> M7 : import L1
 M12 ..> M20 : import L3
 M12 ..> M21 : import L4
 M12 ..> M11 : import L7
 M12 ..> M19 : import L8
 M12 ..> M18 : import L9
 M12 ..> M17 : import L10
 M12 ..> M22 : import L11
 M12 ..> M15 : import L12
 M12 ..> M23 : import L18
 M12 ..> M1 : import L19
 M12 ..> M2 : import L20
 M12 ..> M3 : import L21
 M12 ..> M4 : import L22
 M12 ..> M5 : import L23
 M12 ..> M13 : import L24
 M12 ..> M14 : import L30
 M12 ..> M16 : import L32
 M15 ..> M2 : import L1
 M16 ..> M3 : import L2
 M21 ..> M14 : import L1
 M21 ..> M23 : import L2
 M22 ..> M12 : import L1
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
 Logic["Inspected orchestration - A062"]:::outlier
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
 Module["hydrate-s3-cache.ts"]:::outlier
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
| A062-01 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/scripts/hydrate-s3-cache.ts:L45 | source type boundary | EXPLICIT_ANY=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A062-02 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/dtos/query-filter.dto.ts:L64 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A062-03 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-initial-standings.ts:L4 | source type boundary | EXPLICIT_ANY=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A062-04 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts:L145 | runCricketMetricsPrewarm | 97 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A062-05 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1 | cricket-player-metrics.service.ts | 1509 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A062-06 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L299 | source type boundary | EXPLICIT_ANY=10; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A062-07 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L339 | listResponses, inFlightCareerFeeds, inFlightCareerPeers, inFlightPeers, inFlightRankingCards, inFlightFormIndex, formIndexMemo, inFlightForms, backgroundForms | 9 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A062-08 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L1 | cricket-team-metrics.service.ts | 1124 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A062-09 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L349 | source type boundary | NON_NULL_ASSERT=23 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A062-10 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L236 | pendingFeeds, inFlight, rollingJobs, formatJobs | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A062-11 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/match-hydration.service.ts:L16 | source type boundary | EXPLICIT_ANY=5 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A062-12 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/match-query.service.ts:L1 | match-query.service.ts | 1456 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A062-13 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/match-query.service.ts:L77 | source type boundary | EXPLICIT_ANY=48; NON_NULL_ASSERT=3; CJS_IN_TS=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A062-14 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/match-query.service.ts:L189 | backgroundResultCards | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A062-15 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/utils/league-utils.ts:L1 | normalizeLeagueName | 73 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A062-16 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/live-opta-scorecard.ts:L7 | source type boundary | EXPLICIT_ANY=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A062-17 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/utils/match-home-feed.ts:L76 | buildMatchQuotes | 69 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A062-18 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/match-insight.ts:L82 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A062-19 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/performers-extractor.ts:L10 | source type boundary | EXPLICIT_ANY=43 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A062-20 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/persistent-cricket-results.ts:L6 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A062-21 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/utils/s3-schedule-fixture.ts:L5 | mapS3ScheduleFixture | 151 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A062-22 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/s3-schedule-fixture.ts:L5 | source type boundary | EXPLICIT_ANY=6 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A062-23 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/utils/scorecard-calculator.ts:L40 | calculatePerformanceFromScorecard | 148 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A062-24 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/scorecard-calculator.ts:L3 | source type boundary | EXPLICIT_ANY=12 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A062-01, A062-02, A062-03, A062-04, A062-05, A062-06, A062-07, A062-08, A062-09, A062-10, A062-11, A062-12, A062-13, A062-14, A062-15, A062-16, A062-17, A062-18, A062-19, A062-20, A062-21, A062-22, A062-23, A062-24. State maps to A062-07, A062-10, A062-14.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/scripts/hydrate-s3-cache.ts:L17 |
| CACHE | redisClient.set(sourceCacheKey('cricket:hydration:report:v1')) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/scripts/hydrate-s3-cache.ts:L56 |
| CACHE | redisClient.set(sourceCacheKey('cricket:hydration:batch-report:v1')) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/scripts/hydrate-s3-cache.ts:L61 |
| CACHE | redisClient.get(sourceCacheKey(key)) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/cache/cache-registry.service.ts:L28 |
| CACHE | redisClient.set(sourceCacheKey(key)) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/cache/cache-registry.service.ts:L76 |
| CACHE | redisClient.del(sourceCacheKey(key)) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/cache/cache-registry.service.ts:L87 |
| RELATIONAL_DB | playerImageClient!.from('players') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L137 |
| CACHE | cache.get(ˋ${PLAYER_ID_ALIAS_PREFIX}${name}ˋ) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L406 |
| CACHE | cache.set(ˋ${PLAYER_ID_ALIAS_PREFIX}${name}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L430 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L449 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L461 |
| CACHE | (await this.cache()).get(ˋ${PLAYER_ID_ALIAS_PREFIX}${playerId}ˋ) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L480 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L493 |
| CACHE | cache.get(s3OnlySource() ? sourceCacheKey('cricket:cache:s3-fixtures:parsed:v2') : 'opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L498 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L506 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L518 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L521 |
| CACHE | cache.get(ˋ${FORM_INDEX_PREFIX}${format}ˋ) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L532 |
| CACHE | cache.get(s3OnlySource() ? sourceCacheKey('cricket:cache:s3-fixtures:parsed:v2') : 'opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L582 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L590 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L591 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L610 |
| CACHE | cache.get(matchFeatureKeys.legacyScorecard(matchId)) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L611 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L616 |
| CACHE | cache.set(ˋ${FORM_INDEX_PREFIX}${format}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L640 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L669 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L672 |
| CACHE | cache.get(s3OnlySource() ? sourceCacheKey('cricket:cache:s3-fixtures:parsed:v2') : 'opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L687 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L704 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L707 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L728 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L732 |
| CACHE | cache.get(ˋ${PLAYER_ID_ALIAS_PREFIX}${requestedId}ˋ) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L767 |
| CACHE | cache.set(ˋ${PLAYER_ID_ALIAS_PREFIX}${requestedId}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L804 |
| CACHE | cache.get(cacheKey) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L816 |
| CACHE | cache.set(cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L865 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L881 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L888 |
| CACHE | cache.get(ˋ${key}:checkpointˋ) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L911 |
| CACHE | cache.get(catalogKey) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L920 |
| CACHE | cache.set(catalogKey) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L924 |
| CACHE | cache.get(cardKey) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L936 |
| CACHE | cache.set(cardKey) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L942 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L943 |
| CACHE | cache.set(ˋ${key}:checkpointˋ) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L944 |
| CACHE | cache.set(ˋ${key}:checkpointˋ) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L948 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L949 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L955 |
| CACHE | (await this.cache()).set(cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L964 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L976 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L978 |
| CACHE | cache.get(ˋ${PLAYER_FORM_CACHE_PREFIX}${id}:${scope}ˋ) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1014 |
| CACHE | cache.get(formKey) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1055 |
| CACHE | cache.get(s3OnlySource() ? sourceCacheKey('cricket:cache:s3-fixtures:parsed:v2') : 'opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1058 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1094 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1097 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1131 |
| CACHE | cache.get(matchFeatureKeys.legacyScorecard(fixture.matchId)) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1132 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1135 |
| CACHE | cache.set(formKey) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1155 |
| CACHE | cache.get(cacheKey) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1178 |
| CACHE | cache.get(s3OnlySource() ? sourceCacheKey('cricket:cache:s3-fixtures:parsed:v2') : 'opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1232 |
| CACHE | cache.get(matchFeatureKeys.lineups(fixtureId)) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1281 |
| CACHE | cache.get(matchFeatureKeys.optaLineups(fixtureId)) | READ | UNKNOWN (file not attached) | Y | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1282 |
| CACHE | cache.get(matchFeatureKeys.legacyLineups(fixtureId)) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1283 |
| CACHE | cache.set(cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1380 |
| CACHE | cache.set(ˋ${PLAYER_ID_ALIAS_PREFIX}${player.providerId}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-metrics.service.ts:L1390 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L277 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L287 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L314 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L336 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L383 |
| CACHE | (await this.cache()).get(ˋ${TEAM_METRICS_CACHE_PREFIX}${requested}:format:v5-swr:${query.format}:${range}ˋ) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L416 |
| CACHE | (await this.cache()).get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L444 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L461 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L476 |
| CACHE | cache.get(s3OnlySource() ? sourceCacheKey('cricket:cache:s3-fixtures:parsed:v2') : 'opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L496 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L534 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L566 |
| CACHE | cache.get(s3OnlySource() ? sourceCacheKey('cricket:cache:s3-fixtures:parsed:v2') : 'opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L595 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L665 |
| CACHE | cache.get(ˋ${TEAM_METRICS_CACHE_PREFIX}${prefix}ˋ) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L713 |
| CACHE | cache.get(ˋ${TEAM_METRICS_PERSIST_PREFIX}${prefix}ˋ) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L715 |
| CACHE | cache.get(s3OnlySource() ? sourceCacheKey('cricket:cache:s3-fixtures:parsed:v2') : 'opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L721 |
| CACHE | cache.get(payloadKey) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L779 |
| CACHE | cache.get(persistKey) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L781 |
| CACHE | cache.set(payloadKey) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L982 |
| CACHE | cache.set(persistKey) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L988 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L1014 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L1022 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L1055 |
| CACHE | cache.set(matchFeatureKeys.scorecard(matchId)) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L1067 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L1092 |
| CACHE | cache.set(matchFeatureKeys.manhattan(matchId)) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L1106 |
| RELATIONAL_DB | this.supabase.from('matches') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L320 |
| RELATIONAL_DB | this.supabase.from('players') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L437 |
| RELATIONAL_DB | this.supabase.from('matches') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L1144 |
| RELATIONAL_DB | this.supabase.from('player_match_stats') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L1151 |
| CACHE | redisClient.set(snapshotKey) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/match-query.service.ts:L1434 |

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
| services/schedule-match-service/src/scripts/hydrate-s3-cache.ts | e2c5d4df3568dcca3c3fd3f2e3d9854dee3329df10079b2e9fc81a1f32091e3a |
| services/schedule-match-service/src/cache/cache-registry.service.ts | 80353ddfeab59679256a9acda72c2bc6c31ed2e85f9ec8f9e89cc3c2a181479c |
| services/schedule-match-service/src/cache/match-feature.keys.ts | 31835b8752c1638dc566b6f9e1515514ac02f1de1f92422ac5c547270f12a5f1 |
| services/schedule-match-service/src/config/env.config.ts | ccb6886d02a75d96b8a1a270ab4b1ec5887dfff937273f4c941c4c0581a895dc |
| services/schedule-match-service/src/config/redis.config.ts | 78412eea36830f19758252a90f190f3b2ee9ea4418e14d8483761f4d276f9d58 |
| services/schedule-match-service/src/dtos/query-filter.dto.ts | b7463e0afa7005a976205e64dce92fc03a542f418fab56dde400c321559130f8 |
| services/schedule-match-service/src/services/cricket-home-warmup.service.ts | 4e67a48b13825253ded6d2377cffb9fed17bc1f335127a25f0b3646cf1f71952 |
| services/schedule-match-service/src/services/cricket-initial-standings.ts | f534891032355d6c390121e91b7eb873b54a3f7420ec8b73ff38ea695622e047 |
| services/schedule-match-service/src/services/cricket-metrics-prewarm.service.ts | 7a09ac84e1085903c083b4e8c24b441788a8ceaa38d99a4ea84e9748c26f7ea1 |
| services/schedule-match-service/src/services/cricket-player-metrics.service.ts | 5f6413d2ddd157ce16533af6de1595efe2ad5329605aac3a0615f2780a010e92 |
| services/schedule-match-service/src/services/cricket-team-metrics.service.ts | 9c6d2301cb86f9436bbc760712aa337459552933f0553857cdd30085adb0f5bb |
| services/schedule-match-service/src/services/match-hydration.service.ts | 4cfda112b2c03b34486c8f2cfddf041ae65c082f78b4bcfb6f4a6cae2c0170f3 |
| services/schedule-match-service/src/services/match-query.service.ts | 9dc31d0292032d7d623e909e5fc4ea9c77375041a211d2ce858cd7571aaf14d3 |
| services/schedule-match-service/src/utils/date-range.ts | 431d1e2aac4011db3933552f75929b9007e19a3e9dea6eefd6104fd0864d29bb |
| services/schedule-match-service/src/utils/league-utils.ts | 8cf3160155d415700fb1279967764cae641dde2e00c8a4106f230768327ecf1a |
| services/schedule-match-service/src/utils/live-opta-scorecard.ts | d6b21b559e80c754064aef3219a28b6bfc3cbcbcd12cbda87e69e17168b6aadc |
| services/schedule-match-service/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
| services/schedule-match-service/src/utils/match-home-feed.ts | 381fac2aec4ad71466099bb8c8e9a4c8ad0a8804d1a663bf86f1665c4dff6968 |
| services/schedule-match-service/src/utils/match-insight.ts | 31d382b5055b7e54cdb416d22623a2bc1d05d7eefb8a879a2c9d39b1688b3325 |
| services/schedule-match-service/src/utils/performers-extractor.ts | fefdca240b56e27a4e2ab25257d99461718dabf823a9a0cfd34211c701b7f777 |
| services/schedule-match-service/src/utils/persistent-cricket-results.ts | 612bbf5d0ecb3fa44e32260642bae7470c9ecbb9bf76930496fc5baa1ce4b1cd |
| services/schedule-match-service/src/utils/s3-schedule-fixture.ts | cec18d4fc4c9124739fc501fd3b7e2d9f4936d7dc8e0b2316d25b4c9221fc12b |
| services/schedule-match-service/src/utils/scorecard-calculator.ts | cced30a57b4ab3a346572897891ae9ef9660f83187eb34b5575d044cdd4fae66 |
| services/schedule-match-service/src/utils/sdapi-venue.ts | 381219460d7dc2be9902a1cf545eea131afae165344022613b741c287c0b55a9 |
