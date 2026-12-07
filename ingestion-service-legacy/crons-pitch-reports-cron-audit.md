# pitch-reports.cron.ts — services/ingestion-service-legacy audit

```yaml
deploy_unit: "services/ingestion-service-legacy"
flow_name: "crons-pitch-reports-cron"
unit_type: CRON_WORKER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: pitch-reports-cron
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "services/ingestion-service-legacy/src/crons/pitch-reports.cron.ts"
  - "services/ingestion-service-legacy/src/cache/match-feature.keys.ts"
  - "services/ingestion-service-legacy/src/config/env.config.ts"
  - "services/ingestion-service-legacy/src/config/redis.config.ts"
  - "services/ingestion-service-legacy/src/utils/logger.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [ingestion-service-legacy--crons-pitch-reports-cron-audit.txt](../evidence/ingestion-service-legacy--crons-pitch-reports-cron-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/ingestion-service-legacy/src/crons/pitch-reports.cron.ts | 116 | N | L13 \| class \| PitchReportsCron; L115 \| const \| pitchReportsCron | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/cache/match-feature.keys.ts | 45 | N | L7 \| const \| matchFeatureKeys; L31 \| const \| MATCH_FEATURE_TTL; L42 \| const \| COMMENTARY_CAP; L43 \| const \| DELIVERIES_CAP; L44 \| const \| CHART_BALL_CAP | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/config/env.config.ts | 178 | N | L177 \| const \| env | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/config/redis.config.ts | 46 | N | L5 \| const \| redisClient; L26 \| function \| awaitRedisReady | 0/0/0/0/0/0 | N |
| services/ingestion-service-legacy/src/utils/logger.ts | 17 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/ingestion-service-legacy/src/config/env.config.ts:L162 | Hardcoded URL Credentials (redis://***:***@...): validation-message syntax example, not an embedded credential.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 18 | cron.schedule | this.cronExpression | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["pitch-reports.cron.ts"]
 class M0 {
 }
 class M1["match-feature.keys.ts"]
 class M1 {
 }
 class M2["env.config.ts"]
 class M2 {
  +httpsUrl()
  +realSecret()
  +booleanFlag()
  +positiveInt()
 }
 class M3["redis.config.ts"]
 class M3 {
  +awaitRedisReady()
 }
 class M4["logger.ts"]
 class M4 {
 }
 M0 ..> M1 : import L2
 M0 ..> M2 : import L3
 M0 ..> M3 : import L4
 M0 ..> M4 : import L5
 M1 ..> M2 : import L1
 M3 ..> M4 : import L2
 M3 ..> M2 : import L3
 M4 ..> M2 : import L2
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
 Logic["Inspected orchestration - A052"]
 Reply["Response or background completion"]
 External["Unattached dependency behavior UNKNOWN"]
 Entry --> Guard
 Guard --> Logic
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
 Module["pitch-reports.cron.ts"]
 end
 subgraph Cache_Queue_State_Layer
 State["Process state or distributed cache - source registry"]
 end
 subgraph Persistent_Storage_External_Layer
 Persist["Inspected call targets - unresolved internals UNKNOWN"]
 end
 Trigger --> Module
 Module --> State
 Module --> Persist
classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

## 4.2. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| None | N/A | N/A | N/A | N/A | No verified structural outlier in this scope | Runtime behavior not certified |

Diagram outlier parity: No outlier nodes. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.get('opta_schedule:all') | READ | UNKNOWN (file not attached) | Y | services/ingestion-service-legacy/src/crons/pitch-reports.cron.ts:L27 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service-legacy/src/crons/pitch-reports.cron.ts:L62 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=6, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/ingestion-service-legacy/src/crons/pitch-reports.cron.ts | ce79f511cce39e6c2e0075310c44b2bc839bdc01505a4c52bbcb06001bb67e96 |
| services/ingestion-service-legacy/src/cache/match-feature.keys.ts | fab1bc4bb6bf662365a45e6be9bac3aacbf6908f5b8239e6b073802f370f85d4 |
| services/ingestion-service-legacy/src/config/env.config.ts | 3ff49cec3d5ed1ad81021b1d9f48864299a279671e3742894adbaeed0ca55398 |
| services/ingestion-service-legacy/src/config/redis.config.ts | b0012505888e847d9ca108b38287247167d2681a05e16cffd30068789513ffba |
| services/ingestion-service-legacy/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
