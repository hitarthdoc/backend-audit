# backfill-from-tm4.ts — services/ingestion-service audit

```yaml
deploy_unit: "services/ingestion-service"
flow_name: "module-services-ingestion-service-scripts-backfill-from-tm4"
unit_type: SHARED_PACKAGE
wave: WAVE_2_DORMANT_INGESTION
domain_tag: backfill-from-tm4
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "services/ingestion-service/scripts/backfill-from-tm4.ts"
unattached_dependencies:
  - "services/ingestion-service/scripts/backfill-from-tm4.ts:L1 \u2192 ../src/config/env.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/scripts/backfill-from-tm4.ts:L2 \u2192 ../src/services/statsperform/sdapi-client.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/scripts/backfill-from-tm4.ts:L3 \u2192 ../src/services/opta/parsers/tm4-seasonstats-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/scripts/backfill-from-tm4.ts:L4 \u2192 ../src/services/statsperform/sdapi-sync.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/scripts/backfill-from-tm4.ts:L5 \u2192 ../src/services/statsperform/sdapi-metrics.js \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [ingestion-service--module-services-ingestion-service-scripts-backfill-from-tm4-audit.txt](../evidence/ingestion-service--module-services-ingestion-service-scripts-backfill-from-tm4-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/ingestion-service/scripts/backfill-from-tm4.ts | 211 | N | None | 4/0/0/1/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["backfill-from-tm4.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +main() FAT_129_LOC
  +toSdapiMetricPlayerRow()
  +requireSdapiCredentials()
  +parseNumber()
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
 Module["backfill-from-tm4.ts"]:::outlier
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
| EXTERNAL_API | UNKNOWN (file not attached); no direct store call established | READ | N/A | N | N/A |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A283-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/scripts/backfill-from-tm4.ts:L77 | main | 129 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A283-02 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/scripts/backfill-from-tm4.ts:L18 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A283-03 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | services/ingestion-service/scripts/backfill-from-tm4.ts:L13 | fs.readFileSync | 2 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |

Diagram outlier parity: Module/Logic maps to A283-01, A283-02, A283-03. 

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
| services/ingestion-service/scripts/backfill-from-tm4.ts | 2bcac7fe4f5b4d9487fb4fcba14ed8505907b27c619aa09cd9a6f99a57a07b62 |
