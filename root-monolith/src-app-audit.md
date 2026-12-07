# app.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-app"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: app
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/app.ts"
  - "src/config/env.ts"
  - "src/config/logger.ts"
  - "src/config/mail-from.ts"
  - "src/config/swagger.ts"
  - "src/middlewares/error.middleware.ts"
  - "src/middlewares/http-logger.middleware.ts"
  - "src/middlewares/not-found.middleware.ts"
  - "src/middlewares/rate-limit.middleware.ts"
  - "src/middlewares/request-context.middleware.ts"
  - "src/utils/api-error.ts"
unattached_dependencies:
  - "src/app.ts:L16 \u2192 ./routes \u2014 UNKNOWN (file not attached)"
  - "src/app.ts:L17 \u2192 ./modules/webhooks/opta/opta-webhook.routes \u2014 UNKNOWN (file not attached)"
  - "src/middlewares/request-context.middleware.ts:L4 \u2192 ../constants/app \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-app-audit.txt](../evidence/root-monolith--src-app-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/app.ts | 70 | N | L69 \| named-export \| app | 0/0/0/0/0/0 | N |
| src/config/env.ts | 98 | N | L96 \| const \| env; L97 \| const \| corsOrigins | 0/0/0/0/0/0 | N |
| src/config/logger.ts | 29 | N | L18 \| const \| logger; L24 \| const \| morganStream | 0/0/0/0/0/0 | N |
| src/config/mail-from.ts | 21 | N | L14 \| function \| resolveMailFromEmail; L18 \| function \| resolveMailFromName | 0/0/0/0/0/0 | N |
| src/config/swagger.ts | 34 | N | L33 \| const \| swaggerSpec | 0/0/0/0/0/0 | N |
| src/middlewares/error.middleware.ts | 39 | N | L7 \| const \| errorMiddleware | 0/0/0/0/0/0 | N |
| src/middlewares/http-logger.middleware.ts | 13 | N | L5 \| const \| httpLoggerMiddleware | 0/0/0/0/0/0 | N |
| src/middlewares/not-found.middleware.ts | 8 | N | L5 \| const \| notFoundMiddleware | 0/0/0/0/0/0 | N |
| src/middlewares/rate-limit.middleware.ts | 78 | N | L6 \| const \| shouldApplyGlobalRateLimit; L9 \| const \| tokenRefreshLimiter; L23 \| const \| authLimiter; L43 \| const \| passwordResetRateLimitKey; L50 \| const \| passwordResetLimiter; L65 \| const \| resendVerificationLimiter | 0/0/0/0/0/0 | N |
| src/middlewares/request-context.middleware.ts | 19 | N | L6 \| const \| requestContextMiddleware | 0/0/0/0/0/0 | N |
| src/utils/api-error.ts | 33 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 30 | USE | DYNAMIC_OR_MIDDLEWARE | helmet() |
| 31 | USE | DYNAMIC_OR_MIDDLEWARE | cors() |
| 34 | GET | /health | healthHandler |
| 38 | USE | /webhooks/opta | optaWebhookRouter |
| 41 | USE | /opta/webhook | optaPublicWebhookRouter |
| 44 | USE | DYNAMIC_OR_MIDDLEWARE | rateLimit({ windowMs: env.RATE_LIMIT_WINDOW_MS, limit: env.RATE_LIMIT_MAX, skip: (req) => !shouldApplyGlobalRateLimit(req.path), standardHeaders: true, legacyHeaders: false }) |
| 54 | USE | DYNAMIC_OR_MIDDLEWARE | express.json({ limit: '1mb' }) |
| 55 | USE | DYNAMIC_OR_MIDDLEWARE | express.urlencoded({ extended: true }) |
| 56 | USE | DYNAMIC_OR_MIDDLEWARE | requestContextMiddleware |
| 57 | USE | DYNAMIC_OR_MIDDLEWARE | httpLoggerMiddleware |
| 58 | USE | DYNAMIC_OR_MIDDLEWARE | morgan('combined', { stream: morganStream }) |
| 60 | USE | /docs | swaggerUi.serve; swaggerUi.setup(swaggerSpec) |
| 61 | USE | DYNAMIC_OR_MIDDLEWARE | env.API_PREFIX; apiRouter |
| 63 | USE | /api/v1 | apiRouter |
| 66 | USE | DYNAMIC_OR_MIDDLEWARE | notFoundMiddleware |
| 67 | USE | DYNAMIC_OR_MIDDLEWARE | errorMiddleware |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["app.ts"]
 class M0 {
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
 class M4["swagger.ts"]
 class M4 {
 }
 class M5["error.middleware.ts"]
 class M5 {
  +errorMiddleware()
 }
 class M6["http-logger.middleware.ts"]
 class M6 {
 }
 class M7["not-found.middleware.ts"]
 class M7 {
  +notFoundMiddleware()
 }
 class M8["rate-limit.middleware.ts"]
 class M8 {
  +passwordResetRateLimitKey()
  +shouldApplyGlobalRateLimit()
 }
 class M9["request-context.middleware.ts"]
 class M9 {
  +requestContextMiddleware()
 }
 class M10["api-error.ts"]
 class M10 {
  +statusCodeToErrorCode()
 }
 M0 ..> M1 : import L8
 M0 ..> M2 : import L9
 M0 ..> M4 : import L10
 M0 ..> M5 : import L11
 M0 ..> M6 : import L12
 M0 ..> M7 : import L13
 M0 ..> M8 : import L14
 M0 ..> M9 : import L15
 M1 ..> M3 : import L4
 M2 ..> M1 : import L4
 M4 ..> M1 : import L4
 M5 ..> M2 : import L4
 M5 ..> M10 : import L5
 M6 ..> M2 : import L3
 M7 ..> M10 : import L3
 M8 ..> M1 : import L4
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
 Logic["Inspected orchestration - A069"]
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
| `'1mb'` at src/app.ts:L54 | Serializer expression; upstream mapping UNKNOWN if not literal | `limit` | UNKNOWN (FE file not attached) | N | N |
| `false` at src/middlewares/error.middleware.ts:L15 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `null` at src/middlewares/error.middleware.ts:L16 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `error.issues.map((i) => ˋ${i.path.join('.')}: ${i.message}ˋ).join('; ')` at src/middlewares/error.middleware.ts:L17 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `error.message` at src/middlewares/error.middleware.ts:L26 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `'An unexpected error occurred'` at src/middlewares/error.middleware.ts:L36 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |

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

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=12, D2=5, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| src/app.ts | 48bed1228807e63329e670d170ac6a98f5db3863e0ea0d41f0b3d9ea4ef51d7d |
| src/config/env.ts | c5a23c9f66058d26f4acbbe8c5bbaf6de669fe84b15242c35d8d23c1d5287b35 |
| src/config/logger.ts | bc14591fdbe77874e71ad5e773352ff2b2353725c4c995d5583325f558dcbd8d |
| src/config/mail-from.ts | ed7faf611ee4ff5d49460221c1d3a5548e8389cb5ffd8c007e3f7fbf595f9aa6 |
| src/config/swagger.ts | 56ab8788b7c6a5ca1141cdd56d56769d2d62afd0d9b10207209d730ce2d78df3 |
| src/middlewares/error.middleware.ts | 617447cd24262073b4d3af0e8aaa3a5f0725f426e1172e92c5c573c70ba87481 |
| src/middlewares/http-logger.middleware.ts | 61025912764fcef2c509f1819150c2e8c8ef1cf94153296d7dcdfa97bda9f370 |
| src/middlewares/not-found.middleware.ts | c2a1ba913f399a6b85a97267230188b5f2298a893bafe089beb228363e495488 |
| src/middlewares/rate-limit.middleware.ts | eb42aceed432f9610bfc8a537f58fc86c0e652e8dd8fd9f3a676ad7517a7bbe0 |
| src/middlewares/request-context.middleware.ts | 17d4ddcf0e147f56d9d0c53ef96533c7b8ed24670532fa2101a3865c9df2a81b |
| src/utils/api-error.ts | debd4ceee36ee64d3d5beec890cf1076f6a81237a73f40ac6f830b7ff9e2ac8e |
