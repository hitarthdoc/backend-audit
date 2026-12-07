# gev-replay-sse.service.ts — services/schedule-match-service audit

```yaml
deploy_unit: "services/schedule-match-service"
flow_name: "services-gev-replay-sse-service"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: gev-playback
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/schedule-match-service/src/services/gev-replay-sse.service.ts"
  - "services/schedule-match-service/src/config/env.config.ts"
  - "services/schedule-match-service/src/dtos/gev-replay.dto.ts"
  - "services/schedule-match-service/src/services/cricket-ads/config.ts"
  - "services/schedule-match-service/src/services/cricket-ads/engine.ts"
  - "services/schedule-match-service/src/services/cricket-ads/runtime.ts"
  - "services/schedule-match-service/src/services/cricket-ads/source.ts"
  - "services/schedule-match-service/src/services/cricket-simulation-bowler-stats.ts"
  - "services/schedule-match-service/src/services/gev-replay-clock.service.ts"
  - "services/schedule-match-service/src/services/gev-replay.service.ts"
  - "services/schedule-match-service/src/utils/ad-popup-destinations.ts"
  - "services/schedule-match-service/src/utils/cricket-gev-bowler-stats.ts"
  - "services/schedule-match-service/src/utils/cricket-gev-crease.ts"
  - "services/schedule-match-service/src/utils/cricket-gev-synthetic.ts"
  - "services/schedule-match-service/src/utils/logger.ts"
  - "services/schedule-match-service/src/utils/match-status.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [schedule-match-service--services-gev-replay-sse-service-audit.txt](../evidence/schedule-match-service--services-gev-replay-sse-service-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/schedule-match-service/src/services/gev-replay-sse.service.ts | 216 | N | L24 \| class \| CricketGevReplaySseService; L215 \| const \| cricketGevReplaySseService | 0/0/0/1/0/0 | N |
| services/schedule-match-service/src/config/env.config.ts | 85 | N | L84 \| const \| env | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/dtos/gev-replay.dto.ts | 57 | N | L1 \| type \| CricketGevMode; L3 \| type \| CricketGevSource; L5 \| type \| CricketGevReplayMetadata; L23 \| type \| CricketGevCapabilities; L31 \| type \| CricketGevSnapshot; L50 \| type \| CricketGevStreamEvent | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-ads/config.ts | 126 | N | L3 \| const \| factNames; L10 \| type \| Condition; L33 \| const \| popupIds; L38 \| const \| smallPopupIds; L50 \| const \| adContentSchema; L68 \| type \| AdContent; L69 \| const \| ruleSchema; L88 \| type \| AdRule; L90 \| function \| parseAdConfig; L104 \| type \| Facts; L105 \| function \| evaluate | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-ads/engine.ts | 205 | N | L6 \| type \| AdTrigger; L14 \| type \| DeliveredAdTrigger; L17 \| function \| withPlaybackReference; L28 \| type \| AdFrame; L34 \| type \| AdBatch; L42 \| class \| CricketAdEngine | 0/0/0/2/0/0 | N |
| services/schedule-match-service/src/services/cricket-ads/runtime.ts | 46 | N | L7 \| class \| CricketAdRuntime; L35 \| function \| loadCricketAdRuntime | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-ads/source.ts | 103 | N | L2 \| type \| CricketAdDelivery; L36 \| function \| normalizeCricketAdDelivery; L71 \| function \| adDeliveryFromArchiveRow; L78 \| function \| cricketAdSourceFields; L88 \| const \| TEAM_WICKET_CODES; L89 \| const \| BOWLER_WICKET_CODES; L90 \| function \| catcherId; L98 \| function \| withoutAdSource | 5/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/cricket-simulation-bowler-stats.ts | 27 | N | L3 \| function \| simulationBowlerStats | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/gev-replay-clock.service.ts | 74 | N | L1 \| type \| ReplayClockState; L8 \| const \| CRICKET_SIMULATION_ORIGIN_MS; L9 \| const \| CRICKET_SIMULATION_MATCH_ID; L11 \| const \| CRICKET_SIMULATION_ANIMATION_MS; L12 \| const \| CRICKET_SIMULATION_PAUSE_MS; L13 \| const \| CRICKET_SIMULATION_DELIVERY_MS; L14 \| const \| CRICKET_SIMULATION_PLAYBACK_RATE; L16 \| class \| GevReplayClockService; L73 \| const \| gevReplayClockService | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/gev-replay.service.ts | 621 | Y | L20 \| class \| ReplayNotReadyError; L29 \| class \| ReplayUnavailableError; L53 \| function \| restoreArchivedAdFacts; L80 \| function \| restoreArchivedShotDirections; L219 \| function \| inningsScore; L264 \| function \| replayScoreboard; L331 \| class \| CricketGevReplayService; L620 \| const \| cricketGevReplayService | 5/0/1/4/0/0 | N |
| services/schedule-match-service/src/utils/ad-popup-destinations.ts | 29 | N | L2 \| const \| popupDestinations; L23 \| function \| applyPopupDestination | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/utils/cricket-gev-bowler-stats.ts | 71 | N | L7 \| class \| CricketGevBowlerStats | 1/0/0/1/0/0 | N |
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
| 199 | setInterval | () => { if (viewer.closed) { clearInterval(heartbeat); return; } if (viewer.blocked) return; try { if (!res.write(ˋ: heartbeat ${new Date().toISOString()}\n\nˋ)) { viewer.blocked = true; res.once('drain', () => { viewer. | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["gev-replay-sse.service.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
 }
 class M1["env.config.ts"]
 class M1 {
 }
 class M2["gev-replay.dto.ts"]
 class M2 {
 }
 class M3["config.ts"]
 class M3 {
  +evaluate()
  +parseAdConfig()
 }
 class M4["engine.ts"]
 class M4 {
  <<Outlier>>
  <<Untyped>>
  +withPlaybackReference()
  +keyOf()
  +scope()
 }
 class M5["runtime.ts"]
 class M5 {
  <<Outlier>>
  +loadCricketAdRuntime()
 }
 class M6["source.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
  +normalizeCricketAdDelivery()
  +cricketAdSourceFields()
  +catcherId()
  +integer()
 }
 class M7["cricket-simulation-bowler-stats.ts"]
 class M7 {
  +simulationBowlerStats()
 }
 class M8["gev-replay-clock.service.ts"]
 class M8 {
  <<Outlier>>
 }
 class M9["gev-replay.service.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +tickToEvent()
  +inningsScore()
  +matchHeader()
  +restoreArchivedShotDirections()
 }
 class M10["ad-popup-destinations.ts"]
 class M10 {
  +applyPopupDestination()
 }
 class M11["cricket-gev-bowler-stats.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
 }
 class M12["cricket-gev-crease.ts"]
 class M12 {
  +withNonStrikers()
  +player()
  +same()
  +rows()
 }
 class M13["cricket-gev-synthetic.ts"]
 class M13 {
  <<Outlier>>
  +planCricketGevReplay() FAT_94_LOC
  +identityFromFeed()
  +battingFromFeed()
  +pitchFromFeed()
 }
 class M14["logger.ts"]
 class M14 {
 }
 class M15["match-status.ts"]
 class M15 {
  +matchStatusSatisfiesFilter()
  +scoreLooksLikePlay()
  +effectiveMatchStatusBucket()
  +normalizeMatchStatusBucket()
 }
 M0 ..> M2 : import L2
 M0 ..> M14 : import L3
 M0 ..> M9 : import L4
 M0 ..> M5 : import L5
 M0 ..> M4 : import L6
 M4 ..> M10 : import L1
 M4 ..> M3 : import L3
 M4 ..> M6 : import L4
 M5 ..> M3 : import L3
 M5 ..> M4 : import L4
 M9 ..> M7 : import L1
 M9 ..> M6 : import L2
 M9 ..> M4 : import L3
 M9 ..> M15 : import L4
 M9 ..> M13 : import L5
 M9 ..> M12 : import L12
 M9 ..> M2 : import L13
 M9 ..> M8 : import L18
 M11 ..> M6 : import L1
 M12 ..> M13 : import L1
 M13 ..> M11 : import L1
 M14 ..> M1 : import L2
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
 Logic["Inspected orchestration - A064"]:::outlier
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
| UNKNOWN (file not attached) | Handler forwards a value or uses an uninspected serializer | Complete return schema UNKNOWN | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["gev-replay-sse.service.ts"]:::outlier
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
| A064-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/gev-replay-sse.service.ts:L64 | CricketGevReplaySseService.tick | 74 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A064-02 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/gev-replay-sse.service.ts:L175 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A064-03 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/gev-replay-sse.service.ts:L25 | matches, starting | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A064-04 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/cricket-ads/engine.ts:L55 | CricketAdEngine.advance | 149 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A064-05 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-ads/engine.ts:L115 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A064-06 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/cricket-ads/engine.ts:L43 | observed, occurrences | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A064-07 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/cricket-ads/runtime.ts:L8 | sessions | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A064-08 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | services/schedule-match-service/src/services/cricket-ads/runtime.ts:L39 | readFileSync | 1 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |
| A064-09 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-ads/source.ts:L33 | source type boundary | EXPLICIT_ANY=5 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A064-10 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/gev-replay-clock.service.ts:L17 | origins | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A064-11 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/gev-replay.service.ts:L1 | gev-replay.service.ts | 621 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A064-12 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/gev-replay.service.ts:L66 | source type boundary | EXPLICIT_ANY=5; DOUBLE_CAST=1; NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A064-13 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/gev-replay.service.ts:L332 | preparedReplays, plans, modes, lastLiveDelivery, emitSequence, pendingSeek, adRows | 7 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A064-14 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/utils/cricket-gev-bowler-stats.ts:L15 | source type boundary | EXPLICIT_ANY=1; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A064-15 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/utils/cricket-gev-bowler-stats.ts:L8 | innings, spells, seen | 3 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A064-16 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/utils/cricket-gev-synthetic.ts:L149 | planCricketGevReplay | 94 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |

Diagram outlier parity: Module/Logic maps to A064-01, A064-02, A064-03, A064-04, A064-05, A064-06, A064-07, A064-08, A064-09, A064-10, A064-11, A064-12, A064-13, A064-14, A064-15, A064-16. State maps to A064-03, A064-06, A064-07, A064-10, A064-13, A064-15.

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

- [x] Diagram nodes: D1=17, D2=5, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/schedule-match-service/src/services/gev-replay-sse.service.ts | c98f35593b9f66018f01aeb06b44b9edf8e95665008cae803e99ec0342ee020b |
| services/schedule-match-service/src/config/env.config.ts | ccb6886d02a75d96b8a1a270ab4b1ec5887dfff937273f4c941c4c0581a895dc |
| services/schedule-match-service/src/dtos/gev-replay.dto.ts | c9f75d3ba5b81f7f759cc795579dfb5e999881adc01a19c4a580bfdf9fc858cd |
| services/schedule-match-service/src/services/cricket-ads/config.ts | 68bb5a09863f986e5d48cfe8253d7d22dca3f03f7d400edd1efb642dd2300198 |
| services/schedule-match-service/src/services/cricket-ads/engine.ts | 41bebcaf9447b7597370a3a291f27083669e02bbecc46dd62f6c09813fb6973f |
| services/schedule-match-service/src/services/cricket-ads/runtime.ts | 078d50e6da11b1b88642502127ac6b4eb6096c877dd936a7426d8ebb1f40dcd9 |
| services/schedule-match-service/src/services/cricket-ads/source.ts | 3566d2af368c69d54b1f17f2b967ddacf0c4718c75da16c831ffed76b330a82d |
| services/schedule-match-service/src/services/cricket-simulation-bowler-stats.ts | 294c49592a70fd598bb599e870b9c13adf42a89c6f82749de4a50b6d1e21a44c |
| services/schedule-match-service/src/services/gev-replay-clock.service.ts | c6d6efd7635f894997a4a619ee86b0df044934be3cd6d5a6b7affcee304e991d |
| services/schedule-match-service/src/services/gev-replay.service.ts | 7f701fd944dd52508607636f432ae13cc23425d4032fc663e828baef5b4ea90b |
| services/schedule-match-service/src/utils/ad-popup-destinations.ts | b52739dfebcdb5bed6190a10d6f333a9ae64a82ae24421a1c666ddf2d730e2a1 |
| services/schedule-match-service/src/utils/cricket-gev-bowler-stats.ts | 11e178ddce206c0850ba413534144c418e2ff6cd4f50e432acd39df6a6f5febe |
| services/schedule-match-service/src/utils/cricket-gev-crease.ts | fcc563532cb31f4da2a795f1c119a17da55aad4ec8b6dbfffde547a0d3184b97 |
| services/schedule-match-service/src/utils/cricket-gev-synthetic.ts | c0ee662a32210e8ee6d7503411da22691cd258d903cb088ec9a1243c533db70d |
| services/schedule-match-service/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
| services/schedule-match-service/src/utils/match-status.ts | 167eeba73b372b403af038cb68290bd7ac5d9b98170c7ddbd52e39dfcb1d560d |
