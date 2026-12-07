# matches.routes.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-modules-admin-matches-matches-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: matches-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/modules/admin/matches/matches.routes.ts"
  - "src/config/env.ts"
  - "src/config/logger.ts"
  - "src/data/dao/matches.repository.ts"
  - "src/middlewares/validation.middleware.ts"
  - "src/modules/admin/matches/key-players.controller.ts"
  - "src/modules/admin/matches/key-players.service.ts"
  - "src/modules/admin/matches/key-players.validators.ts"
  - "src/modules/admin/matches/matches.controller.ts"
  - "src/modules/admin/matches/matches.service.ts"
  - "src/modules/admin/matches/matches.validators.ts"
  - "src/services/redis/client.ts"
  - "src/services/supabase/client.ts"
  - "src/utils/api-error.ts"
  - "src/utils/async-handler.ts"
  - "src/utils/response.ts"
unattached_dependencies:
  - "src/config/env.ts:L4 \u2192 ./mail-from \u2014 UNKNOWN (file not attached)"
  - "src/data/dao/matches.repository.ts:L1 \u2192 ../identity/identity \u2014 UNKNOWN (file not attached)"
  - "src/data/dao/matches.repository.ts:L11 \u2192 ./entity-identities.repository \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-modules-admin-matches-matches-routes-audit.txt](../evidence/root-monolith--src-modules-admin-matches-matches-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/modules/admin/matches/matches.routes.ts | 310 | N | L309 \| const \| adminMatchesRoutes | 0/0/0/0/0/0 | N |
