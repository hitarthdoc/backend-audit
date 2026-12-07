# cricket-win-probability.service.ts — services/schedule-match-service audit

```yaml
deploy_unit: "services/schedule-match-service"
flow_name: "module-services-schedule-match-service-src-services-cricket-win-probability-service"
unit_type: SHARED_PACKAGE
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: cricket-win-probability-service
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "services/schedule-match-service/src/services/cricket-win-probability.service.ts"
unattached_dependencies:
  - "services/schedule-match-service/src/services/cricket-win-probability.service.ts:L2 \u2192 ./google-cricket-win-probability.service \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-win-probability.service.ts:L3 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-win-probability.service.ts:L4 \u2192 ../utils/logger \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-win-probability.service.ts:L5 \u2192 ../utils/cricket-pre-gev \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-win-probability.service.ts:L24 \u2192 ../utils/match-status \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-win-probability.service.ts:L25 \u2192 ../utils/cricket-win-probability-model \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [schedule-match-service--module-services-schedule-match-service-src-services-cricket-win-probability-service-audit.txt](../evidence/schedule-match-service--module-services-schedule-match-service-src-services-cricket-win-probability-service-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/schedule-match-service/src/services/cricket-win-probability.service.ts | 514 | Y | L34 \| const \| WIN_PROB_CACHE_TTL_SECONDS; L35 \| const \| WIN_PROB_LIVE_CACHE_TTL_SECONDS; L36 \| const \| WIN_PROB_FETCH_CONCURRENCY; L38 \| type \| CricketWinSplit; L46 \| function \| isCricketWinProbPrior; L52 \| type \| CricketScheduleWinTarget; L68 \| type \| CricketWinProbReader; L75 \| const \| noopCricketWinProb; L122 \| const \| CRICKET_WINPROB_PRIOR; L252 \| class \| CricketWinProbService; L513 \| const \| cricketWinProbService | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["cricket-win-probability.service.ts"]
 class M0 {
  <<Outlier>>
  +h2hFromCompleted()
  +formFromCompleted()
  +readTournamentSeries()
  +defaultHistoryMeetings()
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
 Module["cricket-win-probability.service.ts"]:::outlier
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
| CACHE | this.cache.get(matchFeatureKeys.scheduleWinProbability(matchIdOf(match))) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-win-probability.service.ts:L334 |
| CACHE | this.cache.set(matchFeatureKeys.scheduleWinProbability(matchId)) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-win-probability.service.ts:L502 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A430-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/cricket-win-probability.service.ts:L1 | cricket-win-probability.service.ts | 514 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |

Diagram outlier parity: Module/Logic maps to A430-01. 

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
| services/schedule-match-service/src/services/cricket-win-probability.service.ts | 3b76425016beeb0b935c1fd32bc0982a93299d6d3d0c5bd68d49307376ac5d4b |
