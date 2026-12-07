# football-leaderboard-format.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "module-services-football-service-src-services-football-leaderboard-format"
unit_type: SHARED_PACKAGE
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: leaderboard
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "services/football-service/src/services/football-leaderboard-format.ts"
unattached_dependencies:
  - "services/football-service/src/services/football-leaderboard-format.ts:L1 \u2192 ../utils/opta-xg \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--module-services-football-service-src-services-football-leaderboard-format-audit.txt](../evidence/football-service--module-services-football-service-src-services-football-leaderboard-format-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/services/football-leaderboard-format.ts | 660 | Y | L3 \| type \| FootballLeaderboardTrend; L5 \| type \| LeaderboardSeasonAttacking; L14 \| type \| FootballLeaderboardLeader; L45 \| type \| FootballLeaderboardCategory; L108 \| const \| FOOTBALL_FEATURED_STAT_LABELS; L227 \| function \| shortFootballPosition; L239 \| function \| formatLeaderboardLastFive; L245 \| function \| leaderboardFormHits; L249 \| function \| leaderboardTrend; L512 \| function \| extractFootballRankings; L522 \| function \| formatFootballLeaderboardCategories; L563 \| function \| foldFootballPersonId; L570 \| function \| applyLeaderboardRecentForm; L595 \| function \| applyLeaderboardSeasonAttacking; L657 \| function \| footballLeaderboardHasRenderableData | 0/0/0/1/0/0 | N |

## 1.2 Pre-flight verification log

- services/football-service/src/services/football-leaderboard-format.ts:L157 SKIP_RANKINGS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["football-leaderboard-format.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +applyLeaderboardSeasonAttacking() FAT_61_LOC
  +statsFor()
  +toLeader()
  +formatFootballLeaderboardCategories()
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
 Module["football-leaderboard-format.ts"]:::outlier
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
| A187-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-leaderboard-format.ts:L1 | football-leaderboard-format.ts | 660 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A187-02 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-leaderboard-format.ts:L234 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A187-01, A187-02. 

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
| services/football-service/src/services/football-leaderboard-format.ts | b7f1d0ec2102d2e5d2cd22646552ce4d9391c67a360758b722697cf4588d8fea |
