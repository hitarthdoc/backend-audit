# official-squad-worker.ts — services/schedule-match-service audit

```yaml
deploy_unit: "services/schedule-match-service"
flow_name: "services-official-squad-worker"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: official-squad-worker
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/schedule-match-service/src/services/official-squad-worker.ts"
  - "services/schedule-match-service/src/config/env.config.ts"
  - "services/schedule-match-service/src/config/redis.config.ts"
  - "services/schedule-match-service/src/services/official-match-squad.ts"
  - "services/schedule-match-service/src/services/official-squad-discovery.ts"
  - "services/schedule-match-service/src/services/official-squad-index.ts"
  - "services/schedule-match-service/src/services/official-squad-optional-object.ts"
  - "services/schedule-match-service/src/services/official-squad-scraper.ts"
  - "services/schedule-match-service/src/services/official-squad-sources.ts"
  - "services/schedule-match-service/src/services/official-squad-store.ts"
  - "services/schedule-match-service/src/utils/logger.ts"
unattached_dependencies:
  - "services/schedule-match-service/src/services/official-squad-sources.ts:L1 \u2192 ../utils/cricket-official-t20-squads.json \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/official-squad-sources.ts:L2 \u2192 ../utils/cricket-official-odi-squads.json \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [schedule-match-service--services-official-squad-worker-audit.txt](../evidence/schedule-match-service--services-official-squad-worker-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/schedule-match-service/src/services/official-squad-worker.ts | 131 | N | L18 \| function \| runOfficialSquadSync; L124 \| function \| startOfficialSquadSync | 12/0/0/4/0/0 | N |
| services/schedule-match-service/src/config/env.config.ts | 85 | N | L84 \| const \| env | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/config/redis.config.ts | 49 | N | L6 \| const \| redisClient; L29 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/official-match-squad.ts | 108 | N | L52 \| function \| officialSeriesId; L60 \| function \| matchingOfficialFixture; L67 \| function \| extractOfficialMatchSquad; L93 \| function \| discoverOfficialMatchSquad | 9/0/0/1/0/0 | N |
| services/schedule-match-service/src/services/official-squad-discovery.ts | 113 | N | L5 \| type \| DiscoveryTarget; L15 \| function \| squadDiscoveryQuery; L18 \| function \| officialArticle; L33 \| function \| validateDiscoveredContext; L57 \| function \| extractDiscoveredSquad; L80 \| function \| discoverSquad; L107 \| function \| mergeSquadDocuments | 5/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/official-squad-index.ts | 43 | N | L5 \| type \| OfficialNewsEntry; L6 \| function \| parseOfficialNewsIndex; L24 \| function \| officialNewsIndex | 2/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/official-squad-optional-object.ts | 12 | N | L4 \| function \| readOptionalSquadObject | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/official-squad-scraper.ts | 83 | N | L2 \| type \| SquadSource; L8 \| type \| SquadDocument; L9 \| const \| normalizeName; L10 \| function \| articleText; L16 \| function \| extractSquad; L41 \| function \| selectScrapedSquad; L55 \| function \| dueCalendarIds; L67 \| function \| assertSquadCoverage | 8/0/0/1/0/0 | N |
| services/schedule-match-service/src/services/official-squad-sources.ts | 40 | N | L5 \| function \| seededOfficialSources; L14 \| const \| officialHosts; L24 \| function \| fetchOfficialPage | 0/0/0/0/0/0 | N |
| services/schedule-match-service/src/services/official-squad-store.ts | 41 | N | L7 \| function \| officialSquadStore; L15 \| function \| readScrapedSquads; L37 \| function \| officialSquadRevision | 1/0/0/2/0/0 | N |
| services/schedule-match-service/src/utils/logger.ts | 17 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/schedule-match-service/src/services/official-squad-sources.ts:L14 officialHosts: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 129 | setInterval(()=>void tick(),15*60_000).unref |  | Invocation/enablement UNKNOWN |
| 129 | setInterval | ()=>void tick() | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["official-squad-worker.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +runOfficialSquadSync() FAT_106_LOC
  +startOfficialSquadSync()
 }
 class M1["env.config.ts"]
 class M1 {
 }
 class M2["redis.config.ts"]
 class M2 {
  +awaitRedisReady()
 }
 class M3["official-match-squad.ts"]
 class M3 {
  <<Outlier>>
  <<Untyped>>
  +extractOfficialMatchSquad()
  +readOfficialJson()
  +discoverOfficialMatchSquad()
  +officialSeriesId()
 }
 class M4["official-squad-discovery.ts"]
 class M4 {
  <<Outlier>>
  <<Untyped>>
  +discoverSquad()
  +validateDiscoveredContext()
  +extractDiscoveredSquad()
  +officialArticle()
 }
 class M5["official-squad-index.ts"]
 class M5 {
  <<Outlier>>
  <<Untyped>>
  +officialNewsIndex()
  +readXml()
  +parseOfficialNewsIndex()
  +list()
 }
 class M6["official-squad-optional-object.ts"]
 class M6 {
  +readOptionalSquadObject()
 }
 class M7["official-squad-scraper.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
  +extractSquad()
  +assertSquadCoverage()
  +selectScrapedSquad()
  +dueCalendarIds()
 }
 class M8["official-squad-sources.ts"]
 class M8 {
  +fetchOfficialPage()
  +seededOfficialSources()
 }
 class M9["official-squad-store.ts"]
 class M9 {
  <<Outlier>>
  <<Untyped>>
  +readScrapedSquads()
  +officialSquadStore()
  +officialSquadRevision()
 }
 class M10["logger.ts"]
 class M10 {
 }
 M0 ..> M6 : import L1
 M0 ..> M4 : import L2
 M0 ..> M2 : import L5
 M0 ..> M10 : import L6
 M0 ..> M8 : import L8
 M0 ..> M7 : import L9
 M0 ..> M9 : import L10
 M2 ..> M10 : import L3
 M2 ..> M1 : import L4
 M3 ..> M4 : import L1
 M3 ..> M7 : import L2
 M3 ..> M8 : import L3
 M4 ..> M3 : import L1
 M4 ..> M5 : import L2
 M4 ..> M7 : import L3
 M4 ..> M8 : import L4
 M5 ..> M8 : import L2
 M8 ..> M7 : import L3
 M9 ..> M7 : import L3
 M10 ..> M1 : import L2
 class ExternalUnknown {
  <<ExternalUnknown>>
 }
 M0 ..> ExternalUnknown : external or unattached contracts
```

