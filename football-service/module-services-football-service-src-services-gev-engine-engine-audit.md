# engine.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "module-services-football-service-src-services-gev-engine-engine"
unit_type: SHARED_PACKAGE
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: gev-playback
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "services/football-service/src/services/gev-engine/engine.ts"
unattached_dependencies:
  - "services/football-service/src/services/gev-engine/engine.ts:L10 \u2192 ./vector \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-engine/engine.ts:L11 \u2192 ./kinematics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-engine/engine.ts:L12 \u2192 ./ball \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-engine/engine.ts:L13 \u2192 ./dispatcher \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-engine/engine.ts:L14 \u2192 ./formation \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-engine/engine.ts:L15 \u2192 ./agent \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-engine/engine.ts:L16 \u2192 ./tactics \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-engine/engine.ts:L17 \u2192 ./brain-state \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-engine/engine.ts:L18 \u2192 ./brain \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-engine/engine.ts:L19 \u2192 ./parser \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/gev-engine/engine.ts:L24 \u2192 ./timeline \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--module-services-football-service-src-services-gev-engine-engine-audit.txt](../evidence/football-service--module-services-football-service-src-services-gev-engine-engine-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/services/gev-engine/engine.ts | 769 | Y | L26 \| const \| DEFAULT_FORMATION; L27 \| const \| BALL_SPOT_MAX_SPEED; L29 \| const \| BALL_STAGING_SECS; L30 \| const \| HOLD_STAGING_SECS; L31 \| const \| BALL_SETTLE_STEP; L32 \| const \| BALL_CLAIM_RADIUS; L33 \| const \| PICKUP_HORIZON_SECS; L34 \| const \| EVENT_FEED_CAPACITY; L36 \| const \| TEAM_HOME; L37 \| const \| TEAM_AWAY; L38 \| const \| TEAM_BALL; L40 \| type \| SimulationConfig; L47 \| const \| DEFAULT_CONFIG; L49 \| type \| EventRecord; L78 \| function \| ballSpotExpected; L143 \| class \| SimulationEngine | 0/0/0/1/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["engine.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +initialBlock()
  +desiredLineProgs()
  +minBy()
  +approachProg()
 }
 class ExternalUnknown {
  <<ExternalUnknown>>
 }
 M0 ..> ExternalUnknown : external or unattached contracts
```

Dependency nodes correspond to actual source files. Composition/injection is not inferred from import syntax. Exported methods and source line/LOC ranges are retained verbatim in the isolated prescan.

## 3. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Shared API or edge invocation"]
 end
 subgraph Service_Logic_Layer
 Module["engine.ts"]:::outlier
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

## 4. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| EXTERNAL_API | UNKNOWN (file not attached); no direct store call established | READ | N/A | N | N/A |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A208-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/gev-engine/engine.ts:L1 | engine.ts | 769 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A208-02 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/gev-engine/engine.ts:L230 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A208-03 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/gev-engine/engine.ts:L164 | laneY, eventLookup, agentIdx, pendingSubs, anchorBuffer | 5 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |

Diagram outlier parity: Module/Logic maps to A208-01, A208-02, A208-03. State maps to A208-03.

## 5.1. Reuse and refactoring verdict

REUSE_VERDICT: `N/A`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 6. Reconciliation

- [x] Diagram nodes: D1=2, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/football-service/src/services/gev-engine/engine.ts | 06b551558c7e06d01c5c125d46abf548ce45a015970c336a37e110a77c5d13d7 |
