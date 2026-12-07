# gev-replay-prefetch.service.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "services-gev-replay-prefetch-service"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: gev-playback
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/services/gev-replay-prefetch.service.ts"
  - "services/football-service/src/cache/compressed-json.ts"
  - "services/football-service/src/cache/football-schedule.keys.ts"
  - "services/football-service/src/config/env.config.ts"
  - "services/football-service/src/config/redis.config.ts"
  - "services/football-service/src/dtos/gev-replay.dto.ts"
  - "services/football-service/src/dtos/opta-archive.dto.ts"
  - "services/football-service/src/integrations/opta-archive-source.ts"
  - "services/football-service/src/integrations/sdapi-request-context.ts"
  - "services/football-service/src/integrations/sdapi.client.ts"
  - "services/football-service/src/services/f24-completion.ts"
  - "services/football-service/src/services/football-competition-priority.ts"
  - "services/football-service/src/services/football-match-venue.ts"
  - "services/football-service/src/services/football-motm.ts"
  - "services/football-service/src/services/gev-replay-storage.service.ts"
  - "services/football-service/src/services/ma25-parser.service.ts"
  - "services/football-service/src/services/match-calendar.service.ts"
  - "services/football-service/src/services/prepared-replay-archive.ts"
  - "services/football-service/src/utils/football-competition-name.ts"
  - "services/football-service/src/utils/football-placeholder-team.ts"
  - "services/football-service/src/utils/logger.ts"
  - "services/football-service/src/utils/opta-xg.ts"
  - "services/football-service/src/utils/sdapi-contestant.ts"
unattached_dependencies:
  - "services/football-service/src/integrations/sdapi.client.ts:L3 \u2192 ./sdapi-archive-index.json \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--services-gev-replay-prefetch-service-audit.txt](../evidence/football-service--services-gev-replay-prefetch-service-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/services/gev-replay-prefetch.service.ts | 126 | N | L24 \| class \| GevReplayPrefetchService; L119 \| const \| gevReplayPrefetchService | 0/0/0/1/0/0 | N |