Dependency nodes correspond to actual source files. Composition/injection is not inferred from import syntax. Exported methods and source line/LOC ranges are retained verbatim in the isolated prescan.

## 2.2 Diagram 2 — entry and request-to-storage tree

```mermaid
flowchart TD
 Entry["Declared route or timer entry"]
 Guard["Registered guards and validation - see entry table"]
 Logic["Inspected orchestration - A065"]:::outlier
 Reply["Response or background completion"]
 External["Unattached dependency behavior UNKNOWN"]
 Entry --> Guard
 Guard ==> Logic
 Logic --> Reply
 Logic --> External
 Store["Source storage calls - see contract registry"]
 Logic --> Store
classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

No cache hit/miss order is inferred from import order. Handler guards are the exact registrations above; global mount guards must be checked in the application audit and W0.

## 3.1 Diagram 3a — payload and branch boundaries

```mermaid
sequenceDiagram
 participant Trigger as Client or timer
 participant Entry as Entry handler
 participant Logic as Inspected service collaborators
 participant State as Cache or provider boundary
 Trigger->>Entry: Declared route input or timer invocation
 Entry->>Logic: Imported handler or inline logic
 opt Source contains storage calls - branch order not inferred
 Logic->>State: Symbolic call sites from contract registry
 State-->>Logic: Value or failure - return schema UNKNOWN
 end
 Logic-->>Entry: Serializer inputs shown in field trace
 Entry-->>Trigger: Response or completion
 Note over Entry,State: Cache short-circuit and fallback semantics require method-level source branch review
