# Cricket leaderboard — detailed source audit

```yaml
deploy_unit: services/schedule-match-service
flow_name: leaderboard
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: leaderboard
fe_screen_link: "LeaderboardScreen"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts"
  - "services/schedule-match-service/src/services/leaderboard-format.util.ts"
  - "services/schedule-match-service/src/cache/request-collapse.ts"
unattached_dependencies:
  - "services/schedule-match-service/src/cache/request-collapse.ts:L1 (STATIC) -> ../config/redis.config (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/cache/request-collapse.ts:L2 (STATIC) -> ../utils/logger (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts:L2 (STATIC) -> ../cache/cache-registry.service (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts:L4 (STATIC) -> ../config/env.config (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts:L5 (STATIC) -> ../dtos/query-filter.dto (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts:L7 (STATIC) -> ../utils/pagination (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts:L8 (STATIC) -> ../services/match-query.service (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts:L9 (STATIC) -> ../utils/app-schedule-visibility (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L1 (STATIC) -> ./cricket-initial-standings (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L2 (STATIC) -> ./cricket-standings-reader (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L3 (STATIC) -> ./cricket-scorecard-leaderboard (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L5 (STATIC) -> ../utils/live-opta-scorecard (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L6 (STATIC) -> ../cache/match-feature.keys (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L8 (STATIC) -> ../utils/cricket-standings-scope (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L10 (STATIC) -> ../cache/cache-registry.service (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L11 (STATIC) -> ../config/env.config (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L12 (STATIC) -> ../dtos/query-filter.dto (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L13 (STATIC) -> ../integrations/sdapi.client (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L14 (STATIC) -> ../utils/logger (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts:L15 (STATIC) -> ../utils/tournament-id (outside scanned batch) \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed: []
```

Snapshot a629878a plus existing working-tree edits. Configured gateway reachability is described in W0; runtime flags and actual client callers were not verified. This batch covers one leaderboard flow in one deploy unit.

## 1.1 Inventory

| File | Raw LOC | Fat file | TS any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|
| services/schedule-match-service/src/controllers/leaderboard.controller.ts | 123 | N | 0/0/0/2/0/0 | N |
| services/schedule-match-service/src/services/opta-metrics.service.ts | 734 | Y | 10/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/leaderboard-format.util.ts | 90 | N | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/cache/request-collapse.ts | 88 | N | 0/0/0/0/0/0 | N |

Exported symbols and exact declaration ranges: see the isolated prescan linked in Source evidence below.

## 1.2 Verification log

- A local request-collapse Map is not the only concurrency control in cricket: the inspected helper also takes a Redis NX lease.
- JSON.parse call presence is not treated as a measured bottleneck; payload size and parsing duration were not measured in this audit.
- In football the retained-refresh map has a 128-key timing-map cap. Local coordination is not described as unbounded shared response storage.

## 2.1 Diagram 1 — module and type boundaries

```mermaid
classDiagram
 class Controller {
  +getLeaderboardOrRankings()
 }
 class Service {
  <<Outlier>>
  +getLeaderboard()
 }
 class Formatter {
  <<Outlier>>
 }
 class ExternalUnknown {
  <<ExternalUnknown>>
 }
 Controller ..> Service : calls
 Service ..> Formatter : category mapping
 Controller ..> ExternalUnknown : imported global collaborators
 Service ..> ExternalUnknown : cache and provider interfaces
```

## 2.2 Diagram 2 — request execution

```mermaid
flowchart TD
 Request["Rankings request"] --> Validate["Controller query validation"]
 Validate -- "Invalid" --> Bad["HTTP 400"]
 Validate -- "Valid" --> Hot["Read distributed screen envelope"]
 Hot -- "Hit" --> Response["HTTP 200 payload"]
 Hot -- "Miss" --> Build["Rebuild leaderboard"]:::outlier
 Build --> Lease["Local singleflight plus Redis NX lease"]:::outlier
 Lease --> Leagues["Active league and selection fallback"]
 Leagues --> Source["Cached performers then provider or scorecard fallback"]:::outlier
 Source ==> Format["Format categories and pagination"]:::outlier
 Format --> Write["Write screen cache with data-dependent TTL"]
 Write --> Response
 Build -- "Any caught exception" --> Bad
classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

## 3.1 Diagram 3a — payload and cache sequence

```mermaid
sequenceDiagram
 participant Client
 participant Controller
 participant Service
 participant Cache
 participant Provider
 participant Formatter
 Client->>Controller: Rankings query
 Controller->>Cache: Screen envelope lookup
 Note over Controller,Cache: Screen cache hit returns before rebuilding
 alt Ready cache hit
 Cache-->>Controller: Existing screen payload
 else Cache miss
 Controller->>Service: Resolve selected competition
 Service->>Cache: Performer snapshot lookup
 Service->>Provider: Missing performers or supporting schedule/profile data
 Provider-->>Service: Provider-derived records
 Service->>Formatter: Categories and leaders
 Formatter-->>Service: Version-specific category DTO
 Service->>Cache: Write reusable snapshot
 end
 Service-->>Controller: Leaderboard result
 Controller-->>Client: Screen envelope or validation/service error
