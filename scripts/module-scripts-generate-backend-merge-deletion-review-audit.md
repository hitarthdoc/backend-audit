# generate-backend-merge-deletion-review.mjs — scripts audit

```yaml
deploy_unit: "scripts"
flow_name: "module-scripts-generate-backend-merge-deletion-review"
unit_type: SHARED_PACKAGE
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: generate-backend-merge-deletion-review
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "scripts/generate-backend-merge-deletion-review.mjs"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [scripts--module-scripts-generate-backend-merge-deletion-review-audit.txt](../evidence/scripts--module-scripts-generate-backend-merge-deletion-review-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| scripts/generate-backend-merge-deletion-review.mjs | 251 | N | L8 \| const \| MERGE_COMMIT; L9 \| const \| OPTIMIZED_PARENT; L10 \| const \| CANONICAL_PARENT; L11 \| const \| ARTIFACT; L177 \| function \| collectDeletionReview; L192 \| function \| buildDeletionReview | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- scripts/generate-backend-merge-deletion-review.mjs:L13 ROOT_TESTS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- scripts/generate-backend-merge-deletion-review.mjs:L20 DB_OPS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- scripts/generate-backend-merge-deletion-review.mjs:L40 DATA_ARTIFACTS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["generate-backend-merge-deletion-review.mjs"]
 class M0 {
  <<Outlier>>
  +describe() FAT_91_LOC
  +buildDeletionReview()
  +dbOpsEvidence()
  +existsAtHead()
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
 Module["generate-backend-merge-deletion-review.mjs"]:::outlier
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
| A126-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | scripts/generate-backend-merge-deletion-review.mjs:L85 | describe | 91 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A126-02 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | scripts/generate-backend-merge-deletion-review.mjs:L47 | execFileSync | 4 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |

Diagram outlier parity: Module/Logic maps to A126-01, A126-02. 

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
| scripts/generate-backend-merge-deletion-review.mjs | a594f36d58cd547f0e7142dd0e8efb2a54b156c6733a3443202633cbb9982f0d |
