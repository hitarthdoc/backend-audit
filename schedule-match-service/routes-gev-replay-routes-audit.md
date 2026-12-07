# gev-replay.routes.ts — services/schedule-match-service audit

```yaml
deploy_unit: "services/schedule-match-service"
flow_name: "routes-gev-replay-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: gev-playback
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/schedule-match-service/src/routes/gev-replay.routes.ts"
  - "services/schedule-match-service/src/config/env.config.ts"
  - "services/schedule-match-service/src/controllers/gev-replay.controller.ts"
  - "services/schedule-match-service/src/dtos/gev-replay.dto.ts"
  - "services/schedule-match-service/src/dtos/match-feature.dto.ts"
  - "services/schedule-match-service/src/http/api-response.ts"
  - "services/schedule-match-service/src/services/cricket-ads/engine.ts"
  - "services/schedule-match-service/src/services/cricket-ads/runtime.ts"
  - "services/schedule-match-service/src/services/cricket-ads/source.ts"
  - "services/schedule-match-service/src/services/cricket-simulation-bowler-stats.ts"
  - "services/schedule-match-service/src/services/gev-replay-clock.service.ts"
  - "services/schedule-match-service/src/services/gev-replay-sse.service.ts"
  - "services/schedule-match-service/src/services/gev-replay.service.ts"
  - "services/schedule-match-service/src/utils/cricket-gev-crease.ts"
  - "services/schedule-match-service/src/utils/cricket-gev-synthetic.ts"
  - "services/schedule-match-service/src/utils/logger.ts"
  - "services/schedule-match-service/src/utils/match-status.ts"
unattached_dependencies:
  - "services/schedule-match-service/src/services/cricket-ads/engine.ts:L1 \u2192 ../../utils/ad-popup-destinations.js \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-ads/engine.ts:L3 \u2192 ./config.js \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-ads/runtime.ts:L3 \u2192 ./config.js \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/utils/cricket-gev-synthetic.ts:L1 \u2192 ./cricket-gev-bowler-stats.js \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [schedule-match-service--routes-gev-replay-routes-audit.txt](../evidence/schedule-match-service--routes-gev-replay-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/schedule-match-service/src/routes/gev-replay.routes.ts | 10 | N | L4 \| const \| cricketGevReplayRouter | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/config/env.config.ts | 85 | N | L84 \| const \| env | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/controllers/gev-replay.controller.ts | 113 | N | L12 \| class \| CricketGevReplayController; L112 \| const \| cricketGevReplayController | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/dtos/gev-replay.dto.ts | 57 | N | L1 \| type \| CricketGevMode; L3 \| type \| CricketGevSource; L5 \| type \| CricketGevReplayMetadata; L23 \| type \| CricketGevCapabilities; L31 \| type \| CricketGevSnapshot; L50 \| type \| CricketGevStreamEvent | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/dtos/match-feature.dto.ts | 535 | Y | L3 \| const \| ArenaUuidSchema; L5 \| function \| isArenaUuid; L9 \| type \| CanonicalRelationshipDTO; L14 \| type \| CanonicalSeasonDTO; L18 \| type \| MatchResultDTO; L26 \| type \| MatchPerformanceDTO; L32 \| type \| ScheduleMatchDTO; L116 \| function \| isCanonicalIdentityPayload; L129 \| function \| sanitizeCanonicalIdentityPayload; L178 \| function \| mapMatchResult; L357 \| function \| mapScheduleMatchRow; L454 \| function \| mapMatchKeyPlayerRow; L480 \| const \| MatchIdSchema; L487 \| const \| BowlerIdSchema; L494 \| const \| CommentaryQuerySchema; L504 \| const \| PitchMapQuerySchema; L509 \| const \| ChartsQuerySchema; L516 \| const \| PitchReportBodySchema; L527 \| const \| VenueQuerySchema | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/http/api-response.ts | 32 | N | L7 \| function \| sendSuccess; L11 \| function \| sendError; L20 \| function \| sendBadRequest; L24 \| function \| sendNotFound; L29 \| function \| sendInternalError | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-ads/engine.ts | 205 | N | L6 \| type \| AdTrigger; L14 \| type \| DeliveredAdTrigger; L17 \| function \| withPlaybackReference; L28 \| type \| AdFrame; L34 \| type \| AdBatch; L42 \| class \| CricketAdEngine | 0/0/0/2/0/0 | N |
| services/schedule-match-service/src/services/cricket-ads/runtime.ts | 46 | N | L7 \| class \| CricketAdRuntime; L35 \| function \| loadCricketAdRuntime | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-ads/source.ts | 103 | N | L2 \| type \| CricketAdDelivery; L36 \| function \| normalizeCricketAdDelivery; L71 \| function \| adDeliveryFromArchiveRow; L78 \| function \| cricketAdSourceFields; L88 \| const \| TEAM_WICKET_CODES; L89 \| const \| BOWLER_WICKET_CODES; L90 \| function \| catcherId; L98 \| function \| withoutAdSource | 5/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-simulation-bowler-stats.ts | 27 | N | L3 \| function \| simulationBowlerStats | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/gev-replay-clock.service.ts | 74 | N | L1 \| type \| ReplayClockState; L8 \| const \| CRICKET_SIMULATION_ORIGIN_MS; L9 \| const \| CRICKET_SIMULATION_MATCH_ID; L11 \| const \| CRICKET_SIMULATION_ANIMATION_MS; L12 \| const \| CRICKET_SIMULATION_PAUSE_MS; L13 \| const \| CRICKET_SIMULATION_DELIVERY_MS; L14 \| const \| CRICKET_SIMULATION_PLAYBACK_RATE; L16 \| class \| GevReplayClockService; L73 \| const \| gevReplayClockService | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/gev-replay-sse.service.ts | 216 | N | L24 \| class \| CricketGevReplaySseService; L215 \| const \| cricketGevReplaySseService | 0/0/0/1/0/0 | N |
| services/schedule-match-service/src/services/gev-replay.service.ts | 621 | Y | L20 \| class \| ReplayNotReadyError; L29 \| class \| ReplayUnavailableError; L53 \| function \| restoreArchivedAdFacts; L80 \| function \| restoreArchivedShotDirections; L219 \| function \| inningsScore; L264 \| function \| replayScoreboard; L331 \| class \| CricketGevReplayService; L620 \| const \| cricketGevReplayService | 5/0/1/4/0/0 | N |
| services/schedule-match-service/src/utils/cricket-gev-crease.ts | 83 | N | L34 \| function \| withNonStrikers | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/cricket-gev-synthetic.ts | 257 | N | L3 \| const \| CRICKET_GEV_BALL_MS; L5 \| const \| CRICKET_GEV_LEAD_IN_MS; L7 \| type \| CricketGevStoryMarkerType; L9 \| type \| CricketGevTick; L30 \| type \| CricketGevIdentity; L39 \| type \| CricketGevStoryMarker; L53 \| type \| CricketGevPlan; L149 \| function \| planCricketGevReplay; L244 \| function \| ballAtClock; L254 \| function \| seekClockForMoment | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/logger.ts | 17 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/match-status.ts | 135 | N | L6 \| type \| MatchStatusBucket; L51 \| const \| STALE_UPCOMING_AFTER_MS; L53 \| function \| normalizeMatchStatusBucket; L65 \| function \| parseStartTimeUtcMs; L89 \| function \| effectiveMatchStatusBucket; L106 \| function \| matchStatusSatisfiesFilter | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/schedule-match-service/src/services/cricket-ads/source.ts:L88 TEAM_WICKET_CODES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/services/cricket-ads/source.ts:L89 BOWLER_WICKET_CODES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/utils/match-status.ts:L8 LIVE: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/utils/match-status.ts:L30 UPCOMING: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/schedule-match-service/src/utils/match-status.ts:L32 COMPLETED: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 6 | GET | /session | inline-handler |
| 7 | POST | /:id/seek | inline-handler |
| 8 | GET | /:id/stream | inline-handler |
| 9 | GET | /:id | inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["gev-replay.routes.ts"]
 class M0 {
 }
 class M1["env.config.ts"]
 class M1 {
 }
 class M2["gev-replay.controller.ts"]
 class M2 {
 }
 class M3["gev-replay.dto.ts"]
 class M3 {
 }
 class M4["match-feature.dto.ts"]
 class M4 {
  <<Outlier>>
  +mapScheduleMatchRow() FAT_96_LOC
  +mapPreMatchPerformers()
  +mapBestBowler()
  +mapMatchResult()
 }
 class M5["api-response.ts"]
 class M5 {
  +sendError()
  +sendSuccess()
  +sendBadRequest()
  +sendNotFound()
 }
 class M6["engine.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
  +withPlaybackReference()
  +keyOf()
  +scope()
 }
 class M7["runtime.ts"]
 class M7 {
  <<Outlier>>
  +loadCricketAdRuntime()
 }
 class M8["source.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
  +normalizeCricketAdDelivery()
  +cricketAdSourceFields()
  +catcherId()
  +integer()
 }
 class M9["cricket-simulation-bowler-stats.ts"]
 class M9 {
  +simulationBowlerStats()
 }
 class M10["gev-replay-clock.service.ts"]
 class M10 {
  <<Outlier>>
 }
 class M11["gev-replay-sse.service.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
 }
 class M12["gev-replay.service.ts"]
 class M12 {
  <<Outlier>>
  <<Untyped>>
  +tickToEvent()
  +inningsScore()
  +matchHeader()
  +restoreArchivedShotDirections()
 }
 class M13["cricket-gev-crease.ts"]
 class M13 {
  +withNonStrikers()
  +player()
  +same()
  +rows()
 }
 class M14["cricket-gev-synthetic.ts"]
 class M14 {
  <<Outlier>>
  +planCricketGevReplay() FAT_94_LOC
  +identityFromFeed()
  +battingFromFeed()
  +pitchFromFeed()
 }
 class M15["logger.ts"]
 class M15 {
 }
 class M16["match-status.ts"]
 class M16 {
  +matchStatusSatisfiesFilter()
  +scoreLooksLikePlay()
  +effectiveMatchStatusBucket()
  +normalizeMatchStatusBucket()
 }
 M0 ..> M2 : import L2
 M2 ..> M4 : import L2
 M2 ..> M5 : import L3
 M2 ..> M12 : import L4
 M2 ..> M11 : import L9
 M2 ..> M15 : import L10
 M6 ..> M8 : import L4
 M7 ..> M6 : import L4
 M11 ..> M3 : import L2
 M11 ..> M15 : import L3
 M11 ..> M12 : import L4
 M11 ..> M7 : import L5
 M11 ..> M6 : import L6
 M12 ..> M9 : import L1
 M12 ..> M8 : import L2
 M12 ..> M6 : import L3
 M12 ..> M16 : import L4
 M12 ..> M14 : import L5
 M12 ..> M13 : import L12
 M12 ..> M3 : import L13
 M12 ..> M10 : import L18
 M13 ..> M14 : import L1
 M15 ..> M1 : import L2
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
 Logic["Inspected orchestration - A060"]:::outlier
 Reply["Response or background completion"]
 External["Unattached dependency behavior UNKNOWN"]
 Entry --> Guard
 Guard ==> Logic
 Logic --> Reply
 Logic --> External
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
| `true` at services/schedule-match-service/src/controllers/gev-replay.controller.ts:L28 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ matchId: snapshot.matchId, mode: snapshot.mode, source: snapshot.source, trackingQuality: snapshot.trackingQuality, replay: snapshot.replay, capabilities: snapshot.capabilities, state: snapshot.mode === 'live' ? 'live_` at services/schedule-match-service/src/controllers/gev-replay.controller.ts:L29 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `snapshot` at services/schedule-match-service/src/controllers/gev-replay.controller.ts:L60 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/schedule-match-service/src/http/api-response.ts:L17 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code, message }` at services/schedule-match-service/src/http/api-response.ts:L17 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["gev-replay.routes.ts"]:::outlier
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
| A060-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/dtos/match-feature.dto.ts:L1 | match-feature.dto.ts | 535 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A060-02 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/cricket-ads/engine.ts:L55 | CricketAdEngine.advance | 149 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A060-03 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-ads/engine.ts:L115 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A060-04 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/cricket-ads/engine.ts:L43 | observed, occurrences | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A060-05 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/cricket-ads/runtime.ts:L8 | sessions | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A060-06 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | services/schedule-match-service/src/services/cricket-ads/runtime.ts:L39 | readFileSync | 1 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A060-07 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-ads/source.ts:L33 | source type boundary | EXPLICIT_ANY=5 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A060-08 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/gev-replay-clock.service.ts:L17 | origins | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A060-09 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/gev-replay-sse.service.ts:L64 | CricketGevReplaySseService.tick | 74 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A060-10 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/gev-replay-sse.service.ts:L175 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A060-11 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/gev-replay-sse.service.ts:L25 | matches, starting | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A060-12 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/gev-replay.service.ts:L1 | gev-replay.service.ts | 621 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A060-13 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/gev-replay.service.ts:L66 | source type boundary | EXPLICIT_ANY=5; DOUBLE_CAST=1; NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A060-14 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/gev-replay.service.ts:L332 | preparedReplays, plans, modes, lastLiveDelivery, emitSequence, pendingSeek, adRows | 7 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A060-15 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/utils/cricket-gev-synthetic.ts:L149 | planCricketGevReplay | 94 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |

Diagram outlier parity: Module/Logic maps to A060-01, A060-02, A060-03, A060-04, A060-05, A060-06, A060-07, A060-08, A060-09, A060-10, A060-11, A060-12, A060-13, A060-14, A060-15. State maps to A060-04, A060-05, A060-08, A060-11, A060-14.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| EXTERNAL_API | UNKNOWN (file not attached); no direct store call established | READ | N/A | N | N/A |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=18, D2=5, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/schedule-match-service/src/routes/gev-replay.routes.ts | cb19188c32c9dffe8aeab429f6afa20cd48ee0b27479e4f968e12504ebb1f20e |
| services/schedule-match-service/src/config/env.config.ts | ccb6886d02a75d96b8a1a270ab4b1ec5887dfff937273f4c941c4c0581a895dc |
| services/schedule-match-service/src/controllers/gev-replay.controller.ts | f43dbcdc805483c83c436fd0ae371345bf207c4f9aa5a4e3577571f770f785f6 |
| services/schedule-match-service/src/dtos/gev-replay.dto.ts | c9f75d3ba5b81f7f759cc795579dfb5e999881adc01a19c4a580bfdf9fc858cd |
| services/schedule-match-service/src/dtos/match-feature.dto.ts | 592eb325e66caf3df2f965c527f6edaf1e54735ce042337d2a476810e69c97b8 |
| services/schedule-match-service/src/http/api-response.ts | 818b4808f69d7088e5aa5750ffa685369077de2e44f0b6a160d9f4354a65e006 |
| services/schedule-match-service/src/services/cricket-ads/engine.ts | 41bebcaf9447b7597370a3a291f27083669e02bbecc46dd62f6c09813fb6973f |
| services/schedule-match-service/src/services/cricket-ads/runtime.ts | 078d50e6da11b1b88642502127ac6b4eb6096c877dd936a7426d8ebb1f40dcd9 |
| services/schedule-match-service/src/services/cricket-ads/source.ts | 3566d2af368c69d54b1f17f2b967ddacf0c4718c75da16c831ffed76b330a82d |
| services/schedule-match-service/src/services/cricket-simulation-bowler-stats.ts | 294c49592a70fd598bb599e870b9c13adf42a89c6f82749de4a50b6d1e21a44c |
| services/schedule-match-service/src/services/gev-replay-clock.service.ts | c6d6efd7635f894997a4a619ee86b0df044934be3cd6d5a6b7affcee304e991d |
| services/schedule-match-service/src/services/gev-replay-sse.service.ts | c98f35593b9f66018f01aeb06b44b9edf8e95665008cae803e99ec0342ee020b |
| services/schedule-match-service/src/services/gev-replay.service.ts | 7f701fd944dd52508607636f432ae13cc23425d4032fc663e828baef5b4ea90b |
| services/schedule-match-service/src/utils/cricket-gev-crease.ts | fcc563532cb31f4da2a795f1c119a17da55aad4ec8b6dbfffde547a0d3184b97 |
| services/schedule-match-service/src/utils/cricket-gev-synthetic.ts | c0ee662a32210e8ee6d7503411da22691cd258d903cb088ec9a1243c533db70d |
| services/schedule-match-service/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
| services/schedule-match-service/src/utils/match-status.ts | 167eeba73b372b403af038cb68290bd7ac5d9b98170c7ddbd52e39dfcb1d560d |