| src/config/env.ts | 98 | N | L96 \| const \| env; L97 \| const \| corsOrigins | 0/0/0/0/0/0 | N |
| src/config/logger.ts | 29 | N | L18 \| const \| logger; L24 \| const \| morganStream | 0/0/0/0/0/0 | N |
| src/data/dao/matches.repository.ts | 115 | N | L19 \| type \| MatchIdentity; L26 \| function \| matchCacheLookupIds; L41 \| function \| resolveMatchMapping; L61 \| class \| MatchesRepository; L114 \| const \| matchesRepository | 0/0/0/0/0/0 | N |
| src/middlewares/validation.middleware.ts | 10 | N | L4 \| const \| validate | 0/0/0/0/0/0 | N |
| src/modules/admin/matches/key-players.controller.ts | 38 | N | L8 \| class \| MatchKeyPlayersController; L37 \| const \| matchKeyPlayersController | 0/0/1/5/0/0 | N |
| src/modules/admin/matches/key-players.service.ts | 125 | N | L16 \| class \| MatchKeyPlayersService; L124 \| const \| matchKeyPlayersService | 0/0/0/0/0/0 | N |
| src/modules/admin/matches/key-players.validators.ts | 20 | N | L3 \| const \| matchIdParamSchema; L7 \| const \| keyPlayerIdParamSchema; L12 \| const \| listKeyPlayersQuerySchema; L16 \| const \| setKeyPlayersSchema | 0/0/0/0/0/0 | N |
| src/modules/admin/matches/matches.controller.ts | 58 | N | L8 \| class \| AdminMatchesController; L57 \| const \| adminMatchesController | 0/0/0/4/0/0 | N |
| src/modules/admin/matches/matches.service.ts | 150 | N | L10 \| class \| AdminMatchesService; L149 \| const \| adminMatchesService | 0/0/0/0/0/0 | N |
| src/modules/admin/matches/matches.validators.ts | 20 | N | L3 \| const \| setPitchReportSchema; L8 \| const \| matchIdParamSchema; L12 \| const \| updateMatchDetailsSchema | 0/0/0/0/0/0 | N |
| src/services/redis/client.ts | 86 | N | L8 \| function \| getRedisClient; L29 \| function \| closeRedis; L39 \| const \| cacheKey | 0/0/0/0/0/0 | N |
| src/services/supabase/client.ts | 18 | N | L5 \| const \| supabaseAnonClient; L12 \| const \| supabaseAdminClient | 0/0/0/0/0/0 | N |
| src/utils/api-error.ts | 33 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| src/utils/async-handler.ts | 8 | N | L3 \| const \| asyncHandler | 0/0/0/0/0/0 | N |
| src/utils/response.ts | 33 | N | L14 \| const \| sendSuccess; L24 \| const \| sendError | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 38 | GET | /:matchId/key-players | validate(matchIdParamSchema, 'params'); validate(listKeyPlayersQuerySchema, 'query'); asyncHandler(matchKeyPlayersController.listKeyPlayers) |
| 75 | POST | /:matchId/key-players | validate(matchIdParamSchema, 'params'); validate(setKeyPlayersSchema); asyncHandler(matchKeyPlayersController.setKeyPlayers) |
| 105 | DELETE | /:matchId/key-players/:id | validate(keyPlayerIdParamSchema, 'params'); asyncHandler(matchKeyPlayersController.removeKeyPlayer) |
| 131 | DELETE | /:matchId/key-players | validate(matchIdParamSchema, 'params'); asyncHandler(matchKeyPlayersController.removeAllKeyPlayers) |
| 202 | GET | /:matchId/livewatch-count | validate(matchIdParamSchema, 'params'); asyncHandler(adminMatchesController.getLivewatchCount) |
| 208 | GET | /:matchId | validate(matchIdParamSchema, 'params'); asyncHandler(adminMatchesController.getMatchDetails) |
| 242 | POST | /pitch-report | validate(setPitchReportSchema); asyncHandler(adminMatchesController.setPitchReport) |
| 278 | PATCH | /:matchId | validate(matchIdParamSchema, 'params'); validate(updateMatchDetailsSchema); asyncHandler(adminMatchesController.updateMatchDetails) |
| 303 | DELETE | /:matchId | validate(matchIdParamSchema, 'params'); asyncHandler(adminMatchesController.deleteMatchDetails) |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["matches.routes.ts"]
 class M0 {
 }
 class M1["env.ts"]
 class M1 {
 }
 class M2["logger.ts"]
 class M2 {
 }
 class M3["matches.repository.ts"]
 class M3 {
  +matchCacheLookupIds()
  +resolveMatchMapping()
 }
 class M4["validation.middleware.ts"]
 class M4 {
  +validate()
 }
 class M5["key-players.controller.ts"]
 class M5 {
  <<Outlier>>
  <<Untyped>>
 }
 class M6["key-players.service.ts"]
 class M6 {
 }
 class M7["key-players.validators.ts"]
 class M7 {
 }
 class M8["matches.controller.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
 }
 class M9["matches.service.ts"]
 class M9 {
 }
 class M10["matches.validators.ts"]
 class M10 {
 }
 class M11["client.ts"]
 class M11 {
  +getRedisClient()
  +closeRedis()
 }
 class M12["client.ts"]
 class M12 {
 }
 class M13["api-error.ts"]
 class M13 {
  +statusCodeToErrorCode()
 }
 class M14["async-handler.ts"]
 class M14 {
  +asyncHandler()
 }
 class M15["response.ts"]
 class M15 {
  +sendSuccess()
  +sendError()
 }
 M0 ..> M4 : import L3
 M0 ..> M14 : import L4
 M0 ..> M8 : import L5
 M0 ..> M5 : import L6
 M0 ..> M7 : import L7
 M0 ..> M10 : import L12
 M2 ..> M1 : import L4
 M3 ..> M12 : import L9
 M3 ..> M2 : import L10
 M5 ..> M15 : import L4
 M5 ..> M6 : import L5
 M5 ..> M7 : import L6
 M6 ..> M2 : import L3
 M6 ..> M1 : import L4
 M6 ..> M3 : import L5
 M6 ..> M12 : import L6
 M6 ..> M13 : import L7
 M6 ..> M7 : import L8
 M8 ..> M15 : import L4
 M8 ..> M9 : import L5
 M8 ..> M10 : import L6
 M9 ..> M2 : import L1
 M9 ..> M1 : import L2
 M9 ..> M3 : import L3
 M9 ..> M11 : import L4
 M9 ..> M12 : import L5
 M9 ..> M13 : import L6
 M11 ..> M1 : import L3
 M11 ..> M2 : import L4
 M12 ..> M1 : import L3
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
 Logic["Inspected orchestration - A075"]:::outlier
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
 Module["matches.routes.ts"]:::outlier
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
| A075-01 | TS_SPEC_VIOLATION | LOW | src/modules/admin/matches/key-players.controller.ts:L11 | source type boundary | DOUBLE_CAST=1; NON_NULL_ASSERT=5 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A075-02 | TS_SPEC_VIOLATION | LOW | src/modules/admin/matches/matches.controller.ts:L24 | source type boundary | NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A075-01, A075-02. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | supabaseAdminClient.from('matches') | READ | UNKNOWN (file not attached) | N | src/data/dao/matches.repository.ts:L83 |
| RELATIONAL_DB | supabaseAdminClient.from('match_key_players') | READ | UNKNOWN (file not attached) | N | src/modules/admin/matches/key-players.service.ts:L35 |
| RELATIONAL_DB | supabaseAdminClient .from('match_key_players').upsert(rows) | WRITE | UNKNOWN (file not attached) | N | src/modules/admin/matches/key-players.service.ts:L67 |
| RELATIONAL_DB | supabaseAdminClient.from('match_key_players') | READ | UNKNOWN (file not attached) | N | src/modules/admin/matches/key-players.service.ts:L67 |
| RELATIONAL_DB | supabaseAdminClient.from('match_key_players') | READ | UNKNOWN (file not attached) | N | src/modules/admin/matches/key-players.service.ts:L82 |
| RELATIONAL_DB | supabaseAdminClient.from('match_key_players') | READ | UNKNOWN (file not attached) | N | src/modules/admin/matches/key-players.service.ts:L93 |
| RELATIONAL_DB | supabaseAdminClient.from('match_key_players') | READ | UNKNOWN (file not attached) | N | src/modules/admin/matches/key-players.service.ts:L106 |
| RELATIONAL_DB | supabaseAdminClient.from('match_details') | READ | UNKNOWN (file not attached) | N | src/modules/admin/matches/matches.service.ts:L30 |
| RELATIONAL_DB | supabaseAdminClient .from('match_details').upsert({ arena_match_id: match.arenaId, provider: match.provider, provider_match_id: match.providerId, // Legacy field: provider value only, never an Arena UUID. match_id: match.providerId, pitch_report: pitchReport, updated_at) | WRITE | UNKNOWN (file not attached) | N | src/modules/admin/matches/matches.service.ts:L54 |
| RELATIONAL_DB | supabaseAdminClient.from('match_details') | READ | UNKNOWN (file not attached) | N | src/modules/admin/matches/matches.service.ts:L54 |
| CACHE | redis.set(cacheKey.matchPitchReport(match.providerId)) | WRITE | UNKNOWN (file not attached) | N | src/modules/admin/matches/matches.service.ts:L76 |
| RELATIONAL_DB | supabaseAdminClient.from('match_details') | READ | UNKNOWN (file not attached) | N | src/modules/admin/matches/matches.service.ts:L92 |
| CACHE | redis.set(cacheKey.matchPitchReport(match.providerId)) | WRITE | UNKNOWN (file not attached) | N | src/modules/admin/matches/matches.service.ts:L106 |
| CACHE | redis.get(cacheKey.sseOptaClients(match.providerId)) | READ | UNKNOWN (file not attached) | Y | src/modules/admin/matches/matches.service.ts:L123 |
| RELATIONAL_DB | supabaseAdminClient.from('match_details') | READ | UNKNOWN (file not attached) | N | src/modules/admin/matches/matches.service.ts:L129 |
| CACHE | redis.del(cacheKey.matchPitchReport(match.providerId)) | WRITE | UNKNOWN (file not attached) | N | src/modules/admin/matches/matches.service.ts:L141 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=17, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| src/modules/admin/matches/matches.routes.ts | 34fc467c12b4ae3a996df8fce73a84b7b567865289273e89c98b52aeecfe66fd |
| src/config/env.ts | c5a23c9f66058d26f4acbbe8c5bbaf6de669fe84b15242c35d8d23c1d5287b35 |
| src/config/logger.ts | bc14591fdbe77874e71ad5e773352ff2b2353725c4c995d5583325f558dcbd8d |
| src/data/dao/matches.repository.ts | b2ee894ec994188a89cddd57b25d4659713f0f460eb695bac7c48e8088f1de3a |
| src/middlewares/validation.middleware.ts | 59f93868f581752a8a11d49e44dca06d98cbe3b249be4dee5b4cec7c6da62999 |
| src/modules/admin/matches/key-players.controller.ts | b844120cb6512fd9798e833f4207f12982acaebbf3b3799253678814e23bb918 |
| src/modules/admin/matches/key-players.service.ts | 11c00b7d46ccd15170a0f2d775a7f71e0cb97406ffdeb7c36be824996661049f |
| src/modules/admin/matches/key-players.validators.ts | bef6a28863aed83bf3637317c8cac32f3d7dc8c7ab7b899b3237b5dec328b201 |
| src/modules/admin/matches/matches.controller.ts | c1edb0d918ba6b292f699eebb51f7d364cad74fbeb942275a38a3b243a89aa63 |
| src/modules/admin/matches/matches.service.ts | a9d621bc442e31fed0ef428e5de3f4e4e7509c9d277d2672f7601cb75296a364 |
| src/modules/admin/matches/matches.validators.ts | 34b0393d563747e1a37bfbb4e255226136e1b10edf9ea927cdc31b5b68234a2a |
| src/services/redis/client.ts | d2d5387f12333cefd8f1ec236dea1f8408a8f5e763f807e5db5d5bf4469e66d5 |
| src/services/supabase/client.ts | 2137057ffd6a55f05a8b6a7c1af97c0c9e42fd758774208705c2b17d43a88dfa |
| src/utils/api-error.ts | debd4ceee36ee64d3d5beec890cf1076f6a81237a73f40ac6f830b7ff9e2ac8e |
| src/utils/async-handler.ts | d4d9b8d3d0f2e1b898501d9ddfa802a1101a663602c3d9dce5ead0f94a9d64d6 |
| src/utils/response.ts | ef2ef333c608e0c2b5453eb7d03a69004d0af7392c901c093df7866af72668aa |
