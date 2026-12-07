# app.ts — services/api-gateway audit

```yaml
deploy_unit: "services/api-gateway"
flow_name: "app"
unit_type: API_ROUTER
wave: WAVE_0_FOUNDATION
domain_tag: app
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/api-gateway/src/app.ts"
  - "services/api-gateway/src/config/env.config.ts"
  - "services/api-gateway/src/config/redis.config.ts"
  - "services/api-gateway/src/middleware/error.middleware.ts"
  - "services/api-gateway/src/middleware/ip-rate-limiter.ts"
  - "services/api-gateway/src/middleware/request-id.middleware.ts"
  - "services/api-gateway/src/middleware/security.middleware.ts"
  - "services/api-gateway/src/utils/api-error.ts"
  - "services/api-gateway/src/utils/client-ip.ts"
  - "services/api-gateway/src/utils/logger.ts"
unattached_dependencies:
  - "services/api-gateway/src/app.ts:L8 \u2192 ./routes/gateway-health.routes \u2014 UNKNOWN (file not attached)"
  - "services/api-gateway/src/app.ts:L9 \u2192 ./routes/proxy.routes \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [api-gateway--app-audit.txt](../evidence/api-gateway--app-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/api-gateway/src/app.ts | 72 | N | L71 \| named-export \| app | 0/0/0/0/0/0 | N |
| services/api-gateway/src/config/env.config.ts | 238 | N | L218 \| function \| parseGatewayEnv; L237 \| const \| env | 0/0/0/0/0/0 | N |
| services/api-gateway/src/config/redis.config.ts | 21 | N | L5 \| const \| redisClient | 0/0/0/0/0/0 | N |
| services/api-gateway/src/middleware/error.middleware.ts | 34 | N | L7 \| const \| errorMiddleware | 0/0/0/0/0/0 | N |
| services/api-gateway/src/middleware/ip-rate-limiter.ts | 110 | N | L8 \| named-export \| getClientIp; L52 \| const \| createIpRateLimiterMiddleware; L107 \| const \| ipRateLimiterMiddleware | 0/0/0/0/0/0 | N |
| services/api-gateway/src/middleware/request-id.middleware.ts | 13 | N | L4 \| const \| requestIdMiddleware | 0/0/0/0/0/0 | N |
| services/api-gateway/src/middleware/security.middleware.ts | 111 | N | L31 \| const \| inputSanitizerMiddleware; L44 \| const \| setupSecurityMiddleware | 0/0/0/0/0/0 | N |
| services/api-gateway/src/utils/api-error.ts | 13 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| services/api-gateway/src/utils/client-ip.ts | 13 | N | L7 \| const \| getClientIp | 0/0/0/0/0/0 | N |
| services/api-gateway/src/utils/logger.ts | 17 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 19 | USE | DYNAMIC_OR_MIDDLEWARE | requestIdMiddleware |
| 22 | USE | DYNAMIC_OR_MIDDLEWARE | pinoHttp({ logger }) |
| 28 | USE | DYNAMIC_OR_MIDDLEWARE | ipRateLimiterMiddleware |
| 33 | USE | DYNAMIC_OR_MIDDLEWARE | inline-handler |
| 57 | USE | / | healthRoutes |
| 61 | USE | / | proxyRoutes |
| 64 | USE | DYNAMIC_OR_MIDDLEWARE | inline-handler |
| 69 | USE | DYNAMIC_OR_MIDDLEWARE | errorMiddleware |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["app.ts"]
 class M0 {
 }
 class M1["env.config.ts"]
 class M1 {
  <<Outlier>>
  +createEnvSchema() FAT_87_LOC
  +isPublicExternalHostname()
  +isPublicIpv4()
  +ipv6Groups()
 }
 class M2["redis.config.ts"]
 class M2 {
 }
 class M3["error.middleware.ts"]
 class M3 {
  +errorMiddleware()
 }
 class M4["ip-rate-limiter.ts"]
 class M4 {
  +createIpRateLimiterMiddleware()
 }
 class M5["request-id.middleware.ts"]
 class M5 {
  +requestIdMiddleware()
 }
 class M6["security.middleware.ts"]
 class M6 {
  <<Outlier>>
  +setupSecurityMiddleware() FAT_67_LOC
  +sanitizePayload()
  +inputSanitizerMiddleware()
  +sanitizeString()
 }
 class M7["api-error.ts"]
 class M7 {
 }
 class M8["client-ip.ts"]
 class M8 {
  +getClientIp()
 }
 class M9["logger.ts"]
 class M9 {
 }
 M0 ..> M1 : import L3
 M0 ..> M3 : import L4
 M0 ..> M4 : import L5
 M0 ..> M5 : import L6
 M0 ..> M6 : import L7
 M0 ..> M7 : import L10
 M0 ..> M9 : import L11
 M2 ..> M9 : import L2
 M2 ..> M1 : import L3
 M3 ..> M1 : import L2
 M3 ..> M7 : import L3
 M4 ..> M1 : import L3
 M4 ..> M2 : import L4
 M4 ..> M7 : import L5
 M4 ..> M8 : import L6
 M6 ..> M1 : import L5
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
 Logic["Inspected orchestration - A005"]:::outlier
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
| `'1mb'` at services/api-gateway/src/app.ts:L50 | Serializer expression; upstream mapping UNKNOWN if not literal | `limit` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/api-gateway/src/middleware/error.middleware.ts:L15 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code: err.errorCode, message: err.message }` at services/api-gateway/src/middleware/error.middleware.ts:L16 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INTERNAL_SERVER_ERROR', // M18: never leak internals to clients in staging/production message: isProdLike ? 'An unexpected internal error occurred' : err.message }` at services/api-gateway/src/middleware/error.middleware.ts:L27 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["app.ts"]:::outlier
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
| A005-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/api-gateway/src/config/env.config.ts:L130 | createEnvSchema | 87 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A005-02 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/api-gateway/src/middleware/security.middleware.ts:L44 | setupSecurityMiddleware | 67 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |

