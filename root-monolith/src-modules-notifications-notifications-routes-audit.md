# notifications.routes.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-modules-notifications-notifications-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: notifications-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/modules/notifications/notifications.routes.ts"
  - "src/middlewares/validation.middleware.ts"
  - "src/modules/notifications/notifications.controller.ts"
  - "src/modules/notifications/notifications.service.ts"
  - "src/modules/notifications/notifications.validators.ts"
  - "src/services/supabase/client.ts"
  - "src/utils/api-error.ts"
  - "src/utils/async-handler.ts"
  - "src/utils/response.ts"
unattached_dependencies:
  - "src/services/supabase/client.ts:L3 \u2192 ../../config/env \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-modules-notifications-notifications-routes-audit.txt](../evidence/root-monolith--src-modules-notifications-notifications-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/modules/notifications/notifications.routes.ts | 41 | N | L40 \| const \| notificationsRoutes | 0/0/0/0/0/0 | N |
| src/middlewares/validation.middleware.ts | 10 | N | L4 \| const \| validate | 0/0/0/0/0/0 | N |
| src/modules/notifications/notifications.controller.ts | 57 | N | L7 \| class \| NotificationsController; L56 \| const \| notificationsController | 0/0/0/5/0/0 | N |
| src/modules/notifications/notifications.service.ts | 66 | N | L6 \| class \| NotificationsService; L65 \| const \| notificationsService | 0/0/0/0/0/0 | N |
| src/modules/notifications/notifications.validators.ts | 20 | N | L3 \| const \| registerDeviceTokenSchema; L9 \| const \| removeDeviceTokenSchema; L13 \| const \| matchIdParamSchema; L17 \| const \| subscribeMatchSchema | 0/0/0/0/0/0 | N |
| src/services/supabase/client.ts | 18 | N | L5 \| const \| supabaseAnonClient; L12 \| const \| supabaseAdminClient | 0/0/0/0/0/0 | N |
| src/utils/api-error.ts | 33 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| src/utils/async-handler.ts | 8 | N | L3 \| const \| asyncHandler | 0/0/0/0/0/0 | N |
| src/utils/response.ts | 33 | N | L14 \| const \| sendSuccess; L24 \| const \| sendError | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 14 | POST | /device-token | validate(registerDeviceTokenSchema); asyncHandler(notificationsController.registerDeviceToken) |
| 20 | DELETE | /device-token | validate(removeDeviceTokenSchema); asyncHandler(notificationsController.removeDeviceToken) |
| 26 | GET | /matches | asyncHandler(notificationsController.listMatchSubscriptions) |
| 28 | POST | /matches/:matchId/subscribe | validate(matchIdParamSchema, 'params'); asyncHandler(notificationsController.subscribeToMatch) |
| 34 | DELETE | /matches/:matchId/subscribe | validate(matchIdParamSchema, 'params'); asyncHandler(notificationsController.unsubscribeFromMatch) |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["notifications.routes.ts"]
 class M0 {
 }
 class M1["validation.middleware.ts"]
 class M1 {
  +validate()
 }
 class M2["notifications.controller.ts"]
 class M2 {
  <<Outlier>>
  <<Untyped>>
 }
 class M3["notifications.service.ts"]
 class M3 {
 }
 class M4["notifications.validators.ts"]
 class M4 {
 }
 class M5["client.ts"]
 class M5 {
 }
 class M6["api-error.ts"]
 class M6 {
  +statusCodeToErrorCode()
 }
 class M7["async-handler.ts"]
 class M7 {
  +asyncHandler()
 }
 class M8["response.ts"]
 class M8 {
  +sendSuccess()
  +sendError()
 }
 M0 ..> M1 : import L3
 M0 ..> M7 : import L4
 M0 ..> M2 : import L5
 M0 ..> M4 : import L6
 M2 ..> M8 : import L3
 M2 ..> M3 : import L4
 M2 ..> M4 : import L5
 M3 ..> M5 : import L1
 M3 ..> M6 : import L2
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
 Logic["Inspected orchestration - A094"]:::outlier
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
 Module["notifications.routes.ts"]:::outlier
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
| A094-01 | TS_SPEC_VIOLATION | LOW | src/modules/notifications/notifications.controller.ts:L9 | source type boundary | NON_NULL_ASSERT=5 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A094-01. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | supabaseAdminClient .from('user_device_tokens').upsert({ user_id: userId, fcm_token: fcmToken, platform, app_version: appVersion ?? null, updated_at: new Date().toISOString() }) | WRITE | UNKNOWN (file not attached) | N | src/modules/notifications/notifications.service.ts:L13 |
| RELATIONAL_DB | supabaseAdminClient.from('user_device_tokens') | READ | UNKNOWN (file not attached) | N | src/modules/notifications/notifications.service.ts:L13 |
| RELATIONAL_DB | supabaseAdminClient.from('user_device_tokens') | READ | UNKNOWN (file not attached) | N | src/modules/notifications/notifications.service.ts:L24 |
| RELATIONAL_DB | supabaseAdminClient.from(SUBSCRIPTIONS_TABLE).upsert({ user_id: userId, match_id: matchId, sport: sport ?? null }) | WRITE | UNKNOWN (file not attached) | N | src/modules/notifications/notifications.service.ts:L38 |
| RELATIONAL_DB | supabaseAdminClient.from(SUBSCRIPTIONS_TABLE) | READ | UNKNOWN (file not attached) | N | src/modules/notifications/notifications.service.ts:L38 |
| RELATIONAL_DB | supabaseAdminClient.from(SUBSCRIPTIONS_TABLE) | READ | UNKNOWN (file not attached) | N | src/modules/notifications/notifications.service.ts:L46 |
| RELATIONAL_DB | supabaseAdminClient.from(SUBSCRIPTIONS_TABLE) | READ | UNKNOWN (file not attached) | N | src/modules/notifications/notifications.service.ts:L55 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=10, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| src/modules/notifications/notifications.routes.ts | 84b4b29cbb7fcba57738661f295c12b25d5326b97ae03ad2fdf3bddbdeb29584 |
| src/middlewares/validation.middleware.ts | 59f93868f581752a8a11d49e44dca06d98cbe3b249be4dee5b4cec7c6da62999 |
| src/modules/notifications/notifications.controller.ts | a27e355020f989bffe3d5b4eafc41858500f996e687d5bbc394ed527a21c668a |
| src/modules/notifications/notifications.service.ts | e5d0d9c58c9587afe6190ce8247f1650323dea0e9605a9a8d601a7edcdeddbdb |
| src/modules/notifications/notifications.validators.ts | 9c1d432c857a1d8a474e540aa2dcf4ebf15fdc85c9ed39c80106141b84173766 |
| src/services/supabase/client.ts | 2137057ffd6a55f05a8b6a7c1af97c0c9e42fd758774208705c2b17d43a88dfa |
| src/utils/api-error.ts | debd4ceee36ee64d3d5beec890cf1076f6a81237a73f40ac6f830b7ff9e2ac8e |
| src/utils/async-handler.ts | d4d9b8d3d0f2e1b898501d9ddfa802a1101a663602c3d9dce5ead0f94a9d64d6 |
| src/utils/response.ts | ef2ef333c608e0c2b5453eb7d03a69004d0af7392c901c093df7866af72668aa |
