# notifications.routes.ts — services/core-data-service audit

```yaml
deploy_unit: "services/core-data-service"
flow_name: "modules-notifications-notifications-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: notifications-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/core-data-service/src/modules/notifications/notifications.routes.ts"
  - "services/core-data-service/src/config/env.config.ts"
  - "services/core-data-service/src/config/supabase.config.ts"
  - "services/core-data-service/src/http/api-error.ts"
  - "services/core-data-service/src/http/api-response.ts"
  - "services/core-data-service/src/http/async-handler.ts"
  - "services/core-data-service/src/middleware/require-user.ts"
  - "services/core-data-service/src/modules/notifications/notifications.service.ts"
  - "services/core-data-service/src/utils/gateway-identity.ts"
  - "services/core-data-service/src/utils/logger.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [core-data-service--modules-notifications-notifications-routes-audit.txt](../evidence/core-data-service--modules-notifications-notifications-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/core-data-service/src/modules/notifications/notifications.routes.ts | 70 | N | L69 \| const \| notificationsRoutes | 0/0/0/5/0/0 | N |
| services/core-data-service/src/config/env.config.ts | 67 | N | L65 \| const \| env; L66 \| const \| isProdLikeEnv | 0/0/0/0/0/0 | N |
| services/core-data-service/src/config/supabase.config.ts | 28 | N | L12 \| const \| supabaseAdmin; L19 \| const \| supabaseAnon; L26 \| const \| createEphemeralAnonClient | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/api-error.ts | 12 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/api-response.ts | 14 | N | L3 \| function \| sendSuccess; L7 \| function \| sendError; L11 \| function \| sendInternalError | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/async-handler.ts | 9 | N | L5 \| const \| asyncHandler | 0/0/0/0/0/0 | N |
| services/core-data-service/src/middleware/require-user.ts | 23 | N | L15 \| const \| requireGatewayUser | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/notifications/notifications.service.ts | 125 | N | L9 \| const \| deviceTokenSchema; L17 \| const \| removeDeviceTokenSchema; L23 \| const \| matchIdParamSchema; L29 \| const \| subscribeMatchSchema; L35 \| type \| MatchSport; L37 \| class \| NotificationsService; L111 \| const \| notificationsService | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/gateway-identity.ts | 9 | N | L3 \| const \| resolveGatewayUserId | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/logger.ts | 11 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 14 | USE | DYNAMIC_OR_MIDDLEWARE | requireGatewayUser |
| 16 | POST | /device-token | asyncHandler(async (req, res) => { const body = deviceTokenSchema.parse(req.body); await notificationsService.registerDeviceToken( req.userId!, body.fcmToken, body.platform, body.appVersion ); return sendSuccess(res, nul |
| 30 | DELETE | /device-token | asyncHandler(async (req, res) => { const fromQuery = typeof req.query.fcmToken === 'string' ? req.query.fcmToken : undefined; const body = removeDeviceTokenSchema.parse( fromQuery ? { fcmToken: fromQuery } : (req.body ?? |
| 42 | GET | /matches | asyncHandler(async (req, res) => { const data = await notificationsService.listMatchSubscriptions(req.userId!); return sendSuccess(res, data); }) |
| 50 | POST | /matches/:matchId/subscribe | asyncHandler(async (req, res) => { const { matchId } = matchIdParamSchema.parse(req.params); const body = subscribeMatchSchema.parse(req.body ?? {}); await notificationsService.subscribeToMatch(req.userId!, matchId, body |
| 60 | DELETE | /matches/:matchId/subscribe | asyncHandler(async (req, res) => { const { matchId } = matchIdParamSchema.parse(req.params); await notificationsService.unsubscribeFromMatch(req.userId!, matchId); return sendSuccess(res, { matchId }, 'Unsubscribed from  |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["notifications.routes.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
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
 class M7["notifications.service.ts"]
 class M7 {
  +throwDbError()
 }
 class M8["gateway-identity.ts"]
 class M8 {
  +resolveGatewayUserId()
 }
 class M9["logger.ts"]
 class M9 {
 }
 M0 ..> M5 : import L2
 M0 ..> M4 : import L3
 M0 ..> M6 : import L4
 M0 ..> M7 : import L5
 M2 ..> M1 : import L2
 M6 ..> M3 : import L2
 M6 ..> M8 : import L3
 M7 ..> M2 : import L3
 M7 ..> M3 : import L4
 M7 ..> M9 : import L5
 M9 ..> M1 : import L2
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
 Logic["Inspected orchestration - A017"]:::outlier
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
| A017-01 | TS_SPEC_VIOLATION | LOW | services/core-data-service/src/modules/notifications/notifications.routes.ts:L21 | source type boundary | NON_NULL_ASSERT=5 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A017-01. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | this.db.from('user_device_tokens').upsert({ user_id: userId, fcm_token: fcmToken, platform, app_version: appVersion ?? null, updated_at: new Date().toISOString() }) | WRITE | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/notifications/notifications.service.ts:L46 |
| RELATIONAL_DB | this.db.from('user_device_tokens') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/notifications/notifications.service.ts:L46 |
| RELATIONAL_DB | this.db.from('user_device_tokens') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/notifications/notifications.service.ts:L62 |
| RELATIONAL_DB | this.db.from(SUBSCRIPTIONS_TABLE).upsert({ user_id: userId, match_id: matchId, sport: sport ?? null }) | WRITE | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/notifications/notifications.service.ts:L73 |
| RELATIONAL_DB | this.db.from(SUBSCRIPTIONS_TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/notifications/notifications.service.ts:L73 |
| RELATIONAL_DB | this.db.from(SUBSCRIPTIONS_TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/notifications/notifications.service.ts:L87 |
| RELATIONAL_DB | this.db.from(SUBSCRIPTIONS_TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/notifications/notifications.service.ts:L98 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=11, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/core-data-service/src/modules/notifications/notifications.routes.ts | d1001de3b323a62bf5155b78d07e77445b03d575c553bd0908f0fdce923de8a2 |
| services/core-data-service/src/config/env.config.ts | 61f762294c74d44762da0a89756aa25e94aad83865bd2483c806cd76899a4d99 |
| services/core-data-service/src/config/supabase.config.ts | f3dcc9e4920e8d0b2389d2ba9fd34566fc76fe0a77f54fc1d8d7b4311b3580ca |
| services/core-data-service/src/http/api-error.ts | 0ccb0ff72e69e7f1d59597160f596b441f6f1791797d8286571540b5a4229426 |
| services/core-data-service/src/http/api-response.ts | 90295bd523d049ab34962c86f3b56e6b3f95063ee4acc98c26b021171a6ba74b |
| services/core-data-service/src/http/async-handler.ts | 842b5caab3f1b8f68304f00a29e4f75658c10778b791570a6d61b40cc4fc4023 |
| services/core-data-service/src/middleware/require-user.ts | 2346b0631cd255cbb2b0efea32dd25114cad5c7ae251ebf2be800ce597bff78c |
| services/core-data-service/src/modules/notifications/notifications.service.ts | ace3f36b002bfeba41e7ab4b36b54250b4d54a4feba3adfc88e1e1b8b48d7478 |
| services/core-data-service/src/utils/gateway-identity.ts | 95f2e4937a55f1036dd005fb40a6774a12bd9315c2fb04c5b6df7432ac428140 |
| services/core-data-service/src/utils/logger.ts | e43f1e53eb94313e299645dae5f7837365f92abf8ceb28020f9a8c59db7f3c64 |
