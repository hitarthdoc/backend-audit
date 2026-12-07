# football-schedule.routes.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "routes-football-schedule-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: match-schedule
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/routes/football-schedule.routes.ts"
  - "services/football-service/src/cache/football-schedule.keys.ts"
  - "services/football-service/src/config/env.config.ts"
  - "services/football-service/src/config/redis.config.ts"
  - "services/football-service/src/controllers/football-leaderboard.controller.ts"
  - "services/football-service/src/controllers/football-schedule.controller.ts"
  - "services/football-service/src/integrations/sdapi.client.ts"
  - "services/football-service/src/services/football-app-players.service.ts"
  - "services/football-service/src/services/football-competition-priority.ts"
  - "services/football-service/src/services/football-f24-match-filter.ts"
  - "services/football-service/src/services/football-home-schedule.service.ts"
  - "services/football-service/src/services/football-leaderboard.service.ts"
  - "services/football-service/src/services/football-match-venue.ts"
  - "services/football-service/src/services/football-player-names.ts"
  - "services/football-service/src/services/football-standings.service.ts"
  - "services/football-service/src/services/match-calendar.service.ts"
  - "services/football-service/src/services/match-social-posts.service.ts"
  - "services/football-service/src/services/match-social-sources.ts"
  - "services/football-service/src/utils/football-competition-name.ts"
  - "services/football-service/src/utils/football-placeholder-team.ts"
  - "services/football-service/src/utils/logger.ts"
  - "services/football-service/src/utils/official-social-search.ts"
  - "services/football-service/src/utils/sdapi-contestant.ts"
  - "services/football-service/src/utils/social-post-cache.ts"
unattached_dependencies:
  - "services/football-service/src/integrations/sdapi.client.ts:L1 \u2192 ./sdapi-request-context \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L3 \u2192 ./sdapi-archive-index.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L8 \u2192 ../cache/compressed-json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L11 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-app-players.service.ts:L6 \u2192 ../utils/pre-match-squad \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-f24-match-filter.ts:L1 \u2192 ../integrations/opta-archive-source \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-f24-match-filter.ts:L2 \u2192 ./captured-opta-f24-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-f24-match-filter.ts:L3 \u2192 ./opta-archive-fixtures \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-f24-match-filter.ts:L4 \u2192 ./live-f24-event-store.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L1 \u2192 ../utils/optional-feed \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-schedule.service.ts:L2 \u2192 ./football-player-card-value \u2014 UNKNOWN (file not attached)"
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
  - "services/football-service/src/services/football-leaderboard.service.ts:L2 \u2192 ./football-metrics.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L18 \u2192 ./football-leaderboard-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L27 \u2192 ./football-player-match-aggregation \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L28 \u2192 ./football-season-metrics-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-standings.service.ts:L2 \u2192 ./football-cache-readiness \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-standings.service.ts:L18 \u2192 ./football-standings-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/match-calendar.service.ts:L31 \u2192 ./football-motm \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--routes-football-schedule-routes-audit.txt](../evidence/football-service--routes-football-schedule-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/routes/football-schedule.routes.ts | 57 | N | L8 \| const \| footballScheduleRouter | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/football-schedule.keys.ts | 6 | N | L1 \| const \| FOOTBALL_HOME_ENVELOPE_VERSION; L3 \| function \| footballHomeRecoveryKey | 0/0/0/0/0/0 | N |
