# schedule.routes.ts — services/ingestion-service audit

```yaml
deploy_unit: "services/ingestion-service"
flow_name: "modules-schedule-schedule-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: match-schedule
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "services/ingestion-service/src/modules/schedule/schedule.routes.ts"
  - "services/ingestion-service/src/config/env.js"
  - "services/ingestion-service/src/config/logger.js"
  - "services/ingestion-service/src/data/identity/identity.ts"
  - "services/ingestion-service/src/middlewares/auth.middleware.ts"
  - "services/ingestion-service/src/models/dailySchedule.ts"
  - "services/ingestion-service/src/services/cache/redis.client.js"
  - "services/ingestion-service/src/services/ingestion/team-metadata-sync.service.ts"
  - "services/ingestion-service/src/services/opta/cricket-fixtures.transformer.ts"
  - "services/ingestion-service/src/services/opta/opta-status-map.ts"
  - "services/ingestion-service/src/services/opta/parsers/c1-fixtures-parser.ts"
  - "services/ingestion-service/src/services/opta/parsers/ma2-scorecard-parser.ts"
  - "services/ingestion-service/src/services/opta/sdapi.client.js"
  - "services/ingestion-service/src/services/opta/xml-parser.ts"
  - "services/ingestion-service/src/services/schedule/competition-priority.ts"
  - "services/ingestion-service/src/services/schedule/enrich.ts"
  - "services/ingestion-service/src/services/schedule/opta-daily.ts"
  - "services/ingestion-service/src/services/schedule/schedule-range.ts"
  - "services/ingestion-service/src/services/schedule/types.ts"
  - "services/ingestion-service/src/services/supabase/client.ts"
  - "services/ingestion-service/src/services/supabase/key-players.ts"
  - "services/ingestion-service/src/services/supabase/match-details.ts"
  - "services/ingestion-service/src/types/auth.ts"
  - "services/ingestion-service/src/utils/tournamentName.ts"
unattached_dependencies:
  - "services/ingestion-service/src/services/ingestion/team-metadata-sync.service.ts:L2 \u2192 ../supabase/teams.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/ingestion/team-metadata-sync.service.ts:L5 \u2192 ../../utils/s3.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/parsers/ma2-scorecard-parser.ts:L1 \u2192 ../scorecard.types.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/schedule/enrich.ts:L6 \u2192 ../supabase/venues.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/schedule/enrich.ts:L10 \u2192 ../../utils/s3.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/schedule/enrich.ts:L12 \u2192 ../supabase/squads.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/schedule/enrich.ts:L14 \u2192 ../../models/matchTimeline.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/schedule/enrich.ts:L15 \u2192 ../../models/teamResults.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/schedule/enrich.ts:L16 \u2192 ./match-summary.transformer.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/schedule/enrich.ts:L21 \u2192 ./match-status-text/opta.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/schedule/enrich.ts:L22 \u2192 ./team-results.transformer.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/schedule/enrich.ts:L24 \u2192 ../chat/chat.service.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/schedule/enrich.ts:L25 \u2192 ../opta/opta-timeline.transformer.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/schedule/enrich.ts:L30 \u2192 ./schedule-internal.types.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/schedule/enrich.ts:L42 \u2192 ../../data/dao/entities.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/supabase/key-players.ts:L2 \u2192 ../../utils/s3.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/supabase/key-players.ts:L3 \u2192 ../opta/specialist.mapper.js \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [ingestion-service--modules-schedule-schedule-routes-audit.txt](../evidence/ingestion-service--modules-schedule-schedule-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/ingestion-service/src/modules/schedule/schedule.routes.ts | 131 | N | L7 \| const \| scheduleRouter | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/config/env.js | 88 | N | L76 \| const \| env | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/config/logger.js | 10 | N | L3 \| const \| logger | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/data/identity/identity.ts | 96 | N | L4 \| const \| arenaIdSchema; L7 \| const \| providerSchema; L8 \| type \| Provider; L10 \| const \| entityKindSchema; L18 \| type \| EntityKind; L20 \| const \| providerEntityRefSchema; L25 \| type \| ProviderEntityRef; L27 \| type \| ArenaEntityRef; L32 \| type \| EntityIdentifier; L34 \| type \| ProviderMapping; L44 \| function \| resolveCanonicalArenaId; L62 \| function \| parseEntityIdentifier; L78 \| function \| sameProviderEntityId; L89 \| function \| normalizeOptaFixtureId | 0/0/0/1/0/0 | N |
| services/ingestion-service/src/middlewares/auth.middleware.ts | 91 | N | L40 \| function \| verifyAccessToken; L52 \| function \| verifyBearerHeader; L57 \| function \| requireApiKey; L69 \| function \| requireAuth | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/models/dailySchedule.ts | 67 | N | L58 \| const \| dailyScheduleSchema; L65 \| type \| DailyScheduleResponse; L66 \| type \| ScheduledSportEvent | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/cache/redis.client.js | 134 | N | L4 \| const \| redis; L15 \| function \| bullMQConnectionOpts; L27 \| const \| pubRedis; L33 \| const \| cacheKey; L127 \| function \| setJson; L130 \| function \| getJson | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/services/ingestion/team-metadata-sync.service.ts | 68 | N | L7 \| const \| TEAM_META_TTL; L14 \| function \| getOrFetchTeamMetadata; L59 \| function \| syncTeamMetadataFromSchedule | 0/0/0/2/0/0 | N |
| services/ingestion-service/src/services/opta/cricket-fixtures.transformer.ts | 114 | N | L20 \| function \| transformOptaFixturesToDailySchedule | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/opta/opta-status-map.ts | 128 | N | L7 \| type \| SportradarLikeStatus; L29 \| function \| mapOptaStatus; L80 \| function \| mapOptaGameType | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/opta/parsers/c1-fixtures-parser.ts | 260 | N | L4 \| type \| OptaFixtureTeam; L10 \| type \| OptaFixtureVenue; L21 \| type \| OptaFixture; L45 \| type \| OptaFixturesTour; L53 \| type \| OptaFixturesCompetition; L59 \| type \| OptaTeamRef; L66 \| type \| ParsedC1; L160 \| function \| parseC1Fixtures | 0/0/0/1/0/0 | N |
| services/ingestion-service/src/services/opta/parsers/ma2-scorecard-parser.ts | 173 | N | L3 \| function \| parseMA2ToLiveScorecard | 10/0/0/0/0/0 | N |
| services/ingestion-service/src/services/opta/sdapi.client.js | 180 | N | L4 \| class \| SdapiClient; L179 \| const \| sdapiClient | 0/0/0/0/0/0 | Y |
| services/ingestion-service/src/services/opta/xml-parser.ts | 18 | N | L8 \| function \| parseXml | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/schedule/competition-priority.ts | 207 | N | L3 \| type \| CompetitionType; L5 \| const \| UNKNOWN_INTERNATIONAL_PRIORITY; L6 \| const \| DOMESTIC_PRIORITY; L55 \| function \| getInternationalTeamPriority; L83 \| function \| getSeriesPriority; L93 \| function \| getMatchCompetitionPriority; L150 \| function \| orderMatchesByCompetitionPriority | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/schedule/enrich.ts | 683 | Y | L345 \| function \| buildOptaEnrichedSchedule; L648 \| function \| rebuildEnrichedSchedule; L663 \| const \| ENRICHED_SCHEDULE_TTL_SECONDS; L674 \| function \| scheduleEnrichedRebuild | 14/0/0/2/0/0 | N |
| services/ingestion-service/src/services/schedule/opta-daily.ts | 574 | Y | L41 \| function \| loadOptaRawSchedule; L74 \| function \| getOptaDailySchedule; L107 \| function \| getOptaRecentResults; L457 \| function \| getOptaHomeSchedule; L510 \| const \| MAX_SCHEDULE_RANGE_DAYS; L536 \| function \| getOptaScheduleRange; L558 \| function \| getOptaSDAPIScorecard | 6/0/0/1/0/0 | N |
| services/ingestion-service/src/services/schedule/schedule-range.ts | 24 | N | L8 \| function \| mergeScheduleRangeMatches | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/schedule/types.ts | 148 | N | L6 \| type \| KeyPlayerItem; L18 \| type \| KeyPlayerTeam; L26 \| type \| KeyPlayersGroup; L30 \| type \| TeamResultMatch; L40 \| type \| TeamFormGuide; L44 \| type \| InningsEntry; L55 \| type \| CanonicalIdentityDto; L61 \| type \| EnrichedTeam; L73 \| type \| EnrichedVenue; L84 \| type \| EnrichedSummary; L96 \| type \| EnrichedDailyMatch; L114 \| type \| DailyScheduleEnvelope; L130 \| const \| INACTIVE_STATUSES; L143 \| function \| omitFromDailySchedule | 1/0/0/0/0/0 | N |
| services/ingestion-service/src/services/supabase/client.ts | 60 | N | L10 \| function \| validateSupabaseAccessToken; L31 \| function \| getActiveTournamentIds | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/supabase/key-players.ts | 126 | N | L51 \| function \| fetchKeyPlayersForMatches | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/services/supabase/match-details.ts | 52 | N | L18 \| function \| fetchPitchReportsForMatches | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/types/auth.ts | 7 | N | L1 \| type \| AuthContext | 0/0/0/0/0/0 | N |
| services/ingestion-service/src/utils/tournamentName.ts | 64 | N | L40 \| function \| normalizeTournamentName | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/ingestion-service/src/services/schedule/competition-priority.ts:L8 INTERNATIONAL_GAME_TYPE_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/ingestion-service/src/services/schedule/competition-priority.ts:L13 DOMESTIC_GAME_TYPE_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/ingestion-service/src/services/schedule/types.ts:L130 INACTIVE_STATUSES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 9 | USE | DYNAMIC_OR_MIDDLEWARE | requireAuth |
| 20 | GET | /schedule/daily | inline-handler |
| 52 | GET | /schedule/results | inline-handler |
| 71 | GET | /schedule/range | inline-handler |
| 97 | GET | /schedule/home | inline-handler |
| 118 | GET | /schedule/matches/:matchId/scorecard | inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["schedule.routes.ts"]
 class M0 {
 }
 class M1["env.js"]
 class M1 {
  <<Outlier>>
 }
 class M2["logger.js"]
 class M2 {
  <<Outlier>>
 }
 class M3["identity.ts"]
 class M3 {
  <<Outlier>>
  <<Untyped>>
  +parseEntityIdentifier()
  +resolveCanonicalArenaId()
  +normalizeOptaFixtureId()
  +sameProviderEntityId()
 }
 class M4["auth.middleware.ts"]
 class M4 {
  +requireAuth()
  +readScopesFromJwtClaims()
  +readRoles()
  +verifyAccessToken()
 }
 class M5["dailySchedule.ts"]
 class M5 {
 }
 class M6["redis.client.js"]
 class M6 {
  <<Outlier>>
  +bullMQConnectionOpts()
  +getJson()
  +setJson()
 }
 class M7["team-metadata-sync.service.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
  +getOrFetchTeamMetadata()
  +syncTeamMetadataFromSchedule()
 }
 class M8["cricket-fixtures.transformer.ts"]
 class M8 {
  +toScheduledSportEvent()
  +transformOptaFixturesToDailySchedule()
  +buildAbbreviationMap()
 }
 class M9["opta-status-map.ts"]
 class M9 {
  +mapOptaStatus()
  +mapOptaGameType()
 }
 class M10["c1-fixtures-parser.ts"]
 class M10 {
  <<Outlier>>
  <<Untyped>>
  +parseC1Fixtures() FAT_100_LOC
  +toSlug()
  +gameDateToIso()
  +toNum()
 }
 class M11["ma2-scorecard-parser.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
  +parseMA2ToLiveScorecard() FAT_159_LOC
  +mapStatus()
 }
 class M12["sdapi.client.js"]
 class M12 {
  <<Outlier>>
 }
 class M13["xml-parser.ts"]
 class M13 {
  +parseXml()
 }
 class M14["competition-priority.ts"]
 class M14 {
  +orderMatchesByCompetitionPriority()
  +getMatchCompetitionPriority()
  +getInternationalTeamPriority()
  +getSeriesPriority()
 }
 class M15["enrich.ts"]
 class M15 {
  <<Outlier>>
  <<Untyped>>
  +buildOptaEnrichedSchedule() FAT_284_LOC
  +mapEnrichedMatch() FAT_139_LOC
  +loadTeamMetadata()
  +loadVenueWeather()
 }
 class M16["opta-daily.ts"]
 class M16 {
  <<Outlier>>
  <<Untyped>>
  +getOptaRecentResults() FAT_349_LOC
  +getOptaHomeSchedule()
  +enumerateInclusiveDates()
  +getOptaScheduleRange()
 }
 class M17["schedule-range.ts"]
 class M17 {
  +mergeScheduleRangeMatches()
 }
 class M18["types.ts"]
 class M18 {
  <<Outlier>>
  <<Untyped>>
  +omitFromDailySchedule()
 }
 class M19["client.ts"]
 class M19 {
  +getActiveTournamentIds()
  +validateSupabaseAccessToken()
 }
 class M20["key-players.ts"]
 class M20 {
  <<Outlier>>
  +fetchKeyPlayersForMatches() FAT_75_LOC
  +authHeaders()
  +mapHand()
 }
 class M21["match-details.ts"]
 class M21 {
  +fetchPitchReportsForMatches()
  +authHeaders()
 }
 class M22["auth.ts"]
 class M22 {
 }
 class M23["tournamentName.ts"]
 class M23 {
  +normalizeTournamentName()
  +escapeRegex()
 }
 M0 ..> M4 : import L2
 M0 ..> M1 : import L3
 M0 ..> M16 : import L4
 M0 ..> M18 : import L5
 M2 ..> M1 : import L2
 M4 ..> M1 : import L3
 M4 ..> M19 : import L4
 M4 ..> M22 : import L5
 M6 ..> M1 : import L2
 M6 ..> M2 : import L3
 M7 ..> M6 : import L1
 M7 ..> M5 : import L3
 M7 ..> M2 : import L4
 M8 ..> M10 : import L1
 M8 ..> M5 : import L2
 M8 ..> M7 : import L6
 M8 ..> M23 : import L7
 M10 ..> M13 : import L1
 M10 ..> M9 : import L2
 M12 ..> M1 : import L1
 M12 ..> M2 : import L2
 M12 ..> M6 : import L3
 M14 ..> M18 : import L1
 M15 ..> M6 : import L1
 M15 ..> M1 : import L2
 M15 ..> M2 : import L3
 M15 ..> M20 : import L4
 M15 ..> M21 : import L5
 M15 ..> M7 : import L11
 M15 ..> M5 : import L13
 M15 ..> M16 : import L23
 M15 ..> M18 : import L35
 M15 ..> M23 : import L41
 M15 ..> M3 : import L46
 M15 ..> M3 : import L47
 M15 ..> M14 : import L48
 M16 ..> M6 : import L1
 M16 ..> M10 : import L2
 M16 ..> M8 : import L3
 M16 ..> M5 : import L4
 M16 ..> M18 : import L8
 M16 ..> M2 : import L9
 M16 ..> M15 : import L10
 M16 ..> M12 : import L14
 M16 ..> M11 : import L15
 M16 ..> M3 : import L16
 M16 ..> M14 : import L17
 M16 ..> M17 : import L21
 M17 ..> M14 : import L1
 M17 ..> M18 : import L2
 M19 ..> M1 : import L1
 M20 ..> M1 : import L1
 M20 ..> M18 : import L4
 M21 ..> M1 : import L1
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
 Logic["Inspected orchestration - A043"]:::outlier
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
| `'Invalid data provider'` at services/ingestion-service/src/modules/schedule/schedule.routes.ts:L34 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `ˋUnsupported DATA_PROVIDER=${env.DATA_PROVIDER}ˋ` at services/ingestion-service/src/modules/schedule/schedule.routes.ts:L35 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `'Schedule not found'` at services/ingestion-service/src/modules/schedule/schedule.routes.ts:L41 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `ˋNo cached daily schedule for ${date} (provider=${env.DATA_PROVIDER}).ˋ` at services/ingestion-service/src/modules/schedule/schedule.routes.ts:L42 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `'Results feed is currently only supported for Opta'` at services/ingestion-service/src/modules/schedule/schedule.routes.ts:L55 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | Y |
| `'Range feed is currently only supported for Opta'` at services/ingestion-service/src/modules/schedule/schedule.routes.ts:L74 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | Y |
| `'Invalid query'` at services/ingestion-service/src/modules/schedule/schedule.routes.ts:L81 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Both from and to query params are required (YYYY-MM-DD).'` at services/ingestion-service/src/modules/schedule/schedule.routes.ts:L82 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `'Invalid date range'` at services/ingestion-service/src/modules/schedule/schedule.routes.ts:L91 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `error.message` at services/ingestion-service/src/modules/schedule/schedule.routes.ts:L91 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `'Home feed is currently only supported for Opta'` at services/ingestion-service/src/modules/schedule/schedule.routes.ts:L100 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | Y |
| `'Scorecard not available'` at services/ingestion-service/src/modules/schedule/schedule.routes.ts:L124 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `matchId` at services/ingestion-service/src/modules/schedule/schedule.routes.ts:L124 | Serializer expression; upstream mapping UNKNOWN if not literal | `matchId` | UNKNOWN (FE file not attached) | N | N |
| `'Internal API key not configured'` at services/ingestion-service/src/middlewares/auth.middleware.ts:L60 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Invalid API key'` at services/ingestion-service/src/middlewares/auth.middleware.ts:L64 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Invalid internal service token'` at services/ingestion-service/src/middlewares/auth.middleware.ts:L82 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Invalid or expired token'` at services/ingestion-service/src/middlewares/auth.middleware.ts:L88 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["schedule.routes.ts"]:::outlier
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
| A043-01 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/config/env.js:L1 | env | services/ingestion-service/src/config/env (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A043-02 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/config/logger.js:L1 | logger | services/ingestion-service/src/config/logger (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A043-03 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/data/identity/identity.ts:L54 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A043-04 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/services/cache/redis.client.js:L1 | redis.client | services/ingestion-service/src/services/cache/redis.client (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A043-05 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/services/ingestion/team-metadata-sync.service.ts:L26 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A043-06 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/src/services/opta/parsers/c1-fixtures-parser.ts:L160 | parseC1Fixtures | 100 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A043-07 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/services/opta/parsers/c1-fixtures-parser.ts:L173 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A043-08 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/src/services/opta/parsers/ma2-scorecard-parser.ts:L3 | parseMA2ToLiveScorecard | 159 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A043-09 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/services/opta/parsers/ma2-scorecard-parser.ts:L3 | source type boundary | EXPLICIT_ANY=10 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A043-10 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/services/opta/sdapi.client.js:L1 | sdapi.client | services/ingestion-service/src/services/opta/sdapi.client (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |
| A043-11 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/src/services/schedule/enrich.ts:L1 | enrich.ts | 683 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A043-12 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/services/schedule/enrich.ts:L213 | source type boundary | EXPLICIT_ANY=14; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A043-13 | STATEFUL_MEMORY_CACHE | MEDIUM | services/ingestion-service/src/services/schedule/enrich.ts:L668 | pendingRebuildTimers | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A043-14 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/src/services/schedule/opta-daily.ts:L1 | opta-daily.ts | 574 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A043-15 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/services/schedule/opta-daily.ts:L111 | source type boundary | EXPLICIT_ANY=6; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A043-16 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/services/schedule/types.ts:L111 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A043-17 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/src/services/supabase/key-players.ts:L51 | fetchKeyPlayersForMatches | 75 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |

Diagram outlier parity: Module/Logic maps to A043-01, A043-02, A043-03, A043-04, A043-05, A043-06, A043-07, A043-08, A043-09, A043-10, A043-11, A043-12, A043-13, A043-14, A043-15, A043-16, A043-17. State maps to A043-13.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redis.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/cache/redis.client.js:L128 |
| CACHE | redis.get(key) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/cache/redis.client.js:L131 |
| RELATIONAL_DB | symidByTeamId.get(fixture.home_team.id) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/cricket-fixtures.transformer.ts:L62 |
| RELATIONAL_DB | symidByTeamId.get(fixture.away_team.id) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/cricket-fixtures.transformer.ts:L64 |
| CACHE | redis.get(this.tokenCacheKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/sdapi.client.js:L17 |
| CACHE | redis.set(this.tokenCacheKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/sdapi.client.js:L45 |
| CACHE | redis.setex(cacheKey.optaScorecard(providerId)) | WRITE | JSON.stringify(sc) — argument ordering must be checked; exact TTL UNKNOWN | Y | services/ingestion-service/src/services/schedule/enrich.ts:L383 |
| CACHE | redis.setex(keys[index] as string) | WRITE | JSON.stringify(sc) — argument ordering must be checked; exact TTL UNKNOWN | N | services/ingestion-service/src/services/schedule/opta-daily.ts:L347 |
| CACHE | redis.set(cacheKey.optaScorecard(providerId)) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service/src/services/schedule/opta-daily.ts:L571 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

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
| services/ingestion-service/src/modules/schedule/schedule.routes.ts | f4aca88402697a1053733c036b0da285479f8f4876b55a083b2ec134b5ce8c09 |
| services/ingestion-service/src/config/env.js | d3976806fed7396860c3b28871578de2e7fce89e221c00780686e05fd4f53a78 |
| services/ingestion-service/src/config/logger.js | a6e0e9efd374563502018af2d79cac671451eff1217cbdd43705568735f7a92f |
| services/ingestion-service/src/data/identity/identity.ts | f0bbec3ff5c6abe582b929989082734371c93aace78c6466534cb5b6d0342afb |
| services/ingestion-service/src/middlewares/auth.middleware.ts | 3095649eb1a86c64ceb03ff20943badbdb857c719e53cc425958a205d4c20152 |
| services/ingestion-service/src/models/dailySchedule.ts | f4e5bd6136413a22e4835db482b3ddde9f67e1d454ec37416bdd69cebb28b945 |
| services/ingestion-service/src/services/cache/redis.client.js | c85522105b4917db40732bb83621f4e0418a06112e4a665e91fb8c766723758a |
| services/ingestion-service/src/services/ingestion/team-metadata-sync.service.ts | 61ef22cf9f7ef20ecfe256796d5b8add8170ffdcd077b97cf125324133595333 |
| services/ingestion-service/src/services/opta/cricket-fixtures.transformer.ts | 496b0f2e5249ce1031eedab0268b5b62deb5a72a3e5fab5d92db2709508e4531 |
| services/ingestion-service/src/services/opta/opta-status-map.ts | a599180b5ecfe2954dee0b20bc6bf9abee55525c9774c5e0c03042196772a099 |
| services/ingestion-service/src/services/opta/parsers/c1-fixtures-parser.ts | 84f423cef292759ba58f18844af0fe8032290db6b67e548353af985e48f87f8c |
| services/ingestion-service/src/services/opta/parsers/ma2-scorecard-parser.ts | 29d01a686b2a2f9d2ffc8da23197664d1f7632e64cd05f928fabe964789a9ad0 |
| services/ingestion-service/src/services/opta/sdapi.client.js | 384e026613214e2803b298107c5fd3b6bc301e79b0c8278d31d3c6d81e1b2d20 |
| services/ingestion-service/src/services/opta/xml-parser.ts | 211197578ced742174b7d7ae4faa697a8db35b586b675b2e7424d22c116d2f33 |
| services/ingestion-service/src/services/schedule/competition-priority.ts | 580190a0eedffc67492ac0e02b5f6c5bf30bd2223302ab309fbd16e3ad0cf44c |
| services/ingestion-service/src/services/schedule/enrich.ts | 195f463750715ae1cc90bae3a4bec2e13b371bdaa97a260eb050a01305de8a17 |
| services/ingestion-service/src/services/schedule/opta-daily.ts | f03102785f7ff707bebe21bff8fa9396dffcb78fe017f2e53c4c809e4e9fbecd |
| services/ingestion-service/src/services/schedule/schedule-range.ts | 2f8218754ece776c87bee9edba19f6cee837c06bbd48d1d4dc101cd886bfbb8c |
| services/ingestion-service/src/services/schedule/types.ts | 18dfc75a330c03b3037119710f4cea2af900043c81fcab9f8865fd729bf29815 |
| services/ingestion-service/src/services/supabase/client.ts | cb4aba326d262a65488a77cb57710d678b6862645fc2b826e5f8394ae4887f8e |
| services/ingestion-service/src/services/supabase/key-players.ts | c4c27cc32df7fe266c3f9e5636161a3de48be757afc9e3d7c9b18eac16ba4f2e |
| services/ingestion-service/src/services/supabase/match-details.ts | 9fb8ae7eb819e1415d2d515c0ed9c24f5108f09815c4e9dfadabae69e5cbd660 |
| services/ingestion-service/src/types/auth.ts | 59173b08d5fbdc7230f2f4c6c191d6f715a0ffe8bfb43d433b4f3d8f446fbf5d |
| services/ingestion-service/src/utils/tournamentName.ts | d27557cb854c472452044f3817c07cf27c63854de5a768ea003577d729ac7cc1 |