```

## 3.2 Diagram 3b — field trace and frontend coupling

| Upstream/Storage Key | Internal Field | Response Key | FE Consumer/Screen Link | Presentation Leak? (Y/N) | Vendor-Coupled? (Y/N) |
|---|---|---|---|---|---|
| UNKNOWN (file not attached) | Handler forwards a value or uses an uninspected serializer | Complete return schema UNKNOWN | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["official-squad-worker.ts"]:::outlier
 end
 subgraph Cache_Queue_State_Layer
 State["Process state or distributed cache - source registry"]:::outlier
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

## 4.2. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A065-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/official-squad-worker.ts:L18 | runOfficialSquadSync | 106 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A065-02 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/official-squad-worker.ts:L29 | source type boundary | EXPLICIT_ANY=12; NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A065-03 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/official-match-squad.ts:L7 | source type boundary | EXPLICIT_ANY=9; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A065-04 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/official-match-squad.ts:L7 | memo | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A065-05 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/official-squad-discovery.ts:L23 | source type boundary | EXPLICIT_ANY=5 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A065-06 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/official-squad-index.ts:L4 | source type boundary | EXPLICIT_ANY=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A065-07 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/official-squad-scraper.ts:L6 | source type boundary | EXPLICIT_ANY=8; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A065-08 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/official-squad-store.ts:L15 | source type boundary | EXPLICIT_ANY=1; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A065-09 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/official-squad-store.ts:L5 | pending, memory | 2 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |

Diagram outlier parity: Module/Logic maps to A065-01, A065-02, A065-03, A065-04, A065-05, A065-06, A065-07, A065-08, A065-09. State maps to A065-04, A065-09.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/official-squad-worker.ts:L48 |
| OBJECT_STORE | store.write(ˋ${calendar}.json.gzˋ) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/official-squad-worker.ts:L113 |
| OBJECT_STORE | store.write(ˋstatus/${calendar}.json.gzˋ) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/official-squad-worker.ts:L114 |
| OBJECT_STORE | store.write(ˋstatus/${calendar}.json.gzˋ) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/official-squad-worker.ts:L117 |
| OBJECT_STORE | store.read(key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/official-squad-optional-object.ts:L5 |
| OBJECT_STORE | store.read(ˋ${id}.json.gzˋ) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/official-squad-store.ts:L23 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=12, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/schedule-match-service/src/services/official-squad-worker.ts | 7b4831b22f0ef70e4a49a036d5f67823ed97670f4f14100acc26d8c3e57fde1c |
| services/schedule-match-service/src/config/env.config.ts | ccb6886d02a75d96b8a1a270ab4b1ec5887dfff937273f4c941c4c0581a895dc |
| services/schedule-match-service/src/config/redis.config.ts | 78412eea36830f19758252a90f190f3b2ee9ea4418e14d8483761f4d276f9d58 |
| services/schedule-match-service/src/services/official-match-squad.ts | 7a6d180833877c40f5310f153ed8098fae408354a1ba3ba14f54a0906a81e29b |
| services/schedule-match-service/src/services/official-squad-discovery.ts | 7674a940db5012c3594503ef510888d4690cdb3ee40145e460347f6f3f412132 |
| services/schedule-match-service/src/services/official-squad-index.ts | ba9bd9a07452b0f5e74de69918e4125d073a49b70885d06b867d1fbda05fc7c2 |
| services/schedule-match-service/src/services/official-squad-optional-object.ts | 34dfb52dbadadde77f9e5f9eda55fe8eb3c372be8d396785ca77042a785b5b0f |
| services/schedule-match-service/src/services/official-squad-scraper.ts | e49b9155e1f02ad23d72c017a891d3241fa817ccc692a125c9334d668ea28f72 |
| services/schedule-match-service/src/services/official-squad-sources.ts | fc151fbbc77a0c51840796790bcccb5d270beddf8522598f1fc22671c915717e |
| services/schedule-match-service/src/services/official-squad-store.ts | c9d3c314fd6120df14331d12c941cf636e87658794bceaa95a67792c539d43f5 |
| services/schedule-match-service/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
