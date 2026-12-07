# sdapi.client.ts — services/ingestion-service audit

```yaml
deploy_unit: "services/ingestion-service"
flow_name: "module-services-ingestion-service-src-services-opta-sdapi-client"
unit_type: SHARED_PACKAGE
wave: WAVE_2_DORMANT_INGESTION
domain_tag: sdapi-client
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "services/ingestion-service/src/services/opta/sdapi.client.ts"
unattached_dependencies:
  - "services/ingestion-service/src/services/opta/sdapi.client.ts:L1 \u2192 ../../config/env.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/sdapi.client.ts:L2 \u2192 ../../config/logger.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/opta/sdapi.client.ts:L3 \u2192 ../cache/redis.client.js \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [ingestion-service--module-services-ingestion-service-src-services-opta-sdapi-client-audit.txt](../evidence/ingestion-service--module-services-ingestion-service-src-services-opta-sdapi-client-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/ingestion-service/src/services/opta/sdapi.client.ts | 572 | Y | L5 \| class \| SdapiClient; L571 \| const \| sdapiClient | 10/0/0/0/0/0 | Y |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["sdapi.client.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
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
 Module["sdapi.client.ts"]:::outlier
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
| CACHE | redis.get(this.tokenCacheKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/sdapi.client.ts:L44 |
| CACHE | redis.set(this.tokenCacheKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/sdapi.client.ts:L79 |
| CACHE | redis.get(cacheKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/sdapi.client.ts:L541 |
| CACHE | redis.set(cacheKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/opta/sdapi.client.ts:L560 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A370-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/src/services/opta/sdapi.client.ts:L1 | sdapi.client.ts | 572 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A370-02 | TS_SPEC_VIOLATION | LOW | services/ingestion-service/src/services/opta/sdapi.client.ts:L95 | source type boundary | EXPLICIT_ANY=10 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A370-03 | SHADOW_JS_TS_TWIN | MEDIUM | services/ingestion-service/src/services/opta/sdapi.client.ts:L1 | sdapi.client | services/ingestion-service/src/services/opta/sdapi.client (.js, .ts) | Verify loader and build output selection before deleting either source. NodeNext .js import syntax can legitimately refer to TypeScript. |

Diagram outlier parity: Module/Logic maps to A370-01, A370-02, A370-03. 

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
| services/ingestion-service/src/services/opta/sdapi.client.ts | fae63de064981775b39d2718dffcea100ac87eda7ebb7ec3c7f8a9f97f7a52ec |
