# connection-manager.ts — services/realtime-sse-service audit

```yaml
deploy_unit: "services/realtime-sse-service"
flow_name: "sse-connection-manager"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: live-stream
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/realtime-sse-service/src/sse/connection-manager.ts"
  - "services/realtime-sse-service/src/config/env.config.ts"
  - "services/realtime-sse-service/src/sse/sse-emitter.ts"
  - "services/realtime-sse-service/src/utils/logger.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [realtime-sse-service--sse-connection-manager-audit.txt](../evidence/realtime-sse-service--sse-connection-manager-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/realtime-sse-service/src/sse/connection-manager.ts | 203 | N | L13 \| type \| AdmissionResult; L17 \| class \| ConnectionManager; L202 \| const \| connectionManager | 0/0/0/1/0/0 | N |
| services/realtime-sse-service/src/config/env.config.ts | 61 | N | L60 \| const \| env | 0/0/0/0/0/0 | N |
| services/realtime-sse-service/src/sse/sse-emitter.ts | 61 | N | L3 \| class \| SseEmitter; L60 \| const \| sseEmitter | 0/0/0/0/0/0 | N |
| services/realtime-sse-service/src/utils/logger.ts | 17 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 134 | setInterval | () => { for (const [matchId, pool] of this.matchConnections.entries()) { for (const res of [...pool]) { const ok = sseEmitter.sendHeartbeat(res); if (!ok) { this.#noteFailure(res, () => this.unregisterMatchClient(matchId | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["connection-manager.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
 }
 class M1["env.config.ts"]
 class M1 {
 }
 class M2["sse-emitter.ts"]
 class M2 {
 }
 class M3["logger.ts"]
 class M3 {
 }
 M0 ..> M1 : import L2
 M0 ..> M3 : import L3
 M0 ..> M2 : import L4
 M3 ..> M1 : import L2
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
 Logic["Inspected orchestration - A057"]:::outlier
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
| UNKNOWN (file not attached) | Handler forwards a value or uses an uninspected serializer | Complete return schema UNKNOWN | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["connection-manager.ts"]:::outlier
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
| A057-01 | TS_SPEC_VIOLATION | LOW | services/realtime-sse-service/src/sse/connection-manager.ts:L78 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A057-02 | STATEFUL_MEMORY_CACHE | MEDIUM | services/realtime-sse-service/src/sse/connection-manager.ts:L18 | matchConnections, homeConnections, userConnectionCounts | 3 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |

Diagram outlier parity: Module/Logic maps to A057-01, A057-02. State maps to A057-02.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | pool.add(res) | WRITE | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/connection-manager.ts:L79 |
| EXTERNAL_API | this.clientMeta.set(res) | WRITE | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/connection-manager.ts:L80 |
| EXTERNAL_API | this.clientMeta.set(res) | WRITE | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/connection-manager.ts:L103 |
| EXTERNAL_API | this.clientMeta.get(res) | READ | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/connection-manager.ts:L174 |
| EXTERNAL_API | this.clientMeta.get(res) | READ | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/connection-manager.ts:L187 |
| EXTERNAL_API | this.clientMeta.get(res) | READ | UNKNOWN (file not attached) | N | services/realtime-sse-service/src/sse/connection-manager.ts:L192 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=5, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/realtime-sse-service/src/sse/connection-manager.ts | b6c6ab6ec739b7e63eedd2efb9f235b1838260cc777b027263ecbc22e6d16c85 |
| services/realtime-sse-service/src/config/env.config.ts | 06bec8b0855d9bd6d0f79ff6d24aa86797ff9a3f3490bb17356b684c042d31fa |
| services/realtime-sse-service/src/sse/sse-emitter.ts | d1adcd8d1cb3754dc4fc84af9fec02a3e6eae08cf2f8aacbb7a1f94d2c47a18f |
| services/realtime-sse-service/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
