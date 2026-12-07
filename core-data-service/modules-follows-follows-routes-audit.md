# follows.routes.ts — services/core-data-service audit

```yaml
deploy_unit: "services/core-data-service"
flow_name: "modules-follows-follows-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: follows-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/core-data-service/src/modules/follows/follows.routes.ts"
  - "services/core-data-service/src/config/env.config.ts"
  - "services/core-data-service/src/config/supabase.config.ts"
  - "services/core-data-service/src/http/api-error.ts"
  - "services/core-data-service/src/http/api-response.ts"
  - "services/core-data-service/src/http/async-handler.ts"
  - "services/core-data-service/src/middleware/require-user.ts"
  - "services/core-data-service/src/modules/follows/follows.controller.ts"
  - "services/core-data-service/src/modules/follows/follows.service.ts"
  - "services/core-data-service/src/modules/follows/follows.validators.ts"
  - "services/core-data-service/src/modules/onboarding/onboarding.service.ts"
  - "services/core-data-service/src/modules/onboarding/onboarding.state.ts"
  - "services/core-data-service/src/utils/app-schedule-visibility.ts"
  - "services/core-data-service/src/utils/cursor-pagination.ts"
  - "services/core-data-service/src/utils/gateway-identity.ts"
  - "services/core-data-service/src/utils/logger.ts"
  - "services/core-data-service/src/utils/s3-url.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [core-data-service--modules-follows-follows-routes-audit.txt](../evidence/core-data-service--modules-follows-follows-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/core-data-service/src/modules/follows/follows.routes.ts | 18 | N | L17 \| const \| followsRoutes | 0/0/0/0/0/0 | N |
| services/core-data-service/src/config/env.config.ts | 67 | N | L65 \| const \| env; L66 \| const \| isProdLikeEnv | 0/0/0/0/0/0 | N |
| services/core-data-service/src/config/supabase.config.ts | 28 | N | L12 \| const \| supabaseAdmin; L19 \| const \| supabaseAnon; L26 \| const \| createEphemeralAnonClient | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/api-error.ts | 12 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/api-response.ts | 14 | N | L3 \| function \| sendSuccess; L7 \| function \| sendError; L11 \| function \| sendInternalError | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/async-handler.ts | 9 | N | L5 \| const \| asyncHandler | 0/0/0/0/0/0 | N |
| services/core-data-service/src/middleware/require-user.ts | 23 | N | L15 \| const \| requireGatewayUser | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/follows/follows.controller.ts | 57 | N | L8 \| class \| FollowsController; L56 \| const \| followsController | 0/0/0/8/0/0 | N |
| services/core-data-service/src/modules/follows/follows.service.ts | 216 | N | L76 \| class \| FollowsService; L215 \| const \| followsService | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/follows/follows.validators.ts | 50 | N | L7 \| const \| followTeamsSchema; L8 \| const \| followPlayersSchema; L16 \| const \| onboardingTeamsSchema; L32 \| const \| onboardingPlayersSchema; L49 \| const \| paginationSchema | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/onboarding/onboarding.service.ts | 155 | N | L11 \| class \| OnboardingService; L153 \| const \| onboardingService; L154 \| re-export \| ./onboarding.state | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/onboarding/onboarding.state.ts | 54 | N | L1 \| type \| OnboardingRow; L10 \| type \| OnboardingStatus; L20 \| const \| emptyOnboardingStatus; L29 \| const \| mapOnboardingStatus; L47 \| const \| shouldMarkOnboardingComplete; L52 \| const \| isSkipStep | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/app-schedule-visibility.ts | 175 | N | L116 \| function \| filterSuppressedScheduleMatches; L120 \| function \| filterSuppressedTournaments; L124 \| const \| filterAppVisibleSchedule; L125 \| const \| filterAppVisibleLeagues; L127 \| function \| isAppVisibleScheduleItem; L131 \| function \| filterAppVisiblePlayerStats; L147 \| function \| filterAppVisibleLeagueScreenPayload | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/cursor-pagination.ts | 63 | N | L4 \| const \| DEFAULT_PAGE_LIMIT; L5 \| const \| MAX_PAGE_LIMIT; L7 \| type \| PageInfo; L13 \| type \| CursorPage; L19 \| const \| encodeCursor; L22 \| const \| decodeCursor; L38 \| const \| cursorPaginationSchema; L46 \| const \| paginateByCursor | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/gateway-identity.ts | 9 | N | L3 \| const \| resolveGatewayUserId | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/logger.ts | 11 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/s3-url.ts | 94 | N | L3 \| type \| AssetUrlConfig; L36 \| const \| resolvePublicAssetUrlWithConfig; L86 \| const \| resolvePublicAssetUrl; L89 \| const \| buildAvatarUrl; L92 \| const \| buildAssetUrl | 0/0/0/1/0/0 | N |

## 1.2 Pre-flight verification log

- services/core-data-service/src/utils/app-schedule-visibility.ts:L9 SUPPRESSED_OPTA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/core-data-service/src/utils/s3-url.ts:L11 DEAD_CDN_HOSTS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 8 | USE | DYNAMIC_OR_MIDDLEWARE | requireGatewayUser |
| 10 | POST | /teams | asyncHandler(followsController.followTeams) |
| 11 | DELETE | /teams | asyncHandler(followsController.unfollowTeams) |
| 12 | POST | /players | asyncHandler(followsController.followPlayers) |
| 13 | DELETE | /players | asyncHandler(followsController.unfollowPlayers) |
| 14 | GET | /my-teams | asyncHandler(followsController.myTeams) |
| 15 | GET | /my-players | asyncHandler(followsController.myPlayers) |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["follows.routes.ts"]
 class M0 {
 }
 class M1["env.config.ts"]
 class M1 {
 }
 class M2["supabase.config.ts"]
 class M2 {
  +createEphemeralAnonClient()
 }
 class M3["api-error.ts"]
 class M3 {
 }
 class M4["api-response.ts"]
 class M4 {
  +sendSuccess()
  +sendError()
  +sendInternalError()
 }
 class M5["async-handler.ts"]
 class M5 {
  +asyncHandler()
 }
 class M6["require-user.ts"]
 class M6 {
  +requireGatewayUser()
 }
 class M7["follows.controller.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
 }
 class M8["follows.service.ts"]
 class M8 {
  +applyFollowCursor()
  +unwrap()
 }
 class M9["follows.validators.ts"]
 class M9 {
  +rejectSkipWithIds()
 }
 class M10["onboarding.service.ts"]
 class M10 {
 }
 class M11["onboarding.state.ts"]
 class M11 {
  +mapOnboardingStatus()
  +emptyOnboardingStatus()
  +shouldMarkOnboardingComplete()
  +isSkipStep()
 }
 class M12["app-schedule-visibility.ts"]
 class M12 {
  +isWomenOrTestMatch()
  +collectText()
  +filterAppVisibleLeagueScreenPayload()
  +filterAppVisiblePlayerStats()
 }
 class M13["cursor-pagination.ts"]
 class M13 {
  +paginateByCursor()
  +decodeCursor()
  +encodeCursor()
 }
 class M14["gateway-identity.ts"]
 class M14 {
  +resolveGatewayUserId()
 }
 class M15["logger.ts"]
 class M15 {
 }
 class M16["s3-url.ts"]
 class M16 {
  <<Outlier>>
  <<Untyped>>
  +resolvePublicAssetUrlWithConfig()
  +isUsableCdnBase()
  +s3HostPatterns()
  +fromEnv()
 }
 M0 ..> M5 : import L2
 M0 ..> M6 : import L3
 M0 ..> M7 : import L4
 M2 ..> M1 : import L2
 M6 ..> M3 : import L2
 M6 ..> M14 : import L3
 M7 ..> M4 : import L2
 M7 ..> M13 : import L3
 M7 ..> M10 : import L4
 M7 ..> M8 : import L5
 M7 ..> M9 : import L6
 M8 ..> M1 : import L1
 M8 ..> M2 : import L2
 M8 ..> M3 : import L3
 M8 ..> M13 : import L4
 M8 ..> M16 : import L9
 M8 ..> M12 : import L10
 M9 ..> M3 : import L2
 M9 ..> M13 : import L3
 M10 ..> M2 : import L1
 M10 ..> M3 : import L2
 M10 ..> M15 : import L3
 M10 ..> M11 : import L4
 M13 ..> M3 : import L2
 M15 ..> M1 : import L2
 M16 ..> M1 : import L1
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
 Logic["Inspected orchestration - A016"]:::outlier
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
| `false` at services/core-data-service/src/http/api-response.ts:L8 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code, message }` at services/core-data-service/src/http/api-response.ts:L8 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["follows.routes.ts"]:::outlier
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
| A016-01 | TS_SPEC_VIOLATION | LOW | services/core-data-service/src/modules/follows/follows.controller.ts:L11 | source type boundary | NON_NULL_ASSERT=8 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A016-02 | TS_SPEC_VIOLATION | LOW | services/core-data-service/src/utils/s3-url.ts:L55 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A016-01, A016-02. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | supabaseAdmin .from(TEAMS_TABLE).upsert(rows) | WRITE | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/follows/follows.service.ts:L79 |
| RELATIONAL_DB | supabaseAdmin.from(TEAMS_TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/follows/follows.service.ts:L79 |
| RELATIONAL_DB | supabaseAdmin.from(TEAMS_TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/follows/follows.service.ts:L86 |
| RELATIONAL_DB | supabaseAdmin .from(PLAYERS_TABLE).upsert(rows) | WRITE | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/follows/follows.service.ts:L96 |
| RELATIONAL_DB | supabaseAdmin.from(PLAYERS_TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/follows/follows.service.ts:L96 |
| RELATIONAL_DB | supabaseAdmin.from(PLAYERS_TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/follows/follows.service.ts:L103 |
| RELATIONAL_DB | supabaseAdmin.from(TEAMS_TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/follows/follows.service.ts:L116 |
| RELATIONAL_DB | supabaseAdmin.from(PLAYERS_TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/follows/follows.service.ts:L167 |
| RELATIONAL_DB | supabaseAdmin.from(TABLE).upsert({ supabase_id: userId, updated_at: new Date().toISOString() }) | WRITE | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L14 |
| RELATIONAL_DB | supabaseAdmin.from(TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L14 |
| RELATIONAL_DB | supabaseAdmin.from(TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L31 |
| RELATIONAL_DB | supabaseAdmin.from('user_follows_teams') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L48 |
| RELATIONAL_DB | supabaseAdmin.from('user_follows_players') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L49 |
| RELATIONAL_DB | supabaseAdmin.from(TABLE).upsert(updateData) | WRITE | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L70 |
| RELATIONAL_DB | supabaseAdmin.from(TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L70 |
| RELATIONAL_DB | supabaseAdmin.from(TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L71 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=18, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/core-data-service/src/modules/follows/follows.routes.ts | 3561239a6a07728521ae05a9765c3b34ea6f3f8420c86b7f536e7f1ef8ab959d |
| services/core-data-service/src/config/env.config.ts | 61f762294c74d44762da0a89756aa25e94aad83865bd2483c806cd76899a4d99 |
| services/core-data-service/src/config/supabase.config.ts | f3dcc9e4920e8d0b2389d2ba9fd34566fc76fe0a77f54fc1d8d7b4311b3580ca |
| services/core-data-service/src/http/api-error.ts | 0ccb0ff72e69e7f1d59597160f596b441f6f1791797d8286571540b5a4229426 |
| services/core-data-service/src/http/api-response.ts | 90295bd523d049ab34962c86f3b56e6b3f95063ee4acc98c26b021171a6ba74b |
| services/core-data-service/src/http/async-handler.ts | 842b5caab3f1b8f68304f00a29e4f75658c10778b791570a6d61b40cc4fc4023 |
| services/core-data-service/src/middleware/require-user.ts | 2346b0631cd255cbb2b0efea32dd25114cad5c7ae251ebf2be800ce597bff78c |
| services/core-data-service/src/modules/follows/follows.controller.ts | ba3567d7c78a558ef754b82426c54f57db61e09455081d8d9536765f7dd49b5e |
| services/core-data-service/src/modules/follows/follows.service.ts | 047379fe2faa268d1c6f741ba7be5539f3350c1b4cb5aea517c792ade619d65b |
| services/core-data-service/src/modules/follows/follows.validators.ts | 4c658b9c08c671943e1010075a394c558085db6310006f52ed5ceda0ea71b382 |
| services/core-data-service/src/modules/onboarding/onboarding.service.ts | 00b76098c96cf87350a97ed9e45af65a21d1cb634a42ded5b95e4ff96e19a07a |
| services/core-data-service/src/modules/onboarding/onboarding.state.ts | 600e4c9c0c810495a930d9f5a0945e31d2bd670be129c628605d291db4f4a9bd |
| services/core-data-service/src/utils/app-schedule-visibility.ts | 305f58fd8f82e101dd36ab79ad6e72365df2cbdc00b84a212945071f5c148c77 |
| services/core-data-service/src/utils/cursor-pagination.ts | 8ccfdaa22cacad75da507d8bcd95443c98b689c6a6400fde7f65e7dabf5e681c |
| services/core-data-service/src/utils/gateway-identity.ts | 95f2e4937a55f1036dd005fb40a6774a12bd9315c2fb04c5b6df7432ac428140 |
| services/core-data-service/src/utils/logger.ts | e43f1e53eb94313e299645dae5f7837365f92abf8ceb28020f9a8c59db7f3c64 |
| services/core-data-service/src/utils/s3-url.ts | 4043e2df2d7062ed089f999f3f62d1fab47cf5a3d2db6d36ef5aac1fa8847de4 |
