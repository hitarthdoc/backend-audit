# index.ts — services/chat-community-service audit

```yaml
deploy_unit: "services/chat-community-service"
flow_name: "index"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: index
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/chat-community-service/src/index.ts"
  - "services/chat-community-service/src/cache/chat.keys.ts"
  - "services/chat-community-service/src/config/env.config.ts"
  - "services/chat-community-service/src/config/redis.config.ts"
  - "services/chat-community-service/src/config/stream.config.ts"
  - "services/chat-community-service/src/services/channel-manager.service.ts"
  - "services/chat-community-service/src/services/channel-registry.service.ts"
  - "services/chat-community-service/src/types/channel.types.ts"
  - "services/chat-community-service/src/utils/app-schedule-visibility.ts"
  - "services/chat-community-service/src/utils/channel-id.ts"
  - "services/chat-community-service/src/utils/concurrency.ts"
  - "services/chat-community-service/src/utils/lifetime.ts"
  - "services/chat-community-service/src/utils/logger.ts"
unattached_dependencies:
  - "services/chat-community-service/src/index.ts:L2 \u2192 ./app \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [chat-community-service--index-audit.txt](../evidence/chat-community-service--index-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/chat-community-service/src/index.ts | 54 | N | None | 0/0/0/0/0/0 | N |
| services/chat-community-service/src/cache/chat.keys.ts | 14 | N | L3 \| const \| chatKeys | 0/0/0/0/0/0 | N |
| services/chat-community-service/src/config/env.config.ts | 102 | N | L101 \| const \| env | 0/0/0/0/0/0 | N |
| services/chat-community-service/src/config/redis.config.ts | 55 | N | L5 \| const \| redisClient; L26 \| function \| awaitRedisReady; L47 \| function \| ensureRedisConnected | 0/0/0/0/0/0 | N |
| services/chat-community-service/src/config/stream.config.ts | 5 | N | L4 \| const \| streamClient | 0/0/0/0/0/0 | N |
| services/chat-community-service/src/services/channel-manager.service.ts | 387 | Y | L51 \| class \| ChannelManagerService; L386 \| const \| channelManagerService | 0/0/0/0/0/0 | N |
| services/chat-community-service/src/services/channel-registry.service.ts | 117 | N | L9 \| class \| ChannelRegistryService; L116 \| const \| channelRegistryService | 0/0/0/1/0/0 | N |
| services/chat-community-service/src/types/channel.types.ts | 71 | N | L1 \| type \| ChannelKind; L3 \| type \| ChannelMeta; L22 \| type \| ScheduleMatchInput; L33 \| type \| PublicChannelView; L48 \| function \| toPublicView | 0/0/0/0/0/0 | N |
| services/chat-community-service/src/utils/app-schedule-visibility.ts | 175 | N | L116 \| function \| filterSuppressedScheduleMatches; L120 \| function \| filterSuppressedTournaments; L124 \| const \| filterAppVisibleSchedule; L125 \| const \| filterAppVisibleLeagues; L127 \| function \| isAppVisibleScheduleItem; L131 \| function \| filterAppVisiblePlayerStats; L147 \| function \| filterAppVisibleLeagueScreenPayload | 0/0/0/0/0/0 | N |
| services/chat-community-service/src/utils/channel-id.ts | 12 | N | L2 \| function \| matchStreamChannelId; L6 \| const \| SYSTEM_CHANNELS; L11 \| const \| PUBLIC_CHANNEL_TYPE | 0/0/0/0/0/0 | N |
| services/chat-community-service/src/utils/concurrency.ts | 43 | N | L4 \| function \| createPool; L33 \| function \| sleep; L37 \| function \| isRateLimitError | 0/0/0/0/0/0 | N |
| services/chat-community-service/src/utils/lifetime.ts | 78 | N | L3 \| type \| MatchLifetimeInput; L13 \| function \| computeMatchLifetime; L51 \| function \| computeSystemExpiresAt; L62 \| function \| isActiveWindow; L71 \| function \| ttlSecondsUntil | 0/0/0/0/0/0 | N |
| services/chat-community-service/src/utils/logger.ts | 17 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/chat-community-service/src/config/env.config.ts:L35 forbiddenInternalServiceTokens: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/chat-community-service/src/utils/app-schedule-visibility.ts:L9 SUPPRESSED_OPTA_COMPETITION_IDS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 27 | cron.schedule | env.CHAT_GC_CRON | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["index.ts"]
 class M0 {
  +bootstrap()
  +gracefulShutdown()
 }
 class M1["chat.keys.ts"]
 class M1 {
 }
 class M2["env.config.ts"]
 class M2 {
  <<Outlier>>
 }
 class M3["redis.config.ts"]
 class M3 {
  +awaitRedisReady()
  +ensureRedisConnected()
 }
 class M4["stream.config.ts"]
 class M4 {
 }
 class M5["channel-manager.service.ts"]
 class M5 {
  <<Outlier>>
  +eachUtcDateInclusive()
  +metaUnchanged()
 }
 class M6["channel-registry.service.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
 }
 class M7["channel.types.ts"]
 class M7 {
  +toPublicView()
 }
 class M8["app-schedule-visibility.ts"]
 class M8 {
  +isWomenOrTestMatch()
  +collectText()
  +filterAppVisibleLeagueScreenPayload()
  +filterAppVisiblePlayerStats()
 }
 class M9["channel-id.ts"]
 class M9 {
  +matchStreamChannelId()
 }
 class M10["concurrency.ts"]
 class M10 {
  +createPool()
  +isRateLimitError()
  +sleep()
 }
 class M11["lifetime.ts"]
 class M11 {
  +computeMatchLifetime()
  +computeSystemExpiresAt()
  +isActiveWindow()
  +ttlSecondsUntil()
 }
 class M12["logger.ts"]
 class M12 {
 }
 M0 ..> M2 : import L3
 M0 ..> M3 : import L4
 M0 ..> M5 : import L5
 M0 ..> M12 : import L6
 M3 ..> M2 : import L2
 M3 ..> M12 : import L3
 M4 ..> M2 : import L2
 M5 ..> M1 : import L1
 M5 ..> M2 : import L2
 M5 ..> M3 : import L3
 M5 ..> M4 : import L4
 M5 ..> M7 : import L5
 M5 ..> M7 : import L10
 M5 ..> M8 : import L11
 M5 ..> M9 : import L12
 M5 ..> M10 : import L17
 M5 ..> M11 : import L18
 M5 ..> M12 : import L23
 M5 ..> M6 : import L24
 M6 ..> M1 : import L1
 M6 ..> M3 : import L2
 M6 ..> M7 : import L3
 M6 ..> M11 : import L4
 M6 ..> M12 : import L5
 M11 ..> M2 : import L1
 M12 ..> M2 : import L2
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
 Logic["Inspected orchestration - A009"]:::outlier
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
 Module["index.ts"]:::outlier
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

## 4.2. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A009-01 | HARDCODED_SECRET | MEDIUM | services/chat-community-service/src/config/env.config.ts:L49 | development config default | L49 \| Hardcoded URL Credentials (redis://***:***@...) | Credential-shaped default is source-verified; live credential validity and exposure are UNKNOWN. No authentication was attempted. |
| A009-02 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/chat-community-service/src/services/channel-manager.service.ts:L1 | channel-manager.service.ts | 387 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A009-03 | TS_SPEC_VIOLATION | LOW | services/chat-community-service/src/services/channel-registry.service.ts:L76 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A009-01, A009-02, A009-03. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.set(chatKeys.systemEnsureLock()) | WRITE | UNKNOWN (file not attached) | N | services/chat-community-service/src/services/channel-manager.service.ts:L55 |
| CACHE | redisClient.set(chatKeys.syncDebounce()) | WRITE | UNKNOWN (file not attached) | N | services/chat-community-service/src/services/channel-manager.service.ts:L147 |
| CACHE | redisClient.set(chatKeys.syncPending()) | WRITE | UNKNOWN (file not attached) | N | services/chat-community-service/src/services/channel-manager.service.ts:L156 |
| CACHE | redisClient.get(chatKeys.syncPending()) | READ | UNKNOWN (file not attached) | N | services/chat-community-service/src/services/channel-manager.service.ts:L161 |
| CACHE | redisClient.del(chatKeys.syncPending()) | WRITE | UNKNOWN (file not attached) | N | services/chat-community-service/src/services/channel-manager.service.ts:L163 |
| CACHE | redisClient.get(chatKeys.channel(channelKey)) | READ | UNKNOWN (file not attached) | N | services/chat-community-service/src/services/channel-registry.service.ts:L12 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/chat-community-service/src/services/channel-registry.service.ts:L28 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/chat-community-service/src/services/channel-registry.service.ts:L30 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=14, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/chat-community-service/src/index.ts | f9fa21208b444787d3fd4b1876ed1ef203df553a5a678dffd0af797fc7078ff3 |
| services/chat-community-service/src/cache/chat.keys.ts | 1c45ffdf28ef6807377dc51ace4af5528f798bb7eb0efe8599b35513a19cea48 |
| services/chat-community-service/src/config/env.config.ts | cfafb1375846ae33cbf8cfdb1c2a11a9e8550218a25406a5ea575e4d2acf876e |
| services/chat-community-service/src/config/redis.config.ts | be23d56f53301540047a5194a81885eb544ad2dae3f62825bfaa79c6d4568732 |
| services/chat-community-service/src/config/stream.config.ts | 98b1cf3dd4f273110e5b73fed2f666ca57623d9f76811e182f980e70a5127450 |
| services/chat-community-service/src/services/channel-manager.service.ts | 749ad9494ec0afe0e027c0860054f82928e83cd659687e7645bf39f9a54af587 |
| services/chat-community-service/src/services/channel-registry.service.ts | 13cd249679e39d78380fd01b88ed2f6492fb7effe6d8e29b4f1e51aeef6aa6c8 |
| services/chat-community-service/src/types/channel.types.ts | bd49ed4093c1018a22cdd24328ea8f10045492c07533acc852572696cb5ce17e |
| services/chat-community-service/src/utils/app-schedule-visibility.ts | 305f58fd8f82e101dd36ab79ad6e72365df2cbdc00b84a212945071f5c148c77 |
| services/chat-community-service/src/utils/channel-id.ts | 1a9af191a7356f0d6d471bbbbb7a6b7ede827f9c3c69edd9120c7a4b33816bd0 |
| services/chat-community-service/src/utils/concurrency.ts | 8bc87aef6881ad6fda3a974ff1579a9bb7c8b01b460640def89f34c73d9c01e8 |
| services/chat-community-service/src/utils/lifetime.ts | faa3b6676e57fdfc61f2d1016c8a73c40f0a447be1ed70e5db752be32e7aa60d |
| services/chat-community-service/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