| services/football-service/src/cache/compressed-json.ts | 45 | N | L14 \| const \| CACHE_COMPRESS_MIN_BYTES; L17 \| const \| CACHE_MAX_ENCODED_BYTES; L24 \| function \| encodeCacheJson; L38 \| function \| decodeCacheJson | 0/0/0/0/0/0 | N |
| services/football-service/src/cache/football-schedule.keys.ts | 6 | N | L1 \| const \| FOOTBALL_HOME_ENVELOPE_VERSION; L3 \| function \| footballHomeRecoveryKey | 0/0/0/0/0/0 | N |
| services/football-service/src/config/env.config.ts | 130 | N | L129 \| const \| env | 0/0/0/0/0/0 | N |
| services/football-service/src/config/redis.config.ts | 44 | N | L8 \| const \| redisClient; L32 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/football-service/src/dtos/gev-replay.dto.ts | 122 | N | L1 \| type \| GevEventType; L9 \| type \| TrackingKind; L11 \| type \| GevTrackingObject; L24 \| type \| GevTrackingFrame; L45 \| type \| GevReplayMetadata; L62 \| type \| GevTrackingBufferV2; L72 \| type \| FootballGevSnapshot; L115 \| type \| FootballGevStreamEvent | 0/0/0/0/0/0 | N |
| services/football-service/src/dtos/opta-archive.dto.ts | 235 | N | L3 \| type \| OptaFeedType; L8 \| type \| OptaCatalogEntry; L14 \| type \| OptaPlayer; L27 \| type \| OptaTeam; L34 \| type \| OptaCanonicalEvent; L58 \| type \| OptaDeletion; L65 \| type \| OptaF50Update; L76 \| type \| OptaStatistic; L84 \| type \| OptaF9State; L101 \| type \| OptaCommentary; L111 \| type \| OptaF13State; L118 \| type \| OptaF26State; L126 \| type \| OptaF50Checkpoint; L134 \| type \| OptaReplayPhase; L143 \| type \| OptaMotionPoint; L148 \| type \| OptaMotionSegment; L177 \| type \| OptaMotionKeyframe; L183 \| type \| OptaMotionTimeline; L189 \| type \| OptaPlannedPlayerKnot; L198 \| type \| OptaEngineTrackOwner; L206 \| type \| OptaPlannedPlayerTracks; L208 \| type \| PreparedOptaMatch | 0/0/0/0/0/0 | N |
| services/football-service/src/integrations/opta-archive-source.ts | 525 | Y | L13 \| type \| OptaArchiveObject; L21 \| type \| OptaArchiveListOptions; L30 \| const \| OPTA_REPLAY_FEED_FOLDERS; L34 \| function \| optaFootballRootPrefix; L40 \| function \| optaFootballSeason; L44 \| function \| optaCompetitionPrefixes; L61 \| function \| optaF40Prefixes; L67 \| function \| optaF1Prefixes; L72 \| function \| fixtureIdFromArchivePrefix; L77 \| function \| competitionArchiveBaseFromKey; L117 \| function \| preferredOptaCompetitionIds; L152 \| function \| preferredCompetitionBases; L174 \| function \| optaCompetitionPrefixesForMatch; L182 \| type \| OptaArchiveSource; L198 \| function \| liveF24Seasons; L204 \| function \| liveF24CompetitionBases; L238 \| function \| archiveObjectOrder; L260 \| function \| archiveObjectOrderWithMtime; L277 \| function \| isOptaArchivePayload; L288 \| class \| LocalOptaArchiveSource; L378 \| class \| S3OptaArchiveSource; L520 \| function \| createOptaArchiveSource | 0/0/0/2/0/0 | N |
| services/football-service/src/integrations/sdapi-request-context.ts | 11 | N | L5 \| function \| withInteractiveSdapi; L8 \| function \| isInteractiveSdapi | 0/0/0/0/0/0 | N |
| services/football-service/src/integrations/sdapi.client.ts | 1598 | Y | L13 \| class \| SdapiEntitlementError; L23 \| const \| MA21_LIVE_WIN_PROBABILITY_PATH; L25 \| function \| sdapiMa21Url; L29 \| function \| sdapiMa21FxUrl; L34 \| const \| TM1_TEAM_MATCHES_LOOKBACK_DAYS; L36 \| const \| TM1_H2H_LOOKBACK_DAYS; L37 \| const \| MATCH_CALENDAR_LOOKBACK_DAYS; L38 \| const \| MATCH_CALENDAR_LOOKAHEAD_DAYS; L42 \| function \| sdapiSoccerdataBase; L52 \| function \| sdapiInjuriesUrl; L65 \| function \| sdapiTeamMatchesUrl; L93 \| function \| sdapiMatchCalendarUrl; L106 \| function \| collectSdapiMatches; L112 \| const \| SDAPI_MATCHES_PAGE_SIZE; L113 \| const \| SDAPI_MATCHES_MAX_PAGES; L114 \| const \| SDAPI_UNFILTERED_MATCH_SCAN_MAX_PAGE; L117 \| function \| sdapiMatchesDateWindowUrl; L128 \| function \| sdapiMatchesPageUrl; L132 \| function \| sdapiMatchDay; L139 \| function \| sdapiMatchId; L144 \| function \| sdapiShiftUtcDay; L150 \| function \| sdapiMatchesInDateWindow; L166 \| const \| SDAPI_DATE_WINDOW_NEAR_DAYS; L168 \| function \| sdapiDateWindowMissedNearTerm; L228 \| function \| isSdapiRosterCacheKey; L233 \| function \| isSdapiPlayerCareerCacheKey; L267 \| function \| sdapiFinishedMatchCacheTtlSec; L278 \| function \| sdapiFeedCacheTtlSec; L285 \| function \| sdapiMatchesDateRange; L291 \| function \| sdapiDateRangesOverlap; L308 \| type \| SdapiFeedOutcome; L333 \| class \| SdapiClient; L1597 \| const \| sdapiClient | 2/0/0/10/0/0 | N |
| services/football-service/src/services/f24-completion.ts | 13 | N | L1 \| function \| isFullTimeEvents | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-competition-priority.ts | 246 | N | L12 \| const \| FOOTBALL_EPL_PRIORITY; L13 \| const \| FOOTBALL_UCL_PRIORITY; L14 \| const \| FOOTBALL_EUROPA_PRIORITY; L15 \| const \| FOOTBALL_CHAMPIONSHIP_PRIORITY; L16 \| const \| FOOTBALL_DEFAULT_PRIORITY; L74 \| type \| FootballCompetitionInput; L96 \| function \| parsePriorityCompetitionIds; L123 \| function \| getFootballCompetitionPriority; L153 \| function \| isPremierLeagueCompetition; L158 \| function \| footballF24CompetitionLabel; L167 \| function \| isFootballPriorityCompetition; L176 \| function \| sameFootballCompetition; L202 \| type \| RankableFootballMatch; L218 \| function \| orderFootballMatchesByLivePriority | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-match-venue.ts | 44 | N | L3 \| function \| footballMatchVenue; L14 \| class \| FootballMatchVenueReader | 2/0/0/1/0/0 | N |
| services/football-service/src/services/football-motm.ts | 479 | Y | L2 \| type \| FootballManOfTheMatch; L105 \| function \| calculateFootballPlayerRating; L140 \| function \| normalizeFootballRating; L148 \| function \| formatFootballRating; L467 \| function \| pickFootballManOfTheMatch | 0/0/0/0/0/0 | N |
| services/football-service/src/services/gev-replay-storage.service.ts | 461 | Y | L14 \| type \| ReplayQuality; L15 \| type \| ReplayReadiness; L17 \| type \| ReplaySourceManifest; L31 \| type \| ReplayManifest; L59 \| type \| TrackingDownloadClient; L68 \| class \| ReplayNotReadyError; L75 \| class \| ReplayEntitlementError; L84 \| class \| GevReplayStorageService; L460 \| const \| gevReplayStorageService | 0/0/0/0/0/0 | N |
| services/football-service/src/services/ma25-parser.service.ts | 209 | N | L3 \| type \| Ma25ParserOptions; L9 \| type \| Ma25ParseStats; L121 \| function \| parseMa25Line; L189 \| function \| parseMa25Lines | 0/0/0/2/0/0 | N |
| services/football-service/src/services/match-calendar.service.ts | 659 | Y | L33 \| type \| MatchSummaryItem; L119 \| type \| FootballCalendarResult; L127 \| const \| FOOTBALL_CALENDAR_LOOKBACK_DAYS; L128 \| const \| FOOTBALL_CALENDAR_FORWARD_DAYS; L138 \| type \| CalendarMatchFetcher; L143 \| type \| CalendarRedis; L161 \| function \| calendarSlateMissedNearTerm; L174 \| function \| footballCalendarWindow; L185 \| function \| footballRawCalendarKey; L196 \| function \| parseCalendarMatchList; L236 \| function \| optaMatchIsInPlay; L247 \| function \| formatMatchSummary; L391 \| class \| MatchCalendarService; L658 \| const \| matchCalendarService | 2/0/0/2/0/0 | N |
| services/football-service/src/services/prepared-replay-archive.ts | 288 | N | L6 \| type \| ReplayObjectStore; L14 \| function \| completedPreparedReplay; L19 \| function \| validPreparedReplay; L32 \| class \| PreparedReplayArchive; L111 \| type \| PreparedReplayStore; L136 \| class \| SectionedReplayArchive; L280 \| function \| configuredPreparedReplayArchive | 9/0/0/0/0/0 | N |
| services/football-service/src/utils/football-competition-name.ts | 89 | N | L44 \| function \| normalizeFootballCompetitionName; L77 \| function \| foldFootballCompetitionKey | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/football-placeholder-team.ts | 50 | N | L9 \| function \| foldFootballTeamLabel; L18 \| function \| isFootballPlaceholderTeamName; L23 \| function \| footballNamesFromDescription; L35 \| function \| isUnresolvedFootballMatch | 0/0/0/1/0/0 | N |
| services/football-service/src/utils/logger.ts | 15 | N | L3 \| const \| logger | 0/0/0/0/0/0 | N |
| services/football-service/src/utils/opta-xg.ts | 193 | N | L8 \| const \| XG_ENTITLED_COMPETITION_IDS; L17 \| const \| XG_ENTITLED_CODES; L24 \| type \| CompetitionIdentifier; L31 \| function \| competitionFromMatchInfo; L51 \| function \| isCompetitionXgEntitled; L81 \| type \| ParsedOptaXg; L111 \| function \| parseOptaExpectedGoals; L187 \| function \| calculateEstimatedMatchXg | 3/0/0/0/0/0 | N |
| services/football-service/src/utils/sdapi-contestant.ts | 183 | N | L3 \| function \| contestantSide; L14 \| function \| contestantList; L26 \| function \| findContestant; L41 \| function \| contestantId; L47 \| function \| contestantName; L55 \| function \| contestantCode; L67 \| function \| teamMatchList; L93 \| function \| isCompletedFootballStatus; L99 \| function \| readOptaMatchScore; L125 \| function \| matchContestantSides; L150 \| function \| contestantKey; L156 \| function \| teamPlayedSide; L175 \| function \| previousMeetingList | 3/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/football-service/src/integrations/sdapi.client.ts:L253 SDAPI_FINISHED_MATCH_STATUSES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L21 EPL_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L28 UCL_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L36 EUROPA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/football-competition-priority.ts:L44 CHAMPIONSHIP_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/football-competition-name.ts:L25 LA_LIGA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/football-placeholder-team.ts:L1 PLACEHOLDER_NAMES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/opta-xg.ts:L8 XG_ENTITLED_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/utils/opta-xg.ts:L17 XG_ENTITLED_CODES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 39 | setInterval | () => void this.runOnce() | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["gev-replay-prefetch.service.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +resolveArchiveFixtureId()
 }
 class M1["compressed-json.ts"]
 class M1 {
  <<Outlier>>
  +encodeCacheJson()
  +decodeCacheJson()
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
 class M5["gev-replay.dto.ts"]
 class M5 {
 }
 class M6["opta-archive.dto.ts"]
 class M6 {
 }
 class M7["opta-archive-source.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
  +liveF24CompetitionBases()
  +relatedPremiumCompetitionIds()
  +preferredOptaCompetitionIds()
  +archiveObjectOrder()
 }
 class M8["sdapi-request-context.ts"]
 class M8 {
  +withInteractiveSdapi()
  +isInteractiveSdapi()
 }
 class M9["sdapi.client.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +sdapiTeamMatchesUrl()
  +sdapiDateWindowMissedNearTerm()
  +sdapiInjuriesUrl()
  +sdapiMatchCalendarUrl()
 }
 class M10["f24-completion.ts"]
 class M10 {
  +isFullTimeEvents()
 }
 class M11["football-competition-priority.ts"]
 class M11 {
  +getFootballCompetitionPriority()
  +orderFootballMatchesByLivePriority()
  +sameFootballCompetition()
  +parsePriorityCompetitionIds()
 }
 class M12["football-match-venue.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +footballMatchVenue()
 }
 class M13["football-motm.ts"]
 class M13 {
  <<Outlier>>
  +collectFromPlayer() FAT_101_LOC
  +collectFromGoalEvents()
  +calculateFootballPlayerRating()
  +foldPlayersByIdentity()
 }
 class M14["gev-replay-storage.service.ts"]
 class M14 {
  <<Outlier>>
  +extractTrackingUrls()
  +writeJsonAtomic()
  +isGzip()
  +inferQuality()
 }
 class M15["ma25-parser.service.ts"]
 class M15 {
  <<Outlier>>
  <<Untyped>>
  +parseMa25Line() FAT_67_LOC
  +splitRow()
  +parseMa25Lines()
  +mapObjectType()
 }
 class M16["match-calendar.service.ts"]
 class M16 {
  <<Outlier>>
  <<Untyped>>
  +formatMatchSummary() FAT_91_LOC
  +paginateCalendar()
  +parseCalendarMatchList()
  +calendarSlateMissedNearTerm()
 }
 class M17["prepared-replay-archive.ts"]
 class M17 {
  <<Outlier>>
  <<Untyped>>
  +validPreparedReplay()
  +configuredPreparedReplayArchive()
  +completedPreparedReplay()
  +digest()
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
 class M21["opta-xg.ts"]
 class M21 {
  <<Outlier>>
  <<Untyped>>
  +parseOptaExpectedGoals() FAT_69_LOC
  +isCompetitionXgEntitled()
  +competitionFromMatchInfo()
  +parseStatFloat()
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
 M0 ..> M17 : import L1
 M0 ..> M6 : import L2
 M0 ..> M3 : import L3
 M0 ..> M20 : import L4
 M0 ..> M16 : import L5
 M0 ..> M14 : import L6
 M4 ..> M3 : import L3
 M4 ..> M20 : import L4
 M6 ..> M7 : import L1
 M7 ..> M3 : import L6
 M7 ..> M11 : import L7
 M9 ..> M8 : import L1
 M9 ..> M3 : import L6
 M9 ..> M4 : import L7
 M9 ..> M1 : import L8
 M9 ..> M20 : import L9
 M9 ..> M22 : import L10
 M9 ..> M21 : import L11
 M12 ..> M16 : import L1
 M14 ..> M3 : import L10
 M14 ..> M5 : import L11
 M14 ..> M15 : import L12
 M15 ..> M5 : import L1
 M16 ..> M12 : import L1
 M16 ..> M2 : import L3
 M16 ..> M3 : import L4
 M16 ..> M9 : import L5
 M16 ..> M4 : import L8
 M16 ..> M18 : import L9
 M16 ..> M19 : import L10
 M16 ..> M20 : import L15
 M16 ..> M11 : import L16
 M16 ..> M22 : import L22
 M16 ..> M13 : import L31
 M17 ..> M10 : import L3
 M17 ..> M6 : import L4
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
 Logic["Inspected orchestration - A032"]:::outlier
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
 Module["gev-replay-prefetch.service.ts"]:::outlier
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
| A032-01 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/gev-replay-prefetch.service.ts:L74 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A032-02 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/gev-replay-prefetch.service.ts:L27 | archived | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A032-03 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | services/football-service/src/cache/compressed-json.ts:L29 | gzipSync | 3 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A032-04 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/opta-archive-source.ts:L1 | opta-archive-source.ts | 525 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A032-05 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/opta-archive-source.ts:L302 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A032-06 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L1 | sdapi.client.ts | 1598 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A032-07 | TS_SPEC_VIOLATION | LOW | services/football-service/src/integrations/sdapi.client.ts:L133 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=10 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A032-08 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/integrations/sdapi.client.ts:L345 | forbiddenFeeds, tokenRequests, tokenRetryAfter, feedRequests | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A032-09 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-match-venue.ts:L5 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A032-10 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-match-venue.ts:L15 | entries, pending | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A032-11 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-motm.ts:L1 | football-motm.ts | 479 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A032-12 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/gev-replay-storage.service.ts:L1 | gev-replay-storage.service.ts | 461 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A032-13 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/gev-replay-storage.service.ts:L85 | inFlight, manifestCache, indexCache, chunkCache | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A032-14 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/ma25-parser.service.ts:L121 | parseMa25Line | 67 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A032-15 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/ma25-parser.service.ts:L99 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A032-16 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L1 | match-calendar.service.ts | 659 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A032-17 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/match-calendar.service.ts:L212 | source type boundary | EXPLICIT_ANY=2; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A032-18 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/match-calendar.service.ts:L392 | inFlight | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A032-19 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/prepared-replay-archive.ts:L19 | source type boundary | EXPLICIT_ANY=9 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A032-20 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/prepared-replay-archive.ts:L33 | invalid, invalid | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A032-21 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/football-placeholder-team.ts:L30 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A032-22 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/utils/opta-xg.ts:L111 | parseOptaExpectedGoals | 69 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A032-23 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/opta-xg.ts:L102 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A032-24 | TS_SPEC_VIOLATION | LOW | services/football-service/src/utils/sdapi-contestant.ts:L67 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A032-01, A032-02, A032-03, A032-04, A032-05, A032-06, A032-07, A032-08, A032-09, A032-10, A032-11, A032-12, A032-13, A032-14, A032-15, A032-16, A032-17, A032-18, A032-19, A032-20, A032-21, A032-22, A032-23, A032-24. State maps to A032-02, A032-08, A032-10, A032-13, A032-18, A032-20.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| OBJECT_STORE | this.archived.add(fixtureId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-prefetch.service.ts:L73 |
| CACHE | redisClient.get(input.cacheKey) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L517 |
| CACHE | redisClient.set(input.cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L552 |
| CACHE | redisClient.get(ˋbody:${cacheEtagKey}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L567 |
| CACHE | redisClient.set(ˋbody:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L600 |
| CACHE | redisClient.set(ˋetag:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L601 |
| CACHE | redisClient.set(ˋbody:${cacheEtagKey}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L664 |
| CACHE | redisClient.get(ˋetag:${cacheEtagKey}ˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/integrations/sdapi.client.ts:L681 |
| CACHE | this.manifestCache.get(matchId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L124 |
| CACHE | this.manifestCache.set(matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L128 |
| CACHE | this.indexCache.set(indexPath) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L329 |
| CACHE | this.indexCache.get(indexPath) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L343 |
| CACHE | this.indexCache.set(indexPath) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L346 |
| CACHE | this.chunkCache.get(chunkPath) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L351 |
| CACHE | this.chunkCache.set(chunkPath) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L357 |
| CACHE | this.manifestCache.set(manifest.matchId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/gev-replay-storage.service.ts:L387 |
| CACHE | this.redis.del(ˋ${cacheKey}:recoveredˋ) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L497 |
| CACHE | this.redis.get(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L600 |
| CACHE | this.redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L614 |
| CACHE | this.redis.set(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L622 |
| CACHE | this.redis.del(lockKey) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/match-calendar.service.ts:L631 |
| OBJECT_STORE | this.store.read(root + 'manifest.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L49 |
| OBJECT_STORE | this.store.read(ˋ${root}${m.sha256}/${index}.jsonˋ) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L59 |
| OBJECT_STORE | this.store.read(root + 'manifest.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L81 |
| OBJECT_STORE | this.store.write(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L94 |
| OBJECT_STORE | this.store.read(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L95 |
| OBJECT_STORE | this.store.write(root + 'manifest.json') | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L102 |
| OBJECT_STORE | this.store.read(root + 'manifest.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L103 |
| OBJECT_STORE | this.store.read(this.root(id) + 'manifest.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L147 |
| OBJECT_STORE | this.store.read(key) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L156 |
| OBJECT_STORE | this.store.read(root + 'manifest.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L169 |
| OBJECT_STORE | this.store.read(root + 'manifest.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L239 |
| OBJECT_STORE | this.store.write(key) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L244 |
| OBJECT_STORE | this.store.write(root + 'manifest.json') | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L274 |
| OBJECT_STORE | this.store.read(root + 'manifest.json') | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/prepared-replay-archive.ts:L275 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=24, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/football-service/src/services/gev-replay-prefetch.service.ts | 98b966c51df968f6dbc63ae0ee2b31cb0aa790fd759d2ccc5c5633c8dc27f603 |
| services/football-service/src/cache/compressed-json.ts | ae02cc0e3592e5942f57974e5435569ae04dcef8178714c518ee4c1002539662 |
| services/football-service/src/cache/football-schedule.keys.ts | 47b0a0aa30fe4df7367bc5c1f66d5c6bf3eaff3a0a40e61fa41f5bf47e3a79ec |
| services/football-service/src/config/env.config.ts | 97e27b6e58d38ebc38bf209c8594097ddfae70ffae252ba288dfcff2a6a78ba3 |
| services/football-service/src/config/redis.config.ts | 4e043a837350ab28104da39c0147972869d0df600dd085acb599ade91be5c24e |
| services/football-service/src/dtos/gev-replay.dto.ts | b8cc7acba42f485e9153c3bb2593d7200a13552b6db22c38ca17a95eda52f005 |
| services/football-service/src/dtos/opta-archive.dto.ts | 6e87439ca6547c1d2e34a68c97be7b9af4db26e4800c4a922a23db8bd9bd89a3 |
| services/football-service/src/integrations/opta-archive-source.ts | fbcce7ceda8811fdf1d95260f027b1b7f5cbec9c485c711d4bf6d2ba9196562b |
| services/football-service/src/integrations/sdapi-request-context.ts | 27d83aaaae9a114478c95834c177e80f03bc16f8b414f0d8dcd71f3b775be6ca |
| services/football-service/src/integrations/sdapi.client.ts | d7ef45f168559ab95245ede0c64a1ef6941ca0847ca8fcffde454f4da6357d31 |
| services/football-service/src/services/f24-completion.ts | 1f9b999ed8024af96c032a13035c4f2e536ad7af87ebcaab8b91f8801f435057 |
| services/football-service/src/services/football-competition-priority.ts | c2292d7110f9263abc10fa63a41c2f830e754b69d0506177c64bb01fad5359ab |
| services/football-service/src/services/football-match-venue.ts | dcf0e3d193c8eab912954f432715a793dcb30629440434b6e979a75612b8fa1d |
| services/football-service/src/services/football-motm.ts | cb1814c7b8f9c1140c456703446686fffd5383f4f36755865b30371f3a24021e |
| services/football-service/src/services/gev-replay-storage.service.ts | bc3c05048c53cd027850dc13eaa01c1f96c41a73fb0dd685ac24bb2c82e5b02c |
| services/football-service/src/services/ma25-parser.service.ts | 134c3583f97fc68ee66a10055d091fd1a77107842d733a0260e3f9976622108f |
| services/football-service/src/services/match-calendar.service.ts | 8ee7589c352feb3ef11370cc64c163ef16c935b2ba80e3530a46899858bee510 |
| services/football-service/src/services/prepared-replay-archive.ts | a1c10e7b22f4a7ee6091359fb1cd73fd3927f387a12bf8e14624a729590a2cae |
| services/football-service/src/utils/football-competition-name.ts | f34cff2dc12d339525760ce352287fb2ab8293679be1fefd10edda502b10594f |
| services/football-service/src/utils/football-placeholder-team.ts | c953e9533fcb84daca991731be8dba26d84383150b05459946eab54adc852bb8 |
| services/football-service/src/utils/logger.ts | a81974224457cfb885e016a668c3e3260611dba6506284f4f23b21bcf5e001b2 |
| services/football-service/src/utils/opta-xg.ts | 476d8cab68055b18b25b3dfedb9bc459cb38260e7f080c758edbfb4ef7e29893 |
| services/football-service/src/utils/sdapi-contestant.ts | a7da17661b64925244ec4043315f9603582c6fa01d74c09027109f198cb0d8bf |
