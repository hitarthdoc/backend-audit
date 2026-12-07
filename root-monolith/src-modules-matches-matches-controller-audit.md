# matches.controller.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-modules-matches-matches-controller"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: matches-controller
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/modules/matches/matches.controller.ts"
  - "src/config/env.ts"
  - "src/config/logger.ts"
  - "src/config/mail-from.ts"
  - "src/data/dao/entity-identities.repository.ts"
  - "src/data/dao/matches.repository.ts"
  - "src/data/identity/identity.ts"
  - "src/modules/matches/cricket-chart-select.ts"
  - "src/modules/matches/cricket-scorecard-archive.ts"
  - "src/modules/matches/cricket-timeline.transformer.ts"
  - "src/modules/matches/cricketTimeline.ts"
  - "src/modules/matches/matchLineups.service.ts"
  - "src/modules/matches/matchSummary.transformer.ts"
  - "src/modules/matches/sportradarMatchLineups.ts"
  - "src/modules/matches/sportradarMatchTimeline.ts"
  - "src/modules/players/players.service.ts"
  - "src/modules/players/services/impact-metrics.service.ts"
  - "src/modules/schedule/schedule.types.ts"
  - "src/modules/schedule/sport-event-status.enums.ts"
  - "src/services/redis/client.ts"
  - "src/services/sse/manager.ts"
  - "src/services/supabase/client.ts"
  - "src/utils/playerName.ts"
  - "src/utils/response.ts"
unattached_dependencies:
  - "src/modules/matches/cricket-scorecard-archive.ts:L2 \u2192 ./opta-archive/xml-parser \u2014 UNKNOWN (file not attached)"
  - "src/modules/matches/cricket-scorecard-archive.ts:L3 \u2192 ./opta-archive/c14-scorecard-parser \u2014 UNKNOWN (file not attached)"
  - "src/modules/matches/matchSummary.transformer.ts:L2 \u2192 ../schedule/match-status-text \u2014 UNKNOWN (file not attached)"
  - "src/modules/players/players.service.ts:L4 \u2192 ../../utils/api-error \u2014 UNKNOWN (file not attached)"
  - "src/modules/players/players.service.ts:L7 \u2192 ../../utils/s3 \u2014 UNKNOWN (file not attached)"
  - "src/modules/players/players.service.ts:L8 \u2192 ./players.constants \u2014 UNKNOWN (file not attached)"
  - "src/modules/players/players.service.ts:L10 \u2192 ../schedule/schedule-visibility \u2014 UNKNOWN (file not attached)"
  - "src/modules/players/players.service.ts:L11 \u2192 ../sports/sports \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-modules-matches-matches-controller-audit.txt](../evidence/root-monolith--src-modules-matches-matches-controller-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/modules/matches/matches.controller.ts | 1150 | Y | L95 \| function \| matchLiveHandler; L201 \| function \| optaLiveHandler; L293 \| function \| mockMatchLiveHandler; L358 \| function \| matchLineupsHandler; L493 \| function \| getOptaScorecardHandler; L626 \| function \| getOptaCommentaryHandler; L704 \| function \| matchChartsHandler; L803 \| function \| matchPitchReportHandler; L883 \| function \| matchWagonWheelHandler; L1014 \| function \| matchPitchMapHandler; L1077 \| function \| matchBowlerPitchMapHandler; L1133 \| function \| matchImpactMetricsHandler | 1/0/0/9/0/0 | N |
