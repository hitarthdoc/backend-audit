# admin.routes.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-modules-admin-admin-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: admin-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/modules/admin/admin.routes.ts"
unattached_dependencies:
  - "src/modules/admin/admin.routes.ts:L3 \u2192 ./app/app.routes \u2014 UNKNOWN (file not attached)"
  - "src/modules/admin/admin.routes.ts:L4 \u2192 ./follows/follows.routes \u2014 UNKNOWN (file not attached)"
  - "src/modules/admin/admin.routes.ts:L5 \u2192 ./matches/matches.routes \u2014 UNKNOWN (file not attached)"
  - "src/modules/admin/admin.routes.ts:L6 \u2192 ./players/players.routes \u2014 UNKNOWN (file not attached)"
  - "src/modules/admin/admin.routes.ts:L7 \u2192 ./providers/providers.routes \u2014 UNKNOWN (file not attached)"
  - "src/modules/admin/admin.routes.ts:L8 \u2192 ./sponsor-boards/sponsor-boards.routes \u2014 UNKNOWN (file not attached)"
  - "src/modules/admin/admin.routes.ts:L9 \u2192 ./upload/upload.routes \u2014 UNKNOWN (file not attached)"
  - "src/modules/admin/admin.routes.ts:L10 \u2192 ./teams/teams.routes \u2014 UNKNOWN (file not attached)"
  - "src/modules/admin/admin.routes.ts:L11 \u2192 ./tournaments/tournaments.routes \u2014 UNKNOWN (file not attached)"
  - "src/modules/admin/admin.routes.ts:L12 \u2192 ./users/users.routes \u2014 UNKNOWN (file not attached)"
  - "src/modules/admin/admin.routes.ts:L13 \u2192 ./venues/venues.routes \u2014 UNKNOWN (file not attached)"
  - "src/modules/admin/admin.routes.ts:L14 \u2192 ./vdr/vdr.routes \u2014 UNKNOWN (file not attached)"
  - "src/modules/admin/admin.routes.ts:L15 \u2192 ./football/football.routes \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-modules-admin-admin-routes-audit.txt](../evidence/root-monolith--src-modules-admin-admin-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/modules/admin/admin.routes.ts | 34 | N | L33 \| const \| adminRoutes | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 19 | USE | /users | adminUsersRoutes |
| 20 | USE | /players | adminPlayersRoutes |
| 21 | USE | /teams | adminTeamsRoutes |
| 22 | USE | /follows | adminFollowsRoutes |
| 23 | USE | /matches | adminMatchesRoutes |
| 24 | USE | /tournaments | adminTournamentsRoutes |
| 25 | USE | /app | adminAppRoutes |
| 26 | USE | /providers | adminProvidersRoutes |
| 27 | USE | /sponsor-boards | adminSponsorBoardsRoutes |
| 28 | USE | /upload | adminUploadRoutes |
| 29 | USE | /venues | adminVenuesRoutes |
| 30 | USE | /vdr | adminVdrRoutes |
| 31 | USE | /football | adminFootballRoutes |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["admin.routes.ts"]
 class M0 {
 }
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
 Logic["Inspected orchestration - A070"]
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
| UNKNOWN (file not attached) | Handler forwards a value or uses an uninspected serializer | Complete return schema UNKNOWN | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["admin.routes.ts"]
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

- [x] Diagram nodes: D1=2, D2=5, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| src/modules/admin/admin.routes.ts | 819ad3d18d3f12123902f9b93f8faa9793dd9c81b823c371ef81ce366c1ff95f |
