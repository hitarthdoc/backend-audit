# canonical-feed-canary.ts — services/ingestion-service audit

```yaml
deploy_unit: "services/ingestion-service"
flow_name: "module-services-ingestion-service-src-services-ingestion-canonical-feed-canary"
unit_type: SHARED_PACKAGE
wave: WAVE_2_DORMANT_INGESTION
domain_tag: canonical-feed-canary
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "services/ingestion-service/src/services/ingestion/canonical-feed-canary.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [ingestion-service--module-services-ingestion-service-src-services-ingestion-canonical-feed-canary-audit.txt](../evidence/ingestion-service--module-services-ingestion-service-src-services-ingestion-canonical-feed-canary-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/ingestion-service/src/services/ingestion/canonical-feed-canary.ts | 561 | Y | L3 \| const \| STAGING_PROJECT_REF; L4 \| const \| PRODUCTION_PROJECT_REF; L5 \| const \| MAXIMUM_CANARY_PAYLOAD_BYTES; L6 \| const \| MAXIMUM_CANARY_SCOPES; L7 \| const \| MAXIMUM_CANARY_REPORT_ROWS; L8 \| const \| MAXIMUM_CANARY_ISSUE_SAMPLES; L9 \| const \| MAXIMUM_POSTGREST_IN_IDS; L10 \| const \| MAXIMUM_POSTGREST_FILTER_BYTES; L16 \| type \| CanonicalFeedType; L18 \| type \| PlayerStatSourceScope; L26 \| type \| CanonicalFeedSnapshot; L35 \| type \| BoundedIssueReport; L37 \| type \| DoubleReplayComparison; L44 \| type \| CanonicalFeedCanaryEvaluation; L51 \| function \| assertCanonicalFeedCanaryTarget; L107 \| function \| assertCanonicalFeedCanaryRedisTargets; L131 \| function \| assertCanonicalFeedPayloadSize; L142 \| function \| compareDoubleReplaySnapshots; L169 \| function \| chunkProviderIdsForPostgrest; L215 \| function \| buildExactTypedMappingOwnership; L252 \| function \| buildExpectedCanonicalSquadPairs; L275 \| function \| auditCanonicalSquadPairs; L307 \| function \| filterPlayerStatsToSourceScopes; L359 \| function \| auditPlayerStatSourceScope; L446 \| function \| evaluateCanonicalFeedCanary; L480 \| function \| assertCanonicalFeedSnapshotBounds; L509 \| function \| assertPostgrestQueryRowCeiling | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["canonical-feed-canary.ts"]
 class M0 {
  <<Outlier>>
  +auditPlayerStatSourceScope() FAT_86_LOC
  +assertCanonicalFeedCanaryTarget()
  +filterPlayerStatsToSourceScopes()
  +chunkProviderIdsForPostgrest()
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
 Module["canonical-feed-canary.ts"]:::outlier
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
| A329-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/src/services/ingestion/canonical-feed-canary.ts:L1 | canonical-feed-canary.ts | 561 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |

Diagram outlier parity: Module/Logic maps to A329-01. 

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
| services/ingestion-service/src/services/ingestion/canonical-feed-canary.ts | a9f6d6547295ec247ccddc4e4b734d3aa0a6b789866f0c17d9ac44bef90859ee |
