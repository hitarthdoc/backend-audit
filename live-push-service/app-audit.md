# app.ts — services/live-push-service audit

```yaml
deploy_unit: "services/live-push-service"
flow_name: "app"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: app
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/live-push-service/src/app.ts"
  - "services/live-push-service/src/config.ts"
  - "services/live-push-service/src/infra.ts"
  - "services/live-push-service/src/repository.ts"
  - "services/live-push-service/src/schemas.ts"
  - "services/live-push-service/src/security.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [live-push-service--app-audit.txt](../evidence/live-push-service--app-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/live-push-service/src/app.ts | 95 | N | L7 \| const \| app | 0/0/0/0/0/0 | N |
| services/live-push-service/src/config.ts | 72 | N | L71 \| const \| env | 0/0/0/0/0/0 | N |
| services/live-push-service/src/infra.ts | 37 | N | L6 \| const \| logger; L27 \| const \| redis; L28 \| const \| redisSubscriber; L29 \| const \| supabase | 0/0/0/0/0/0 | N |
| services/live-push-service/src/repository.ts | 129 | N | L4 \| type \| SubscriptionTarget; L9 \| type \| ActivityTarget; L15 \| const \| repository | 0/0/0/0/0/0 | N |
| services/live-push-service/src/schemas.ts | 70 | N | L6 \| const \| subscriptionSchema; L30 \| const \| activityTokenSchema; L37 \| const \| subscriptionIdSchema; L50 \| const \| liveEventSchema; L65 \| type \| SubscriptionInput; L66 \| type \| ActivityTokenInput; L67 \| type \| LiveEvent; L69 \| const \| parseBody | 0/0/0/0/0/0 | N |
| services/live-push-service/src/security.ts | 33 | N | L5 \| function \| safeTokenEqual; L11 \| function \| requireInternalGateway; L22 \| function \| requireGatewayUser | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 9 | USE | DYNAMIC_OR_MIDDLEWARE | express.json({ limit: '16kb' }) |
| 14 | GET | /health | health |
| 15 | GET | /api/v1/live-push/health | health |
| 17 | USE | DYNAMIC_OR_MIDDLEWARE | requireInternalGateway |
| 18 | USE | /api/v1/live-push | requireGatewayUser |
| 20 | POST | /api/v1/live-push/subscriptions | inline-handler |
| 32 | GET | /api/v1/live-push/subscriptions | inline-handler |
| 41 | DELETE | /api/v1/live-push/subscriptions/:subscriptionId | inline-handler |
| 57 | PATCH | /api/v1/live-push/activity-tokens | inline-handler |
| 69 | USE | DYNAMIC_OR_MIDDLEWARE | inline-handler |
| 76 | USE | DYNAMIC_OR_MIDDLEWARE | inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["app.ts"]
 class M0 {
  +health()
 }
 class M1["config.ts"]
 class M1 {
 }
 class M2["infra.ts"]
 class M2 {
 }
 class M3["repository.ts"]
 class M3 {
  +fail()
 }
 class M4["schemas.ts"]
 class M4 {
  +parseBody()
 }
 class M5["security.ts"]
 class M5 {
  +requireGatewayUser()
  +requireInternalGateway()
  +safeTokenEqual()
 }
 M0 ..> M3 : import L3
 M0 ..> M4 : import L4
 M0 ..> M5 : import L5
 M2 ..> M1 : import L4
 M3 ..> M4 : import L1
 M3 ..> M2 : import L2
 M5 ..> M1 : import L3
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
 Logic["Inspected orchestration - A054"]
 Reply["Response or background completion"]
 External["Unattached dependency behavior UNKNOWN"]
 Entry --> Guard
 Guard --> Logic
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
| `'16kb'` at services/live-push-service/src/app.ts:L9 | Serializer expression; upstream mapping UNKNOWN if not literal | `limit` | UNKNOWN (FE file not attached) | N | N |
| `'arena-live-push-service'` at services/live-push-service/src/app.ts:L12 | Serializer expression; upstream mapping UNKNOWN if not literal | `service` | UNKNOWN (FE file not attached) | N | N |
| `'ok'` at services/live-push-service/src/app.ts:L12 | Serializer expression; upstream mapping UNKNOWN if not literal | `status` | UNKNOWN (FE file not attached) | N | N |
| `true` at services/live-push-service/src/app.ts:L26 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `subscription` at services/live-push-service/src/app.ts:L26 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `subscriptions` at services/live-push-service/src/app.ts:L35 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/live-push-service/src/app.ts:L47 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'NOT_FOUND', message: 'Subscription not found' }` at services/live-push-service/src/app.ts:L48 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ id }` at services/live-push-service/src/app.ts:L51 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `token` at services/live-push-service/src/app.ts:L63 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'NOT_FOUND', message: 'Route not found' }` at services/live-push-service/src/app.ts:L72 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'VALIDATION_ERROR', message: 'Invalid request', details: error.issues }` at services/live-push-service/src/app.ts:L86 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INTERNAL_ERROR', message: 'Request could not be completed' }` at services/live-push-service/src/app.ts:L91 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/live-push-service/src/security.ts:L15 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'UNAUTHORIZED', message: 'Missing or invalid internal gateway token' }` at services/live-push-service/src/security.ts:L16 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'USER_IDENTITY_REQUIRED', message: 'Verified user identity is required' }` at services/live-push-service/src/security.ts:L27 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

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
| RELATIONAL_DB | supabase .from('live_match_subscriptions').upsert({ user_id: userId, match_id: input.matchId, platform: input.platform, device_id: input.deviceId, fcm_token: input.fcmToken ?? null, enabled: true, updated_at: new Date().toISOString() }) | WRITE | UNKNOWN (file not attached) | N | services/live-push-service/src/repository.ts:L17 |
| RELATIONAL_DB | supabase.from('live_match_subscriptions') | READ | UNKNOWN (file not attached) | N | services/live-push-service/src/repository.ts:L17 |
| RELATIONAL_DB | supabase.from('live_match_subscriptions') | READ | UNKNOWN (file not attached) | N | services/live-push-service/src/repository.ts:L38 |
| RELATIONAL_DB | supabase.from('live_match_subscriptions') | READ | UNKNOWN (file not attached) | N | services/live-push-service/src/repository.ts:L49 |
| RELATIONAL_DB | supabase.from('live_activity_tokens') | READ | UNKNOWN (file not attached) | N | services/live-push-service/src/repository.ts:L61 |
| RELATIONAL_DB | supabase .from('live_activity_tokens').upsert({ user_id: userId, match_id: input.matchId, activity_id: input.activityId, push_token: input.pushToken, updated_at: new Date().toISOString() }) | WRITE | UNKNOWN (file not attached) | N | services/live-push-service/src/repository.ts:L69 |
| RELATIONAL_DB | supabase.from('live_activity_tokens') | READ | UNKNOWN (file not attached) | N | services/live-push-service/src/repository.ts:L69 |
| RELATIONAL_DB | supabase.from('live_match_subscriptions') | READ | UNKNOWN (file not attached) | N | services/live-push-service/src/repository.ts:L89 |
| RELATIONAL_DB | supabase.from('live_activity_tokens') | READ | UNKNOWN (file not attached) | N | services/live-push-service/src/repository.ts:L94 |
| RELATIONAL_DB | supabase.from('live_match_subscriptions') | READ | UNKNOWN (file not attached) | N | services/live-push-service/src/repository.ts:L108 |
| RELATIONAL_DB | supabase.from('live_activity_tokens') | READ | UNKNOWN (file not attached) | N | services/live-push-service/src/repository.ts:L113 |
| RELATIONAL_DB | supabase.from('live_match_subscriptions') | READ | UNKNOWN (file not attached) | N | services/live-push-service/src/repository.ts:L119 |
| RELATIONAL_DB | supabase.from('live_activity_tokens') | READ | UNKNOWN (file not attached) | N | services/live-push-service/src/repository.ts:L123 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=7, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/live-push-service/src/app.ts | 40aaa1d15f135e159daf6bb93021b591491cda67b0261d8a2559cc3d62baefab |
| services/live-push-service/src/config.ts | a241b34cda52cbe256a9a9db3f2e0f04029175ef4af0e53ca8cb649d2b67e224 |
| services/live-push-service/src/infra.ts | a62086a1388993f2d648b5f48e37a0c6c54104be8b040097d85bdd9f17dd80db |
| services/live-push-service/src/repository.ts | 72b445b9f008ae26687e4966c8c3ef29c2171b30190011a381195f2e3fde141c |
| services/live-push-service/src/schemas.ts | 244aa353142d5c58bc68d6df7396aa677611f2539d02fdfc22b0aaa8348b0290 |
| services/live-push-service/src/security.ts | a1b4a37659897c912c4415982ee6d33d8f8315ff7a9dc6a1286063cc7f352bc7 |
