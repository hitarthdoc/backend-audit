# proxy.routes.ts — services/api-gateway audit

```yaml
deploy_unit: "services/api-gateway"
flow_name: "routes-proxy-routes"
unit_type: API_ROUTER
wave: WAVE_0_FOUNDATION
domain_tag: proxy-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/api-gateway/src/routes/proxy.routes.ts"
  - "services/api-gateway/src/config/env.config.ts"
  - "services/api-gateway/src/config/redis.config.ts"
  - "services/api-gateway/src/config/services.config.ts"
  - "services/api-gateway/src/middleware/auth.middleware.ts"
  - "services/api-gateway/src/middleware/device-rate-limiter.ts"
  - "services/api-gateway/src/middleware/gateway-cache-path.ts"
  - "services/api-gateway/src/middleware/gateway-cache.middleware.ts"
  - "services/api-gateway/src/middleware/ip-rate-limiter.ts"
  - "services/api-gateway/src/middleware/normalize-query-params.ts"
  - "services/api-gateway/src/middleware/proxy-body.ts"
  - "services/api-gateway/src/middleware/proxy-cors.ts"
  - "services/api-gateway/src/middleware/proxy.middleware.ts"
  - "services/api-gateway/src/utils/api-error.ts"
  - "services/api-gateway/src/utils/client-ip.ts"
  - "services/api-gateway/src/utils/logger.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [api-gateway--routes-proxy-routes-audit.txt](../evidence/api-gateway--routes-proxy-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/api-gateway/src/routes/proxy.routes.ts | 123 | N | L122 \| const \| proxyRoutes | 0/0/0/0/0/0 | N |
| services/api-gateway/src/config/env.config.ts | 238 | N | L218 \| function \| parseGatewayEnv; L237 \| const \| env | 0/0/0/0/0/0 | N |
| services/api-gateway/src/config/redis.config.ts | 21 | N | L5 \| const \| redisClient | 0/0/0/0/0/0 | N |
| services/api-gateway/src/config/services.config.ts | 246 | N | L3 \| type \| MicroserviceRouteConfig; L23 \| function \| routePatternMatches; L32 \| function \| isLegacyMatchSsePath; L39 \| function \| resolveDownstreamTarget; L59 \| function \| shouldUseGatewayCache; L63 \| function \| createDownstreamServices; L245 \| const \| downstreamServices | 0/0/0/0/0/0 | N |
| services/api-gateway/src/middleware/auth.middleware.ts | 151 | N | L11 \| const \| blacklistKeyForToken; L14 \| type \| AuthenticatedUser; L84 \| const \| authMiddleware; L137 \| const \| requireRole | 0/0/0/0/0/0 | N |
| services/api-gateway/src/middleware/device-rate-limiter.ts | 173 | N | L57 \| const \| getDeviceFingerprint; L91 \| const \| deviceSignupLimiterMiddleware; L104 \| const \| authAbuseLimiterMiddleware; L123 \| const \| chatTokenLimiterMiddleware; L136 \| const \| chatChannelsLimiterMiddleware; L149 \| const \| searchLimiterMiddleware; L162 \| const \| livePushLimiterMiddleware | 0/0/0/0/0/0 | N |
| services/api-gateway/src/middleware/gateway-cache-path.ts | 29 | N | L3 \| function \| gatewayRequestPath; L14 \| function \| shouldSkipGatewayCacheForPath; L26 \| function \| isCricketScheduleHomePath | 0/0/0/0/0/0 | N |
| services/api-gateway/src/middleware/gateway-cache.middleware.ts | 228 | N | L117 \| function \| gatewayRedisCacheMiddleware | 0/0/0/6/0/0 | N |
| services/api-gateway/src/middleware/ip-rate-limiter.ts | 110 | N | L8 \| named-export \| getClientIp; L52 \| const \| createIpRateLimiterMiddleware; L107 \| const \| ipRateLimiterMiddleware | 0/0/0/0/0/0 | N |
| services/api-gateway/src/middleware/normalize-query-params.ts | 69 | N | L6 \| function \| normalizeQueryParams | 0/0/0/0/0/0 | N |
| services/api-gateway/src/middleware/proxy-body.ts | 26 | N | L12 \| function \| decorateProxyRequestBody | 0/0/0/0/0/0 | N |
| services/api-gateway/src/middleware/proxy-cors.ts | 42 | N | L11 \| function \| decorateProxyResponseHeaders | 0/0/0/0/0/0 | N |
| services/api-gateway/src/middleware/proxy.middleware.ts | 211 | N | L91 \| const \| createReverseProxy; L199 \| function \| isSseRequest | 0/0/0/0/0/0 | N |
| services/api-gateway/src/utils/api-error.ts | 13 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| services/api-gateway/src/utils/client-ip.ts | 13 | N | L7 \| const \| getClientIp | 0/0/0/0/0/0 | N |
| services/api-gateway/src/utils/logger.ts | 17 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/api-gateway/src/middleware/proxy.middleware.ts:L10 HOP_BY_HOP: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 27 | USE | /api/v1/auth/signup | deviceSignupLimiterMiddleware |
| 28 | USE | /api/v1/auth/register | deviceSignupLimiterMiddleware |
| 29 | USE | /api/v1/auth/reset-password | deviceSignupLimiterMiddleware |
| 31 | USE | /api/v1/auth/login | authAbuseLimiterMiddleware |
| 32 | USE | /api/v1/auth/refresh | authAbuseLimiterMiddleware |
| 33 | USE | /api/v1/auth/resend-verification | authAbuseLimiterMiddleware |
| 34 | USE | /api/v1/auth/verify-email | authAbuseLimiterMiddleware |
| 35 | USE | /api/v1/auth/verify-recovery-code | authAbuseLimiterMiddleware |
| 36 | USE | /api/v1/auth/forgot-password | authAbuseLimiterMiddleware |
| 38 | USE | /api/auth/signup | deviceSignupLimiterMiddleware |
| 39 | USE | /api/auth/register | deviceSignupLimiterMiddleware |
| 40 | USE | /api/auth/reset-password | deviceSignupLimiterMiddleware |
| 42 | USE | /api/auth/login | authAbuseLimiterMiddleware |
| 43 | USE | /api/auth/refresh | authAbuseLimiterMiddleware |
| 44 | USE | /api/auth/resend-verification | authAbuseLimiterMiddleware |
| 45 | USE | /api/auth/verify-email | authAbuseLimiterMiddleware |
| 46 | USE | /api/auth/verify-recovery-code | authAbuseLimiterMiddleware |
| 47 | USE | /api/auth/forgot-password | authAbuseLimiterMiddleware |
| 51 | PUT | /api/v1/matches/:matchId/pitch-report | authMiddleware; requireRole(['admin']) |
| 114 | USE | DYNAMIC_OR_MIDDLEWARE | svc.prefix; ...middlewareStack |
| 120 | USE | DYNAMIC_OR_MIDDLEWARE | legacyCompatibilityPath; createReverseProxy(env.LEGACY_BACKEND_BASE_URL) |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["proxy.routes.ts"]
 class M0 {
  <<Outlier>>
  +chatRateLimitMiddleware()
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
 class M3["services.config.ts"]
 class M3 {
  <<Outlier>>
  +createDownstreamServices() FAT_181_LOC
  +resolveDownstreamTarget()
  +routePatternMatches()
  +isLegacyMatchSsePath()
 }
 class M4["auth.middleware.ts"]
 class M4 {
  +authMiddleware()
  +requireRole()
  +verifySupabaseToken()
  +isTokenBlacklisted()
 }
 class M5["device-rate-limiter.ts"]
 class M5 {
  +consumeOrFail()
  +deviceSignupLimiterMiddleware()
  +authAbuseLimiterMiddleware()
  +chatTokenLimiterMiddleware()
 }
 class M6["gateway-cache-path.ts"]
 class M6 {
  +shouldSkipGatewayCacheForPath()
  +gatewayRequestPath()
  +isCricketScheduleHomePath()
 }
 class M7["gateway-cache.middleware.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
  +gatewayRedisCacheMiddleware() FAT_110_LOC
  +resolveFeatureCacheKey()
  +resolveFootballCacheKey()
  +generateQueryHash()
 }
 class M8["ip-rate-limiter.ts"]
 class M8 {
  +createIpRateLimiterMiddleware()
 }
 class M9["normalize-query-params.ts"]
 class M9 {
  <<Outlier>>
  +normalizeQueryParams() FAT_63_LOC
 }
 class M10["proxy-body.ts"]
 class M10 {
  +decorateProxyRequestBody()
  +isPlainObject()
 }
 class M11["proxy-cors.ts"]
 class M11 {
  +decorateProxyResponseHeaders()
 }
 class M12["proxy.middleware.ts"]
 class M12 {
  <<Outlier>>
  +pipeSseToTarget() FAT_73_LOC
  +createReverseProxy()
  +decorateProxyReqOpts()
  +proxyErrorHandler()
 }
 class M13["api-error.ts"]
 class M13 {
 }
 class M14["client-ip.ts"]
 class M14 {
  +getClientIp()
 }
 class M15["logger.ts"]
 class M15 {
 }
 M0 ..> M3 : import L2
 M0 ..> M4 : import L3
 M0 ..> M5 : import L4
 M0 ..> M7 : import L12
 M0 ..> M12 : import L13
 M0 ..> M1 : import L14
 M2 ..> M15 : import L2
 M2 ..> M1 : import L3
 M3 ..> M1 : import L1
 M4 ..> M1 : import L4
 M4 ..> M2 : import L5
 M4 ..> M13 : import L6
 M5 ..> M1 : import L4
 M5 ..> M2 : import L5
 M5 ..> M13 : import L6
 M5 ..> M8 : import L7
 M7 ..> M2 : import L3
 M7 ..> M15 : import L4
 M7 ..> M9 : import L5
 M7 ..> M6 : import L6
 M8 ..> M1 : import L3
 M8 ..> M2 : import L4
 M8 ..> M13 : import L5
 M8 ..> M14 : import L6
 M12 ..> M1 : import L5
 M12 ..> M8 : import L6
 M12 ..> M10 : import L7
 M12 ..> M11 : import L8
 M15 ..> M1 : import L2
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
 Logic["Inspected orchestration - A007"]:::outlier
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
| `false` at services/api-gateway/src/middleware/proxy.middleware.ts:L66 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'SERVICE_UNAVAILABLE', message: 'Target microservice is temporarily unavailable or unreachable.' }` at services/api-gateway/src/middleware/proxy.middleware.ts:L67 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["proxy.routes.ts"]:::outlier
 end
 subgraph Cache_Queue_State_Layer
 State["Process state or distributed cache - source registry"]:::outlier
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
| A007-01 | STATEFUL_MEMORY_CACHE | MEDIUM | services/api-gateway/src/routes/proxy.routes.ts:L17 | configuredProxies | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A007-02 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/api-gateway/src/config/env.config.ts:L130 | createEnvSchema | 87 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A007-03 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/api-gateway/src/config/services.config.ts:L63 | createDownstreamServices | 181 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A007-04 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/api-gateway/src/middleware/gateway-cache.middleware.ts:L117 | gatewayRedisCacheMiddleware | 110 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A007-05 | TS_SPEC_VIOLATION | LOW | services/api-gateway/src/middleware/gateway-cache.middleware.ts:L35 | source type boundary | NON_NULL_ASSERT=6 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A007-06 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/api-gateway/src/middleware/normalize-query-params.ts:L6 | normalizeQueryParams | 63 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A007-07 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/api-gateway/src/middleware/proxy.middleware.ts:L125 | pipeSseToTarget | 73 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |

