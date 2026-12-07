# app.ts — services/search-analytics-service audit

```yaml
deploy_unit: "services/search-analytics-service"
flow_name: "app"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: app
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/search-analytics-service/src/app.ts"
  - "services/search-analytics-service/src/config/env.config.ts"
  - "services/search-analytics-service/src/http/api-error.ts"
  - "services/search-analytics-service/src/middleware/error-handler.ts"
  - "services/search-analytics-service/src/middleware/internal-gateway-auth.ts"
  - "services/search-analytics-service/src/utils/logger.ts"
unattached_dependencies:
  - "services/search-analytics-service/src/app.ts:L4 \u2192 ./search/search.routes \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [search-analytics-service--app-audit.txt](../evidence/search-analytics-service--app-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/search-analytics-service/src/app.ts | 20 | N | L6 \| const \| app | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/config/env.config.ts | 53 | N | L52 \| const \| env | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/http/api-error.ts | 11 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/middleware/error-handler.ts | 25 | N | L6 \| const \| errorHandler | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/middleware/internal-gateway-auth.ts | 23 | N | L5 \| function \| safeTokenEqual; L11 \| function \| requireInternalGateway | 0/0/0/0/0/0 | N |
| services/search-analytics-service/src/utils/logger.ts | 10 | N | L3 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 9 | USE | DYNAMIC_OR_MIDDLEWARE | express.json({ limit: '32kb' }) |
| 14 | GET | /health | health |
| 15 | GET | /api/v1/search/health | health |
| 17 | USE | DYNAMIC_OR_MIDDLEWARE | requireInternalGateway |
| 18 | USE | /api/v1/search | searchRoutes |
| 19 | USE | DYNAMIC_OR_MIDDLEWARE | errorHandler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["app.ts"]
 class M0 {
  +health()
 }
 class M1["env.config.ts"]
 class M1 {
 }
 class M2["api-error.ts"]
 class M2 {
 }
 class M3["error-handler.ts"]
 class M3 {
  +errorHandler()
 }
 class M4["internal-gateway-auth.ts"]
 class M4 {
  +requireInternalGateway()
  +safeTokenEqual()
 }
 class M5["logger.ts"]
 class M5 {
 }
 M0 ..> M3 : import L2
 M0 ..> M4 : import L3
 M3 ..> M2 : import L3
 M3 ..> M5 : import L4
 M4 ..> M1 : import L3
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
 Logic["Inspected orchestration - A066"]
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
| `'32kb'` at services/search-analytics-service/src/app.ts:L9 | Serializer expression; upstream mapping UNKNOWN if not literal | `limit` | UNKNOWN (FE file not attached) | N | N |
| `'arena-search-analytics-service'` at services/search-analytics-service/src/app.ts:L12 | Serializer expression; upstream mapping UNKNOWN if not literal | `service` | UNKNOWN (FE file not attached) | N | N |
| `'ok'` at services/search-analytics-service/src/app.ts:L12 | Serializer expression; upstream mapping UNKNOWN if not literal | `status` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/search-analytics-service/src/middleware/error-handler.ts:L9 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INVALID_SEARCH_QUERY', message: error.issues[0]?.message \|\| 'Invalid query' }` at services/search-analytics-service/src/middleware/error-handler.ts:L10 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: error.code, message: error.message }` at services/search-analytics-service/src/middleware/error-handler.ts:L16 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INTERNAL_ERROR', message: 'Search temporarily unavailable' }` at services/search-analytics-service/src/middleware/error-handler.ts:L22 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/search-analytics-service/src/middleware/internal-gateway-auth.ts:L17 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'UNAUTHORIZED', message: 'Missing or invalid internal gateway token' }` at services/search-analytics-service/src/middleware/internal-gateway-auth.ts:L18 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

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

- [x] Diagram nodes: D1=7, D2=5, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/search-analytics-service/src/app.ts | fd215a84b8442480f086695522f494c9face8d4d715ad25f347571471d57ee78 |
| services/search-analytics-service/src/config/env.config.ts | 5c98c4bfbc875a9ac16b73421f965b6cdc6b3d79e963a7a5a31dc4bf45f55367 |
| services/search-analytics-service/src/http/api-error.ts | e91ff6e71443cb96399768971b09ad841407f852144ae335bccccdfc8dadc562 |
| services/search-analytics-service/src/middleware/error-handler.ts | cd4395978b8c473476df7b0e02e0067ccbdcf601dd860ee57a9bb810ffd886b1 |
| services/search-analytics-service/src/middleware/internal-gateway-auth.ts | 1fc3d02c0c270ea5416cb7ae844a56da6d83a8b69ffd3b59f297f7cb1781cfe6 |
| services/search-analytics-service/src/utils/logger.ts | 30528478467777b4e150d7f94126a9d561ee6c6cf8de17c5e1f0749ff0b8e237 |
