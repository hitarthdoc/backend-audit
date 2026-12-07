# pre-match.routes.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "routes-pre-match-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: pre-match-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/routes/pre-match.routes.ts"
  - "services/football-service/src/cache/cache-registry.service.ts"
  - "services/football-service/src/cache/match-feature.keys.ts"
  - "services/football-service/src/controllers/pre-match.controller.ts"
  - "services/football-service/src/integrations/accuweather.client.ts"
  - "services/football-service/src/integrations/sdapi.client.ts"
  - "services/football-service/src/services/football-driver-last-five.ts"
  - "services/football-service/src/services/football-driver-pairs.ts"
  - "services/football-service/src/services/football-player-form.ts"
  - "services/football-service/src/services/football-player-names.ts"
  - "services/football-service/src/services/football-team-metrics-format.ts"
  - "services/football-service/src/services/football-transfer-value.ts"
  - "services/football-service/src/services/football-xpoints-history.ts"
  - "services/football-service/src/services/football-xpoints.ts"
  - "services/football-service/src/services/head-to-head.service.ts"
  - "services/football-service/src/services/key-battle.service.ts"
  - "services/football-service/src/services/tactical-battle-card.ts"
  - "services/football-service/src/services/xg-projection.service.ts"
  - "services/football-service/src/utils/async-route.ts"
  - "services/football-service/src/utils/opta-xg.ts"
  - "services/football-service/src/utils/optional-feed.ts"
  - "services/football-service/src/utils/pre-match-kickoff.ts"
  - "services/football-service/src/utils/pre-match-squad.ts"
  - "services/football-service/src/utils/sdapi-contestant.ts"
unattached_dependencies:
  - "services/football-service/src/cache/cache-registry.service.ts:L3 \u2192 ../config/redis.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/cache/cache-registry.service.ts:L4 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/cache/cache-registry.service.ts:L6 \u2192 ./compressed-json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/controllers/pre-match.controller.ts:L55 \u2192 ../services/football-players-to-watch \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/controllers/pre-match.controller.ts:L63 \u2192 ../services/football-driver-role \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/accuweather.client.ts:L1 \u2192 ../config/redis.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/accuweather.client.ts:L2 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L1 \u2192 ./sdapi-request-context \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L3 \u2192 ./sdapi-archive-index.json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L6 \u2192 ../config/env.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L7 \u2192 ../config/redis.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L8 \u2192 ../cache/compressed-json \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/integrations/sdapi.client.ts:L9 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-form.ts:L1 \u2192 ./football-motm \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-form.ts:L2 \u2192 ./football-players-to-watch \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-player-names.ts:L1 \u2192 ../config/env.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L2 \u2192 ./football-standings-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L8 \u2192 ./football-app-players.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L15 \u2192 ./football-season-metrics-format \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L20 \u2192 ./football-match-xg \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L21 \u2192 ./football-player-match-aggregation \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L35 \u2192 ../utils/football-opta-id \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-team-metrics-format.ts:L36 \u2192 ./football-competition-priority \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-transfer-value.ts:L1 \u2192 ./football-players-to-watch \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/head-to-head.service.ts:L1 \u2192 ../utils/football-opta-id \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/utils/pre-match-squad.ts:L1 \u2192 ../services/opta-parser.utils \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--routes-pre-match-routes-audit.txt](../evidence/football-service--routes-pre-match-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/routes/pre-match.routes.ts | 19 | N | L18 \| named-export \| preMatchRouter | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/cache-registry.service.ts | 89 | N | L10 \| class \| CacheRegistryService; L88 \| const \| cacheRegistryService | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/match-feature.keys.ts | 45 | N | L4 \| const \| matchFeatureKeys | 0/0/0/0/0/0 | N |