Diagram outlier parity: Module/Logic maps to A005-01, A005-02. 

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

- [x] Diagram nodes: D1=11, D2=5, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/api-gateway/src/app.ts | caef6961a2eda1bf72cb9cff537265d6f8d54c5008be25691794a7de6a3bb916 |
| services/api-gateway/src/config/env.config.ts | efa94a798da8947e9402de988a46852b3c4e8f7d9577e9aa37f655b639fbcf2a |
| services/api-gateway/src/config/redis.config.ts | e2a28f8e9655a273fc45029c6f509b0e21dd23016b55cb64f8b5aebd9c44a1b7 |
| services/api-gateway/src/middleware/error.middleware.ts | f749174885165e9ec1bb9550b5ef358f98774225cf16514e57a3e556e41146e9 |
| services/api-gateway/src/middleware/ip-rate-limiter.ts | e33d9f78727cba87a0f038a7e134c3fcf9307fd9d5723d6368a2407ab9ca742d |
| services/api-gateway/src/middleware/request-id.middleware.ts | e78d95b0796b05535b0db7b9fd5568bfaf0689172e381fa011d30184510092ea |
| services/api-gateway/src/middleware/security.middleware.ts | 55b945da900c44eb2f8c6bc609ac8a09ef7d68c2f5a2a197fd2eca64084e5eca |
| services/api-gateway/src/utils/api-error.ts | a0bd5e561c8bd4563c34df5e1395e75686027db6111ee8ee22dbaa6e9f9a8f00 |
| services/api-gateway/src/utils/client-ip.ts | 66c48fdc60d98e66308f6396745351845d9bfc2f2f83b4c21762e5b1f0b19061 |
| services/api-gateway/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