```

## 3.2 Diagram 3b — material response fields

| Upstream/Storage Key | Internal Field | Response Key | FE Consumer/Screen Link | Presentation Leak? (Y/N) | Vendor-Coupled? (Y/N) |
|---|---|---|---|---|---|
| query competitionId/tournamentId/compId | normalized selected competition | selectedLeagueId | UNKNOWN (FE file not attached) | N | N |
| active league discovery | league identity/name/priority | leagues[] | UNKNOWN (FE file not attached) | N | Y |
| ranking category records | category mapping | categories[] | UNKNOWN (FE file not attached) | N | Y |
| provider player identity | leader/player record | data[] and categories[].leaders[] | UNKNOWN (FE file not attached) | N | Y |
| page/limit and leader count | pagination calculation | pagination | UNKNOWN (FE file not attached) | N | N |
| query.metric | metric selector | metric | UNKNOWN (FE file not attached) | N | N |
| numeric performer value | display-oriented value string | data[].value | UNKNOWN (FE file not attached) | Y | Y |
| empty discovery or provider data | empty screen arrays | leagues/data/categories | UNKNOWN (FE file not attached) | N | N |
| validation or caught runtime exception | error descriptor | success/error.code/error.message | UNKNOWN (FE file not attached) | N | N |
| constant envelope discriminator | leaderboard tab | success/tab | UNKNOWN (FE file not attached) | N | N |

Rows group related DTO families rather than inventing unseen nested contracts. Specific category keys and provider translations are visible in the attached formatter; full frontend consumption is unverified.

## 4.1 Diagram 4 — cache and data-plane wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Http["Rankings endpoint"]
 end
 subgraph Service_Logic_Layer
 Control["Controller and orchestration"]:::outlier
 Format["Provider/category formatter"]:::outlier
 end
 subgraph Cache_Queue_State_Layer
 Local["Local refresh or in-flight state"]:::outlier
 Redis["Distributed screen and source caches"]
 end
 subgraph Persistent_Storage_External_Layer
 Feed["Provider interface - physical archive behavior UNKNOWN"]
 end
 Http ==> Control
 Control ==> Format
 Control ==> Local
 Control --> Redis
 Control --> Feed
classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

## 4.2 Outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| CR-L1 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/controllers/leaderboard.controller.ts:16–120 | getLeaderboard | Controller includes validation, caching, selection loop and broad HTTP 400 catch | Operational failures can be mislabeled as invalid client requests. |
| CR-L2 | VENDOR_COUPLED_SCHEMA | MEDIUM | services/schedule-match-service/src/services/opta-metrics.service.ts:321–335,372 | getLeaderboard | Provider ranking alternatives and sixesScored/sixeScored/sixes aliases | Provider changes reach application orchestration instead of one typed boundary. |
| CR-L3 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/cache/request-collapse.ts:4,11–20,53–79 | collapseCacheMiss | Local singleflight plus Redis lease; release uses separate GET/DEL | Local Map is expected optimization, but release ownership check has a lease-expiry interleaving race. |
| CR-L4 | UI_PRESENTATION_LEAK | MEDIUM | services/schedule-match-service/src/services/opta-metrics.service.ts:416 | performer record | Numeric metric is transformed into a display value | Keep numeric metric/unit as a stable contract alongside compatibility text. |

Every red node is covered: orchestration → first/FAT row; formatter → presentation/provider row; local state → state/lease row. Type-escape counts are listed in inventory and isolated evidence.

## 4.3 Data-plane contracts

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | generateQueryHash(leaderboard_screen_v7, normalized query DTO) | READ_WRITE | CACHE_SCHEDULE_TTL_SEC with rows; 30s empty final result | N | services/schedule-match-service/src/controllers/leaderboard.controller.ts:26–28,98–103 |
| CACHE | arena:lock:screen-cache-key | READ_WRITE | 5s default lease; 400ms wait and 40ms polling; local fallback after timeout | N | services/schedule-match-service/src/cache/request-collapse.ts:35–43,48–79 |
| CACHE | opta_performers:id and opta_performers_v2:id, wrapped by metricsSourceKey | READ_WRITE | Configured feature TTL; exact runtime value UNKNOWN | Y | services/schedule-match-service/src/services/opta-metrics.service.ts:62,102–123,473–479 |
| EXTERNAL_API | sdapi.fetchTopPerformers(tournamentId) and supporting scorecards | READ | N/A; remote vs saved archive behavior UNKNOWN | Y | services/schedule-match-service/src/services/opta-metrics.service.ts:321,504–522 |

## 4.4 Reuse verdict

REUSE_VERDICT: KEEP_ACTIVE

- Preserve current competition selection and fallback behavior while introducing provider-normalized records.
- Keep compatibility UI fields versioned; do not silently change existing clients.
- Add replica-aware coordination where the measured rebuild path needs it; do not remove bounded local acceleration indiscriminately.
- Separate validation exceptions from service failures and test cache-loss/lease-expiry interleavings.

## 4.5 Reconciliation

- [x] Four diagrams; D1=4; D2=11; D3=6 participants; D4=6. All below 40.
- [x] Outlier-node parity with the registry.
- [x] Relative imports outside this batch are explicitly listed as UNKNOWN.
- [x] No raw secret or environment-file contents included.
- [ ] Runtime enablement, live request traces and frontend field usage not verified.

## Source evidence

[schedule-match-service-leaderboard-detailed.txt](../evidence/schedule-match-service-leaderboard-detailed.txt)

## Frontend caller evidence supplement

Read-only caller check in the mobile football-only workspace at commit 19804f5a:
`lib/feature/leaderboard/UI/leaderboard_screen.dart:30,106` declares LeaderboardScreen and reads the shared repository.
`lib/feature/leaderboard/data/leaderboard_repository.dart:104–145` selects the football rankings path through its response cache when sport is football, or the cricket rankings path otherwise. This proves a shared screen/repository contract split by selected sport, not that both endpoints are called simultaneously. Per-field widget lineage remains unverified.

These caller files are supplementary evidence and are not part of the backend TypeScript prescan. Runtime gateway feature flags remain UNKNOWN.