| services/football-service/src/controllers/pre-match.controller.ts | 1006 | Y | L73 \| class \| PreMatchController; L1005 \| const \| preMatchController | 68/0/0/0/0/0 | N |
| services/football-service/src/integrations/accuweather.client.ts | 28 | N | L4 \| class \| AccuWeatherClient; L27 \| const \| accuWeatherClient | 0/0/0/0/0/0 | N |
| services/football-service/src/integrations/sdapi.client.ts | 1598 | Y | L13 \| class \| SdapiEntitlementError; L23 \| const \| MA21_LIVE_WIN_PROBABILITY_PATH; L25 \| function \| sdapiMa21Url; L29 \| function \| sdapiMa21FxUrl; L34 \| const \| TM1_TEAM_MATCHES_LOOKBACK_DAYS; L36 \| const \| TM1_H2H_LOOKBACK_DAYS; L37 \| const \| MATCH_CALENDAR_LOOKBACK_DAYS; L38 \| const \| MATCH_CALENDAR_LOOKAHEAD_DAYS; L42 \| function \| sdapiSoccerdataBase; L52 \| function \| sdapiInjuriesUrl; L65 \| function \| sdapiTeamMatchesUrl; L93 \| function \| sdapiMatchCalendarUrl; L106 \| function \| collectSdapiMatches; L112 \| const \| SDAPI_MATCHES_PAGE_SIZE; L113 \| const \| SDAPI_MATCHES_MAX_PAGES; L114 \| const \| SDAPI_UNFILTERED_MATCH_SCAN_MAX_PAGE; L117 \| function \| sdapiMatchesDateWindowUrl; L128 \| function \| sdapiMatchesPageUrl; L132 \| function \| sdapiMatchDay; L139 \| function \| sdapiMatchId; L144 \| function \| sdapiShiftUtcDay; L150 \| function \| sdapiMatchesInDateWindow; L166 \| const \| SDAPI_DATE_WINDOW_NEAR_DAYS; L168 \| function \| sdapiDateWindowMissedNearTerm; L228 \| function \| isSdapiRosterCacheKey; L233 \| function \| isSdapiPlayerCareerCacheKey; L267 \| function \| sdapiFinishedMatchCacheTtlSec; L278 \| function \| sdapiFeedCacheTtlSec; L285 \| function \| sdapiMatchesDateRange; L291 \| function \| sdapiDateRangesOverlap; L308 \| type \| SdapiFeedOutcome; L333 \| class \| SdapiClient; L1597 \| const \| sdapiClient | 2/0/0/10/0/0 | N |
| services/football-service/src/services/football-driver-last-five.ts | 69 | N | L3 \| type \| DriverLastFive; L7 \| function \| footballDriverStatsRoot; L38 \| function \| footballDriverLastFive | 4/0/0/2/0/0 | N |
| services/football-service/src/services/football-driver-pairs.ts | 53 | N | L2 \| type \| DriverPairRole; L3 \| function \| driverPairRole; L11 \| function \| resolveDriverPairRole; L17 \| function \| selectFootballDriverPairs | 0/0/0/6/0/0 | N |
| services/football-service/src/services/football-player-form.ts | 380 | Y | L7 \| const \| FOOTBALL_PLAYER_FORM_MATCHES; L69 \| function \| performanceRatingFromInvolvement; L145 \| function \| performanceRatingFromPlayer; L243 \| function \| ratingsFromPayload; L254 \| function \| contestantAverageRating; L276 \| function \| uniqueFormMatchIds; L302 \| function \| playerFormSeriesFromRatings; L323 \| function \| loadIndependentMatchFeeds; L344 \| function \| collectPlayerFormSeries; L371 \| function \| withPlayerForm | 0/0/0/1/0/0 | N |
| services/football-service/src/services/football-player-names.ts | 206 | N | L4 \| type \| NameRow; L12 \| function \| footballNameKey; L23 \| function \| pickFootballShortName; L41 \| function \| footballProfileDisplayName; L51 \| function \| footballCardDisplayName; L67 \| class \| FootballPlayerNames; L136 \| const \| footballPlayerNames; L140 \| function \| attachFootballPlayerNames | 4/0/0/3/0/0 | N |
| services/football-service/src/services/football-team-metrics-format.ts | 1522 | Y | L41 \| type \| FootballTeamFormMatch; L63 \| type \| FootballTeamSeasonRow; L86 \| type \| FootballTeamAttackRow; L93 \| type \| FootballTransfer; L108 \| type \| FootballTeamTrophies; L121 \| type \| FootballTeamCompetitionChoice; L128 \| type \| FootballTeamAchievement; L133 \| type \| FootballTeamMetricFeed; L148 \| type \| FootballTeamMatchFeeds; L153 \| type \| FootballTeamProviderReferences; L160 \| type \| FootballTeamMetricsPayload; L617 \| function \| applyHomeAwayFormSplits; L679 \| function \| extractTeamAttackStats; L711 \| function \| parseTeamFormMatches; L799 \| function \| rollingFormFromGoalMatches; L909 \| function \| parseFootballTransfers; L957 \| function \| parseFootballTrophies; L1039 \| function \| tournamentCalendarIdForCompetition; L1069 \| function \| parseTeamCompetitionChoices; L1186 \| function \| formatFootballTeamMetrics | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-transfer-value.ts | 141 | N | L22 \| function \| footballPersonKey; L55 \| function \| formatFootballTransferValue; L99 \| function \| lastKnownTransferValueByPlayer; L129 \| function \| withPlayerTransferValue | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-xpoints-history.ts | 33 | N | L3 \| type \| ReferenceTeamMatch; L6 \| function \| selectReferencePointsHistory; L12 \| class \| FootballReferencePointsHistory; L28 \| function \| referencePointsHistory | 2/0/0/0/0/0 | N |
| services/football-service/src/services/football-xpoints.ts | 31 | N | L4 \| function \| expectedFootballPoints; L18 \| type \| XpointsMatch; L19 \| function \| projectFootballPoints | 0/0/0/4/0/0 | N |
| services/football-service/src/services/head-to-head.service.ts | 282 | N | L10 \| type \| HeadToHeadTeam; L16 \| function \| h2hBlockFromPreview; L29 \| function \| h2hMatchId; L34 \| function \| rankedCompletedH2hRows; L68 \| class \| HeadToHeadService; L280 \| const \| headToHeadService; L281 \| re-export \| ../utils/sdapi-contestant | 7/0/0/0/0/0 | N |
| services/football-service/src/services/key-battle.service.ts | 516 | Y | L1 \| type \| KeyBattleTeam; L8 \| type \| KeyBattleInput; L14 \| type \| KeyBattleParticipant; L27 \| type \| KeyBattleEvidence; L33 \| type \| KeyBattleWatchItem; L40 \| type \| KeyBattle; L96 \| class \| KeyBattleService; L515 \| const \| keyBattleService | 15/0/0/0/0/0 | N |
| services/football-service/src/services/tactical-battle-card.ts | 135 | N | L48 \| function \| tacticalPillars; L75 \| function \| tacticalAdvantage; L110 \| function \| buildTacticalBattleCard | 0/0/0/0/0/0 | N |
| services/football-service/src/services/xg-projection.service.ts | 382 | Y | L13 \| class \| XgProjectionService; L381 \| const \| xgProjectionService | 11/0/0/0/0/0 | N |
| services/football-service/src/utils/async-route.ts | 7 | N | L4 \| const \| asyncRoute | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/opta-xg.ts | 193 | N | L8 \| const \| XG_ENTITLED_COMPETITION_IDS; L17 \| const \| XG_ENTITLED_CODES; L24 \| type \| CompetitionIdentifier; L31 \| function \| competitionFromMatchInfo; L51 \| function \| isCompetitionXgEntitled; L81 \| type \| ParsedOptaXg; L111 \| function \| parseOptaExpectedGoals; L187 \| function \| calculateEstimatedMatchXg | 3/0/0/0/0/0 | N |
| services/football-service/src/utils/optional-feed.ts | 9 | N | L2 \| function \| optionalFeed | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/pre-match-kickoff.ts | 41 | N | L19 \| function \| formatMatchKickoff | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/pre-match-squad.ts | 974 | Y | L24 \| type \| SquadInjury; L108 \| function \| currentFirstTeamSquads; L128 \| function \| isCurrentSquadMember; L155 \| function \| isLoanedOutFrom; L171 \| function \| contractedLoanSquads; L182 \| function \| squadShirtNumber; L227 \| function \| squadPersons; L259 \| function \| isSquadStaff; L275 \| function \| isManagerStaff; L283 \| function \| squadPersonName; L293 \| function \| pickTeamOfficial; L307 \| function \| pickSquadManager; L338 \| function \| parseSquadPlayers; L359 \| function \| parsePositionalSquad; L442 \| type \| PositionalSquad; L448 \| function \| isInjuryStatus; L542 \| function \| parseInjuries; L571 \| function \| injuryMatchesPlayer; L596 \| function \| markInjuredPlayers; L616 \| function \| applyInjuriesToPositionalSquad; L653 \| type \| PositionBand; L655 \| type \| FormationSlot; L662 \| type \| ProjectedXiStarter; L716 \| function \| formationSlots; L740 \| function \| positionBand; L835 \| function \| projectXiFromPlayers; L908 \| function \| realProjectedStarters; L917 \| function \| projectTacticalFromSquad | 0/0/0/1/0/0 | N |
| services/football-service/src/utils/sdapi-contestant.ts | 183 | N | L3 \| function \| contestantSide; L14 \| function \| contestantList; L26 \| function \| findContestant; L41 \| function \| contestantId; L47 \| function \| contestantName; L55 \| function \| contestantCode; L67 \| function \| teamMatchList; L93 \| function \| isCompletedFootballStatus; L99 \| function \| readOptaMatchScore; L125 \| function \| matchContestantSides; L150 \| function \| contestantKey; L156 \| function \| teamPlayedSide; L175 \| function \| previousMeetingList | 3/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/football-service/src/integrations/sdapi.client.ts:L253 SDAPI_FINISHED_MATCH_STATUSES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-player-names.ts:L138 SKIP: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/key-battle.service.ts:L88 TRACKED_STATS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/opta-xg.ts:L8 XG_ENTITLED_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/opta-xg.ts:L17 XG_ENTITLED_CODES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 7 | GET | /:id/hero | asyncRoute(preMatchController.getHero.bind(preMatchController)) |
| 10 | GET | /:id/predictions | asyncRoute(preMatchController.getPredictions.bind(preMatchController)) |
| 13 | GET | /:id/players | asyncRoute(preMatchController.getPlayers.bind(preMatchController)) |
| 16 | GET | /:id/history | asyncRoute(preMatchController.getHistory.bind(preMatchController)) |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["pre-match.routes.ts"]
 class M0 {
 }
 class M1["cache-registry.service.ts"]
 class M1 {
 }
 class M2["match-feature.keys.ts"]
 class M2 {
 }
 class M3["pre-match.controller.ts"]
 class M3 {
  <<Outlier>>
  <<Untyped>>
  +recentInboundTransfers()
  +formatTransferValue()
  +playedMatchIds()
  +wrapMatchStatsHistory()
 }
 class M4["accuweather.client.ts"]
 class M4 {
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
 class M6["football-driver-last-five.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
  +footballDriverLastFive()
  +counters()
  +players()
  +footballDriverStatsRoot()
 }
 class M7["football-driver-pairs.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
  +selectFootballDriverPairs()
  +driverPairRole()
  +resolveDriverPairRole()
 }
 class M8["football-player-form.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
  +performanceRatingFromInvolvement() FAT_75_LOC
  +performanceRatingFromPlayer()
  +collectPlayerFormSeries()
  +contestantPlayerIds()
 }
 class M9["football-player-names.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +attachFootballPlayerNames() FAT_66_LOC
  +pickFootballShortName()
  +footballCardDisplayName()
  +footballNameKey()
 }
 class M10["football-team-metrics-format.ts"]
 class M10 {
  <<Outlier>>
  +formatFootballTeamMetrics() FAT_336_LOC
  +parseTeamCompetitionChoices() FAT_116_LOC
  +parseTeamFormMatches() FAT_87_LOC
  +applyHomeAwayFormSplits() FAT_61_LOC
 }
 class M11["football-transfer-value.ts"]
 class M11 {
  +lastKnownTransferValueByPlayer()
  +collectPeople()
  +withPlayerTransferValue()
  +compactAmount()
 }
 class M12["football-xpoints-history.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +selectReferencePointsHistory()
  +referencePointsHistory()
  +fold()
  +alias()
 }
 class M13["football-xpoints.ts"]
 class M13 {
  <<Outlier>>
  <<Untyped>>
  +expectedFootballPoints()
  +projectFootballPoints()
 }
 class M14["head-to-head.service.ts"]
 class M14 {
  <<Outlier>>
  <<Untyped>>
  +rankedCompletedH2hRows()
  +h2hBlockFromPreview()
  +h2hMatchId()
 }
 class M15["key-battle.service.ts"]
 class M15 {
  <<Outlier>>
  <<Untyped>>
 }
 class M16["tactical-battle-card.ts"]
 class M16 {
  +tacticalAdvantage()
  +tacticalPillars()
  +buildTacticalBattleCard()
  +formWins()
 }
 class M17["xg-projection.service.ts"]
 class M17 {
  <<Outlier>>
  <<Untyped>>
 }
 class M18["async-route.ts"]
 class M18 {
  +asyncRoute()
 }
 class M19["opta-xg.ts"]
 class M19 {
  <<Outlier>>
  <<Untyped>>
  +parseOptaExpectedGoals() FAT_69_LOC
  +isCompetitionXgEntitled()
  +competitionFromMatchInfo()
  +parseStatFloat()
 }
 class M20["optional-feed.ts"]
 class M20 {
  +optionalFeed()
 }
 class M21["pre-match-kickoff.ts"]
 class M21 {
  +formatMatchKickoff()
  +timePart()
  +datePart()
  +asRecord()
 }
 class M22["pre-match-squad.ts"]
 class M22 {
  <<Outlier>>
  <<Untyped>>
  +parsePositionalSquad() FAT_82_LOC
  +projectXiFromPlayers() FAT_72_LOC
  +projectTacticalFromSquad()
  +positionBand()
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
 M0 ..> M18 : import L2
 M0 ..> M3 : import L3
 M1 ..> M2 : import L5
 M3 ..> M9 : import L1
 M3 ..> M6 : import L2
 M3 ..> M7 : import L3
 M3 ..> M12 : import L4
 M3 ..> M13 : import L5
 M3 ..> M20 : import L6
 M3 ..> M1 : import L8
 M3 ..> M2 : import L9
 M3 ..> M5 : import L10
 M3 ..> M4 : import L11
 M3 ..> M17 : import L12
 M3 ..> M19 : import L13
 M3 ..> M21 : import L14
 M3 ..> M22 : import L15
 M3 ..> M10 : import L22
 M3 ..> M15 : import L28
 M3 ..> M16 : import L29
 M3 ..> M14 : import L30
 M3 ..> M5 : import L36
 M3 ..> M23 : import L37
 M3 ..> M11 : import L45
 M3 ..> M8 : import L49
 M5 ..> M23 : import L10
 M5 ..> M19 : import L11
 M10 ..> M13 : import L1
 M10 ..> M22 : import L14
 M10 ..> M11 : import L22
 M10 ..> M23 : import L26
 M12 ..> M13 : import L2
 M14 ..> M23 : import L2
 M17 ..> M13 : import L1
 M17 ..> M23 : import L6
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
 Logic["Inspected orchestration - A026"]:::outlier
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
 Module["pre-match.routes.ts"]:::outlier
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
| A026-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/controllers/pre-match.controller.ts:L1 | pre-match.controller.ts | 1006 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A026-02 | TS_SPEC_VIOLATION | LOW | services/football-service/src/controllers/pre-match.controller.ts:L89 | source type boundary | EXPLICIT_ANY=68 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A026-03 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L1 | sdapi.client.ts | 1598 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A026-04 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/sdapi.client.ts:L133 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=10 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A026-05 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L345 | forbiddenFeeds, tokenRequests, tokenRetryAfter, feedRequests | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A026-06 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-driver-last-five.ts:L2 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A026-07 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-driver-pairs.ts:L39 | source type boundary | NON_NULL_ASSERT=6 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A026-08 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-player-form.ts:L1 | football-player-form.ts | 380 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A026-09 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-form.ts:L362 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A026-10 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-player-names.ts:L140 | attachFootballPlayerNames | 66 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A026-11 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-player-names.ts:L143 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A026-12 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-player-names.ts:L68 | cache, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A026-13 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-team-metrics-format.ts:L1 | football-team-metrics-format.ts | 1522 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A026-14 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-xpoints-history.ts:L18 | source type boundary | EXPLICIT_ANY=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A026-15 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-xpoints.ts:L24 | source type boundary | NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A026-16 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/head-to-head.service.ts:L69 | HeadToHeadService.build | 64 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A026-17 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/head-to-head.service.ts:L30 | source type boundary | EXPLICIT_ANY=7 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A026-18 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/key-battle.service.ts:L1 | key-battle.service.ts | 516 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A026-19 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/key-battle.service.ts:L5 | source type boundary | EXPLICIT_ANY=15 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A026-20 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/xg-projection.service.ts:L1 | xg-projection.service.ts | 382 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A026-21 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/xg-projection.service.ts:L27 | source type boundary | EXPLICIT_ANY=11 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A026-22 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/utils/opta-xg.ts:L111 | parseOptaExpectedGoals | 69 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A026-23 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/opta-xg.ts:L102 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A026-24 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/utils/pre-match-squad.ts:L1 | pre-match-squad.ts | 974 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A026-25 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/pre-match-squad.ts:L862 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A026-26 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/sdapi-contestant.ts:L67 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A026-01, A026-02, A026-03, A026-04, A026-05, A026-06, A026-07, A026-08, A026-09, A026-10, A026-11, A026-12, A026-13, A026-14, A026-15, A026-16, A026-17, A026-18, A026-19, A026-20, A026-21, A026-22, A026-23, A026-24, A026-25, A026-26. State maps to A026-05, A026-12.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.get(sourceCacheKey(key)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/cache/cache-registry.service.ts:L22 |
| CACHE | redisClient.set(sourceCacheKey(key)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/cache/cache-registry.service.ts:L63 |
| CACHE | redisClient.del(sourceCacheKey(key)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/cache/cache-registry.service.ts:L74 |
| CACHE | redisClient.get(cacheKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/accuweather.client.ts:L13 |
| CACHE | redisClient.get(input.cacheKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L517 |
| CACHE | redisClient.set(input.cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L552 |
| CACHE | redisClient.get(ˋbody:${cacheEtagKey}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L567 |
| CACHE | redisClient.set(ˋbody:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L600 |
| CACHE | redisClient.set(ˋetag:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L601 |
| CACHE | redisClient.set(ˋbody:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L664 |
| CACHE | redisClient.get(ˋetag:${cacheEtagKey}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L681 |
| CACHE | this.cache.get(keyOf(key)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L78 |
| CACHE | this.cache.get(k) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L85 |
| CACHE | this.cache.get(keyOf(k)) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L104 |
| CACHE | this.cache.set(keyOf(k)) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-player-names.ts:L125 |
| OBJECT_STORE | store.read('team-matches.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-xpoints-history.ts:L27 |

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
| services/football-service/src/routes/pre-match.routes.ts | 5c8478e29e9465b5a3c82233c60a950265d313a5fe24f44e1883acd67b8151c7 |
| services/football-service/src/cache/cache-registry.service.ts | 5023daa32895f98a851ab8f7b957e0953cedb99347cdac5e9f538d4f7680c64e |
| services/football-service/src/cache/match-feature.keys.ts | 324acf28a4ad2091d06b0c54a77f18d26e1a2e85df941a6d8c105815d8748cde |
| services/football-service/src/controllers/pre-match.controller.ts | aa5a4f0418ab30ae1a7c6de1855cb56675c9ac28b1b9ccc4abc7728b1bba561e |
| services/football-service/src/integrations/accuweather.client.ts | 619c6ac17dc894695286e9e69174c2e3d9695dd68266ced438ace259fad8caac |
| services/football-service/src/integrations/sdapi.client.ts | d7ef45f168559ab95245ede0c64a1ef6941ca0847ca8fcffde454f4da6357d31 |
| services/football-service/src/services/football-driver-last-five.ts | d21b4e1b132d7dd3b4cbf7818403c0eee9bb80f4ef672a0ee47a22ff8b897330 |
| services/football-service/src/services/football-driver-pairs.ts | 08724ee7f9a0c46e344ecc4d8cd6207709114fe55119187f970a6415362b6ca0 |
| services/football-service/src/services/football-player-form.ts | 0ae9ab1b568ea97b850e40156fc2f93e5b16cd82960c59c2d999a9fb9dea81c1 |
| services/football-service/src/services/football-player-names.ts | 90a2f6d5e2bc40247b56c2785bce8fcc69f6cd3afdbe44ec2cf209174b976964 |
| services/football-service/src/services/football-team-metrics-format.ts | b1f734e0bcac574371efe4e81b1d718b65c84bcbd854b6d0e8111555cbb1b283 |
| services/football-service/src/services/football-transfer-value.ts | 10903e099c0f98c79a4cf54150fc894e36a2c4e213dad0f416b5aa0d5be52858 |
| services/football-service/src/services/football-xpoints-history.ts | e764b9e27be1265eff21e1658e6f4c005976b35d848c7c3642d1e05d455f3e57 |
| services/football-service/src/services/football-xpoints.ts | 52162920398f455652f33ad84ba5315eae0ffb26a3b4af194ce7592055de8ca6 |
| services/football-service/src/services/head-to-head.service.ts | 463900181cdef9073291392834a2af02cf0cb4ce383268089e46bf04b990c63d |
| services/football-service/src/services/key-battle.service.ts | 4b9417f542e0994e971745c2aa5c7075818535f59c7b53f50fc6480436a03b62 |
| services/football-service/src/services/tactical-battle-card.ts | 279a9d811e0c4fb51b40f0c91be52100a878e747df922e1105756e3ee092e50e |
| services/football-service/src/services/xg-projection.service.ts | 0c98005c37bcad36bb8f1d0eebe75c4720d197339cea0625c37f3b69796e9d27 |
| services/football-service/src/utils/async-route.ts | 42be4b284079deada1ddf64a39f33ac872180b6ddd189abce15d864992b4fc30 |
| services/football-service/src/utils/opta-xg.ts | 476d8cab68055b18b25b3dfedb9bc459cb38260e7f080c758edbfb4ef7e29893 |
| services/football-service/src/utils/optional-feed.ts | fdd999997952532f717f2252e683d410b6bd0c69d01589b265da7f3bd05b125d |
| services/football-service/src/utils/pre-match-kickoff.ts | ac7cca8cfc321f5dc5d87cee3e414786ac19b76303ca9885a09e582292f02f85 |
| services/football-service/src/utils/pre-match-squad.ts | 1c007185677397c404986220da1a47e2b0392d0657802399ebd0d1b9fd323eb1 |
| services/football-service/src/utils/sdapi-contestant.ts | a7da17661b64925244ec4043315f9603582c6fa01d74c09027109f198cb0d8bf |
