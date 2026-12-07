# players.routes.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-modules-players-players-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: players-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/modules/players/players.routes.ts"
  - "src/config/env.ts"
  - "src/config/logger.ts"
  - "src/data/identity/identity.ts"
  - "src/middlewares/validation.middleware.ts"
  - "src/modules/players/players.constants.ts"
  - "src/modules/players/players.controller.ts"
  - "src/modules/players/players.service.ts"
  - "src/modules/players/players.validators.ts"
  - "src/modules/players/services/playerDesignations.service.ts"
  - "src/modules/schedule/schedule-visibility.ts"
  - "src/modules/sports/sports.ts"
  - "src/services/redis/client.ts"
  - "src/services/supabase/client.ts"
  - "src/utils/api-error.ts"
  - "src/utils/async-handler.ts"
  - "src/utils/response.ts"
  - "src/utils/s3.ts"
unattached_dependencies:
  - "src/config/env.ts:L4 \u2192 ./mail-from \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-modules-players-players-routes-audit.txt](../evidence/root-monolith--src-modules-players-players-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/modules/players/players.routes.ts | 101 | N | L100 \| const \| playersRoutes | 0/0/0/0/0/0 | N |
| src/config/env.ts | 98 | N | L96 \| const \| env; L97 \| const \| corsOrigins | 0/0/0/0/0/0 | N |
| src/config/logger.ts | 29 | N | L18 \| const \| logger; L24 \| const \| morganStream | 0/0/0/0/0/0 | N |
| src/data/identity/identity.ts | 84 | N | L4 \| const \| arenaIdSchema; L7 \| const \| providerSchema; L8 \| type \| Provider; L10 \| const \| entityKindSchema; L18 \| type \| EntityKind; L20 \| const \| providerEntityRefSchema; L25 \| type \| ProviderEntityRef; L27 \| type \| ArenaEntityRef; L32 \| type \| EntityIdentifier; L34 \| type \| ProviderMapping; L44 \| function \| resolveCanonicalArenaId; L62 \| function \| parseEntityIdentifier; L78 \| function \| sameProviderEntityId | 0/0/0/1/0/0 | N |
| src/middlewares/validation.middleware.ts | 10 | N | L4 \| const \| validate | 0/0/0/0/0/0 | N |
| src/modules/players/players.constants.ts | 15 | N | L1 \| const \| BATTING_HANDED; L6 \| const \| BOWLING_HANDED; L11 \| const \| BALL_TYPE | 0/0/0/0/0/0 | N |
| src/modules/players/players.controller.ts | 62 | N | L7 \| class \| PlayersController; L61 \| const \| playersController | 0/0/0/3/0/0 | N |
| src/modules/players/players.service.ts | 271 | N | L13 \| class \| PlayersService; L270 \| const \| playersService | 6/0/0/0/0/0 | N |
| src/modules/players/players.validators.ts | 8 | N | L5 \| const \| playerIdParamSchema | 0/0/0/0/0/0 | N |
| src/modules/players/services/playerDesignations.service.ts | 295 | N | L12 \| type \| HeroStarScore; L18 \| class \| PlayerDesignationsService; L294 \| const \| playerDesignationsService | 3/0/0/1/0/0 | N |
| src/modules/schedule/schedule-visibility.ts | 175 | N | L116 \| function \| filterSuppressedScheduleMatches; L120 \| function \| filterSuppressedTournaments; L124 \| const \| filterAppVisibleSchedule; L125 \| const \| filterAppVisibleLeagues; L127 \| function \| isAppVisibleScheduleItem; L131 \| function \| filterAppVisiblePlayerStats; L147 \| function \| filterAppVisibleLeagueScreenPayload | 0/0/0/0/0/0 | N |
| src/modules/sports/sports.ts | 29 | N | L1 \| const \| SPORT_SLUGS; L2 \| type \| SportSlug; L4 \| const \| SPORT_IDS; L9 \| function \| isSportSlug; L13 \| function \| sportIdFor; L17 \| function \| assertSportRecord | 0/0/0/0/0/0 | N |
| src/services/redis/client.ts | 86 | N | L8 \| function \| getRedisClient; L29 \| function \| closeRedis; L39 \| const \| cacheKey | 0/0/0/0/0/0 | N |
| src/services/supabase/client.ts | 18 | N | L5 \| const \| supabaseAnonClient; L12 \| const \| supabaseAdminClient | 0/0/0/0/0/0 | N |
| src/utils/api-error.ts | 33 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| src/utils/async-handler.ts | 8 | N | L3 \| const \| asyncHandler | 0/0/0/0/0/0 | N |
| src/utils/response.ts | 33 | N | L14 \| const \| sendSuccess; L24 \| const \| sendError | 0/0/0/0/0/0 | N |
| src/utils/s3.ts | 9 | N | L3 \| function \| s3Url | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- src/modules/schedule/schedule-visibility.ts:L9 SUPPRESSED_OPTA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 22 | GET | / | asyncHandler(playersController.listPlayers) |
| 44 | GET | /:id | validate(playerIdParamSchema, 'params'); asyncHandler(playersController.getPlayer) |
| 64 | GET | /:id/metrics | validate(playerIdParamSchema, 'params'); asyncHandler(playersController.getPlayerMetrics) |
| 78 | POST | /admin/recalculate-designations | asyncHandler(playersController.recalculateDesignations) |
| 98 | GET | /:id/designation | validate(playerIdParamSchema, 'params'); asyncHandler(playersController.getPlayerDesignation) |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["players.routes.ts"]
 class M0 {
 }
 class M1["env.ts"]
 class M1 {
 }
 class M2["logger.ts"]
 class M2 {
 }
 class M3["identity.ts"]
 class M3 {
  <<Outlier>>
  <<Untyped>>
  +parseEntityIdentifier()
  +resolveCanonicalArenaId()
  +sameProviderEntityId()
 }
 class M4["validation.middleware.ts"]
 class M4 {
  +validate()
 }
 class M5["players.constants.ts"]
 class M5 {
 }
 class M6["players.controller.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
 }
 class M7["players.service.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
 }
 class M8["players.validators.ts"]
 class M8 {
 }
 class M9["playerDesignations.service.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
 }
 class M10["schedule-visibility.ts"]
 class M10 {
  +isWomenOrTestMatch()
  +collectText()
  +filterAppVisibleLeagueScreenPayload()
  +filterAppVisiblePlayerStats()
 }
 class M11["sports.ts"]
 class M11 {
  +assertSportRecord()
  +isSportSlug()
  +sportIdFor()
 }
 class M12["client.ts"]
 class M12 {
  +getRedisClient()
  +closeRedis()
 }
 class M13["client.ts"]
 class M13 {
 }
 class M14["api-error.ts"]
 class M14 {
  +statusCodeToErrorCode()
 }
 class M15["async-handler.ts"]
 class M15 {
  +asyncHandler()
 }
 class M16["response.ts"]
 class M16 {
  +sendSuccess()
  +sendError()
 }
 class M17["s3.ts"]
 class M17 {
  +s3Url()
 }
 M0 ..> M15 : import L3
 M0 ..> M4 : import L4
 M0 ..> M6 : import L5
 M0 ..> M8 : import L6
 M2 ..> M1 : import L4
 M6 ..> M16 : import L3
 M6 ..> M7 : import L4
 M6 ..> M9 : import L5
 M7 ..> M13 : import L2
 M7 ..> M2 : import L3
 M7 ..> M14 : import L4
 M7 ..> M1 : import L5
 M7 ..> M12 : import L6
 M7 ..> M17 : import L7
 M7 ..> M5 : import L8
 M7 ..> M3 : import L9
 M7 ..> M10 : import L10
 M7 ..> M11 : import L11
 M8 ..> M3 : import L3
 M9 ..> M13 : import L7
 M9 ..> M12 : import L8
 M9 ..> M2 : import L9
 M9 ..> M14 : import L10
 M12 ..> M1 : import L3
 M12 ..> M2 : import L4
 M13 ..> M1 : import L3
 M17 ..> M1 : import L1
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
 Logic["Inspected orchestration - A095"]:::outlier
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
 Module["players.routes.ts"]:::outlier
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
| A095-01 | TS_SPEC_VIOLATION | LOW | src/data/identity/identity.ts:L54 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A095-02 | TS_SPEC_VIOLATION | LOW | src/modules/players/players.controller.ts:L10 | source type boundary | NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A095-03 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/players/players.service.ts:L104 | PlayersService.getPlayerMetrics | 125 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A095-04 | TS_SPEC_VIOLATION | LOW | src/modules/players/players.service.ts:L131 | source type boundary | EXPLICIT_ANY=6 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A095-05 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/players/services/playerDesignations.service.ts:L66 | PlayerDesignationsService.recalculateAllDesignations | 122 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A095-06 | TS_SPEC_VIOLATION | LOW | src/modules/players/services/playerDesignations.service.ts:L24 | source type boundary | EXPLICIT_ANY=3; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A095-01, A095-02, A095-03, A095-04, A095-05, A095-06. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | supabaseAdminClient.from('players') | READ | UNKNOWN (file not attached) | N | src/modules/players/players.service.ts:L15 |
| RELATIONAL_DB | supabaseAdminClient.from('players') | READ | UNKNOWN (file not attached) | N | src/modules/players/players.service.ts:L58 |
| RELATIONAL_DB | supabaseAdminClient.from('player_stats') | READ | UNKNOWN (file not attached) | N | src/modules/players/players.service.ts:L111 |
| RELATIONAL_DB | supabaseAdminClient.from('player_match_impacts') | READ | UNKNOWN (file not attached) | N | src/modules/players/players.service.ts:L164 |
| RELATIONAL_DB | supabaseAdminClient.from('player_stats') | READ | UNKNOWN (file not attached) | N | src/modules/players/players.service.ts:L239 |
| RELATIONAL_DB | supabaseAdminClient.from('player_stats') | READ | UNKNOWN (file not attached) | N | src/modules/players/services/playerDesignations.service.ts:L75 |
| RELATIONAL_DB | supabaseAdminClient.from('player_match_impacts') | READ | UNKNOWN (file not attached) | N | src/modules/players/services/playerDesignations.service.ts:L89 |
| RELATIONAL_DB | supabaseAdminClient .from('match_player_designations').upsert(chunk) | WRITE | UNKNOWN (file not attached) | N | src/modules/players/services/playerDesignations.service.ts:L159 |
| RELATIONAL_DB | supabaseAdminClient.from('match_player_designations') | READ | UNKNOWN (file not attached) | N | src/modules/players/services/playerDesignations.service.ts:L159 |
| RELATIONAL_DB | supabaseAdminClient.from('match_player_designations') | READ | UNKNOWN (file not attached) | N | src/modules/players/services/playerDesignations.service.ts:L216 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=19, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| src/modules/players/players.routes.ts | 03d7d9fea316579f4da447dc6955757c1c94ea6de71908a1dccdba1fced4f1d9 |
| src/config/env.ts | c5a23c9f66058d26f4acbbe8c5bbaf6de669fe84b15242c35d8d23c1d5287b35 |
| src/config/logger.ts | bc14591fdbe77874e71ad5e773352ff2b2353725c4c995d5583325f558dcbd8d |
| src/data/identity/identity.ts | 4507c3d76a5f3ed91c55175a0d1cafcb98065704bf88ed1b91aff219bc228348 |
| src/middlewares/validation.middleware.ts | 59f93868f581752a8a11d49e44dca06d98cbe3b249be4dee5b4cec7c6da62999 |
| src/modules/players/players.constants.ts | 68633ab694835901a49d23abfa36d3979a2ab83cc87c74ae6cdefb5d16224176 |
| src/modules/players/players.controller.ts | ebad16e39e636a45179f62861439be2df4b8ec4fff976d574691514eab61be2a |
| src/modules/players/players.service.ts | aba1b3be8c8b1976aed80921bbaaa6284b167a359f3269676daa9a82c6188ddd |
| src/modules/players/players.validators.ts | d354be9ff4df6e52ff72dde6dfa527a52daf2bab7d46840447b715c7e784ca0b |
| src/modules/players/services/playerDesignations.service.ts | 11efeccb5946638ef835ec70ee79a29909990faccccdc1f948c9280ea8d866c6 |
| src/modules/schedule/schedule-visibility.ts | 305f58fd8f82e101dd36ab79ad6e72365df2cbdc00b84a212945071f5c148c77 |
| src/modules/sports/sports.ts | 0dcdf09da4b7301f8146a1e0e09773e10405ae894fc532fa23d20aea402170df |
| src/services/redis/client.ts | d2d5387f12333cefd8f1ec236dea1f8408a8f5e763f807e5db5d5bf4469e66d5 |
| src/services/supabase/client.ts | 2137057ffd6a55f05a8b6a7c1af97c0c9e42fd758774208705c2b17d43a88dfa |
| src/utils/api-error.ts | debd4ceee36ee64d3d5beec890cf1076f6a81237a73f40ac6f830b7ff9e2ac8e |
| src/utils/async-handler.ts | d4d9b8d3d0f2e1b898501d9ddfa802a1101a663602c3d9dce5ead0f94a9d64d6 |
| src/utils/response.ts | ef2ef333c608e0c2b5453eb7d03a69004d0af7392c901c093df7866af72668aa |
| src/utils/s3.ts | ff53126543c6b33749785125e2100f1de8e8f6255fc83606f6a7170854609d68 |
