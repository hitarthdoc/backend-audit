# validate-canonical-feed-canaries.ts — services/ingestion-service audit

```yaml
deploy_unit: "services/ingestion-service"
flow_name: "module-services-ingestion-service-scripts-validate-canonical-feed-canaries"
unit_type: SHARED_PACKAGE
wave: WAVE_2_DORMANT_INGESTION
domain_tag: validate-canonical-feed-canaries
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "services/ingestion-service/scripts/validate-canonical-feed-canaries.ts"
unattached_dependencies:
  - "services/ingestion-service/scripts/validate-canonical-feed-canaries.ts:L4 \u2192 ../src/services/ingestion/canonical-feed-canary.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/scripts/validate-canonical-feed-canaries.ts:L25 \u2192 ../src/services/opta/opta-ingestion.service.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/scripts/validate-canonical-feed-canaries.ts:L26 \u2192 ../src/services/opta/parsers/c5-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/scripts/validate-canonical-feed-canaries.ts:L27 \u2192 ../src/services/opta/parsers/c30-feed-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/scripts/validate-canonical-feed-canaries.ts:L28 \u2192 ../src/services/opta/parsers/c40-squads-parser.js \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [ingestion-service--module-services-ingestion-service-scripts-validate-canonical-feed-canaries-audit.txt](../evidence/ingestion-service--module-services-ingestion-service-scripts-validate-canonical-feed-canaries-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/ingestion-service/scripts/validate-canonical-feed-canaries.ts | 813 | Y | None | 0/0/0/4/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["validate-canonical-feed-canaries.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +statSnapshot() FAT_170_LOC
  +squadSnapshot() FAT_158_LOC
  +main() FAT_145_LOC
  +parseArgs()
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
 Module["validate-canonical-feed-canaries.ts"]:::outlier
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
| A287-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/scripts/validate-canonical-feed-canaries.ts:L1 | validate-canonical-feed-canaries.ts | 813 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A287-02 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/scripts/validate-canonical-feed-canaries.ts:L111 | source type boundary | NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A287-01, A287-02. 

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
| services/ingestion-service/scripts/validate-canonical-feed-canaries.ts | 129dc611670eca66f5248f27dfb257134963a742dbb00c9bc0d405a11e85271f |