| src/config/env.ts | 98 | N | L96 \| const \| env; L97 \| const \| corsOrigins | 0/0/0/0/0/0 | N |
| src/config/logger.ts | 29 | N | L18 \| const \| logger; L24 \| const \| morganStream | 0/0/0/0/0/0 | N |
| src/config/mail-from.ts | 21 | N | L14 \| function \| resolveMailFromEmail; L18 \| function \| resolveMailFromName | 0/0/0/0/0/0 | N |
| src/data/dao/entity-identities.repository.ts | 132 | N | L11 \| type \| MappingWriteSource; L31 \| function \| providerMappingTable; L40 \| function \| assertProviderMappingOwnership; L53 \| class \| EntityIdentitiesRepository; L131 \| const \| entityIdentitiesRepository | 0/0/1/0/0/0 | N |
| src/data/dao/matches.repository.ts | 115 | N | L19 \| type \| MatchIdentity; L26 \| function \| matchCacheLookupIds; L41 \| function \| resolveMatchMapping; L61 \| class \| MatchesRepository; L114 \| const \| matchesRepository | 0/0/0/0/0/0 | N |
| src/data/identity/identity.ts | 84 | N | L4 \| const \| arenaIdSchema; L7 \| const \| providerSchema; L8 \| type \| Provider; L10 \| const \| entityKindSchema; L18 \| type \| EntityKind; L20 \| const \| providerEntityRefSchema; L25 \| type \| ProviderEntityRef; L27 \| type \| ArenaEntityRef; L32 \| type \| EntityIdentifier; L34 \| type \| ProviderMapping; L44 \| function \| resolveCanonicalArenaId; L62 \| function \| parseEntityIdentifier; L78 \| function \| sameProviderEntityId | 0/0/0/1/0/0 | N |
| src/modules/matches/cricket-chart-select.ts | 138 | N | L6 \| type \| ChartSeries; L12 \| function \| parseChartArray; L22 \| function \| ballRunSum; L33 \| function \| wormCumulativeTotal; L94 \| function \| chooseCricketCharts; L128 \| function \| parseAlias | 0/0/0/2/0/0 | N |
| src/modules/matches/cricket-scorecard-archive.ts | 188 | N | L6 \| function \| needsScorecardDismissalDetails; L15 \| type \| ArchiveStorage; L20 \| class \| S3ScorecardStorage; L67 \| function \| parseCompletedArchive; L88 \| class \| CricketScorecardArchive | 4/0/0/4/0/0 | N |
| src/modules/matches/cricket-timeline.transformer.ts | 159 | N | L57 \| function \| transformTimelineForBroadcast | 0/0/0/0/0/0 | N |
| src/modules/matches/cricketTimeline.ts | 285 | N | L3 \| named-export \| OverBall; L3 \| named-export \| OverManhattan; L3 \| named-export \| WormPoint; L6 \| type \| PlayerRef; L14 \| type \| ArenaMetricsRef; L19 \| type \| BatterRef; L37 \| type \| BowlerRef; L54 \| type \| CricketTeam; L68 \| type \| DeliveryInfo; L85 \| type \| BowlingInfo; L104 \| type \| BattingInfo; L133 \| type \| DismissalInfo; L143 \| type \| FieldingInfo; L167 \| type \| CricketTimelineEvent; L203 \| type \| MatchState; L225 \| type \| ReEmitReason; L245 \| type \| LatestChartPoints; L251 \| type \| CricketTimelineBroadcast | 0/0/0/0/0/0 | N |
| src/modules/matches/matchLineups.service.ts | 228 | N | L8 \| type \| LineupPlayerRow; L19 \| type \| LineupEntry; L41 \| type \| TeamLineupResult; L52 \| type \| MatchLineupsResult; L67 \| function \| buildMatchLineups | 0/0/0/3/0/0 | N |
| src/modules/matches/matchSummary.transformer.ts | 381 | Y | L8 \| type \| OverBall; L16 \| type \| OverTimeline; L21 \| type \| InningsBallByBall; L26 \| type \| OverManhattan; L33 \| type \| InningsManhattan; L38 \| type \| WormPoint; L44 \| type \| InningsWorm; L79 \| function \| computeMatchCharts; L171 \| function \| extractCompletedInningsOvers; L228 \| type \| MatchSummaryBroadcast; L267 \| const \| DEFAULT_INNINGS; L337 \| function \| transformSummaryForBroadcast | 0/0/0/4/0/0 | N |
| src/modules/matches/sportradarMatchLineups.ts | 58 | N | L32 \| const \| matchLineupsSchema; L55 \| type \| MatchLineupsResponse; L56 \| type \| LineupPlayer; L57 \| type \| TeamLineup | 0/0/0/0/0/0 | N |
| src/modules/matches/sportradarMatchTimeline.ts | 362 | Y | L329 \| const \| matchTimelineSchema; L361 \| type \| MatchTimelineResponse | 0/0/0/0/0/0 | N |
| src/modules/players/players.service.ts | 271 | N | L13 \| class \| PlayersService; L270 \| const \| playersService | 6/0/0/0/0/0 | N |
| src/modules/players/services/impact-metrics.service.ts | 276 | N | L4 \| type \| AdvancedMetricsEvent; L30 \| type \| PlayerImpactScore; L44 \| class \| ImpactMetricsService; L272 \| const \| impactMetricsService | 0/0/0/0/0/0 | N |
| src/modules/schedule/schedule.types.ts | 100 | N | L3 \| type \| Competitor; L12 \| type \| Venue; L20 \| type \| VenueWeather; L34 \| type \| Tournament; L43 \| type \| ScheduledSportEvent; L53 \| type \| DailyScheduleResponse; L58 \| type \| PeriodScore; L74 \| type \| SummaryCompetitor; L81 \| type \| SportEventStatus | 0/0/0/0/0/0 | N |
| src/modules/schedule/sport-event-status.enums.ts | 49 | N | L43 \| const \| CLOSE_SSE_SUMMARY_STATUSES | 0/0/0/0/0/0 | N |
| src/services/redis/client.ts | 86 | N | L8 \| function \| getRedisClient; L29 \| function \| closeRedis; L39 \| const \| cacheKey | 0/0/0/0/0/0 | N |
| src/services/sse/manager.ts | 145 | N | L142 \| const \| sseManager; L143 \| const \| sseMockManager; L144 \| const \| sseOptaManager | 0/0/0/0/0/0 | N |
| src/services/supabase/client.ts | 18 | N | L5 \| const \| supabaseAnonClient; L12 \| const \| supabaseAdminClient | 0/0/0/0/0/0 | N |
| src/utils/playerName.ts | 38 | N | L12 \| function \| parsePlayerName | 0/0/0/0/0/0 | N |
| src/utils/response.ts | 33 | N | L14 \| const \| sendSuccess; L24 \| const \| sendError | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- src/modules/matches/matches.controller.ts:L674 CHART_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- src/modules/matches/matchSummary.transformer.ts:L62 MARKER_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- src/modules/schedule/sport-event-status.enums.ts:L43 CLOSE_SSE_SUMMARY_STATUSES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 183 | setInterval | () => writeHeartbeat(res) | Invocation/enablement UNKNOWN |
| 271 | setInterval | () => res.write(': keep-alive\n\n') | Invocation/enablement UNKNOWN |
| 344 | setInterval | () => writeHeartbeat(res) | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["matches.controller.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +getOptaScorecardHandler() FAT_114_LOC
  +matchChartsHandler() FAT_98_LOC
  +matchLiveHandler() FAT_93_LOC
  +optaLiveHandler() FAT_75_LOC
 }
 class M1["env.ts"]
 class M1 {
 }
 class M2["logger.ts"]
 class M2 {
 }
 class M3["mail-from.ts"]
 class M3 {
  +firstDefined()
  +resolveMailFromEmail()
  +resolveMailFromName()
 }
 class M4["entity-identities.repository.ts"]
 class M4 {
  <<Outlier>>
  <<Untyped>>
  +assertProviderMappingOwnership()
  +providerMappingTable()
  +canonicalColumn()
 }
 class M5["matches.repository.ts"]
 class M5 {
  +matchCacheLookupIds()
  +resolveMatchMapping()
 }
 class M6["identity.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
  +parseEntityIdentifier()
  +resolveCanonicalArenaId()
  +sameProviderEntityId()
 }
 class M7["cricket-chart-select.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
  +chartsFromBalls()
  +chooseCricketCharts()
  +wormCumulativeTotal()
  +parseAlias()
 }
 class M8["cricket-scorecard-archive.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
  +limited()
  +needsScorecardDismissalDetails()
  +parseCompletedArchive()
 }
 class M9["cricket-timeline.transformer.ts"]
 class M9 {
  <<Outlier>>
  +transformTimelineForBroadcast() FAT_102_LOC
  +extractTeams()
  +extractMatchState()
 }
 class M10["cricketTimeline.ts"]
 class M10 {
 }
 class M11["matchLineups.service.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
  +buildMatchLineups() FAT_161_LOC
 }
 class M12["matchSummary.transformer.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +computeMatchCharts() FAT_81_LOC
  +transformSummaryForBroadcast()
  +buildTeamInnings()
  +extractCompletedInningsOvers()
 }
 class M13["sportradarMatchLineups.ts"]
 class M13 {
 }
 class M14["sportradarMatchTimeline.ts"]
 class M14 {
  <<Outlier>>
 }
 class M15["players.service.ts"]
 class M15 {
  <<Outlier>>
  <<Untyped>>
 }
 class M16["impact-metrics.service.ts"]
 class M16 {
  <<Outlier>>
 }
 class M17["schedule.types.ts"]
 class M17 {
 }
 class M18["sport-event-status.enums.ts"]
 class M18 {
 }
 class M19["client.ts"]
 class M19 {
  +getRedisClient()
  +closeRedis()
 }
 class M20["manager.ts"]
 class M20 {
  <<Outlier>>
 }
 class M21["client.ts"]
 class M21 {
 }
 class M22["playerName.ts"]
 class M22 {
  +parsePlayerName()
 }
 class M23["response.ts"]
 class M23 {
  +sendSuccess()
  +sendError()
 }
 M0 ..> M1 : import L4
 M0 ..> M2 : import L5
 M0 ..> M5 : import L6
 M0 ..> M19 : import L7
 M0 ..> M21 : import L8
 M0 ..> M20 : import L9
 M0 ..> M18 : import L10
 M0 ..> M17 : import L11
 M0 ..> M7 : import L12
 M0 ..> M9 : import L13
 M0 ..> M11 : import L14
 M0 ..> M12 : import L15
 M0 ..> M13 : import L17
 M0 ..> M14 : import L18
 M0 ..> M23 : import L19
 M0 ..> M16 : import L20
 M0 ..> M8 : import L22
 M1 ..> M3 : import L4
 M2 ..> M1 : import L4
 M4 ..> M2 : import L1
 M4 ..> M21 : import L2
 M4 ..> M6 : import L3
 M5 ..> M6 : import L1
 M5 ..> M21 : import L9
 M5 ..> M2 : import L10
 M5 ..> M4 : import L11
 M9 ..> M14 : import L1
 M9 ..> M22 : import L2
 M9 ..> M10 : import L3
 M10 ..> M12 : import L1
 M11 ..> M21 : import L2
 M11 ..> M19 : import L3
 M11 ..> M1 : import L4
 M11 ..> M13 : import L5
 M11 ..> M15 : import L6
 M12 ..> M1 : import L1
 M12 ..> M14 : import L3
 M12 ..> M17 : import L4
 M15 ..> M21 : import L2
 M15 ..> M2 : import L3
 M15 ..> M1 : import L5
 M15 ..> M19 : import L6
 M15 ..> M6 : import L9
 M16 ..> M19 : import L1
 M16 ..> M2 : import L2
 M17 ..> M18 : import L1
 M19 ..> M1 : import L3
 M19 ..> M2 : import L4
 M20 ..> M2 : import L4
 M20 ..> M19 : import L5
 M21 ..> M1 : import L3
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
 Logic["Inspected orchestration - A092"]:::outlier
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
| `'Could not reach ingestion service'` at src/modules/matches/matches.controller.ts:L375 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Ingestion service error'` at src/modules/matches/matches.controller.ts:L387 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Cache unavailable'` at src/modules/matches/matches.controller.ts:L405 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `parsed.error` at src/modules/matches/matches.controller.ts:L1023 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'No deliveries found'` at src/modules/matches/matches.controller.ts:L1030 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'Delivery data is populated as C50 ball events arrive for this match.'` at src/modules/matches/matches.controller.ts:L1030 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `true` at src/utils/response.ts:L18 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `data` at src/utils/response.ts:L19 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `message` at src/utils/response.ts:L20 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `false` at src/utils/response.ts:L28 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `null` at src/utils/response.ts:L29 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["matches.controller.ts"]:::outlier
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
| A092-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/matches/matches.controller.ts:L1 | matches.controller.ts | 1150 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A092-02 | TS_SPEC_VIOLATION | LOW | src/modules/matches/matches.controller.ts:L592 | source type boundary | EXPLICIT_ANY=1; NON_NULL_ASSERT=9 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A092-03 | TS_SPEC_VIOLATION | LOW | src/data/dao/entity-identities.repository.ts:L74 | source type boundary | DOUBLE_CAST=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A092-04 | TS_SPEC_VIOLATION | LOW | src/data/identity/identity.ts:L54 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A092-05 | TS_SPEC_VIOLATION | LOW | src/modules/matches/cricket-chart-select.ts:L76 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A092-06 | TS_SPEC_VIOLATION | LOW | src/modules/matches/cricket-scorecard-archive.ts:L6 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A092-07 | STATEFUL_MEMORY_CACHE | MEDIUM | src/modules/matches/cricket-scorecard-archive.ts:L89 | pending, known, indexed, misses | 4 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A092-08 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/matches/cricket-timeline.transformer.ts:L57 | transformTimelineForBroadcast | 102 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A092-09 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/matches/matchLineups.service.ts:L67 | buildMatchLineups | 161 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A092-10 | TS_SPEC_VIOLATION | LOW | src/modules/matches/matchLineups.service.ts:L102 | source type boundary | NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A092-11 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/matches/matchSummary.transformer.ts:L1 | matchSummary.transformer.ts | 381 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A092-12 | TS_SPEC_VIOLATION | LOW | src/modules/matches/matchSummary.transformer.ts:L104 | source type boundary | NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A092-13 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/matches/sportradarMatchTimeline.ts:L1 | sportradarMatchTimeline.ts | 362 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A092-14 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/players/players.service.ts:L104 | PlayersService.getPlayerMetrics | 125 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A092-15 | TS_SPEC_VIOLATION | LOW | src/modules/players/players.service.ts:L131 | source type boundary | EXPLICIT_ANY=6 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A092-16 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/players/services/impact-metrics.service.ts:L48 | ImpactMetricsService.accumulateMetrics | 104 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A092-17 | STATEFUL_MEMORY_CACHE | MEDIUM | src/services/sse/manager.ts:L35 | localClients | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |

Diagram outlier parity: Module/Logic maps to A092-01, A092-02, A092-03, A092-04, A092-05, A092-06, A092-07, A092-08, A092-09, A092-10, A092-11, A092-12, A092-13, A092-14, A092-15, A092-16, A092-17. State maps to A092-07, A092-17.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redis.get(cacheKey.optaMatchAlias(id)) | READ | UNKNOWN (file not attached) | Y | src/modules/matches/matches.controller.ts:L36 |
| CACHE | redis.get(keyFn(id)) | READ | UNKNOWN (file not attached) | N | src/modules/matches/matches.controller.ts:L62 |
| CACHE | redis.get(cacheKey.matchTimeline(matchId)) | READ | UNKNOWN (file not attached) | N | src/modules/matches/matches.controller.ts:L126 |
| CACHE | redis.get(cacheKey.optaPredictions(matchId)) | READ | UNKNOWN (file not attached) | Y | src/modules/matches/matches.controller.ts:L233 |
| CACHE | redis.get(cacheKey.optaLatestCommentary(matchId)) | READ | UNKNOWN (file not attached) | Y | src/modules/matches/matches.controller.ts:L259 |
| CACHE | redis.get(cacheKey.mockMatchTimeline(matchId)) | READ | UNKNOWN (file not attached) | N | src/modules/matches/matches.controller.ts:L319 |
| CACHE | redis.get(ˋcricket:replay:provider-id:${id}ˋ) | READ | UNKNOWN (file not attached) | N | src/modules/matches/matches.controller.ts:L516 |
| CACHE | redis.get(cacheKey.matchPitchReport(match.providerId)) | READ | UNKNOWN (file not attached) | N | src/modules/matches/matches.controller.ts:L813 |
| RELATIONAL_DB | supabaseAdminClient.from('match_details') | READ | UNKNOWN (file not attached) | N | src/modules/matches/matches.controller.ts:L821 |
| CACHE | redis.set(cacheKey.matchPitchReport(match.providerId)) | WRITE | UNKNOWN (file not attached) | N | src/modules/matches/matches.controller.ts:L835 |
| RELATIONAL_DB | supabaseAdminClient.from(providerMappingTable(ref.entity)) | READ | UNKNOWN (file not attached) | N | src/data/dao/entity-identities.repository.ts:L57 |
| RELATIONAL_DB | supabaseAdminClient.from(providerMappingTable(reference.entity)) | READ | UNKNOWN (file not attached) | N | src/data/dao/entity-identities.repository.ts:L84 |
| RELATIONAL_DB | supabaseAdminClient.from(table) | READ | UNKNOWN (file not attached) | N | src/data/dao/entity-identities.repository.ts:L113 |
| RELATIONAL_DB | supabaseAdminClient .from(table).upsert({ [column]: arenaId, provider: ref.provider, external_id: ref.providerId, source }) | WRITE | UNKNOWN (file not attached) | N | src/data/dao/entity-identities.repository.ts:L122 |
| RELATIONAL_DB | supabaseAdminClient.from(table) | READ | UNKNOWN (file not attached) | N | src/data/dao/entity-identities.repository.ts:L122 |
| RELATIONAL_DB | supabaseAdminClient.from('matches') | READ | UNKNOWN (file not attached) | N | src/data/dao/matches.repository.ts:L83 |
| EXTERNAL_API | this.client.send(new ListObjectsV2Command({ Bucket: this.bucket, Prefix: prefix, ...(folders ? { Delimiter: '/' } : {}), ContinuationToken: token })) | READ | UNKNOWN (file not attached) | N | src/modules/matches/cricket-scorecard-archive.ts:L32 |
| EXTERNAL_API | this.client.send(new GetObjectCommand({ Bucket: this.bucket, Key: key })) | READ | UNKNOWN (file not attached) | N | src/modules/matches/cricket-scorecard-archive.ts:L60 |
| RELATIONAL_DB | supabaseAdminClient.from('players') | READ | UNKNOWN (file not attached) | N | src/modules/matches/matchLineups.service.ts:L83 |
| RELATIONAL_DB | supabaseAdminClient.from('match_player_designations') | READ | UNKNOWN (file not attached) | N | src/modules/matches/matchLineups.service.ts:L167 |
| RELATIONAL_DB | supabaseAdminClient.from('players') | READ | UNKNOWN (file not attached) | N | src/modules/players/players.service.ts:L15 |
| RELATIONAL_DB | supabaseAdminClient.from('players') | READ | UNKNOWN (file not attached) | N | src/modules/players/players.service.ts:L58 |
| RELATIONAL_DB | supabaseAdminClient.from('player_stats') | READ | UNKNOWN (file not attached) | N | src/modules/players/players.service.ts:L111 |
| RELATIONAL_DB | supabaseAdminClient.from('player_match_impacts') | READ | UNKNOWN (file not attached) | N | src/modules/players/players.service.ts:L164 |
| RELATIONAL_DB | supabaseAdminClient.from('player_stats') | READ | UNKNOWN (file not attached) | N | src/modules/players/players.service.ts:L239 |
| CACHE | redis.publish(ˋarena:opta:advanced_metrics_enriched:${event.matchId}ˋ) | WRITE | UNKNOWN (file not attached) | Y | src/modules/players/services/impact-metrics.service.ts:L146 |
| EXTERNAL_API | this.localClients.get(matchId) | READ | UNKNOWN (file not attached) | N | src/services/sse/manager.ts:L63 |
| EXTERNAL_API | this.localClients.set(matchId) | WRITE | UNKNOWN (file not attached) | N | src/services/sse/manager.ts:L68 |
| EXTERNAL_API | this.localClients.get(matchId) | READ | UNKNOWN (file not attached) | N | src/services/sse/manager.ts:L89 |
| EXTERNAL_API | this.localClients.get(matchId) | READ | UNKNOWN (file not attached) | N | src/services/sse/manager.ts:L112 |
| EXTERNAL_API | this.localClients.get(matchId) | READ | UNKNOWN (file not attached) | N | src/services/sse/manager.ts:L130 |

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
| src/modules/matches/matches.controller.ts | 0711695e583831339c7b207d43372246c436e3b3a76f900b2e87bdac8e985401 |
| src/config/env.ts | c5a23c9f66058d26f4acbbe8c5bbaf6de669fe84b15242c35d8d23c1d5287b35 |
| src/config/logger.ts | bc14591fdbe77874e71ad5e773352ff2b2353725c4c995d5583325f558dcbd8d |
| src/config/mail-from.ts | ed7faf611ee4ff5d49460221c1d3a5548e8389cb5ffd8c007e3f7fbf595f9aa6 |
| src/data/dao/entity-identities.repository.ts | 83e64bfd35928aea88658cab7627876b81b2d26946414b722c75ef13bfde3475 |
| src/data/dao/matches.repository.ts | b2ee894ec994188a89cddd57b25d4659713f0f460eb695bac7c48e8088f1de3a |
| src/data/identity/identity.ts | 4507c3d76a5f3ed91c55175a0d1cafcb98065704bf88ed1b91aff219bc228348 |
| src/modules/matches/cricket-chart-select.ts | be3d90ddaaff8e06a57f8beb0ff06537bc0eebe056ad43e66acfa857c2a698a4 |
| src/modules/matches/cricket-scorecard-archive.ts | 6e850f5d4ad8a0f989ed2b5786248f835e55ca88da969f28ab5ce7d8a3983187 |
| src/modules/matches/cricket-timeline.transformer.ts | 52b43b87872bb5d5a24fc6c9f3b3c13f30b89f4ef363b3ae86e2aabe258dad35 |
| src/modules/matches/cricketTimeline.ts | 7cbb1551e49a4f8f78a2f11859f7671cc2a4ec988e2a66eb996408acbb371592 |
| src/modules/matches/matchLineups.service.ts | 08c3092718f9cd7feab01ab9aae99218446f80a58f7f934cd888e49cc32af3ea |
| src/modules/matches/matchSummary.transformer.ts | 85aacbdd8c872990c943bfb43e63e2edd43b60712b1f244362f267d84fb99861 |
| src/modules/matches/sportradarMatchLineups.ts | e88eb40758468afce9b66b288784c81ffaca51a39e6c806c0f2f0a44cfb171ec |
| src/modules/matches/sportradarMatchTimeline.ts | 315f78445b52fd953d2660b0836813345e08aec27728a2e2da3bc56b6e5812a3 |
| src/modules/players/players.service.ts | aba1b3be8c8b1976aed80921bbaaa6284b167a359f3269676daa9a82c6188ddd |
| src/modules/players/services/impact-metrics.service.ts | 62e76d8241929886e476b0edd98d49c4f39336e9f3107065c1207d822eb170df |
| src/modules/schedule/schedule.types.ts | f24b44a20e7f92fb655d79e4403040f0e4c90536e2403ba3f94aca74e9a12e71 |
| src/modules/schedule/sport-event-status.enums.ts | c180b5ca7caa59fe4ca5f27742e5596b2549c81d66d583aea6b38c549ed36d8a |
| src/services/redis/client.ts | d2d5387f12333cefd8f1ec236dea1f8408a8f5e763f807e5db5d5bf4469e66d5 |
| src/services/sse/manager.ts | afc89a4fc14268c605b1ae6254e6896dd8446d7c9c268222893389695ba3348a |
| src/services/supabase/client.ts | 2137057ffd6a55f05a8b6a7c1af97c0c9e42fd758774208705c2b17d43a88dfa |
| src/utils/playerName.ts | de7947406df23d251b633939cca89899dc3b9785e99eb2737d2b81f1d0ec1718 |
| src/utils/response.ts | ef2ef333c608e0c2b5453eb7d03a69004d0af7392c901c093df7866af72668aa |
