# daily-schedule.cron.ts — services/ingestion-service-legacy audit

```yaml
deploy_unit: "services/ingestion-service-legacy"
flow_name: "crons-daily-schedule-cron"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: match-schedule
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts"
  - "services/ingestion-service-legacy/src/cache/match-feature.keys.ts"
  - "services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts"
  - "services/ingestion-service-legacy/src/config/env.config.ts"
  - "services/ingestion-service-legacy/src/config/redis.config.ts"
  - "services/ingestion-service-legacy/src/crons/schedule-merge.ts"
  - "services/ingestion-service-legacy/src/integrations/chat-sync.client.ts"
  - "services/ingestion-service-legacy/src/integrations/sdapi.client.ts"
  - "services/ingestion-service-legacy/src/sports/cricket/parsers/ma1-fixtures.parser.ts"
  - "services/ingestion-service-legacy/src/sports/cricket/parsers/ma2-scorecard.parser.ts"
  - "services/ingestion-service-legacy/src/sports/cricket/parsers/pe6-performers.parser.ts"
  - "services/ingestion-service-legacy/src/sports/cricket/parsers/tm2-standings.parser.ts"
  - "services/ingestion-service-legacy/src/utils/logger.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [ingestion-service-legacy--crons-daily-schedule-cron-audit.txt](../evidence/ingestion-service-legacy--crons-daily-schedule-cron-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts | 322 | N | L19 \| class \| DailyScheduleCron; L321 \| const \| dailyScheduleCron | 6/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/cache/match-feature.keys.ts | 45 | N | L7 \| const \| matchFeatureKeys; L31 \| const \| MATCH_FEATURE_TTL; L42 \| const \| COMMENTARY_CAP; L43 \| const \| DELIVERIES_CAP; L44 \| const \| CHART_BALL_CAP | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts | 303 | N | L4 \| type \| ScheduleCardPatch; L171 \| function \| denormalizeScorecardIntoSchedule; L242 \| function \| denormalizeLiveScoresIntoSchedule | 4/0/0/1/0/0 | N |
| services/ingestion-service-legacy/src/config/env.config.ts | 178 | N | L177 \| const \| env | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/config/redis.config.ts | 46 | N | L5 \| const \| redisClient; L26 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/crons/schedule-merge.ts | 33 | N | L1 \| function \| mergeScheduleMatchPreservingCardFields | 3/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/integrations/chat-sync.client.ts | 76 | N | L5 \| type \| ChatSyncMatch; L16 \| function \| mapScheduleMatchesForChat; L33 \| function \| notifyChatChannelSync | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/integrations/sdapi.client.ts | 482 | Y | L6 \| class \| SdapiClient; L481 \| const \| sdapiClient | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/sports/cricket/parsers/ma1-fixtures.parser.ts | 188 | N | L1 \| type \| OptaScheduleMatchItem; L77 \| function \| parseMA1ToScheduleMatches; L187 \| const \| parseMA1FixturesJson | 7/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/sports/cricket/parsers/ma2-scorecard.parser.ts | 232 | N | L1 \| type \| DetailedScorecardBattingRow; L16 \| type \| DetailedScorecardBowlingRow; L28 \| type \| DetailedScorecardInnings; L49 \| type \| OptaDetailedMatchScorecard; L78 \| function \| parseMA2ToDetailedScorecard; L231 \| const \| parseMA2ScorecardJson | 6/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/sports/cricket/parsers/pe6-performers.parser.ts | 157 | N | L1 \| type \| OptaPerformerItem; L34 \| function \| parsePE6ToPerformers | 2/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/sports/cricket/parsers/tm2-standings.parser.ts | 98 | N | L1 \| type \| OptaStandingItem; L17 \| function \| parseTM2ToStandings | 1/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/utils/logger.ts | 17 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/ingestion-service-legacy/src/config/env.config.ts:L162 | Hardcoded URL Credentials (redis://***:***@...): validation-message syntax example, not an embedded credential.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 28 | cron.schedule | this.fullSyncExpression | Invocation/enablement UNKNOWN |
| 31 | cron.schedule | this.scheduleSyncExpression | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["daily-schedule.cron.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
 }
 class M1["match-feature.keys.ts"]
 class M1 {
 }
 class M2["schedule-denormalize.service.ts"]
 class M2 {
  <<Outlier>>
  <<Untyped>>
  +patchScheduleArrayKey() FAT_108_LOC
  +denormalizeScorecardIntoSchedule() FAT_67_LOC
  +denormalizeLiveScoresIntoSchedule() FAT_61_LOC
  +scoreFromInnings()
 }
 class M3["env.config.ts"]
 class M3 {
  +httpsUrl()
  +realSecret()
  +booleanFlag()
  +positiveInt()
 }
 class M4["redis.config.ts"]
 class M4 {
  +awaitRedisReady()
 }
 class M5["schedule-merge.ts"]
 class M5 {
  <<Outlier>>
  <<Untyped>>
  +mergeScheduleMatchPreservingCardFields()
 }
 class M6["chat-sync.client.ts"]
 class M6 {
  +notifyChatChannelSync()
  +mapScheduleMatchesForChat()
 }
 class M7["sdapi.client.ts"]
 class M7 {
  <<Outlier>>
 }
 class M8["ma1-fixtures.parser.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
  +parseMA1ToScheduleMatches() FAT_109_LOC
  +resolveGameTypeId()
  +mapGameTypeLabel()
 }
 class M9["ma2-scorecard.parser.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +parseMA2ToDetailedScorecard() FAT_141_LOC
  +mapStatus()
 }
 class M10["pe6-performers.parser.ts"]
 class M10 {
  <<Outlier>>
  <<Untyped>>
  +parsePE6ToPerformers() FAT_123_LOC
  +toNum()
 }
 class M11["tm2-standings.parser.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
  +parseTM2ToStandings() FAT_81_LOC
 }
 class M12["logger.ts"]
 class M12 {
 }
 M0 ..> M1 : import L3
 M0 ..> M2 : import L4
 M0 ..> M3 : import L5
 M0 ..> M4 : import L6
 M0 ..> M6 : import L7
 M0 ..> M7 : import L8
 M0 ..> M8 : import L9
 M0 ..> M9 : import L10
 M0 ..> M10 : import L11
 M0 ..> M11 : import L12
 M0 ..> M12 : import L13
 M0 ..> M5 : import L14
 M1 ..> M3 : import L1
 M2 ..> M4 : import L1
 M2 ..> M12 : import L2
 M4 ..> M12 : import L2
 M4 ..> M3 : import L3
 M6 ..> M3 : import L1
 M6 ..> M12 : import L2
 M6 ..> M8 : import L3
 M7 ..> M3 : import L2
 M7 ..> M4 : import L3
 M7 ..> M12 : import L4
 M12 ..> M3 : import L2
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
 Logic["Inspected orchestration - A049"]:::outlier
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
 Module["daily-schedule.cron.ts"]:::outlier
 end
 subgraph Cache_Queue_State_Layer
 State["Process state or distributed cache - source registry"]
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
| A049-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L208 | DailyScheduleCron.#syncStandingsAndPerformers | 77 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A049-02 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L139 | source type boundary | EXPLICIT_ANY=6 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A049-03 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts:L30 | patchScheduleArrayKey | 108 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A049-04 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts:L44 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A049-05 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/crons/schedule-merge.ts:L2 | source type boundary | EXPLICIT_ANY=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A049-06 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L1 | sdapi.client.ts | 482 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A049-07 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/sports/cricket/parsers/ma1-fixtures.parser.ts:L77 | parseMA1ToScheduleMatches | 109 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A049-08 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/sports/cricket/parsers/ma1-fixtures.parser.ts:L58 | source type boundary | EXPLICIT_ANY=7 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A049-09 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/sports/cricket/parsers/ma2-scorecard.parser.ts:L78 | parseMA2ToDetailedScorecard | 141 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A049-10 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/sports/cricket/parsers/ma2-scorecard.parser.ts:L78 | source type boundary | EXPLICIT_ANY=6 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A049-11 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/sports/cricket/parsers/pe6-performers.parser.ts:L34 | parsePE6ToPerformers | 123 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A049-12 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/sports/cricket/parsers/pe6-performers.parser.ts:L28 | source type boundary | EXPLICIT_ANY=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A049-13 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service-legacy/src/sports/cricket/parsers/tm2-standings.parser.ts:L17 | parseTM2ToStandings | 81 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A049-14 | TS_SPEC_VIOLATION | LOW | services/ingestion-service-legacy/src/sports/cricket/parsers/tm2-standings.parser.ts:L17 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A049-01, A049-02, A049-03, A049-04, A049-05, A049-06, A049-07, A049-08, A049-09, A049-10, A049-11, A049-12, A049-13, A049-14. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L79 |
| EXTERNAL_API | transactionClient.get('opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L149 |
| CACHE | redisClient.get('opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L218 |
| CACHE | redisClient.set('opta_standings:all') | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L239 |
| CACHE | redisClient.set('opta_performers:all') | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L247 |
| CACHE | redisClient.set(ˋopta_standings:${tournId}ˋ) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L260 |
| CACHE | redisClient.set(ˋopta_standings:${numericId}ˋ) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L262 |
| CACHE | redisClient.set(ˋopta_performers:${tournId}ˋ) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L274 |
| CACHE | redisClient.set(ˋopta_performers:${numericId}ˋ) | WRITE | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L276 |
| CACHE | redisClient.get('opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L287 |
| CACHE | redisClient.get(scorecardKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L297 |
| CACHE | redisClient.set(scorecardKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts:L310 |
| CACHE | redisClient.get(key) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts:L38 |
| CACHE | redisClient.get(GLOBAL_SCHEDULE_KEY) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts:L188 |
| CACHE | redisClient.get(GLOBAL_SCHEDULE_KEY) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts:L258 |
| CACHE | redisClient.set(this.tokenCacheKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L81 |
| CACHE | redisClient.get(this.tokenCacheKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L96 |
| CACHE | redisClient.set(this.tokenCacheKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L139 |
| CACHE | pageCache.get(page) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L180 |
| CACHE | pageCache.set(page) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L189 |
| CACHE | pageCache.set(page) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L194 |
| CACHE | pageCache.set(page) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L208 |
| CACHE | redisClient.get(cacheKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L401 |
| CACHE | redisClient.set(cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/integrations/sdapi.client.ts:L417 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=14, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/ingestion-service-legacy/src/crons/daily-schedule.cron.ts | c2b4cf50fc8a222b8172e56df64a80133f441649a3f3502f82d9bf764bbca45e |
| services/ingestion-service-legacy/src/cache/match-feature.keys.ts | fab1bc4bb6bf662365a45e6be9bac3aacbf6908f5b8239e6b073802f370f85d4 |
| services/ingestion-service-legacy/src/cache/schedule-denormalize.service.ts | c848b36fb75f69fab9604b8119079ec32299117210b095b8cc2efd076a43b268 |
| services/ingestion-service-legacy/src/config/env.config.ts | 3ff49cec3d5ed1ad81021b1d9f48864299a279671e3742894adbaeed0ca55398 |
| services/ingestion-service-legacy/src/config/redis.config.ts | b0012505888e847d9ca108b38287247167d2681a05e16cffd30068789513ffba |
| services/ingestion-service-legacy/src/crons/schedule-merge.ts | 55ed0a3461f1eada4276ca519bc3234052ebc49d1f01f704eb48277d054c1a7f |
| services/ingestion-service-legacy/src/integrations/chat-sync.client.ts | 05818ca14702d931b267e1f71bceac4d0a264ed6beaecafcc466bf7670ba1370 |
| services/ingestion-service-legacy/src/integrations/sdapi.client.ts | a7518459aaa54cedb4af85e69003972da28e5d3278d63328ba81f931c020e613 |
| services/ingestion-service-legacy/src/sports/cricket/parsers/ma1-fixtures.parser.ts | d42d5885eb8bc40ad31b658e5139f4d7752cd19b3668f17e17c1a0366430d6c3 |
| services/ingestion-service-legacy/src/sports/cricket/parsers/ma2-scorecard.parser.ts | 6a969906c2ba7f2aa2411d92d8729d50d3c7e72f07c00a69c6fb1c0a6dadbc47 |
| services/ingestion-service-legacy/src/sports/cricket/parsers/pe6-performers.parser.ts | 8b9c124dab3fd01c3f22de20ef5f603a29c685691918ed16c2fb4fef2881ca30 |
| services/ingestion-service-legacy/src/sports/cricket/parsers/tm2-standings.parser.ts | a203752b0e668d981225f017fdd45884c0a4d5046a8af8ae604da70d9c8ebf0d |
| services/ingestion-service-legacy/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
