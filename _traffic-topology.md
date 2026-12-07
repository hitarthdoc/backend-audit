# Ingress and gateway traffic topology

Block W0 · Source snapshot a629878a plus existing working-tree changes · 30 November 2026

**Static configuration audit.** ACTIVE below means configured reachability, not observed production traffic. Runtime URL values, deployment flags and request volumes are UNKNOWN (file not attached). No environment-file contents were inspected.

## 1. Inventory and source evidence

- Edge: `infra/nginx/nginx.conf.template`, lines 29–239. This non-JS source is read separately because the supplied scanner does not parse Nginx.
- Gateway route policy: `services/api-gateway/src/config/services.config.ts`, especially `createDownstreamServices`, `resolveDownstreamTarget`, `isLegacyMatchSsePath` and `shouldUseGatewayCache`.
- Middleware composition: `services/api-gateway/src/routes/proxy.routes.ts`, `middleware/gateway-cache.middleware.ts`, `middleware/gateway-cache-path.ts`. Source statements are reviewed; JWT verifier internals and per-feature limiter quotas are UNKNOWN (file not attached to this W0 batch).
- Symbolic gateway target values were evaluated from the route factory with symbolic configuration placeholders. No actual environment values or network calls were used.

## 2. Traffic topology

```mermaid
flowchart LR
 subgraph Client_And_External_Triggers
 Client["Application clients"]
 Opta["External sports feed"]
 end
 subgraph Edge_Ingress_Layer
 Edge["Nginx HTTPS entry"]
 Site["Frontend host"]
 end
 subgraph Gateway_Middleware_Layer
 Gateway["Gateway route policy"]
 Auth["JWT and role middleware"]
 Cache["Eligible distributed response cache"]
 end
 subgraph Upstream_Deploy_Units
 Core["Core data service"]
 Schedule["Schedule match service"]
 Realtime["Realtime SSE service"]
 Football["Football service"]
 Search["Search analytics service"]
 AI["Generative content service"]
 Chat["Chat community service"]
 Push["Live push service"]
 ML["Metrics worker"]
 Ingest["Configured ingestion origin - identity UNKNOWN"]
 end
 subgraph Legacy_Fallback_Layer
 Legacy["Legacy origin and fallback"]:::outlier
 end
 Client --> Edge
 Edge --> Site
 Edge --> Gateway
 Gateway --> Auth --> Cache
 Cache --> Core
 Cache --> Schedule
 Cache --> Realtime
 Cache --> Football
 Cache --> Search
 Cache --> AI
 Cache --> Chat
 Cache --> Push
 Cache --> ML
 Cache ==> Legacy
 Opta --> Edge
 Edge --> Ingest
 Edge --> Football
classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

Diagram nodes: 18. Legacy node maps to W0-01 below. SSE is configured without response buffering in its dedicated locations.

## 3. Route ownership matrix

| Route prefix / exact path | Methods | Edge rule | Gateway rule | Target | Auth policy | Source status |
|---|---|---|---|---|---|---|
| `/` on frontend hostname | ALL | Frontend host location | None | FRONTEND_SERVICE_URL | Not established here | ACTIVE |
| `/opta/webhook`, `/webhooks/opta` | ALL; edge verb handling applies | Exact direct proxy | Bypasses gateway | OPTA_INGESTION_BASE_URL `/api/webhook/opta` | IP allowlist include and deny rules | BYPASS_DIRECT |
| `/api/v1/football/f24-push` | POST exception; edge verb handling applies | Exact football proxy | POST JWT exemption also exists in gateway | FOOTBALL_SERVICE_URL | Edge IP allowlist; verify origin cannot be reached around edge | BYPASS_DIRECT |
| `/api/teams` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | GET/HEAD allowlist and True | `env.LEGACY_BACKEND_BASE_URL or env.CORE_DATA_SERVICE_URL` | JWT required | FALLBACK_LEGACY |
| `/api/v1/admin` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.LEGACY_BACKEND_BASE_URL` | JWT required; roles admin | FALLBACK_LEGACY |
| `/api/v1/auth` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.CORE_DATA_SERVICE_URL` | Public at gateway; downstream validation applies | ACTIVE |
| `/api/auth` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.CORE_DATA_SERVICE_URL` | Public at gateway; downstream validation applies | ACTIVE |
| `/api/v1/users` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.CORE_DATA_SERVICE_URL` | JWT required | ACTIVE |
| `/api/v1/follows` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.CORE_DATA_SERVICE_URL` | JWT required | ACTIVE |
| `/api/v1/notifications` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.CORE_DATA_SERVICE_URL` | JWT required | ACTIVE |
| `/api/v1/players` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.CORE_DATA_SERVICE_URL` | JWT required | ACTIVE |
| `/api/v1/teams` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.CORE_DATA_SERVICE_URL` | JWT required | ACTIVE |
| `/api/v1/sponsors` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.CORE_DATA_SERVICE_URL` | Public at gateway; downstream validation applies | ACTIVE |
| `/api/v1/tournaments` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.LEGACY_BACKEND_BASE_URL` | JWT required | FALLBACK_LEGACY |
| `/api/v1/seasons` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.LEGACY_BACKEND_BASE_URL` | JWT required | FALLBACK_LEGACY |
| `/api/v1/venues` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.LEGACY_BACKEND_BASE_URL` | JWT required | FALLBACK_LEGACY |
| `/api/v1/cms` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.LEGACY_BACKEND_BASE_URL` | JWT required | FALLBACK_LEGACY |
| `/api/v1/schedule` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | GET/HEAD allowlist and env.USE_OPTIMIZED_SCHEDULE_READS | `env.LEGACY_BACKEND_BASE_URL or env.SCHEDULE_MATCH_SERVICE_URL` | JWT required | FALLBACK_LEGACY |
| `/api/v1/matches` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target; exact live stream override; mock-live legacy | `env.SCHEDULE_MATCH_SERVICE_URL; live SSE → env.REALTIME_SSE_SERVICE_URL` | JWT required | ACTIVE |
| `/api/v1/realtime` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | GET/HEAD allowlist and env.USE_OPTIMIZED_SSE | `env.LEGACY_BACKEND_BASE_URL or env.REALTIME_SSE_SERVICE_URL` | JWT required | FALLBACK_LEGACY |
| `/api/v1/search` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target; write/admin legacy override | `env.SEARCH_ANALYTICS_SERVICE_URL; writes/admin → env.LEGACY_BACKEND_BASE_URL` | JWT required | ACTIVE |
| `/api/v1/ml` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target; write/admin legacy override | `env.ML_METRICS_WORKER_URL; writes/admin → env.LEGACY_BACKEND_BASE_URL` | JWT required | ACTIVE |
| `/api/v1/ai` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.AI_GEN_SERVICE_URL` | JWT required | ACTIVE |
| `/api/ai` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.AI_GEN_SERVICE_URL` | JWT required | ACTIVE |
| `/api/v1/chat` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.CHAT_COMMUNITY_SERVICE_URL` | JWT required | ACTIVE |
| `/api/chat` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.CHAT_COMMUNITY_SERVICE_URL` | JWT required | ACTIVE |
| `/api/v1/live-push` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.LIVE_PUSH_SERVICE_URL` | JWT required | ACTIVE |
| `/api/v1/cricket` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.SCHEDULE_MATCH_SERVICE_URL` | JWT required | ACTIVE |
| `/api/v1/football` | ALL proxy; downstream verbs apply | API default or dedicated SSE location | Fixed configured target | `env.FOOTBALL_SERVICE_URL` | JWT required | ACTIVE |
| `/api` excluding `/api/v1` unmatched paths | ALL | API default | Final compatibility regex | LEGACY_BACKEND_BASE_URL | No generic gateway JWT in this fallback; legacy auth must be checked per endpoint | FALLBACK_LEGACY |