| services/football-service/src/config/env.config.ts | 130 | N | L129 \| const \| env | 0/0/0/0/0/0 | N |
| services/football-service/src/config/redis.config.ts | 44 | N | L8 \| const \| redisClient; L32 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/football-service/src/controllers/football-leaderboard.controller.ts | 90 | N | L17 \| class \| FootballLeaderboardController; L89 \| const \| footballLeaderboardController | 0/0/0/0/0/0 | N |
| services/football-service/src/controllers/football-schedule.controller.ts | 84 | N | L13 \| class \| FootballScheduleController; L83 \| const \| footballScheduleController | 0/0/0/0/0/0 | N |
| services/football-service/src/integrations/sdapi.client.ts | 1598 | Y | L13 \| class \| SdapiEntitlementError; L23 \| const \| MA21_LIVE_WIN_PROBABILITY_PATH; L25 \| function \| sdapiMa21Url; L29 \| function \| sdapiMa21FxUrl; L34 \| const \| TM1_TEAM_MATCHES_LOOKBACK_DAYS; L36 \| const \| TM1_H2H_LOOKBACK_DAYS; L37 \| const \| MATCH_CALENDAR_LOOKBACK_DAYS; L38 \| const \| MATCH_CALENDAR_LOOKAHEAD_DAYS; L42 \| function \| sdapiSoccerdataBase; L52 \| function \| sdapiInjuriesUrl; L65 \| function \| sdapiTeamMatchesUrl; L93 \| function \| sdapiMatchCalendarUrl; L106 \| function \| collectSdapiMatches; L112 \| const \| SDAPI_MATCHES_PAGE_SIZE; L113 \| const \| SDAPI_MATCHES_MAX_PAGES; L114 \| const \| SDAPI_UNFILTERED_MATCH_SCAN_MAX_PAGE; L117 \| function \| sdapiMatchesDateWindowUrl; L128 \| function \| sdapiMatchesPageUrl; L132 \| function \| sdapiMatchDay; L139 \| function \| sdapiMatchId; L144 \| function \| sdapiShiftUtcDay; L150 \| function \| sdapiMatchesInDateWindow; L166 \| const \| SDAPI_DATE_WINDOW_NEAR_DAYS; L168 \| function \| sdapiDateWindowMissedNearTerm; L228 \| function \| isSdapiRosterCacheKey; L233 \| function \| isSdapiPlayerCareerCacheKey; L267 \| function \| sdapiFinishedMatchCacheTtlSec; L278 \| function \| sdapiFeedCacheTtlSec; L285 \| function \| sdapiMatchesDateRange; L291 \| function \| sdapiDateRangesOverlap; L308 \| type \| SdapiFeedOutcome; L333 \| class \| SdapiClient; L1597 \| const \| sdapiClient | 2/0/0/10/0/0 | N |
| services/football-service/src/services/football-app-players.service.ts | 506 | Y | L33 \| type \| FootballAppPlayer; L55 \| type \| FootballAppManager; L83 \| function \| homeTeamsFromSchedule; L186 \| function \| parseSquadPersons; L224 \| function \| parseSquadPersonIdentities; L268 \| function \| parseLoanedOutPlayers; L291 \| function \| parseSquadManagers; L333 \| class \| FootballAppPlayersService; L505 \| const \| footballAppPlayersService | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-competition-priority.ts | 246 | N | L12 \| const \| FOOTBALL_EPL_PRIORITY; L13 \| const \| FOOTBALL_UCL_PRIORITY; L14 \| const \| FOOTBALL_EUROPA_PRIORITY; L15 \| const \| FOOTBALL_CHAMPIONSHIP_PRIORITY; L16 \| const \| FOOTBALL_DEFAULT_PRIORITY; L74 \| type \| FootballCompetitionInput; L96 \| function \| parsePriorityCompetitionIds; L123 \| function \| getFootballCompetitionPriority; L153 \| function \| isPremierLeagueCompetition; L158 \| function \| footballF24CompetitionLabel; L167 \| function \| isFootballPriorityCompetition; L176 \| function \| sameFootballCompetition; L202 \| type \| RankableFootballMatch; L218 \| function \| orderFootballMatchesByLivePriority | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-f24-match-filter.ts | 129 | N | L11 \| function \| footballFixtureIsFuture; L34 \| class \| FootballF24MatchFilter; L92 \| function \| isFootballF24Object; L101 \| const \| footballF24MatchFilter; L117 \| function \| filterFootballF24Schedule | 0/0/0/1/0/0 | N |
| services/football-service/src/services/football-home-schedule.service.ts | 1207 | Y | L57 \| type \| FootballHomeSchedule; L71 \| type \| FootballScheduleMode; L73 \| type \| FootballHomeScheduleOptions; L77 \| type \| FootballCalendarReader; L85 \| type \| LiveF24ScheduleOverlay; L89 \| type \| LiveScoreReader; L94 \| function \| hasFootballScore; L101 \| function \| hydrateLiveFootballScores; L152 \| function \| footballMatchKickoffMs; L163 \| function \| footballScheduleRowIsLiveNow; L196 \| function \| footballScheduleDay; L213 \| function \| retainFootballDriverFees; L223 \| const \| DEFAULT_FOOTBALL_SCHEDULE_DAYS; L224 \| const \| MAX_FOOTBALL_SCHEDULE_DAYS; L225 \| const \| LIVE_SCORE_FETCH_CONCURRENCY; L234 \| type \| HomeScheduleCache; L239 \| function \| footballHomeEnvelopeKey; L251 \| function \| footballHomeLastGoodKey; L259 \| function \| homeScheduleHasMatches; L268 \| function \| homeScheduleLooksCurrent; L295 \| const \| FOOTBALL_LEAGUE_LOOKBACK_DAYS; L297 \| function \| footballLeagueScheduleAnchor; L301 \| function \| homeEnvelopeTtlSeconds; L313 \| function \| uniqueScheduleMatches; L329 \| function \| isValidScheduleDate; L335 \| function \| parseScheduleDays; L343 \| function \| parseScheduleMode; L421 \| class \| FootballHomeScheduleService; L1177 \| const \| footballHomeScheduleService | 0/0/0/8/0/0 | N |
| services/football-service/src/services/football-leaderboard.service.ts | 673 | Y | L31 \| type \| FootballLeaderboardLeague; L39 \| type \| FootballLeaderboardScreen; L62 \| function \| footballLeaderboardCacheKey; L71 \| function \| footballLeaderboardLeaguesCacheKey; L110 \| class \| FootballLeaderboardService; L666 \| const \| footballLeaderboardService | 0/0/0/7/0/0 | N |
| services/football-service/src/services/football-match-venue.ts | 44 | N | L3 \| function \| footballMatchVenue; L14 \| class \| FootballMatchVenueReader | 2/0/0/1/0/0 | N |
| services/football-service/src/services/football-player-names.ts | 206 | N | L4 \| type \| NameRow; L12 \| function \| footballNameKey; L23 \| function \| pickFootballShortName; L41 \| function \| footballProfileDisplayName; L51 \| function \| footballCardDisplayName; L67 \| class \| FootballPlayerNames; L136 \| const \| footballPlayerNames; L140 \| function \| attachFootballPlayerNames | 4/0/0/3/0/0 | N |
| services/football-service/src/services/football-standings.service.ts | 430 | Y | L26 \| type \| FootballStandingsLeague; L34 \| type \| FootballStandingsScreen; L57 \| function \| footballStandingsCacheKey; L66 \| function \| footballStandingsLeaguesCacheKey; L95 \| class \| FootballStandingsService; L424 \| const \| footballStandingsService | 0/0/0/3/0/0 | N |
| services/football-service/src/services/match-calendar.service.ts | 659 | Y | L33 \| type \| MatchSummaryItem; L119 \| type \| FootballCalendarResult; L127 \| const \| FOOTBALL_CALENDAR_LOOKBACK_DAYS; L128 \| const \| FOOTBALL_CALENDAR_FORWARD_DAYS; L138 \| type \| CalendarMatchFetcher; L143 \| type \| CalendarRedis; L161 \| function \| calendarSlateMissedNearTerm; L174 \| function \| footballCalendarWindow; L185 \| function \| footballRawCalendarKey; L196 \| function \| parseCalendarMatchList; L236 \| function \| optaMatchIsInPlay; L247 \| function \| formatMatchSummary; L391 \| class \| MatchCalendarService; L658 \| const \| matchCalendarService | 2/0/0/2/0/0 | N |
| services/football-service/src/services/match-social-posts.service.ts | 218 | N | L5 \| type \| SocialMatchContext; L8 \| type \| MatchSocialPost; L37 \| function \| parseSocialMatchContext; L50 \| function \| socialSearchQuery; L71 \| function \| normalizeSocialPost; L121 \| class \| MatchSocialPostsService; L217 \| const \| matchSocialPostsService | 4/0/0/0/0/0 | N |
| services/football-service/src/services/match-social-sources.ts | 52 | N | L6 \| function \| officialTeamHandle; L9 \| function \| socialSources; L29 \| function \| sourceSearch; L33 \| function \| rankSocialPosts; L39 \| function \| selectSocialPosts | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/football-competition-name.ts | 89 | N | L44 \| function \| normalizeFootballCompetitionName; L77 \| function \| foldFootballCompetitionKey | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/football-placeholder-team.ts | 50 | N | L9 \| function \| foldFootballTeamLabel; L18 \| function \| isFootballPlaceholderTeamName; L23 \| function \| footballNamesFromDescription; L35 \| function \| isUnresolvedFootballMatch | 0/0/0/1/0/0 | N |
| services/football-service/src/utils/logger.ts | 15 | N | L3 \| const \| logger | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/official-social-search.ts | 72 | N | L3 \| function \| officialSocialSearch | 10/0/0/0/0/0 | N |
| services/football-service/src/utils/sdapi-contestant.ts | 183 | N | L3 \| function \| contestantSide; L14 \| function \| contestantList; L26 \| function \| findContestant; L41 \| function \| contestantId; L47 \| function \| contestantName; L55 \| function \| contestantCode; L67 \| function \| teamMatchList; L93 \| function \| isCompletedFootballStatus; L99 \| function \| readOptaMatchScore; L125 \| function \| matchContestantSides; L150 \| function \| contestantKey; L156 \| function \| teamPlayedSide; L175 \| function \| previousMeetingList | 3/0/0/0/0/0 | N |
| services/football-service/src/utils/social-post-cache.ts | 175 | N | L2 \| type \| SocialResult; L7 \| type \| SocialSnapshot; L8 \| type \| SocialPostStore; L17 \| class \| SocialPostCache; L156 \| const \| redisSocialPostStore | 5/0/0/4/0/0 | N |

