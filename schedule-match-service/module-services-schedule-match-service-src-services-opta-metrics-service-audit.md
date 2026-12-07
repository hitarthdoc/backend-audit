# opta-metrics.service.ts — services/schedule-match-service audit

```yaml
deploy_unit: "services/schedule-match-service"
flow_name: "module-services-schedule-match-service-src-services-opta-metrics-service"
unit_type: SHARED_PACKAGE
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: opta-metrics-service
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "services/schedule-match-service/src/services/opta-metrics.service.ts"
unattached_dependencies:
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L1 \u2192 ./cricket-initial-standings \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L2 \u2192 ./cricket-standings-reader \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L3 \u2192 ./cricket-scorecard-leaderboard \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L4 \u2192 ../cache/request-collapse \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L5 \u2192 ../utils/live-opta-scorecard \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L6 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L8 \u2192 ../utils/cricket-standings-scope \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L10 \u2192 ../cache/cache-registry.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L11 \u2192 ../config/env.config \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L12 \u2192 ../dtos/query-filter.dto \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L13 \u2192 ../integrations/sdapi.client \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L14 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L15 \u2192 ../utils/tournament-id \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L20 \u2192 ./leaderboard-format.util.js \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [schedule-match-service--module-services-schedule-match-service-src-services-opta-metrics-service-audit.txt](../evidence/schedule-match-service--module-services-schedule-match-service-src-services-opta-metrics-service-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/schedule-match-service/src/services/opta-metrics.service.ts | 734 | Y | L26 \| named-export \| leaderboardHasRenderableData; L28 \| type \| StandingsItem; L42 \| type \| PerformerItem; L77 \| class \| OptaMetricsService; L733 \| const \| optaMetricsService | 10/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["opta-metrics.service.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +flattenCachedStandings()
  +isStandingsArray()
  +metricsSourceKey()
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
 Module["opta-metrics.service.ts"]:::outlier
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
| OBJECT_STORE | this.s3Standings.get(tournamentId) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/opta-metrics.service.ts:L136 |
| OBJECT_STORE | this.s3Standings.get(tournamentId) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/opta-metrics.service.ts:L207 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A435-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/opta-metrics.service.ts:L1 | opta-metrics.service.ts | 734 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A435-02 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/opta-metrics.service.ts:L216 | source type boundary | EXPLICIT_ANY=10 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A435-01, A435-02. 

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
| services/schedule-match-service/src/services/opta-metrics.service.ts | f99d7cd5238c6e4847cb6c6e2a92441d23536ba175fee863d321dde8106c7f2b |
