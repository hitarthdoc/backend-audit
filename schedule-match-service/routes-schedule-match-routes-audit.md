# schedule-match.routes.ts — services/schedule-match-service audit

```yaml
deploy_unit: "services/schedule-match-service"
flow_name: "routes-schedule-match-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: match-schedule
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/schedule-match-service/src/routes/schedule-match.routes.ts"
  - "services/schedule-match-service/src/cache/cache-registry.service.ts"
  - "services/schedule-match-service/src/config/redis.config.ts"
  - "services/schedule-match-service/src/controllers/cricket-player-metrics.controller.ts"
  - "services/schedule-match-service/src/controllers/cricket-team-metrics.controller.ts"
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts"
  - "services/schedule-match-service/src/controllers/leagues.controller.ts"
  - "services/schedule-match-service/src/controllers/match-features.controller.ts"
  - "services/schedule-match-service/src/controllers/schedule-match.controller.ts"
  - "services/schedule-match-service/src/controllers/standings.controller.ts"
  - "services/schedule-match-service/src/controllers/venue.controller.ts"
  - "services/schedule-match-service/src/dtos/match-feature.dto.ts"
  - "services/schedule-match-service/src/services/cricket-driver-cards.ts"
  - "services/schedule-match-service/src/services/cricket-player-card-stats.ts"
  - "services/schedule-match-service/src/services/cricket-social-posts.service.ts"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts"
  - "services/schedule-match-service/src/services/google-cricket-win-probability.service.ts"
  - "services/schedule-match-service/src/services/pre-gev.service.ts"
  - "services/schedule-match-service/src/utils/cricket-driver-history.ts"
  - "services/schedule-match-service/src/utils/cricket-fixture-context.ts"
  - "services/schedule-match-service/src/utils/cricket-performance-points.ts"
  - "services/schedule-match-service/src/utils/cricket-performance-scorecard.ts"
  - "services/schedule-match-service/src/utils/cricket-pre-gev.ts"
  - "services/schedule-match-service/src/utils/cricket-rolling-form.ts"
unattached_dependencies:
  - "services/schedule-match-service/src/cache/cache-registry.service.ts:L4 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/cache/cache-registry.service.ts:L5 \u2192 ./match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/config/redis.config.ts:L3 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/config/redis.config.ts:L4 \u2192 ./env.config \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-player-metrics.controller.ts:L1 \u2192 ../utils/cricket-player-profile-identity \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-player-metrics.controller.ts:L2 \u2192 ../utils/cricket-player-comparison-view \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-player-metrics.controller.ts:L5 \u2192 ../services/cricket-player-metrics.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-player-metrics.controller.ts:L6 \u2192 ../http/api-response \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-player-metrics.controller.ts:L7 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-player-metrics.controller.ts:L8 \u2192 ../services/cricket-saved-player-form \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-player-metrics.controller.ts:L9 \u2192 ../services/cricket-expected-metrics \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-team-metrics.controller.ts:L1 \u2192 ../utils/cricket-team-home-ground \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-team-metrics.controller.ts:L2 \u2192 ../services/cricket-team-card-sample \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-team-metrics.controller.ts:L3 \u2192 ../services/cricket-team-snapshot-scope \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-team-metrics.controller.ts:L4 \u2192 ../services/official-squad-store \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-team-metrics.controller.ts:L7 \u2192 ../http/api-response \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-team-metrics.controller.ts:L14 \u2192 ../utils/cricket-team-format-sample \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-team-metrics.controller.ts:L15 \u2192 ../utils/cricket-team-payload-slim \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-team-metrics.controller.ts:L16 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-team-metrics.controller.ts:L17 \u2192 ../services/cricket-expected-metrics \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/cricket-team-metrics.controller.ts:L18 \u2192 ../services/cricket-team-profile-enrichment \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts:L3 \u2192 ../cache/request-collapse \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts:L4 \u2192 ../config/env.config \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts:L5 \u2192 ../dtos/query-filter.dto \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts:L6 \u2192 ../services/opta-metrics.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts:L7 \u2192 ../utils/pagination \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts:L8 \u2192 ../services/match-query.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts:L9 \u2192 ../utils/app-schedule-visibility \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leagues.controller.ts:L3 \u2192 ../cache/request-collapse \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leagues.controller.ts:L4 \u2192 ../config/env.config \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leagues.controller.ts:L5 \u2192 ../dtos/query-filter.dto \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leagues.controller.ts:L6 \u2192 ../services/match-query.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leagues.controller.ts:L7 \u2192 ../utils/app-schedule-visibility \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leagues.controller.ts:L8 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/match-features.controller.ts:L1 \u2192 ../services/cricket-ads/source.js \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/match-features.controller.ts:L4 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/match-features.controller.ts:L5 \u2192 ../cache/match-feature.reader \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/match-features.controller.ts:L10 \u2192 ../cache/request-collapse \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/match-features.controller.ts:L11 \u2192 ../config/env.config \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/match-features.controller.ts:L20 \u2192 ../http/api-response \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/match-features.controller.ts:L27 \u2192 ../services/match-feature.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/match-features.controller.ts:L28 \u2192 ../services/impact-metrics.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/match-features.controller.ts:L29 \u2192 ../services/pitch-map.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/match-features.controller.ts:L30 \u2192 ../services/pitch-report.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/match-features.controller.ts:L32 \u2192 ../utils/cricket-charts.util \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/match-features.controller.ts:L33 \u2192 ../utils/performers-extractor \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/match-features.controller.ts:L34 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/schedule-match.controller.ts:L1 \u2192 ../utils/bounded-response-cache \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/schedule-match.controller.ts:L2 \u2192 ../utils/schedule-response-cache \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/schedule-match.controller.ts:L6 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/schedule-match.controller.ts:L7 \u2192 ../cache/request-collapse \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/schedule-match.controller.ts:L8 \u2192 ../config/env.config \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/schedule-match.controller.ts:L15 \u2192 ../dtos/query-filter.dto \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/schedule-match.controller.ts:L16 \u2192 ../services/cricket-trending.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/schedule-match.controller.ts:L17 \u2192 ../services/match-query.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/schedule-match.controller.ts:L18 \u2192 ../utils/pagination \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/schedule-match.controller.ts:L19 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/schedule-match.controller.ts:L20 \u2192 ../utils/app-schedule-visibility \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/schedule-match.controller.ts:L21 \u2192 ../utils/live-opta-scorecard \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/standings.controller.ts:L3 \u2192 ../cache/request-collapse \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/standings.controller.ts:L4 \u2192 ../utils/cricket-standings-scope \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/standings.controller.ts:L5 \u2192 ../utils/cricket-tmcl \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/standings.controller.ts:L6 \u2192 ../dtos/query-filter.dto \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/standings.controller.ts:L7 \u2192 ../services/opta-metrics.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/standings.controller.ts:L8 \u2192 ../utils/pagination \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/standings.controller.ts:L9 \u2192 ../services/match-query.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/standings.controller.ts:L10 \u2192 ../utils/app-schedule-visibility \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/venue.controller.ts:L3 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/venue.controller.ts:L4 \u2192 ../cache/request-collapse \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/venue.controller.ts:L5 \u2192 ../config/env.config \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/venue.controller.ts:L7 \u2192 ../http/api-response \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/venue.controller.ts:L12 \u2192 ../services/venue.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/venue.controller.ts:L13 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-card-stats.ts:L2 \u2192 ../utils/match-status \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-card-stats.ts:L3 \u2192 ../utils/live-opta-scorecard \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-card-stats.ts:L4 \u2192 ../utils/bounded-response-cache \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-card-stats.ts:L5 \u2192 ./cricket-lineup-fallback \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-card-stats.ts:L6 \u2192 ../utils/cricket-card-rating \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-card-stats.ts:L7 \u2192 ../utils/cricket-player-recent-form \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-player-card-stats.ts:L8 \u2192 ./cricket-expected-metrics \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-social-posts.service.ts:L1 \u2192 ../utils/official-social-search \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-social-posts.service.ts:L2 \u2192 ../utils/social-post-cache \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-social-posts.service.ts:L3 \u2192 ./match-social-sources \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L1 \u2192 ./official-squad-store \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L4 \u2192 ../utils/cricket-standings-scope \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L6 \u2192 ../utils/cricket-team-format-sample \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L8 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L9 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L10 \u2192 ../utils/cricket-tmcl \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L15 \u2192 ../utils/cricket-team-metrics-format \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L21 \u2192 ../utils/cricket-team-metrics-ttl \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/google-cricket-win-probability.service.ts:L2 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/google-cricket-win-probability.service.ts:L3 \u2192 ../utils/match-status \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/pre-gev.service.ts:L13 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/pre-gev.service.ts:L14 \u2192 ../config/env.config \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/pre-gev.service.ts:L15 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/pre-gev.service.ts:L16 \u2192 ../dtos/query-filter.dto \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/pre-gev.service.ts:L17 \u2192 ./opta-metrics.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/pre-gev.service.ts:L18 \u2192 ./pitch-report.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/pre-gev.service.ts:L19 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/pre-gev.service.ts:L49 \u2192 ../utils/cricket-win-probability-model \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/pre-gev.service.ts:L55 \u2192 ./match-feature.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/pre-gev.service.ts:L56 \u2192 ../utils/sdapi-venue \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [schedule-match-service--routes-schedule-match-routes-audit.txt](../evidence/schedule-match-service--routes-schedule-match-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/schedule-match-service/src/routes/schedule-match.routes.ts | 120 | N | L119 \| const \| scheduleMatchRoutes | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/cache/cache-registry.service.ts | 102 | N | L10 \| class \| CacheRegistryService; L101 \| const \| cacheRegistryService | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/config/redis.config.ts | 49 | N | L6 \| const \| redisClient; L29 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/controllers/cricket-player-metrics.controller.ts | 106 | N | L11 \| class \| CricketPlayerMetricsController; L105 \| const \| cricketPlayerMetricsController | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/controllers/cricket-team-metrics.controller.ts | 135 | N | L20 \| class \| CricketTeamMetricsController; L133 \| const \| cricketTeamMetricsController | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/controllers/leaderboard.controller.ts | 123 | N | L11 \| class \| LeaderboardController; L122 \| const \| leaderboardController | 0/0/0/2/0/0 | N |
| services/schedule-match-service/src/controllers/leagues.controller.ts | 60 | N | L10 \| class \| LeaguesController; L59 \| const \| leaguesController | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/controllers/match-features.controller.ts | 506 | Y | L45 \| class \| MatchFeaturesController; L505 \| const \| matchFeaturesController | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/controllers/schedule-match.controller.ts | 404 | Y | L48 \| function \| canonicalCachedSchedule; L107 \| class \| ScheduleMatchController; L403 \| const \| scheduleMatchController | 1/0/0/1/0/0 | N |
| services/schedule-match-service/src/controllers/standings.controller.ts | 120 | N | L12 \| class \| StandingsController; L119 \| const \| standingsController | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/controllers/venue.controller.ts | 80 | N | L17 \| class \| VenueController; L79 \| const \| venueController | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/dtos/match-feature.dto.ts | 535 | Y | L3 \| const \| ArenaUuidSchema; L5 \| function \| isArenaUuid; L9 \| type \| CanonicalRelationshipDTO; L14 \| type \| CanonicalSeasonDTO; L18 \| type \| MatchResultDTO; L26 \| type \| MatchPerformanceDTO; L32 \| type \| ScheduleMatchDTO; L116 \| function \| isCanonicalIdentityPayload; L129 \| function \| sanitizeCanonicalIdentityPayload; L178 \| function \| mapMatchResult; L357 \| function \| mapScheduleMatchRow; L454 \| function \| mapMatchKeyPlayerRow; L480 \| const \| MatchIdSchema; L487 \| const \| BowlerIdSchema; L494 \| const \| CommentaryQuerySchema; L504 \| const \| PitchMapQuerySchema; L509 \| const \| ChartsQuerySchema; L516 \| const \| PitchReportBodySchema; L527 \| const \| VenueQuerySchema | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-driver-cards.ts | 109 | N | L5 \| type \| DriverCards; L6 \| type \| DriverCardSources; L20 \| function \| buildCricketDriverCards; L73 \| function \| driverCardsScope; L76 \| function \| getCricketDriverCards; L87 \| class \| CricketDriverCardsWarmup | 4/0/0/3/0/0 | N |
| services/schedule-match-service/src/services/cricket-player-card-stats.ts | 351 | Y | L15 \| function \| playerCardContext; L27 \| function \| loadPlayerCardStats; L134 \| function \| archivedPlayerCardStats; L178 \| function \| playerCardResponseTtl; L188 \| function \| enrichPlayerCardExpectedStats; L198 \| function \| replayCardStatsScope; L203 \| function \| buildReplayCardStats; L224 \| function \| getPlayerCardStats; L312 \| function \| summarizeCardRecentForm | 22/0/0/8/0/0 | N |
| services/schedule-match-service/src/services/cricket-social-posts.service.ts | 201 | N | L5 \| type \| CricketSocialMatchContext; L8 \| type \| MatchSocialPost; L21 \| function \| cricketFormat; L38 \| function \| parseCricketSocialMatchContext; L52 \| function \| socialSearchQuery; L66 \| function \| normalizeSocialPost; L114 \| class \| CricketSocialPostsService; L200 \| const \| cricketSocialPostsService | 3/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-team-metrics.service.ts | 1124 | Y | L233 \| class \| CricketTeamMetricsService; L1123 \| const \| cricketTeamMetricsService | 0/0/0/23/0/0 | N |
| services/schedule-match-service/src/services/google-cricket-win-probability.service.ts | 138 | N | L5 \| type \| GoogleWinProbability; L8 \| type \| GoogleCricketTarget; L13 \| type \| GoogleMatchCard; L14 \| type \| ProbabilityTable; L17 \| function \| parseGoogleProbabilityTable; L31 \| function \| googleCricketSearchUrl; L41 \| function \| selectGoogleMatch; L64 \| class \| GoogleCricketWinProbabilityService; L137 \| const \| googleCricketWinProbability | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/pre-gev.service.ts | 966 | Y | L80 \| function \| archivedMatchInformation; L123 \| class \| PreGevService; L965 \| const \| preGevService | 2/0/0/6/0/0 | N |
| services/schedule-match-service/src/utils/cricket-driver-history.ts | 53 | N | L3 \| function \| latestDriverHistory | 0/0/0/3/0/0 | N |
| services/schedule-match-service/src/utils/cricket-fixture-context.ts | 24 | N | L4 \| function \| cricketFixtureContext | 0/0/0/1/0/0 | N |
| services/schedule-match-service/src/utils/cricket-performance-points.ts | 170 | N | L2 \| const \| PERFORMANCE_RULES; L56 \| type \| PointsFormat; L57 \| type \| PointsInnings; L74 \| function \| oversToLegalBalls; L79 \| function \| calculatePerformancePoints; L146 \| function \| eligibleCricketDriver; L153 \| function \| rankTeamPerformers; L167 \| function \| selectTeamPerformers | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/cricket-performance-scorecard.ts | 181 | N | L31 \| function \| scoreCompleteMatch | 2/0/0/1/0/0 | N |
| services/schedule-match-service/src/utils/cricket-pre-gev.ts | 1048 | Y | L3 \| type \| FormPip; L5 \| type \| PreGevTeamForm; L16 \| type \| PreGevH2h; L22 \| type \| PreGevIntelligence; L29 \| type \| PreGevWinProbability; L37 \| type \| PreGevWatchPlayer; L54 \| type \| PreGevFact; L59 \| type \| CricketPreGevDto; L76 \| function \| asRecord; L81 \| function \| asArray; L101 \| function \| unwrapMatchPreview; L107 \| function \| previewStats; L112 \| function \| previewMatchInfo; L117 \| function \| contestantsFromPreview; L144 \| function \| gameTypeIdFromPreview; L151 \| const \| T20_GAME_TYPE_IDS; L152 \| const \| ODI_GAME_TYPE_IDS; L153 \| const \| TEST_GAME_TYPE_IDS; L154 \| const \| HUNDRED_GAME_TYPE_IDS; L156 \| function \| isT20GameType; L161 \| function \| isOdiGameType; L165 \| function \| isTestGameType; L169 \| function \| isHundredGameType; L177 \| function \| relatedGameTypesForHistory; L218 \| function \| parseResultSequence; L226 \| function \| countWl; L241 \| function \| averageSeries; L265 \| function \| parseTeamForm; L296 \| function \| parseH2h; L314 \| function \| parseIntelligenceFromMa8; L358 \| function \| parsePlayersLast10; L395 \| function \| pe2FormatKeysForGameType; L406 \| type \| WatchCandidate; L414 \| function \| watchPlayerFromPe2; L505 \| function \| splitFromWinPredictionRows; L539 \| function \| parseCachedWinSplit; L568 \| function \| parseMa4WinProbability; L586 \| function \| parseMa21CricketWinProbability; L616 \| function \| parseMa4PredictedFirstInnings; L627 \| function \| parseMa9Facts; L655 \| function \| parseMa23Insights; L676 \| function \| intelligenceOrNull; L698 \| type \| HistoricalMeeting; L709 \| function \| inferCricketGameTypeId; L725 \| function \| cricketTeamsMatch; L765 \| function \| formFromMeetings; L790 \| function \| h2hFromMeetings; L822 \| function \| parseMa1Meetings; L885 \| const \| CRICKET_HOME_ADVANTAGE; L901 \| function \| mergeTeamForm; L940 \| function \| formHomeShare; L967 \| function \| winProbabilityFromHistory; L1000 \| function \| cricketMatchInformation; L1037 \| function \| cricketTossInformation | 0/0/0/1/0/0 | N |
| services/schedule-match-service/src/utils/cricket-rolling-form.ts | 77 | N | L10 \| function \| scorecardRuns; L36 \| function \| rollingEstimate; L68 \| function \| selectTeamRollingSeries | 0/0/0/1/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 17 | GET | /cricket/social-posts | inline-handler |
| 26 | GET | /matches/:matchId/driver-cards | inline-handler |
| 32 | GET | /matches/:matchId/player-card-stats | inline-handler |
| 40 | GET | /cricket/players | inline-handler |
| 43 | GET | /cricket/players/resolve | inline-handler |
| 46 | GET | /cricket/players/:playerId/peers | inline-handler |
| 49 | GET | /cricket/players/:playerId/metrics | inline-handler |
| 52 | GET | /cricket/teams/:teamId/rolling-form | inline-handler |
| 55 | GET | /cricket/teams/:teamId/metrics | inline-handler |
| 58 | GET | /cricket/teams/:teamId/matches/:matchId | inline-handler |
| 64 | GET | /schedule/leagues | inline-handler |
| 67 | GET | /schedule/home | inline-handler |
| 70 | GET | /schedule/trending | inline-handler |
| 74 | GET | /schedule/matches | inline-handler |
| 77 | GET | /schedule/standings | inline-handler |
| 80 | GET | /schedule/rankings | inline-handler |
| 83 | GET | /schedule/venue | inline-handler |
| 86 | GET | /matches/:matchId/lineups | inline-handler |
| 87 | GET | /matches/:matchId/rolling-form | inline-handler |
| 93 | GET | /matches/:matchId/driver-points | inline-handler |
| 99 | GET | /matches/:matchId/pre-gev | inline-handler |
| 100 | GET | /matches/:matchId/commentary | inline-handler |
| 101 | GET | /matches/:matchId/wagon-wheel | inline-handler |
| 102 | GET | /matches/:matchId/charts | inline-handler |
| 103 | GET | /matches/:matchId/pitch-report | inline-handler |
| 104 | PUT | /matches/:matchId/pitch-report | inline-handler |
| 105 | GET | /matches/:matchId/pitch-map | inline-handler |
| 106 | GET | /matches/:matchId/bowlers/:bowlerId/pitch-map | inline-handler |
| 109 | GET | /matches/:matchId/impact-metrics | inline-handler |
| 112 | GET | /matches/:matchId/scorecard | inline-handler |
| 117 | GET | /matches/:matchId | inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["schedule-match.routes.ts"]
 class M0 {
 }
 class M1["cache-registry.service.ts"]
 class M1 {
 }
 class M2["redis.config.ts"]
 class M2 {
  +awaitRedisReady()
 }
 class M3["cricket-player-metrics.controller.ts"]
 class M3 {
 }
 class M4["cricket-team-metrics.controller.ts"]
 class M4 {
 }
 class M5["leaderboard.controller.ts"]
 class M5 {
  <<Outlier>>
  <<Untyped>>
 }
 class M6["leagues.controller.ts"]
 class M6 {
 }
 class M7["match-features.controller.ts"]
 class M7 {
  <<Outlier>>
 }
 class M8["schedule-match.controller.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
  +canonicalCachedSchedule()
  +filterHomeDayPayload()
  +canonicalCachedMatchDetail()
  +utcToday()
 }
 class M9["standings.controller.ts"]
 class M9 {
  <<Outlier>>
 }
 class M10["venue.controller.ts"]
 class M10 {
 }
 class M11["match-feature.dto.ts"]
 class M11 {
  <<Outlier>>
  +mapScheduleMatchRow() FAT_96_LOC
  +mapPreMatchPerformers()
  +mapBestBowler()
  +mapMatchResult()
 }
 class M12["cricket-driver-cards.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +buildCricketDriverCards()
  +getCricketDriverCards()
  +player()
  +driverCardsScope()
 }
 class M13["cricket-player-card-stats.ts"]
 class M13 {
  <<Outlier>>
  <<Untyped>>
  +loadPlayerCardStats() FAT_99_LOC
  +loadDetailedPlayerCardStats()
  +archivedPlayerCardStats()
  +summarizeCardRecentForm()
 }
 class M14["cricket-social-posts.service.ts"]
 class M14 {
  <<Outlier>>
  <<Untyped>>
  +normalizeSocialPost()
  +parseCricketSocialMatchContext()
  +cricketFormat()
  +socialSearchQuery()
 }
 class M15["cricket-team-metrics.service.ts"]
 class M15 {
  <<Outlier>>
  <<Untyped>>
  +fixturesFrom()
  +selectContext()
  +teamMatches()
  +parseJson()
 }
 class M16["google-cricket-win-probability.service.ts"]
 class M16 {
  <<Outlier>>
  +selectGoogleMatch()
  +parseGoogleProbabilityTable()
  +googleCricketSearchUrl()
  +normalize()
 }
 class M17["pre-gev.service.ts"]
 class M17 {
  <<Outlier>>
  <<Untyped>>
  +archivedMatchInformation()
  +normalizedPlayerName()
  +isEmptyCache()
 }
 class M18["cricket-driver-history.ts"]
 class M18 {
  <<Outlier>>
  <<Untyped>>
  +latestDriverHistory()
 }
 class M19["cricket-fixture-context.ts"]
 class M19 {
  <<Outlier>>
  <<Untyped>>
  +cricketFixtureContext()
 }
 class M20["cricket-performance-points.ts"]
 class M20 {
  <<Outlier>>
  +calculatePerformancePoints() FAT_66_LOC
  +rankTeamPerformers()
  +eligibleCricketDriver()
  +oversToLegalBalls()
 }
 class M21["cricket-performance-scorecard.ts"]
 class M21 {
  <<Outlier>>
  <<Untyped>>
  +scoreCompleteMatch() FAT_150_LOC
  +empty()
  +integer()
  +list()
 }
 class M22["cricket-pre-gev.ts"]
 class M22 {
  <<Outlier>>
  <<Untyped>>
  +watchPlayerFromPe2() FAT_84_LOC
  +parseMa1Meetings() FAT_61_LOC
  +parseIntelligenceFromMa8()
  +cricketMatchInformation()
 }
 class M23["cricket-rolling-form.ts"]
 class M23 {
  <<Outlier>>
  <<Untyped>>
  +rollingEstimate()
  +scorecardRuns()
  +selectTeamRollingSeries()
  +asNumber()
 }
 M0 ..> M12 : import L1
 M0 ..> M17 : import L2
 M0 ..> M14 : import L3
 M0 ..> M11 : import L5
 M0 ..> M13 : import L6
 M0 ..> M6 : import L7
 M0 ..> M7 : import L8
 M0 ..> M8 : import L9
 M0 ..> M9 : import L10
 M0 ..> M5 : import L11
 M0 ..> M10 : import L12
 M0 ..> M3 : import L13
 M0 ..> M4 : import L14
 M1 ..> M2 : import L3
 M4 ..> M15 : import L13
 M5 ..> M1 : import L2
 M6 ..> M1 : import L2
 M7 ..> M1 : import L3
 M7 ..> M11 : import L12
 M7 ..> M17 : import L31
 M8 ..> M1 : import L5
 M8 ..> M11 : import L9
 M9 ..> M1 : import L2
 M10 ..> M1 : import L2
 M10 ..> M11 : import L6
 M12 ..> M20 : import L1
 M15 ..> M23 : import L5
 M15 ..> M22 : import L7
 M17 ..> M2 : import L2
 M17 ..> M19 : import L3
 M17 ..> M18 : import L4
 M17 ..> M21 : import L5
 M17 ..> M20 : import L6
 M17 ..> M22 : import L7
 M17 ..> M15 : import L8
 M17 ..> M23 : import L9
 M17 ..> M16 : import L10
 M17 ..> M1 : import L12
 M17 ..> M22 : import L20
 M18 ..> M22 : import L1
 M19 ..> M22 : import L1
 M21 ..> M20 : import L1
 M23 ..> M22 : import L1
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
 Logic["Inspected orchestration - A061"]:::outlier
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
| `false` at services/schedule-match-service/src/routes/schedule-match.routes.ts:L21 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'Valid matchId, home, away and ISO kickoff are required'` at services/schedule-match-service/src/routes/schedule-match.routes.ts:L21 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `true` at services/schedule-match-service/src/routes/schedule-match.routes.ts:L24 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `await cricketSocialPostsService.get(context)` at services/schedule-match-service/src/routes/schedule-match.routes.ts:L24 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `'Invalid match ID'` at services/schedule-match-service/src/routes/schedule-match.routes.ts:L28 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `await getCricketDriverCards(id.data)` at services/schedule-match-service/src/routes/schedule-match.routes.ts:L29 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `'Driver cards unavailable'` at services/schedule-match-service/src/routes/schedule-match.routes.ts:L30 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `await getPlayerCardStats(id.data, {preferSavedReplay:true})` at services/schedule-match-service/src/routes/schedule-match.routes.ts:L35 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `'Player match stats unavailable'` at services/schedule-match-service/src/routes/schedule-match.routes.ts:L36 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `await preGevService.getRollingForm(id.data)` at services/schedule-match-service/src/routes/schedule-match.routes.ts:L90 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `await preGevService.getDriverPoints(id.data)` at services/schedule-match-service/src/routes/schedule-match.routes.ts:L96 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/schedule-match-service/src/controllers/leaderboard.controller.ts:L115 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INVALID_LEADERBOARD_PARAMS', message: 'Invalid leaderboard parameters' }` at services/schedule-match-service/src/controllers/leaderboard.controller.ts:L116 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `data` at services/schedule-match-service/src/controllers/leagues.controller.ts:L26 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/schedule-match-service/src/controllers/leagues.controller.ts:L54 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to fetch leagues'` at services/schedule-match-service/src/controllers/leagues.controller.ts:L54 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `true` at services/schedule-match-service/src/controllers/match-features.controller.ts:L60 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `data` at services/schedule-match-service/src/controllers/match-features.controller.ts:L60 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `data.source === 'previous_match' ? 'Previous same-format match lineup; current XI not announced' : data.source === 'unavailable' ? 'Squad available; previous XI unavailable' : 'Confirmed match lineup'` at services/schedule-match-service/src/controllers/match-features.controller.ts:L61 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `true` at services/schedule-match-service/src/controllers/schedule-match.controller.ts:L120 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `data` at services/schedule-match-service/src/controllers/schedule-match.controller.ts:L120 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/schedule-match-service/src/controllers/schedule-match.controller.ts:L124 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'TRENDING_UNAVAILABLE', message: 'Trending temporarily unavailable' }` at services/schedule-match-service/src/controllers/schedule-match.controller.ts:L125 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INVALID_QUERY_PARAMS', message: 'Invalid query parameters' }` at services/schedule-match-service/src/controllers/schedule-match.controller.ts:L179 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INVALID_ARENA_RELATIONSHIP_ID', message: 'tournamentId and teamId must be valid identifiers' }` at services/schedule-match-service/src/controllers/schedule-match.controller.ts:L209 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INTERNAL_ERROR', message: 'An unexpected error occurred' }` at services/schedule-match-service/src/controllers/schedule-match.controller.ts:L254 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INVALID_ARENA_MATCH_ID', message: 'matchId is invalid' }` at services/schedule-match-service/src/controllers/schedule-match.controller.ts:L269 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'NOT_FOUND', message: 'Match not found' }` at services/schedule-match-service/src/controllers/schedule-match.controller.ts:L297 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `detailsFromLiveOptaScorecard(matchId, liveScorecard)` at services/schedule-match-service/src/controllers/schedule-match.controller.ts:L379 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | Y |
| `detailsFromLiveOptaScorecard(matchId, recovered.scorecard)` at services/schedule-match-service/src/controllers/schedule-match.controller.ts:L384 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | Y |
| `{ code: 'NOT_FOUND', message: 'Scorecard not found' }` at services/schedule-match-service/src/controllers/schedule-match.controller.ts:L389 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `details` at services/schedule-match-service/src/controllers/schedule-match.controller.ts:L392 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/schedule-match-service/src/controllers/standings.controller.ts:L112 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INVALID_STANDINGS_PARAMS', message: 'Invalid standings parameters' }` at services/schedule-match-service/src/controllers/standings.controller.ts:L113 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["schedule-match.routes.ts"]:::outlier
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
| A061-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/controllers/leaderboard.controller.ts:L16 | LeaderboardController.getLeaderboard | 104 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A061-02 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/controllers/leaderboard.controller.ts:L57 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A061-03 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/controllers/match-features.controller.ts:L1 | match-features.controller.ts | 506 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A061-04 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/controllers/schedule-match.controller.ts:L1 | schedule-match.controller.ts | 404 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A061-05 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/controllers/schedule-match.controller.ts:L108 | source type boundary | EXPLICIT_ANY=1; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A061-06 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/controllers/schedule-match.controller.ts:L108 | responses | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A061-07 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/controllers/standings.controller.ts:L17 | StandingsController.getStandings | 100 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A061-08 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/dtos/match-feature.dto.ts:L1 | match-feature.dto.ts | 535 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A061-09 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-driver-cards.ts:L4 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A061-10 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/cricket-driver-cards.ts:L89 | retryAt | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A061-11 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/cricket-player-card-stats.ts:L1 | cricket-player-card-stats.ts | 351 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A061-12 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-player-card-stats.ts:L10 | source type boundary | EXPLICIT_ANY=22; NON_NULL_ASSERT=8 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A061-13 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/cricket-player-card-stats.ts:L253 | responses, previous | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A061-14 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/cricket-social-posts.service.ts:L123 | CricketSocialPostsService.load | 76 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A061-15 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-social-posts.service.ts:L66 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A061-16 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L1 | cricket-team-metrics.service.ts | 1124 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A061-17 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L349 | source type boundary | NON_NULL_ASSERT=23 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A061-18 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/cricket-team-metrics.service.ts:L236 | pendingFeeds, inFlight, rollingJobs, formatJobs | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A061-19 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/google-cricket-win-probability.service.ts:L66 | pending | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A061-20 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/pre-gev.service.ts:L1 | pre-gev.service.ts | 966 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A061-21 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/pre-gev.service.ts:L164 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=6 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A061-22 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/pre-gev.service.ts:L134 | #driverLoads, rollingJobs | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A061-23 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/cricket-driver-history.ts:L40 | source type boundary | NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A061-24 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/cricket-fixture-context.ts:L8 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A061-25 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/utils/cricket-performance-points.ts:L79 | calculatePerformancePoints | 66 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A061-26 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/utils/cricket-performance-scorecard.ts:L31 | scoreCompleteMatch | 150 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A061-27 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/cricket-performance-scorecard.ts:L7 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A061-28 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/utils/cricket-pre-gev.ts:L1 | cricket-pre-gev.ts | 1048 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A061-29 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/cricket-pre-gev.ts:L985 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A061-30 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/cricket-rolling-form.ts:L51 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A061-01, A061-02, A061-03, A061-04, A061-05, A061-06, A061-07, A061-08, A061-09, A061-10, A061-11, A061-12, A061-13, A061-14, A061-15, A061-16, A061-17, A061-18, A061-19, A061-20, A061-21, A061-22, A061-23, A061-24, A061-25, A061-26, A061-27, A061-28, A061-29, A061-30. State maps to A061-06, A061-10, A061-13, A061-18, A061-19, A061-22.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.get(sourceCacheKey(key)) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/cache/cache-registry.service.ts:L28 |
| CACHE | redisClient.set(sourceCacheKey(key)) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/cache/cache-registry.service.ts:L76 |
| CACHE | redisClient.del(sourceCacheKey(key)) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/cache/cache-registry.service.ts:L87 |
| RELATIONAL_DB | uuidById.get(archiveId) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-card-stats.ts:L164 |
| OBJECT_STORE | store.get(player.playerId) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-player-card-stats.ts:L192 |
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
| CACHE | redis.get(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/google-cricket-win-probability.service.ts:L97 |
| CACHE | redis.set(ˋ${key}:pollˋ) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/google-cricket-win-probability.service.ts:L110 |
| CACHE | redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/google-cricket-win-probability.service.ts:L128 |
| RELATIONAL_DB | this.#supabase.from('matches') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/pre-gev.service.ts:L591 |
| RELATIONAL_DB | this.#supabase.from('matches') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/pre-gev.service.ts:L594 |
| RELATIONAL_DB | this.#supabase.from('players') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/pre-gev.service.ts:L879 |
| RELATIONAL_DB | this.#supabase.from('players') | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/pre-gev.service.ts:L891 |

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
| services/schedule-match-service/src/routes/schedule-match.routes.ts | ff5784d4ffe24a1ceb59acf6ce4212984db2a5ae65ad86be195489d8ab0c3164 |
| services/schedule-match-service/src/cache/cache-registry.service.ts | 80353ddfeab59679256a9acda72c2bc6c31ed2e85f9ec8f9e89cc3c2a181479c |
| services/schedule-match-service/src/config/redis.config.ts | 78412eea36830f19758252a90f190f3b2ee9ea4418e14d8483761f4d276f9d58 |
| services/schedule-match-service/src/controllers/cricket-player-metrics.controller.ts | d6ec2a8a573c99cfd783c2b900c5b300305a132d62fd226e9ab58cfceda1c69c |
| services/schedule-match-service/src/controllers/cricket-team-metrics.controller.ts | cfc9993febc7cbd3d769485f7c1b467663076d00eae04d188a099a2144e5d8b3 |
| services/schedule-match-service/src/controllers/leaderboard.controller.ts | 9fd5ebc21a8b0f1a9a16367bf165189480b66e0fa792e6cd099c9a5e1a39fd9f |
| services/schedule-match-service/src/controllers/leagues.controller.ts | 4558d84371db6b3bdc22dcb5dfbfa82ca83e3364329af812cafbdf1479a5a4fc |
| services/schedule-match-service/src/controllers/match-features.controller.ts | f461c0979fab7a910b298efc846ab4d99f353203c88a62ac78cd0b0fa6a67f6c |
| services/schedule-match-service/src/controllers/schedule-match.controller.ts | 5430f41e24f9c851fc94cf95f69a4e446cbe897cd63cfdabf31f5dfd3dec4af6 |
| services/schedule-match-service/src/controllers/standings.controller.ts | a8528a86b3942d8f8ef5f44514804cad80e5c94b599088096c962b372d27bb44 |
| services/schedule-match-service/src/controllers/venue.controller.ts | 50090c68ac6455622203861a59b95b377cb022eafb651bc21559c3f284f0c1dc |
| services/schedule-match-service/src/dtos/match-feature.dto.ts | 592eb325e66caf3df2f965c527f6edaf1e54735ce042337d2a476810e69c97b8 |
| services/schedule-match-service/src/services/cricket-driver-cards.ts | 924f86f26cff3d8dd94cca2fdf8db9c65e3f9698f0fbd2a8a2c5e75a3598034d |
| services/schedule-match-service/src/services/cricket-player-card-stats.ts | cf5f94d23310744bd6eab767eee753c1cc609159d36ca313cf2690faae515622 |
| services/schedule-match-service/src/services/cricket-social-posts.service.ts | 0a7e3286d68d0269147974b8b3e2956424fbd691676e6dd57e3317c13de9e44e |
| services/schedule-match-service/src/services/cricket-team-metrics.service.ts | 9c6d2301cb86f9436bbc760712aa337459552933f0553857cdd30085adb0f5bb |
| services/schedule-match-service/src/services/google-cricket-win-probability.service.ts | ac1945badd36763e1593be0c70e6544d8af6856fdcee277395105699a2579fc5 |
| services/schedule-match-service/src/services/pre-gev.service.ts | f2041a838741c80636df6a52b04df36de97126a6daf4158740bf59a615dd48fd |
| services/schedule-match-service/src/utils/cricket-driver-history.ts | 91b1380be1437f965a3edcb7e6ccceb81bd0a53af90f17dbe6f4378f20559e17 |
| services/schedule-match-service/src/utils/cricket-fixture-context.ts | bbc5ebb7fbc300cdd790c6d642706bf302e4370f22b14b0caa1174c098de6e57 |
| services/schedule-match-service/src/utils/cricket-performance-points.ts | 627d471ae5b9c237f9f180a4794577d635c5b4178f8a6b79ff9f46083c51f02c |
| services/schedule-match-service/src/utils/cricket-performance-scorecard.ts | 7e17390cfaa541dbb5b3c59f640945a80309950eb4ac1390fb3d2738cd40f551 |
| services/schedule-match-service/src/utils/cricket-pre-gev.ts | cd5b014c7917b1f587833867b7cb3bf3b53a033ae53f8150656b879fa279fd9b |
| services/schedule-match-service/src/utils/cricket-rolling-form.ts | da31c50eea3bd8f08fa843f231cbdf5f6a179933e43d787cd36e7c5bb6c17ec9 |
