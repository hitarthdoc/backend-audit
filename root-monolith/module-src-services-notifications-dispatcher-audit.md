# dispatcher.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "module-src-services-notifications-dispatcher"
unit_type: SHARED_PACKAGE
wave: WAVE_2_DORMANT_INGESTION
domain_tag: dispatcher
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/services/notifications/dispatcher.ts"
unattached_dependencies:
  - "src/services/notifications/dispatcher.ts:L1 \u2192 ../fcm/firebase-admin \u2014 UNKNOWN (file not attached)"
  - "src/services/notifications/dispatcher.ts:L2 \u2192 ../supabase/client \u2014 UNKNOWN (file not attached)"
  - "src/services/notifications/dispatcher.ts:L3 \u2192 ../../config/logger \u2014 UNKNOWN (file not attached)"
  - "src/services/notifications/dispatcher.ts:L4 \u2192 ../../config/env \u2014 UNKNOWN (file not attached)"
  - "src/services/notifications/dispatcher.ts:L5 \u2192 ./fcm-payload \u2014 UNKNOWN (file not attached)"
  - "src/services/notifications/dispatcher.ts:L6 \u2192 ./types \u2014 UNKNOWN (file not attached)"
  - "src/services/notifications/dispatcher.ts:L7 \u2192 ./audience \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--module-src-services-notifications-dispatcher-audit.txt](../evidence/root-monolith--module-src-services-notifications-dispatcher-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/services/notifications/dispatcher.ts | 121 | N | L15 \| type \| DispatchDeps; L19 \| function \| dispatchNotification | 1/0/0/2/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["dispatcher.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +dispatchNotification() FAT_93_LOC
  +isTokenInvalidError()
  +chunk()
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
 Module["dispatcher.ts"]:::outlier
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

## 4. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | supabaseAdminClient.from('user_device_tokens') | READ | UNKNOWN (file not attached) | N | src/services/notifications/dispatcher.ts:L77 |
| RELATIONAL_DB | supabaseAdminClient.from('notification_log') | READ | UNKNOWN (file not attached) | N | src/services/notifications/dispatcher.ts:L88 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A510-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/services/notifications/dispatcher.ts:L19 | dispatchNotification | 93 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A510-02 | TS_SPEC_VIOLATION | LOW | src/services/notifications/dispatcher.ts:L23 | source type boundary | EXPLICIT_ANY=1; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A510-01, A510-02. 

## 5.1. Reuse and refactoring verdict

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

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
| src/services/notifications/dispatcher.ts | a722f0714a1542de019fd12c5227a2686438d124a35fbf811c6469176f6f86ea |
