# sse.routes.ts — services/realtime-sse-service audit

```yaml
deploy_unit: "services/realtime-sse-service"
flow_name: "routes-sse-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: live-stream
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/realtime-sse-service/src/routes/sse.routes.ts"
  - "services/realtime-sse-service/src/config/env.config.ts"
  - "services/realtime-sse-service/src/config/redis.config.ts"
  - "services/realtime-sse-service/src/sse/connection-manager.ts"
  - "services/realtime-sse-service/src/sse/match-event-identity.ts"
  - "services/realtime-sse-service/src/sse/sse-emitter.ts"
  - "services/realtime-sse-service/src/sse/stream-consumer.ts"
  - "services/realtime-sse-service/src/utils/logger.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [realtime-sse-service--routes-sse-routes-audit.txt](../evidence/realtime-sse-service--routes-sse-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/realtime-sse-service/src/routes/sse.routes.ts | 221 | N | L36 \| function \| connectMatchLiveSse; L220 \| const \| sseRoutes | 0/0/0/0/0/0 | N |
| services/realtime-sse-service/src/config/env.config.ts | 61 | N | L60 \| const \| env | 0/0/0/0/0/0 | N |
| services/realtime-sse-service/src/config/redis.config.ts | 77 | N | L10 \| const \| redisSubscriber; L18 \| const \| redisQueryClient; L43 \| function \| waitForRedisSubscriber | 0/0/0/0/0/0 | N |
| services/realtime-sse-service/src/sse/connection-manager.ts | 203 | N | L13 \| type \| AdmissionResult; L17 \| class \| ConnectionManager; L202 \| const \| connectionManager | 0/0/0/1/0/0 | N |
| services/realtime-sse-service/src/sse/match-event-identity.ts | 8 | N | L2 \| function \| matchEventIdentity | 0/0/0/0/0/0 | N |
| services/realtime-sse-service/src/sse/sse-emitter.ts | 61 | N | L3 \| class \| SseEmitter; L60 \| const \| sseEmitter | 0/0/0/0/0/0 | N |
| services/realtime-sse-service/src/sse/stream-consumer.ts | 219 | N | L28 \| class \| LiveEventFanout; L218 \| const \| streamConsumer | 0/0/0/2/0/0 | N |
| services/realtime-sse-service/src/utils/logger.ts | 17 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/realtime-sse-service/src/sse/stream-consumer.ts:L18 HOME_SSE_EVENT_TYPES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 147 | GET | /health | inline-handler |
| 156 | GET | /health/detail | inline-handler |
| 165 | GET | /sse/matches/:matchId | connectMatchLiveSse |
| 167 | GET | /sse/home | inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["sse.routes.ts"]
 class M0 {
  <<Outlier>>
  +connectMatchLiveSse() FAT_107_LOC
  +resolveUserId()
 }
 class M1["env.config.ts"]
 class M1 {
 }
 class M2["redis.config.ts"]
 class M2 {
  +waitForRedisSubscriber()
 }
 class M3["connection-manager.ts"]
 class M3 {
  <<Outlier>>
  <<Untyped>>
 }
 class M4["match-event-identity.ts"]
 class M4 {
  +matchEventIdentity()
 }
 class M5["sse-emitter.ts"]
 class M5 {
 }
 class M6["stream-consumer.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
  +isHomeRelevantEvent()
 }
 class M7["logger.ts"]
 class M7 {
 }
 M0 ..> M4 : import L1
 M0 ..> M1 : import L3
 M0 ..> M2 : import L4
 M0 ..> M7 : import L5
 M0 ..> M3 : import L6
 M0 ..> M5 : import L7
 M0 ..> M6 : import L8
 M2 ..> M1 : import L2
 M2 ..> M7 : import L3
 M3 ..> M1 : import L2
 M3 ..> M7 : import L3
 M3 ..> M5 : import L4
 M6 ..> M4 : import L1
 M6 ..> M1 : import L2
 M6 ..> M2 : import L3
 M6 ..> M7 : import L4
 M6 ..> M3 : import L5
 M7 ..> M1 : import L2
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
 Logic["Inspected orchestration - A056"]:::outlier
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
| `false` at services/realtime-sse-service/src/routes/sse.routes.ts:L41 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code: identity.code, message: identity.message }` at services/realtime-sse-service/src/routes/sse.routes.ts:L42 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: admission.code, message: admission.reason }` at services/realtime-sse-service/src/routes/sse.routes.ts:L53 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `'arena-realtime-sse-service'` at services/realtime-sse-service/src/routes/sse.routes.ts:L149 | Serializer expression; upstream mapping UNKNOWN if not literal | `service` | UNKNOWN (FE file not attached) | N | N |
| `'ok'` at services/realtime-sse-service/src/routes/sse.routes.ts:L150 | Serializer expression; upstream mapping UNKNOWN if not literal | `status` | UNKNOWN (FE file not attached) | N | N |
| `new Date().toISOString()` at services/realtime-sse-service/src/routes/sse.routes.ts:L151 | Serializer expression; upstream mapping UNKNOWN if not literal | `timestamp` | UNKNOWN (FE file not attached) | N | N |
| `connectionManager.getStats()` at services/realtime-sse-service/src/routes/sse.routes.ts:L161 | Serializer expression; upstream mapping UNKNOWN if not literal | `sse` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["sse.routes.ts"]:::outlier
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
| A056-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/realtime-sse-service/src/routes/sse.routes.ts:L36 | connectMatchLiveSse | 107 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A056-02 | TS_SPEC_VIOLATION | LOW | services/realtime-sse-service/src/sse/connection-manager.ts:L78 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A056-03 | STATEFUL_MEMORY_CACHE | MEDIUM | services/realtime-sse-service/src/sse/connection-manager.ts:L18 | matchConnections, homeConnections, userConnectionCounts | 3 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A056-04 | TS_SPEC_VIOLATION | LOW | services/realtime-sse-service/src/sse/stream-consumer.ts:L182 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A056-05 | STATEFUL_MEMORY_CACHE | MEDIUM | services/realtime-sse-service/src/sse/stream-consumer.ts:L30 | matchChannels, channelMatches, pendingSubscriptions | 3 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |

Diagram outlier parity: Module/Logic maps to A056-01, A056-02, A056-03, A056-04, A056-05. State maps to A056-03, A056-05.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisQueryClient.get(ˋ${env.REDIS_KEY_PREFIX}:opta_match_alias:${matchId}ˋ) | READ | UNKNOWN (file not attached) | Y | services/realtime-sse-service/src/routes/sse.routes.ts:L100 |
| CACHE | redisQueryClient.get(ˋopta_match_alias:${matchId}ˋ) | READ | UNKNOWN (file not attached) | Y | services/realtime-sse-service/src/routes/sse.routes.ts:L101 |
| CACHE | redisQueryClient.get(ˋcricket:replay:provider-id:${matchId}ˋ) | READ | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/routes/sse.routes.ts:L102 |
| RELATIONAL_DB | pool.add(res) | WRITE | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/connection-manager.ts:L79 |
| EXTERNAL_API | this.clientMeta.set(res) | WRITE | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/connection-manager.ts:L80 |
| EXTERNAL_API | this.clientMeta.set(res) | WRITE | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/connection-manager.ts:L103 |
| EXTERNAL_API | this.clientMeta.get(res) | READ | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/connection-manager.ts:L174 |
| EXTERNAL_API | this.clientMeta.get(res) | READ | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/connection-manager.ts:L187 |
| EXTERNAL_API | this.clientMeta.get(res) | READ | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/connection-manager.ts:L192 |
| CACHE | redisSubscriber.subscribe(env.REDIS_PUBSUB_CHANNEL) | READ | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/stream-consumer.ts:L55 |
| CACHE | redisQueryClient.get(ˋ${env.REDIS_KEY_PREFIX}:opta_match_alias:${matchId}ˋ) | READ | UNKNOWN (file not attached) | Y | services/realtime-sse-service/src/sse/stream-consumer.ts:L68 |
| CACHE | redisQueryClient.get(ˋopta_match_alias:${matchId}ˋ) | READ | UNKNOWN (file not attached) | Y | services/realtime-sse-service/src/sse/stream-consumer.ts:L69 |
| CACHE | redisQueryClient.get(ˋcricket:replay:provider-id:${matchId}ˋ) | READ | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/stream-consumer.ts:L70 |
| CACHE | redisSubscriber.subscribe(channel) | READ | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/stream-consumer.ts:L90 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=9, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/realtime-sse-service/src/routes/sse.routes.ts | 79a4cdaf18c47b9e0fbec3dd4e2e71f25ce25ddb979c773d23b9263b355f4afe |
| services/realtime-sse-service/src/config/env.config.ts | 06bec8b0855d9bd6d0f79ff6d24aa86797ff9a3f3490bb17356b684c042d31fa |
| services/realtime-sse-service/src/config/redis.config.ts | f285801fff13589a183b4c6fa2fd65e0fe4463b011bc22d08078087576c0f09d |
| services/realtime-sse-service/src/sse/connection-manager.ts | b6c6ab6ec739b7e63eedd2efb9f235b1838260cc777b027263ecbc22e6d16c85 |
| services/realtime-sse-service/src/sse/match-event-identity.ts | a7bc95762fbc58b32b027b832239e12610247eb74f96f20670d75becc1315fca |
| services/realtime-sse-service/src/sse/sse-emitter.ts | d1adcd8d1cb3754dc4fc84af9fec02a3e6eae08cf2f8aacbb7a1f94d2c47a18f |
| services/realtime-sse-service/src/sse/stream-consumer.ts | 2a3c38077ef7f9a0b1d8f531b902ff3c4e3398523f6046547ed16c237ff55cde |
| services/realtime-sse-service/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