## 1.2 Pre-flight verification log

- services/football-service/src/integrations/sdapi.client.ts:L253 SDAPI_FINISHED_MATCH_STATUSES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L21 EPL_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L28 UCL_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L36 EUROPA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L44 CHAMPIONSHIP_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-f24-match-filter.ts:L100 captured: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-player-names.ts:L138 SKIP: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/football-competition-name.ts:L25 LA_LIGA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/football-placeholder-team.ts:L1 PLACEHOLDER_NAMES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 10 | GET | /social-posts | inline-handler |
| 39 | GET | /home | inline-handler |
| 42 | GET | /home/players | inline-handler |
| 45 | GET | /home/managers | inline-handler |
| 48 | GET | /leagues | inline-handler |
| 51 | GET | /rankings | inline-handler |
| 54 | GET | /standings | inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["football-schedule.routes.ts"]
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
 class M4["football-leaderboard.controller.ts"]
 class M4 {
  +parsePage()
  +competitionId()
 }
 class M5["football-schedule.controller.ts"]
 class M5 {
 }
 class M6["sdapi.client.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
  +sdapiTeamMatchesUrl()
  +sdapiDateWindowMissedNearTerm()
  +sdapiInjuriesUrl()
  +sdapiMatchCalendarUrl()
 }
 class M7["football-app-players.service.ts"]
 class M7 {
  <<Outlier>>
  +collectNamedPeople()
  +parseSquadPersons()
  +parseSquadManagers()
  +parseSquadPersonIdentities()
 }
 class M8["football-competition-priority.ts"]
 class M8 {
  +getFootballCompetitionPriority()
  +orderFootballMatchesByLivePriority()
  +sameFootballCompetition()
  +parsePriorityCompetitionIds()
 }
 class M9["football-f24-match-filter.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +footballFixtureIsFuture()
  +filterFootballF24Schedule()
  +isFootballF24Object()
 }
 class M10["football-home-schedule.service.ts"]
 class M10 {
  <<Outlier>>
  <<Untyped>>
  +hydrateLiveFootballScores()
  +summaryFromLiveF24()
  +homeScheduleLooksCurrent()
  +uniqueScheduleMatches()
 }
 class M11["football-leaderboard.service.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
  +pickFormMatchIds()
  +nearestDistance()
  +contestantIdForLeader()
  +emptyScreen()
 }
 class M12["football-match-venue.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +footballMatchVenue()
 }
 class M13["football-player-names.ts"]
 class M13 {
  <<Outlier>>
  <<Untyped>>
  +attachFootballPlayerNames() FAT_66_LOC
  +pickFootballShortName()
  +footballCardDisplayName()
  +footballNameKey()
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
 class M15["match-calendar.service.ts"]
 class M15 {
  <<Outlier>>
  <<Untyped>>
  +formatMatchSummary() FAT_91_LOC
  +paginateCalendar()
  +parseCalendarMatchList()
  +calendarSlateMissedNearTerm()
 }
 class M16["match-social-posts.service.ts"]
 class M16 {
  <<Outlier>>
  <<Untyped>>
  +normalizeSocialPost()
  +parseSocialMatchContext()
  +socialSearchQuery()
  +imageUrl()
 }
 class M17["match-social-sources.ts"]
 class M17 {
  +socialSources()
  +selectSocialPosts()
  +rankSocialPosts()
  +sourceSearch()
 }
 class M18["football-competition-name.ts"]
 class M18 {
  +normalizeFootballCompetitionName()
  +foldFootballCompetitionKey()
  +fold()
  +stripCompetitionId()
 }
 class M19["football-placeholder-team.ts"]
 class M19 {
  <<Outlier>>
  <<Untyped>>
  +isUnresolvedFootballMatch()
  +footballNamesFromDescription()
  +foldFootballTeamLabel()
  +isFootballPlaceholderTeamName()
 }
 class M20["logger.ts"]
 class M20 {
 }
 class M21["official-social-search.ts"]
 class M21 {
  <<Outlier>>
  <<Untyped>>
  +officialSocialSearch() FAT_69_LOC
 }
 class M22["sdapi-contestant.ts"]
 class M22 {
  <<Outlier>>
  <<Untyped>>
  +readOptaMatchScore()
  +matchContestantSides()
  +teamMatchList()
  +teamPlayedSide()
 }
 class M23["social-post-cache.ts"]
 class M23 {
  <<Outlier>>
  <<Untyped>>
  +bounded()
  +unavailable()
 }
 M0 ..> M5 : import L2
 M0 ..> M4 : import L3
 M0 ..> M16 : import L4
 M0 ..> M15 : import L5
 M0 ..> M10 : import L6
 M3 ..> M2 : import L3
 M3 ..> M20 : import L4
 M4 ..> M13 : import L1
 M4 ..> M11 : import L3
 M4 ..> M14 : import L4
 M4 ..> M10 : import L5
 M4 ..> M20 : import L6
 M5 ..> M13 : import L1
 M5 ..> M9 : import L2
 M5 ..> M7 : import L4
 M5 ..> M10 : import L5
 M5 ..> M20 : import L11
 M6 ..> M2 : import L6
 M6 ..> M3 : import L7
 M6 ..> M20 : import L9
 M6 ..> M22 : import L10
 M7 ..> M2 : import L2
 M7 ..> M3 : import L3
 M7 ..> M6 : import L4
 M7 ..> M20 : import L5
 M7 ..> M8 : import L20
 M7 ..> M10 : import L25
 M9 ..> M15 : import L5
 M9 ..> M10 : import L6
 M10 ..> M12 : import L7
 M10 ..> M1 : import L10
 M10 ..> M2 : import L12
 M10 ..> M3 : import L13
 M10 ..> M6 : import L14
 M10 ..> M22 : import L15
 M10 ..> M19 : import L16
 M10 ..> M20 : import L17
 M10 ..> M15 : import L18
 M10 ..> M8 : import L24
 M11 ..> M2 : import L3
 M11 ..> M3 : import L4
 M11 ..> M6 : import L5
 M11 ..> M18 : import L6
 M11 ..> M8 : import L7
 M11 ..> M10 : import L11
 M11 ..> M15 : import L29
 M12 ..> M15 : import L1
 M13 ..> M2 : import L1
 M14 ..> M2 : import L3
 M14 ..> M3 : import L4
 M14 ..> M6 : import L5
 M14 ..> M18 : import L6
 M14 ..> M8 : import L7
 M14 ..> M10 : import L11
 M14 ..> M15 : import L24
 M15 ..> M12 : import L1
 M15 ..> M1 : import L3
 M15 ..> M2 : import L4
 M15 ..> M6 : import L5
 M15 ..> M3 : import L8
 M15 ..> M18 : import L9
 M15 ..> M19 : import L10
 M15 ..> M20 : import L15
 M15 ..> M8 : import L16
 M15 ..> M22 : import L22
 M16 ..> M21 : import L1
 M16 ..> M23 : import L2
 M16 ..> M17 : import L3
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
 Logic["Inspected orchestration - A022"]:::outlier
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
| `false` at services/football-service/src/routes/football-schedule.routes.ts:L14 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'Valid matchId, home, away and ISO kickoff are required'` at services/football-service/src/routes/football-schedule.routes.ts:L14 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `true` at services/football-service/src/routes/football-schedule.routes.ts:L36 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `data` at services/football-service/src/routes/football-schedule.routes.ts:L36 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/football-service/src/controllers/football-leaderboard.controller.ts:L21 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'date must be YYYY-MM-DD'` at services/football-service/src/controllers/football-leaderboard.controller.ts:L21 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to load football leagues'` at services/football-service/src/controllers/football-leaderboard.controller.ts:L42 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to load football leaderboard'` at services/football-service/src/controllers/football-leaderboard.controller.ts:L63 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to load football points table'` at services/football-service/src/controllers/football-leaderboard.controller.ts:L84 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/football-service/src/controllers/football-schedule.controller.ts:L20 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'date must be YYYY-MM-DD, days must be an integer from 1 to 90, and mode must be home or schedule'` at services/football-service/src/controllers/football-schedule.controller.ts:L21 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to load football home schedule'` at services/football-service/src/controllers/football-schedule.controller.ts:L32 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'date must be YYYY-MM-DD and days must be an integer from 1 to 45'` at services/football-service/src/controllers/football-schedule.controller.ts:L42 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to load football app players'` at services/football-service/src/controllers/football-schedule.controller.ts:L55 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to load football app managers'` at services/football-service/src/controllers/football-schedule.controller.ts:L78 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["football-schedule.routes.ts"]:::outlier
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
| A022-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L1 | sdapi.client.ts | 1598 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A022-02 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/sdapi.client.ts:L133 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=10 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A022-03 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L345 | forbiddenFeeds, tokenRequests, tokenRetryAfter, feedRequests | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A022-04 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-app-players.service.ts:L1 | football-app-players.service.ts | 506 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A022-05 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-app-players.service.ts:L334 | inFlightRoster, inFlightManagers | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A022-06 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-f24-match-filter.ts:L83 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A022-07 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-f24-match-filter.ts:L35 | cache, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A022-08 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-home-schedule.service.ts:L1 | football-home-schedule.service.ts | 1207 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A022-09 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-home-schedule.service.ts:L219 | source type boundary | NON_NULL_ASSERT=8 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A022-10 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-home-schedule.service.ts:L422 | inFlight, fixtureCatalogWrites, fixtureCatalogReads, responseEnrichments, cachedRefreshes, cachedRefreshedAt, pendingResultAwards, pendingResultAwardWorkers, recentResultAwardAttempts, watchRefreshAt | 10 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A022-11 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-leaderboard.service.ts:L1 | football-leaderboard.service.ts | 673 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A022-12 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-leaderboard.service.ts:L184 | source type boundary | NON_NULL_ASSERT=7 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A022-13 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-leaderboard.service.ts:L111 | #retainedRefresh, #retainedRefreshAt, #enrichments | 3 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A022-14 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-match-venue.ts:L5 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A022-15 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-match-venue.ts:L15 | entries, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A022-16 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-player-names.ts:L140 | attachFootballPlayerNames | 66 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A022-17 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-names.ts:L143 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A022-18 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-player-names.ts:L68 | cache, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A022-19 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-standings.service.ts:L1 | football-standings.service.ts | 430 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A022-20 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-standings.service.ts:L150 | source type boundary | NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A022-21 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-standings.service.ts:L96 | #retainedRefresh, #retainedRefreshAt | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A022-22 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L1 | match-calendar.service.ts | 659 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A022-23 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/match-calendar.service.ts:L212 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A022-24 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L392 | inFlight | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A022-25 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/match-social-posts.service.ts:L130 | MatchSocialPostsService.load | 86 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A022-26 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/match-social-posts.service.ts:L71 | source type boundary | EXPLICIT_ANY=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A022-27 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/football-placeholder-team.ts:L30 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A022-28 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/utils/official-social-search.ts:L3 | officialSocialSearch | 69 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A022-29 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/official-social-search.ts:L9 | source type boundary | EXPLICIT_ANY=10 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A022-30 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/sdapi-contestant.ts:L67 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A022-31 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/social-post-cache.ts:L4 | source type boundary | EXPLICIT_ANY=5; NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A022-32 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/utils/social-post-cache.ts:L18 | entries, pending, hydrating | 3 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |

Diagram outlier parity: Module/Logic maps to A022-01, A022-02, A022-03, A022-04, A022-05, A022-06, A022-07, A022-08, A022-09, A022-10, A022-11, A022-12, A022-13, A022-14, A022-15, A022-16, A022-17, A022-18, A022-19, A022-20, A022-21, A022-22, A022-23, A022-24, A022-25, A022-26, A022-27, A022-28, A022-29, A022-30, A022-31, A022-32. State maps to A022-03, A022-05, A022-07, A022-10, A022-13, A022-15, A022-18, A022-21, A022-24, A022-32.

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
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-app-players.service.ts:L357 |
| CACHE | cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-app-players.service.ts:L360 |
| CACHE | cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-app-players.service.ts:L362 |
| CACHE | redisClient.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-app-players.service.ts:L419 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-app-players.service.ts:L428 |
| CACHE | this.cache.get(this.key(match)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-f24-match-filter.ts:L49 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-f24-match-filter.ts:L78 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-f24-match-filter.ts:L84 |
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
| CACHE | this.cache.get(keyOf(key)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L78 |
| CACHE | this.cache.get(k) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L85 |
| CACHE | this.cache.get(keyOf(k)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L104 |
| CACHE | this.cache.set(keyOf(k)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L125 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L251 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L267 |
| CACHE | this.cache.set(sourceCacheKey(ˋfootball:retained:standings:v1:${id}:${value.pagination.page}:${value.pagination.limit}ˋ)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L270 |
| CACHE | this.cache.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L280 |
| CACHE | this.cache.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-standings.service.ts:L293 |
| CACHE | this.redis.del(ˋ${cacheKey}:recoveredˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L497 |
| CACHE | this.redis.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L600 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L614 |
| CACHE | this.redis.set(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L622 |
| CACHE | this.redis.del(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L631 |
| OBJECT_STORE | this.store.read(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/utils/social-post-cache.ts:L93 |
| OBJECT_STORE | this.store.read(legacy) | READ | UNKNOWN (file not attached) | N | services/football-service/src/utils/social-post-cache.ts:L96 |
| OBJECT_STORE | this.store.write(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/utils/social-post-cache.ts:L128 |
| CACHE | redisClient.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/utils/social-post-cache.ts:L160 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/utils/social-post-cache.ts:L172 |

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
| services/football-service/src/routes/football-schedule.routes.ts | fc2af46733eb922fba22746ac5ae08678d14b8555a8c838454ef2156df59d18d |
| services/football-service/src/cache/football-schedule.keys.ts | 47b0a0aa30fe4df7367bc5c1f66d5c6bf3eaff3a0a40e61fa41f5bf47e3a79ec |
| services/football-service/src/config/env.config.ts | 97e27b6e58d38ebc38bf209c8594097ddfae70ffae252ba288dfcff2a6a78ba3 |
| services/football-service/src/config/redis.config.ts | 4e043a837350ab28104da39c0147972869d0df600dd085acb599ade91be5c24e |
| services/football-service/src/controllers/football-leaderboard.controller.ts | 9ceba3abdb2c89ebc05d8778fc0b94a3a76864d41d9254d88e0d3fa3d7839178 |
| services/football-service/src/controllers/football-schedule.controller.ts | cb22141494933c92ae8a63297a8257ca435380a220524a475b5fa0b277fad0cf |
| services/football-service/src/integrations/sdapi.client.ts | d7ef45f168559ab95245ede0c64a1ef6941ca0847ca8fcffde454f4da6357d31 |
| services/football-service/src/services/football-app-players.service.ts | b31ef7efcac265506e1ec96296d00a069b3d499b152d84ad9cdcccb1a25593dc |
| services/football-service/src/services/football-competition-priority.ts | c2292d7110f9263abc10fa63a41c2f830e754b69d0506177c64bb01fad5359ab |
| services/football-service/src/services/football-f24-match-filter.ts | 11555b1a7c40ef24f8e0173227d7d04d9b51082b5fbcbe430de8863ef1a829a1 |
| services/football-service/src/services/football-home-schedule.service.ts | 5d1b06c8b795376686eb8ea2dd891959550c701ad6ffba1c39a4ca7176073842 |
| services/football-service/src/services/football-leaderboard.service.ts | 8c1eb1e97e272e1de296ba6df7afa1734f0bacd4b3c09087142ad191abe54abe |
| services/football-service/src/services/football-match-venue.ts | dcf0e3d193c8eab912954f432715a793dcb30629440434b6e979a75612b8fa1d |
| services/football-service/src/services/football-player-names.ts | 90a2f6d5e2bc40247b56c2785bce8fcc69f6cd3afdbe44ec2cf209174b976964 |
| services/football-service/src/services/football-standings.service.ts | 1c9fb3972f5fd50e44f1a41ae497e68ce19711c2be3c44e89056e951ccb48942 |
| services/football-service/src/services/match-calendar.service.ts | 8ee7589c352feb3ef11370cc64c163ef16c935b2ba80e3530a46899858bee510 |
| services/football-service/src/services/match-social-posts.service.ts | a66f47ade697711622b8593efe1d187ca0b2ee4c9dc3156ffc7a4ef2d2256831 |
| services/football-service/src/services/match-social-sources.ts | 39e7af01d7674b4033c978c8ff40dd67bbdacfdce01844c5dec9b5340b1dd415 |
| services/football-service/src/utils/football-competition-name.ts | f34cff2dc12d339525760ce352287fb2ab8293679be1fefd10edda502b10594f |
| services/football-service/src/utils/football-placeholder-team.ts | c953e9533fcb84daca991731be8dba26d84383150b05459946eab54adc852bb8 |
| services/football-service/src/utils/logger.ts | a81974224457cfb885e016a668c3e3260611dba6506284f4f23b21bcf5e001b2 |
| services/football-service/src/utils/official-social-search.ts | 3e53a81fbdd562a3883d8c651cdddd64c1d45a141ec2731dace70bace68b1cba |
| services/football-service/src/utils/sdapi-contestant.ts | a7da17661b64925244ec4043315f9603582c6fa01d74c09027109f198cb0d8bf |
| services/football-service/src/utils/social-post-cache.ts | be6e8c64009afec6c7eceb7c293832340ab7c2217b2a7b8bb8283c02f13d279c |
