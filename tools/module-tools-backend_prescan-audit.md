# backend_prescan.ts — tools audit

```yaml
deploy_unit: "tools"
flow_name: "module-tools-backend_prescan"
unit_type: SHARED_PACKAGE
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: backend_prescan
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "tools/backend_prescan.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [tools--module-tools-backend_prescan-audit.txt](../evidence/tools--module-tools-backend_prescan-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| tools/backend_prescan.ts | 1113 | Y | None | 0/0/0/7/0/0 | N |

## 1.2 Pre-flight verification log

- tools/backend_prescan.ts:L28 IGNORE_DIRS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- tools/backend_prescan.ts:L42 CODE_EXTS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- tools/backend_prescan.ts:L43 TS_EXTS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- tools/backend_prescan.ts:L44 JS_EXTS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- tools/backend_prescan.ts:L49 EXPLICIT_CACHE_CLASSES: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 872 | /\b(app\|router\|server\|fastify)\.(get\|post\|put\|delete\|patch\|use)\|cron\.schedule\|setInterval\|export\s+(async\s+)?function/.test | rawTrimmed | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["backend_prescan.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +analyzeAst() FAT_352_LOC
  +formatFileSection() FAT_182_LOC
  +main() FAT_127_LOC
  +collectFiles() FAT_81_LOC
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
 Module["backend_prescan.ts"]:::outlier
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
| A519-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | tools/backend_prescan.ts:L1 | backend_prescan.ts | 1113 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A519-02 | TS_SPEC_VIOLATION | LOW | tools/backend_prescan.ts:L419 | source type boundary | NON_NULL_ASSERT=7 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A519-03 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | tools/backend_prescan.ts:L1005 | fs.readFileSync | 2 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |

Diagram outlier parity: Module/Logic maps to A519-01, A519-02, A519-03. 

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
| tools/backend_prescan.ts | 17b0da8467064717ea34ee8949ce948b94671bf683d4af698b089ccf53ed57d4 |
