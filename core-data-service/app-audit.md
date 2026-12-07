# app.ts — services/core-data-service audit

```yaml
deploy_unit: "services/core-data-service"
flow_name: "app"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: app
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/core-data-service/src/app.ts"
  - "services/core-data-service/src/config/env.config.ts"
  - "services/core-data-service/src/http/api-error.ts"
  - "services/core-data-service/src/http/api-response.ts"
  - "services/core-data-service/src/middleware/error-handler.ts"
  - "services/core-data-service/src/middleware/internal-gateway-auth.ts"
  - "services/core-data-service/src/utils/logger.ts"
unattached_dependencies:
  - "services/core-data-service/src/app.ts:L4 \u2192 ./modules/auth/auth.routes \u2014 UNKNOWN (file not attached)"
  - "services/core-data-service/src/app.ts:L5 \u2192 ./modules/catalog/catalog.routes \u2014 UNKNOWN (file not attached)"
  - "services/core-data-service/src/app.ts:L6 \u2192 ./modules/catalog/asset-teams.routes \u2014 UNKNOWN (file not attached)"
  - "services/core-data-service/src/app.ts:L7 \u2192 ./modules/follows/follows.routes \u2014 UNKNOWN (file not attached)"
  - "services/core-data-service/src/app.ts:L8 \u2192 ./modules/notifications/notifications.routes \u2014 UNKNOWN (file not attached)"
  - "services/core-data-service/src/app.ts:L9 \u2192 ./modules/onboarding/users.routes \u2014 UNKNOWN (file not attached)"
  - "services/core-data-service/src/app.ts:L10 \u2192 ./modules/sponsors/sponsors.routes \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [core-data-service--app-audit.txt](../evidence/core-data-service--app-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/core-data-service/src/app.ts | 47 | N | L46 \| named-export \| app | 0/0/0/0/0/0 | N |
| services/core-data-service/src/config/env.config.ts | 67 | N | L65 \| const \| env; L66 \| const \| isProdLikeEnv | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/api-error.ts | 12 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/api-response.ts | 14 | N | L3 \| function \| sendSuccess; L7 \| function \| sendError; L11 \| function \| sendInternalError | 0/0/0/0/0/0 | N |
| services/core-data-service/src/middleware/error-handler.ts | 19 | N | L7 \| const \| errorHandler | 0/0/0/0/0/0 | N |
| services/core-data-service/src/middleware/internal-gateway-auth.ts | 35 | N | L12 \| const \| requireInternalGateway | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/logger.ts | 11 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 16 | USE | DYNAMIC_OR_MIDDLEWARE | inline-handler |
| 24 | GET | /health | inline-handler |
| 32 | USE | DYNAMIC_OR_MIDDLEWARE | requireInternalGateway |
| 34 | USE | /api/v1/auth | authRoutes |
| 35 | USE | /api/auth | authRoutes |
| 36 | USE | /api/v1/users | usersRoutes |
| 37 | USE | /api/v1/follows | followsRoutes |
| 38 | USE | /api/v1/notifications | notificationsRoutes |
| 39 | USE | /api/v1/teams | teamsRoutes |
| 40 | USE | /api/teams | assetTeamsRoutes |
| 41 | USE | /api/v1/players | playersRoutes |
| 42 | USE | /api/v1/sponsors | sponsorsRoutes |
| 44 | USE | DYNAMIC_OR_MIDDLEWARE | errorHandler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["app.ts"]
 class M0 {
 }
 class M1["env.config.ts"]
 class M1 {
 }
 class M2["api-error.ts"]
 class M2 {
 }
 class M3["api-response.ts"]
 class M3 {
  +sendSuccess()
  +sendError()
  +sendInternalError()
 }
 class M4["error-handler.ts"]
 class M4 {
  +errorHandler()
 }
 class M5["internal-gateway-auth.ts"]
 class M5 {
  +requireInternalGateway()
  +safeEqual()
 }
 class M6["logger.ts"]
 class M6 {
 }
 M0 ..> M5 : import L2
 M0 ..> M4 : import L3
 M4 ..> M2 : import L3
 M4 ..> M3 : import L4
 M4 ..> M6 : import L5
 M5 ..> M1 : import L3
 M6 ..> M1 : import L2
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
 Logic["Inspected orchestration - A012"]
 Reply["Response or background completion"]
 External["Unattached dependency behavior UNKNOWN"]
 Entry --> Guard
 Guard --> Logic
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
| `'1mb'` at services/core-data-service/src/app.ts:L21 | Serializer expression; upstream mapping UNKNOWN if not literal | `limit` | UNKNOWN (FE file not attached) | N | N |
| `'arena-core-data-service'` at services/core-data-service/src/app.ts:L26 | Serializer expression; upstream mapping UNKNOWN if not literal | `service` | UNKNOWN (FE file not attached) | N | N |
| `'ok'` at services/core-data-service/src/app.ts:L27 | Serializer expression; upstream mapping UNKNOWN if not literal | `status` | UNKNOWN (FE file not attached) | N | N |
| `new Date().toISOString()` at services/core-data-service/src/app.ts:L28 | Serializer expression; upstream mapping UNKNOWN if not literal | `timestamp` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/core-data-service/src/http/api-response.ts:L8 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code, message }` at services/core-data-service/src/http/api-response.ts:L8 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/core-data-service/src/middleware/internal-gateway-auth.ts:L20 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'GATEWAY_AUTH_MISCONFIGURED', message: 'Internal gateway token not configured' }` at services/core-data-service/src/middleware/internal-gateway-auth.ts:L21 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'UNAUTHORIZED', message: 'Missing or invalid internal gateway token' }` at services/core-data-service/src/middleware/internal-gateway-auth.ts:L29 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["app.ts"]
 end
 subgraph Cache_Queue_State_Layer
 State["Process state or distributed cache - source registry"]
 end
 subgraph Persistent_Storage_External_Layer
 Persist["Inspected call targets - unresolved internals UNKNOWN"]
 end
 Trigger --> Module
 Module --> State
 Module --> Persist
classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

## 4.2. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| None | N/A | N/A | N/A | N/A | No verified structural outlier in this scope | Runtime behavior not certified |

Diagram outlier parity: No outlier nodes. 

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

- [x] Diagram nodes: D1=8, D2=5, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/core-data-service/src/app.ts | a2231547752e509a86cebbe526ebce981024b318ba10c906b7392d4f5e78cf4f |
| services/core-data-service/src/config/env.config.ts | 61f762294c74d44762da0a89756aa25e94aad83865bd2483c806cd76899a4d99 |
| services/core-data-service/src/http/api-error.ts | 0ccb0ff72e69e7f1d59597160f596b441f6f1791797d8286571540b5a4229426 |
| services/core-data-service/src/http/api-response.ts | 90295bd523d049ab34962c86f3b56e6b3f95063ee4acc98c26b021171a6ba74b |
| services/core-data-service/src/middleware/error-handler.ts | bee88b3d1e12a9f1dae411f3a21313e92ed7abc971f95492b09882b9623438d0 |
| services/core-data-service/src/middleware/internal-gateway-auth.ts | 9686bf861a0dbe0e53d0b4a684bcf7620919785b6bc13d1c74d044d1126d53e6 |
| services/core-data-service/src/utils/logger.ts | e43f1e53eb94313e299645dae5f7837365f92abf8ceb28020f9a8c59db7f3c64 |
