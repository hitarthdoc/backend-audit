# Football leaderboard — detailed source audit

```yaml
deploy_unit: services/football-service
flow_name: leaderboard
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: leaderboard
fe_screen_link: "LeaderboardScreen"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/football-service/src/controllers/football-leaderboard.controller.ts"
  - "services/football-service/src/services/football-leaderboard.service.ts"
  - "services/football-service/src/services/football-leaderboard-format.ts"
unattached_dependencies:
  - "services/football-service/src/controllers/football-leaderboard.controller.ts:L1 (STATIC) -> ../services/football-player-names (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/controllers/football-leaderboard.controller.ts:L4 (STATIC) -> ../services/football-standings.service (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/controllers/football-leaderboard.controller.ts:L5 (STATIC) -> ../services/football-home-schedule.service (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/controllers/football-leaderboard.controller.ts:L6 (STATIC) -> ../utils/logger (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard-format.ts:L1 (STATIC) -> ../utils/opta-xg (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L2 (STATIC) -> ./football-metrics.service (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L3 (STATIC) -> ../config/env.config (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L4 (STATIC) -> ../config/redis.config (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L5 (STATIC) -> ../integrations/sdapi.client (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L6 (STATIC) -> ../utils/football-competition-name (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L7 (STATIC) -> ./football-competition-priority (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L11 (STATIC) -> ./football-home-schedule.service (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L27 (STATIC) -> ./football-player-match-aggregation (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L28 (STATIC) -> ./football-season-metrics-format (outside scanned batch) \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/football-leaderboard.service.ts:L29 (STATIC) -> ./match-calendar.service (outside scanned batch) \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed: []
```

Snapshot a629878a plus existing working-tree edits. Configured gateway reachability is described in W0; runtime flags and actual client callers were not verified. This batch covers one leaderboard flow in one deploy unit.

## 1.1 Inventory

| File | Raw LOC | Fat file | TS any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|
| services/football-service/src/controllers/football-leaderboard.controller.ts | 90 | N | 0/0/0/0/0/0 | N |
| services/football-service/src/services/football-leaderboard.service.ts | 673 | Y | 0/0/0/7/0/0 | N |
| services/football-service/src/services/football-leaderboard-format.ts | 660 | Y | 0/0/0/1/0/0 | N |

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
 Build --> Retained["Try retained competition snapshot when eligible"]
 Retained ==>|Hit| Refresh["Return retained and locally coalesce background refresh"]:::outlier
 Refresh --> Response
 Retained -- "Miss" --> Provider["Discover schedule and performer categories"]
 Provider ==> Format["Format category leaders and compatibility UI fields"]:::outlier
 Format --> Write["Write hot and eligible retained snapshots"]
 Write --> Response
 Build -- "Service exception" --> Fail["Controller HTTP 500"]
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
 Controller->>Service: getLeaderboard normalized query
 Service->>Cache: Hot v6 then v5 envelope
 alt Ready cache hit
 Cache-->>Service: Existing screen payload
 else Cache miss
 Service->>Cache: Eligible retained snapshot lookup
 Note over Service,Cache: Retained hit can return while refresh runs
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
| numeric attacking metrics | formatted category slots | stat1..stat5/statLabels | UNKNOWN (FE file not attached) | Y | Y |
| goals/shots ratio | formatted conversion | conversion | UNKNOWN (FE file not attached) | Y | N |
| recent match goals | last-five formatting | lastFive/lastFiveLabel | UNKNOWN (FE file not attached) | Y | N |
| fixed envelope discriminators | success/tab | success/tab | UNKNOWN (FE file not attached) | N | N |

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
| FT-L1 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-leaderboard.service.ts:111–112,178–184,248–264 | retained refresh/enrichment | Local maps coalesce jobs and throttle refresh per process | Other replicas do not share those in-flight promises. Response data is distributed separately. |
| FT-L2 | PAYLOAD_BRANCH | MEDIUM | services/football-service/src/services/football-leaderboard.service.ts:152–198 | getLeaderboard | v6 then v5 cache lookup and conditional retained fallback | Keep compatibility tests and scope validation before retiring fallback. |
| FT-L3 | UI_PRESENTATION_LEAK | MEDIUM | services/football-service/src/services/football-leaderboard-format.ts:488–499,534 | leader/category serializer | stat slots, conversion strings and lastFiveLabel | Backend contract depends on current presentation fields. |
| FT-L4 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/football-leaderboard.service.ts:1 | leaderboard orchestration | Large service combines discovery, source enrichment and persistence | Extract typed source adapters without altering fallback selection. |

Every red node is covered: orchestration → first/FAT row; formatter → presentation/provider row; local state → state/lease row. Type-escape counts are listed in inventory and isolated evidence.

## 4.3 Data-plane contracts

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | sourceCacheKey(football:cache:schedule:leaderboard:v6:date:competition:page:limit); read v5 fallback | READ_WRITE | 900s with form; 15s without form; no EX in S3-only mode | N | services/football-service/src/services/football-leaderboard.service.ts:59,68,152–153,450–460 |
| CACHE | sourceCacheKey(football:retained:leaderboard:v1:id:page:limit) | READ_WRITE | No expiry set in inspected write | N | services/football-service/src/services/football-leaderboard.service.ts:176,195,460 |
| CACHE | sourceCacheKey(football:cache:schedule:leagues:leaderboard:v1:date) | READ_WRITE | 900s; no EX in S3-only mode | N | services/football-service/src/services/football-leaderboard.service.ts:60,72,482–485 |
| EXTERNAL_API | performer reader plus cached match/season stats | READ | N/A; physical source behavior UNKNOWN | Y | services/football-service/src/services/football-leaderboard.service.ts:273–298,351,405 |

## 4.4 Reuse verdict

REUSE_VERDICT: KEEP_ACTIVE

- Preserve current competition selection and fallback behavior while introducing provider-normalized records.
- Keep compatibility UI fields versioned; do not silently change existing clients.
- Add replica-aware coordination where the measured rebuild path needs it; do not remove bounded local acceleration indiscriminately.
- Separate validation exceptions from service failures and test cache-loss/lease-expiry interleavings.

## 4.5 Reconciliation

- [x] Four diagrams; D1=4; D2=12; D3=6 participants; D4=6. All below 40.
- [x] Outlier-node parity with the registry.
- [x] Relative imports outside this batch are explicitly listed as UNKNOWN.
- [x] No raw secret or environment-file contents included.
- [ ] Runtime enablement, live request traces and frontend field usage not verified.

## Source evidence

[football-service-leaderboard-detailed.txt](../evidence/football-service-leaderboard-detailed.txt)

## Frontend caller evidence supplement

Read-only caller check in the mobile football-only workspace at commit 19804f5a:
`lib/feature/leaderboard/UI/leaderboard_screen.dart:30,106` declares LeaderboardScreen and reads the shared repository.
`lib/feature/leaderboard/data/leaderboard_repository.dart:104–145` selects the football rankings path through its response cache when sport is football, or the cricket rankings path otherwise. This proves a shared screen/repository contract split by selected sport, not that both endpoints are called simultaneously. Per-field widget lineage remains unverified.

These caller files are supplementary evidence and are not part of the backend TypeScript prescan. Runtime gateway feature flags remain UNKNOWN.