Diagram outlier parity: Module/Logic maps to A007-01, A007-02, A007-03, A007-04, A007-05, A007-06, A007-07. State maps to A007-01.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.get(blacklistKeyForToken(token)) | READ | UNKNOWN (file not attached) | N | services/api-gateway/src/middleware/auth.middleware.ts:L73 |
| CACHE | redisClient.get(cacheKey) | READ | UNKNOWN (file not attached) | N | services/api-gateway/src/middleware/gateway-cache.middleware.ts:L188 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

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
| services/api-gateway/src/routes/proxy.routes.ts | b0faeaa7657c327ea344cee27d2e0aab02dcb491e90714629a425fb391cca312 |
| services/api-gateway/src/config/env.config.ts | efa94a798da8947e9402de988a46852b3c4e8f7d9577e9aa37f655b639fbcf2a |
| services/api-gateway/src/config/redis.config.ts | e2a28f8e9655a273fc45029c6f509b0e21dd23016b55cb64f8b5aebd9c44a1b7 |
| services/api-gateway/src/config/services.config.ts | f20d9f6dc1af2c5e3765c03dfca3408d62a57d1264a34b746113552f2c170bda |
| services/api-gateway/src/middleware/auth.middleware.ts | 9c086e5941c823afa2064164869ef0519ee3b8c9423e77814fd067b4be220ba8 |
| services/api-gateway/src/middleware/device-rate-limiter.ts | 719977ca1a8599f5aa8475fbd5122daebe3e72ae1d86130642f6ea3e13d03249 |
| services/api-gateway/src/middleware/gateway-cache-path.ts | eb1ddbf7ef690828f82a699e02f0056a6df505755020fe72ee1524d836c36199 |
| services/api-gateway/src/middleware/gateway-cache.middleware.ts | 0b831803544004a1a05688484b1412939c4ee8e81e5f726eff4cec1052dedb83 |
| services/api-gateway/src/middleware/ip-rate-limiter.ts | e33d9f78727cba87a0f038a7e134c3fcf9307fd9d5723d6368a2407ab9ca742d |
| services/api-gateway/src/middleware/normalize-query-params.ts | bc6a512393b1b5df948c790cd58d7840ff55872272b4304948c81d0cd3dec4a6 |
| services/api-gateway/src/middleware/proxy-body.ts | dffa57112289f679eb61d1bfed5fadbb56ca06c9c67e9ac514e0e0be03973f0a |
| services/api-gateway/src/middleware/proxy-cors.ts | 08f185ae23a06dbeacb93dd0440c82421330e6ece0b3ac15b4a3cbc59b0bbd0b |
| services/api-gateway/src/middleware/proxy.middleware.ts | a29d8de70988784c2c7556e40d5fe2f30a36c81e145600a3c90ab459546e23b3 |
| services/api-gateway/src/utils/api-error.ts | a0bd5e561c8bd4563c34df5e1395e75686027db6111ee8ee22dbaa6e9f9a8f00 |
| services/api-gateway/src/utils/client-ip.ts | 66c48fdc60d98e66308f6396745351845d9bfc2f2f83b4c21762e5b1f0b19061 |
| services/api-gateway/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
