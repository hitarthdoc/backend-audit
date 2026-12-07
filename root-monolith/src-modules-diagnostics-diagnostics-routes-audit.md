# diagnostics.routes.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-modules-diagnostics-diagnostics-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: diagnostics-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/modules/diagnostics/diagnostics.routes.ts"
  - "src/config/logger.ts"
  - "src/modules/diagnostics/diagnostics.controller.ts"
  - "src/modules/diagnostics/diagnostics.service.ts"
  - "src/modules/diagnostics/diagnostics.validators.ts"
unattached_dependencies:
  - "src/config/logger.ts:L4 \u2192 ./env \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-modules-diagnostics-diagnostics-routes-audit.txt](../evidence/root-monolith--src-modules-diagnostics-diagnostics-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/modules/diagnostics/diagnostics.routes.ts | 23 | N | L22 \| const \| diagnosticsRoutes | 0/0/0/0/0/0 | N |
| src/config/logger.ts | 29 | N | L18 \| const \| logger; L24 \| const \| morganStream | 0/0/0/0/0/0 | N |
| src/modules/diagnostics/diagnostics.controller.ts | 40 | N | L14 \| const \| submitCrashReport | 0/0/0/0/0/0 | N |
| src/modules/diagnostics/diagnostics.service.ts | 149 | N | L4 \| const \| isIgnoredCrashReport; L111 \| const \| buildCrashBrief; L131 \| const \| sendCrashReport | 0/0/0/0/0/0 | N |
| src/modules/diagnostics/diagnostics.validators.ts | 16 | N | L3 \| const \| crashReportSchema; L15 \| type \| CrashReportInput | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 20 | POST | /crash | crashReportLimiter; submitCrashReport |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["diagnostics.routes.ts"]
 class M0 {
 }
 class M1["logger.ts"]
 class M1 {
 }
 class M2["diagnostics.controller.ts"]
 class M2 {
  +submitCrashReport()
  +clientIp()
 }
 class M3["diagnostics.service.ts"]
 class M3 {
  +causeAndFix()
  +classify()
  +buildCrashBrief()
  +sendCrashReport()
 }
 class M4["diagnostics.validators.ts"]
 class M4 {
 }
 M0 ..> M2 : import L4
 M2 ..> M3 : import L3
 M2 ..> M4 : import L4
 M3 ..> M1 : import L1
 M3 ..> M4 : import L2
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
 Logic["Inspected orchestration - A089"]
 Reply["Response or background completion"]
 External["Unattached dependency behavior UNKNOWN"]
 Entry --> Guard
 Guard --> Logic
 Logic --> Reply
 Logic --> External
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
| `false` at src/modules/diagnostics/diagnostics.controller.ts:L18 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `null` at src/modules/diagnostics/diagnostics.controller.ts:L19 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `parsed.error.issues.map((issue) => issue.message).join(', ')` at src/modules/diagnostics/diagnostics.controller.ts:L20 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `true` at src/modules/diagnostics/diagnostics.controller.ts:L27 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ id: parsed.data.id }` at src/modules/diagnostics/diagnostics.controller.ts:L28 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `null` at src/modules/diagnostics/diagnostics.controller.ts:L29 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `'Crash report processing failed'` at src/modules/diagnostics/diagnostics.controller.ts:L36 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["diagnostics.routes.ts"]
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
| EXTERNAL_API | UNKNOWN (file not attached); no direct store call established | READ | N/A | N | N/A |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=6, D2=5, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| src/modules/diagnostics/diagnostics.routes.ts | 588284786a9a0e0f97d97385ace223363dda515ad1fae39ff1e8bad1c7d41bee |
| src/config/logger.ts | bc14591fdbe77874e71ad5e773352ff2b2353725c4c995d5583325f558dcbd8d |
| src/modules/diagnostics/diagnostics.controller.ts | e371c3bc040d8c8a18ac052e69ed7d537e8ebc5a1d4c75cde7f6ba776c1106aa |
| src/modules/diagnostics/diagnostics.service.ts | 87f7e24c113fab0f448607999f1b7bc3ed35fecc31f8ff7a3b93e72930902a79 |
| src/modules/diagnostics/diagnostics.validators.ts | 68530dc35845453ae7bfd1ae15dbfaacb5d9a5af20b98c5ee95375c9aa6f0c7f |