The dedicated match-live, football session and football stream locations tune buffering/timeouts but still target the gateway. They do not prove a direct service bypass.

### 3b. Deploy-unit disposition

| Deploy unit / origin | Configured gateway families | Shadow/fallback | Wave | Priority |
|---|---:|---|---|---|
| `env.AI_GEN_SERVICE_URL` | 2 | Some domain routes coexist with legacy | WAVE_1 | HIGH |
| `env.CHAT_COMMUNITY_SERVICE_URL` | 2 | Some domain routes coexist with legacy | WAVE_1 | HIGH |
| `env.CORE_DATA_SERVICE_URL` | 9 | Some domain routes coexist with legacy | WAVE_1 | HIGH |
| `env.FOOTBALL_SERVICE_URL` | 1 | Some domain routes coexist with legacy | WAVE_1 | HIGH |
| `env.LEGACY_BACKEND_BASE_URL` | 10 | Legacy fallback and transitioned families | WAVE_2 | HIGH |
| `env.LIVE_PUSH_SERVICE_URL` | 1 | Some domain routes coexist with legacy | WAVE_1 | HIGH |
| `env.ML_METRICS_WORKER_URL` | 1 | Some domain routes coexist with legacy | WAVE_1 | HIGH |
| `env.REALTIME_SSE_SERVICE_URL` | 2 | Some domain routes coexist with legacy | WAVE_1 | HIGH |
| `env.SCHEDULE_MATCH_SERVICE_URL` | 3 | Some domain routes coexist with legacy | WAVE_1 | HIGH |
| `env.SEARCH_ANALYTICS_SERVICE_URL` | 1 | Some domain routes coexist with legacy | WAVE_1 | HIGH |
| ingestion-service / ingestion-service-legacy | 0 explicit gateway families | Direct ingestion origin resolves one at runtime; identity UNKNOWN | WAVE_2 | HIGH |
| edge functions | 0 gateway families | Platform invocation UNKNOWN | WAVE_2 | MEDIUM |

## 4. Mechanical outlier registry

| ID | Outlier Code | Severity | File:Line | Symbol | Evidence | Impact |
|---|---|---|---|---|---|---|
| W0-01 | STRANGLER_SHADOW | HIGH | services/api-gateway/src/config/services.config.ts:61–86; services/api-gateway/src/routes/proxy.routes.ts:121–124 | legacyOnly / transitionedReads / compatibility fallback | Read transitions and compatibility fallback preserve legacy ownership alongside extracted services | Removing legacy without route parity validation can break writes or untransitioned reads; coexistence is intentional until migration completes |

## 5. Reconciliation

- [x] All 26 configured gateway route families are listed; direct ingress and fallback rules are distinguished.
- [x] Diagram has 18 nodes, below 40; outlier node Legacy maps to W0-01.
- [x] Symbolic targets appear in ownership disposition; resolved deployment values remain UNKNOWN.
- [x] No raw secret values or environment contents were printed.
- [x] Source configured reachability is distinguished from measured active traffic.
