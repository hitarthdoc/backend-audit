# football-home-players-watch.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "module-services-football-service-src-services-football-home-players-watch"
unit_type: SHARED_PACKAGE
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: football-home-players-watch
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "services/football-service/src/services/football-home-players-watch.ts"
unattached_dependencies:
  - "services/football-service/src/services/football-home-players-watch.ts:L1 \u2192 ./football-driver-last-five \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-players-watch.ts:L2 \u2192 ./football-driver-pairs \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-players-watch.ts:L3 \u2192 ../cache/match-feature.keys \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-players-watch.ts:L4 \u2192 ../utils/pre-match-squad \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-players-watch.ts:L5 \u2192 ./football-player-form \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-players-watch.ts:L9 \u2192 ./football-players-to-watch \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-players-watch.ts:L15 \u2192 ./football-transfer-value \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-home-players-watch.ts:L19 \u2192 ./match-calendar.service \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--module-services-football-service-src-services-football-home-players-watch-audit.txt](../evidence/football-service--module-services-football-service-src-services-football-home-players-watch-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/services/football-home-players-watch.ts | 935 | Y | L21 \| type \| HomeWatchPlayer; L53 \| type \| FootballPlayersWatchReader; L57 \| type \| HomeWatchSeasonStatsReader; L64 \| type \| HomeWatchOptaFeeds; L76 \| const \| HOME_WATCH_UPCOMING_PER_LEAGUE; L77 \| const \| HOME_WATCH_TEAM_TIMEOUT_MS; L78 \| const \| HOME_WATCH_DEFAULT_TEAM_LIMIT; L79 \| const \| HOME_WATCH_FETCH_CONCURRENCY; L81 \| class \| WatchEnrichmentCircuitBreaker; L108 \| const \| watchCircuitBreaker; L218 \| function \| mixHomeWatchPlayers; L226 \| function \| applyPlayersToWatch; L298 \| function \| selectHomeWatchMatches; L360 \| function \| lastCompletedMatchByTeam; L403 \| function \| applyWatchFromLastMatch; L418 \| function \| recentCompletedByTeam; L446 \| function \| applyRecentWatchSelection; L488 \| function \| applyWatchForm; L541 \| function \| fillWatchFromSeasonStats; L623 \| function \| fillWatchFromSquad; L711 \| function \| formMatchIds; L760 \| function \| fillWatchTransferValues; L811 \| function \| fillWatchChancesCreated; L869 \| const \| noopFootballPlayersWatch; L873 \| function \| createFootballPlayersWatchReader | 3/0/0/1/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["football-home-players-watch.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +fillWatchFromSeasonStats() FAT_64_LOC
  +createFootballPlayersWatchReader() FAT_62_LOC
  +fillWatchFromSquad()
  +fillWatchChancesCreated()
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
 Module["football-home-players-watch.ts"]:::outlier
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
| CACHE | cachedByMatchId.get(match.id) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-players-watch.ts:L232 |
| CACHE | cachedByMatchId.set(match.id) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/football-home-players-watch.ts:L894 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A186-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-home-players-watch.ts:L1 | football-home-players-watch.ts | 935 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A186-02 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/football-home-players-watch.ts:L484 | source type boundary | EXPLICIT_ANY=3; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A186-01, A186-02. 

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
| services/football-service/src/services/football-home-players-watch.ts | 3ff9ca3491b714929d12e84b68db833d1acc80d9cc6187368b2b8244947b42c6 |
