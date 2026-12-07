# index.ts — arena-edge-functions audit

```yaml
deploy_unit: "arena-edge-functions"
flow_name: "ingest-squads"
unit_type: EDGE_FUNCTION
wave: WAVE_2_DORMANT_INGESTION
domain_tag: index
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "arena-edge-functions/supabase/functions/ingest-squads/index.ts"
  - "arena-edge-functions/supabase/functions/_shared/error-handler.ts"
  - "arena-edge-functions/supabase/functions/_shared/logger.ts"
  - "arena-edge-functions/supabase/functions/_shared/merge-helpers.ts"
  - "arena-edge-functions/supabase/functions/_shared/sportradar.ts"
  - "arena-edge-functions/supabase/functions/_shared/supabase.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [edge-functions--ingest-squads-audit.txt](../evidence/edge-functions--ingest-squads-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| arena-edge-functions/supabase/functions/ingest-squads/index.ts | 174 | N | None | 3/0/0/2/0/0 | N |
| arena-edge-functions/supabase/functions/_shared/error-handler.ts | 66 | N | L10 \| function \| requireServiceRole; L27 \| class \| APIError; L38 \| function \| handleError | 0/0/0/0/0/0 | N |
| arena-edge-functions/supabase/functions/_shared/logger.ts | 40 | N | L8 \| class \| Logger | 0/0/0/0/0/0 | N |
| arena-edge-functions/supabase/functions/_shared/merge-helpers.ts | 136 | N | L7 \| function \| parseSportradarName; L21 \| function \| resolveTeam; L73 \| function \| resolvePlayer | 0/0/0/0/0/0 | N |
| arena-edge-functions/supabase/functions/_shared/sportradar.ts | 17 | N | L4 \| function \| sportradarFetch | 0/0/0/2/0/0 | N |
| arena-edge-functions/supabase/functions/_shared/supabase.ts | 15 | N | L5 \| function \| getSupabaseClient | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["index.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
 }
 class M1["error-handler.ts"]
 class M1 {
  +handleError()
  +requireServiceRole()
 }
 class M2["logger.ts"]
 class M2 {
 }
 class M3["merge-helpers.ts"]
 class M3 {
  <<Outlier>>
  +resolvePlayer() FAT_63_LOC
  +resolveTeam()
  +parseSportradarName()
 }
 class M4["sportradar.ts"]
 class M4 {
  <<Outlier>>
  <<Untyped>>
  +sportradarFetch()
 }
 class M5["supabase.ts"]
 class M5 {
  +getSupabaseClient()
 }
 M0 ..> M5 : import L2
 M0 ..> M4 : import L3
 M0 ..> M2 : import L4
 M0 ..> M1 : import L5
 M0 ..> M3 : import L6
 M5 ..> M1 : import L3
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

## 4. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | supabase.from('seasons') | READ | UNKNOWN (file not attached) | N | arena-edge-functions/supabase/functions/ingest-squads/index.ts:L35 |
| RELATIONAL_DB | supabase.from('teams') | READ | UNKNOWN (file not attached) | N | arena-edge-functions/supabase/functions/ingest-squads/index.ts:L44 |
| RELATIONAL_DB | supabase.from('players') | READ | UNKNOWN (file not attached) | N | arena-edge-functions/supabase/functions/ingest-squads/index.ts:L76 |
| RELATIONAL_DB | supabase.from('tournament_squads').upsert({ season_id, team_id, player_id: playerId, }) | WRITE | UNKNOWN (file not attached) | N | arena-edge-functions/supabase/functions/ingest-squads/index.ts:L99 |
| RELATIONAL_DB | supabase.from('tournament_squads') | READ | UNKNOWN (file not attached) | N | arena-edge-functions/supabase/functions/ingest-squads/index.ts:L99 |
| RELATIONAL_DB | supabase.from('sync_logs') | READ | UNKNOWN (file not attached) | N | arena-edge-functions/supabase/functions/ingest-squads/index.ts:L137 |
| RELATIONAL_DB | supabase.from('sync_logs') | READ | UNKNOWN (file not attached) | N | arena-edge-functions/supabase/functions/ingest-squads/index.ts:L159 |
| RELATIONAL_DB | supabase.from('teams') | READ | UNKNOWN (file not attached) | N | arena-edge-functions/supabase/functions/_shared/merge-helpers.ts:L35 |
| RELATIONAL_DB | supabase.from('teams') | READ | UNKNOWN (file not attached) | N | arena-edge-functions/supabase/functions/_shared/merge-helpers.ts:L43 |
| RELATIONAL_DB | supabase.from('teams') | READ | UNKNOWN (file not attached) | N | arena-edge-functions/supabase/functions/_shared/merge-helpers.ts:L52 |
| RELATIONAL_DB | supabase.from('players') | READ | UNKNOWN (file not attached) | N | arena-edge-functions/supabase/functions/_shared/merge-helpers.ts:L89 |
| RELATIONAL_DB | supabase.from('players') | READ | UNKNOWN (file not attached) | N | arena-edge-functions/supabase/functions/_shared/merge-helpers.ts:L97 |
| RELATIONAL_DB | supabase.from('players') | READ | UNKNOWN (file not attached) | N | arena-edge-functions/supabase/functions/_shared/merge-helpers.ts:L113 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A108-01 | TS_SPEC_VIOLATION | LOW | arena-edge-functions/supabase/functions/ingest-squads/index.ts:L69 | source type boundary | EXPLICIT_ANY=3; NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A108-02 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | arena-edge-functions/supabase/functions/_shared/merge-helpers.ts:L73 | resolvePlayer | 63 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A108-03 | TS_SPEC_VIOLATION | LOW | arena-edge-functions/supabase/functions/_shared/sportradar.ts:L1 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A108-01, A108-02, A108-03. 

## 5.1. Reuse and refactoring verdict

REUSE_VERDICT: `N/A`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 6. Reconciliation

- [x] Diagram nodes: D1=7, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| arena-edge-functions/supabase/functions/ingest-squads/index.ts | 1991ee98cf6a52d6303a3676cee7afbd73bb3abfe0baa5e22f62d01c4e4479a1 |
| arena-edge-functions/supabase/functions/_shared/error-handler.ts | 3748dc6c3074fabdc1579cd061919e06544bedbd65ec734384aeff85b032dfe1 |
| arena-edge-functions/supabase/functions/_shared/logger.ts | 2be650cfee2a6ad8fac38528da793ea285a3d633d69ffc711eb3c3e1af94a436 |
| arena-edge-functions/supabase/functions/_shared/merge-helpers.ts | ee7907b82c4bf7e769195b41bcdc9ad4a113cac71fafb232518d0c2d291e8553 |
| arena-edge-functions/supabase/functions/_shared/sportradar.ts | b6bdbe8680d32bc78d1f8af84ae87af4d1debef4e0faa8f510cc28c148170ca4 |
| arena-edge-functions/supabase/functions/_shared/supabase.ts | 2995a41f095de60c7e8be1620be05b3a5129bc4cd151150abac7de6c4ef2325d |
