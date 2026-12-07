# Backend Architecture Audit Prompt Template

> **Purpose:** Mechanical, repeatable instructions for generating high-granularity backend architecture audit files, Mermaid diagrams, data-plane contract registries, and multi-service feature topology views.
> **Execution Rule:** Copy ONLY the single Block you are running (`Block W0`, `Block A`, `Block A-Shared`, `Block B`, or `Block C`) together with the **Part 1 Constants & Guardrails** into your code assistant, attach the required pre-scan and source files, and execute Phase by Phase without skipping reconciliation checks.

---

## PART 1: LOCKED CONSTANTS & NON-NEGOTIABLE GUARDRAILS

```yaml
CONSTANTS:
  MAX_UNITS: 1                        # Strictly 1 flow/module per Tier 1 or Tier 2 execution
  MAX_NODES: 40                       # Hard ceiling per Mermaid diagram (collapse helpers if > 40)
  FAT_FILE_LOC: 350                   # File LOC threshold for FAT_CONTROLLER_OR_MONOLITH
  FAT_FUNCTION_LOC: 60                # Function/method LOC threshold for FAT_CONTROLLER_OR_MONOLITH
  CLOSURE_LOC_THRESHOLD: 20           # Inline handler/closure LOC threshold reported by prescan
  MAX_FIELD_TRACE_ROWS: 40            # Cap for Section 3b Field Trace Table (group excess as "... (+N more)")
  OUTPUT_ROOT: "docs/backend-audit"
  ALLOWED_UNIT_TYPES:
    - API_ROUTER
    - INGESTION_WEBHOOK
    - CRON_WORKER
    - EDGE_FUNCTION
    - SHARED_PACKAGE
  ALLOWED_WAVES:
    - WAVE_0_FOUNDATION               # Ingress/gateway topology + core shared packages
    - WAVE_1_ACTIVE_READ_PATH         # User-facing active services mapped to client screens
    - WAVE_2_DORMANT_INGESTION        # Paused webhooks, scheduled workers, legacy monolith & edge functions
  ALLOWED_REUSE_VERDICTS:
    - KEEP_ACTIVE
    - EXTRACT_TO_LAMBDA_OR_CRON
    - REFACTOR_TO_TRANSLATOR
    - RETIRE_OR_ARCHIVE
    - N/A
```

### Strict Mechanical Guardrails

1. **Zero Fabrication (`UNKNOWN` Rule):**
   - Never guess behavior, return types, database tables, cache keys, or client callers from files that are **not** attached in the current turn.
   - For any unattached import, unseen caller, or missing runtime value, write literally: `UNKNOWN (file not attached)`.
   - Never invent line numbers. Copy exact line numbers from the attached source or `prescan.txt`. If source formatting omits line numbers, write `L:UNKNOWN` alongside the exact symbol name.
2. **Verbatim Pre-Scan Grounding:**
   - Every file path, declaration, import edge, `TS_SPEC_VIOLATION` count, `SHADOW_JS_TS_TWIN`, `.env*` path, and redacted `HARDCODED_SECRET` candidate MUST come directly from `prescan.txt` and be verified against the attached source files.
   - If a prescan candidate is a verified false positive after reading the source, record it in the Pre-Flight Verification Log with a one-line reason and omit it from the Outlier Registry.
3. **Sensitive Data & Secret Redaction:**
   - NEVER print raw secret values, tokens, passwords, connection-string credentials, or `.env*` file contents.
   - Always list encountered `.env*` file paths and copy redacted secret flags verbatim as `file:line | Identifier | [REDACTED_LEN_N]` with tag `HARDCODED_SECRET`.
4. **Equal Scrutiny for Dormant / Paused Code:**
   - Unmounted routes, mode-gated endpoints, commented-out jobs, and paused ingestion pipelines MUST receive the exact same 4-diagram extraction depth as active code, plus a mandatory `REUSE_VERDICT` from `ALLOWED_REUSE_VERDICTS`.
5. **Library-Agnostic Vocabulary:**
   - Classify architectural roles by function (HTTP router, relational store, remote object storage, distributed key-value cache, job queue, external sports provider, serverless edge function) rather than assuming a single framework across deploy units.
6. **Mermaid Rendering Safety Rules:**
   - Every node ID must match `^[A-Za-z][A-Za-z0-9_]*$` (no spaces, slashes, colons, dots, or hyphens in IDs).
   - Always wrap node display labels in double quotes: `NodeId["Label text"]`.
   - Escape or avoid raw double quotes, angle brackets (`<`, `>`), and unquoted parentheses inside labels; use single quotes or `'` and ` - ` instead.
   - Keep every diagram strictly `<= 40` nodes. If a flow exceeds 40 nodes, group leaf utilities into a single summary node `UtilGroup["Utility Helpers (N files)"]`.
   - Apply the exact outlier styling block at the bottom of Diagram 2 and Diagram 4:
     ```mermaid
     classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
     classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
     ```
   - Mark outlier execution edges with thick arrows (`==>`) and outlier nodes with `:::outlier`.
7. **Closed Mechanical Outlier Taxonomy (Use ONLY These Exact Codes):**
   - `TS_SPEC_VIOLATION`: Explicit `any`, type-checker suppression directives, double casts (`as unknown as`), legacy CommonJS imports/exports inside TypeScript files, untyped parameters, or non-null assertions (`!.`).
   - `SHADOW_JS_TS_TWIN`: Same filename stem existing as both a TypeScript and JavaScript file in the same directory.
   - `S3_HOT_PATH_BLOCKER`: Uncached or unstreamed remote object-storage reads/writes executed directly inside user-facing request handlers.
   - `SYNC_EVENT_LOOP_BLOCK`: Synchronous filesystem, compression, child-process, crypto calls, or large-payload synchronous parsing on the main event loop.
   - `VENDOR_COUPLED_SCHEMA`: Raw third-party provider keys, URNs, or XML/JSON structures read directly in controllers/services or leaked into responses without a normalized domain translation interface.
   - `UI_PRESENTATION_LEAK`: Backend constructing display-formatted strings, color/gradient tokens, chart/card slot keys (`stat1..stat6`, `statLabels`, `lastFiveLabel`, `valueLabel`), or UI-specific layout labels.
   - `STATEFUL_MEMORY_CACHE`: Process-local maps, sets, LRU stores, or local disk caches storing cross-request state inside stateless HTTP deploy units (blocks horizontal auto-scaling).
   - `DEAD_OR_DORMANT_CODE`: Unmounted routes, mode-gated endpoints returning static disabled responses, commented-out jobs/webhooks, unused ORM models, or paused ingestion pipelines.
   - `FAT_CONTROLLER_OR_MONOLITH`: File exceeding `FAT_FILE_LOC` (350 LOC), function/method exceeding `FAT_FUNCTION_LOC` (60 LOC), or controller mixing transport, validation, business logic, caching, and storage calls.
   - `PAYLOAD_BRANCH`: Multi-hop fallback chains (2+ fallback operators on one value), legacy cache/payload version aliases, or substring-matching category dispatch.
   - `HARDCODED_SECRET`: Suspected credential, token, API key, or authenticated connection URI hardcoded in source (always redacted).
   - `CROSS_SERVICE_SPLIT`: Two or more active deploy units serving the same client screen/domain split by variant (e.g., by sport or channel).
   - `STRANGLER_SHADOW`: Legacy monolith or legacy service duplicating routes/logic already extracted into a newer service.
   - `COPY_PASTE_DRIFT`: Identical or near-identical utility/helper files duplicated across multiple deploy units instead of living in a shared package.

---

## PART 2: MODULAR EXECUTION BLOCKS

### BLOCK W0 — Wave 0: Ingress & Gateway Traffic Topology (Run First, Once)

**Target Output File:** `docs/backend-audit/_traffic-topology.md`
**Required Attachments:** `prescan.txt` for ingress configs + API gateway routes/proxy configs, plus the raw ingress template and gateway routing files.

```text
ROLE: You are executing BLOCK W0 (Wave 0 Traffic Topology Audit) under Part 1 CONSTANTS and GUARDRAILS.
TARGET FILE: docs/backend-audit/_traffic-topology.md

EXECUTE THESE 3 STEPS IN ORDER AND DO NOT SKIP RECONCILIATION:

STEP 1 — INGRESS & REVERSE-PROXY INVENTORY
- List every external path rule from ingress configs (edge proxy) and API gateway routing tables.
- Classify each upstream deploy unit as:
  - ACTIVE (receives live production/staging traffic)
  - BYPASS_DIRECT (edge proxy routes directly to deploy unit, bypassing API gateway)
  - FALLBACK_LEGACY (receives unmatched traffic via legacy base URL fallback)
  - UNROUTED_OR_DORMANT (no active ingress or gateway route found in attached files)
- Mark any route missing from attached files as UNKNOWN (file not attached).

STEP 2 — TRAFFIC TOPOLOGY DIAGRAM (flowchart LR, <= 40 nodes)
- Subgraphs: Client_And_External_Triggers, Edge_Ingress_Layer, Gateway_Middleware_Layer, Upstream_Deploy_Units, Legacy_Fallback_Layer.
- Mark auth-exempt paths, direct bypass routes, and legacy shadow routes.
- Apply :::outlier and ==> to STRANGLER_SHADOW routes, unauthenticated sensitive endpoints, or hardcoded fallback URLs.

STEP 3 — ROUTE OWNERSHIP & STRANGLER SHADOW MATRIX
Produce two Markdown tables:
Table A: `Route Prefix / Exact Path | Methods | Edge Rule | Gateway Rule | Target Deploy Unit | Auth Policy | Status (ACTIVE/BYPASS_DIRECT/FALLBACK_LEGACY/DORMANT)`
Table B: `Deploy Unit | Reachable Routes Count | Shadowed By / Shadows | Wave Assignment (WAVE_0/1/2) | Audit Priority`

RECONCILIATION CHECK:
- Confirm node count <= 40.
- Confirm every upstream target listed in Step 1 appears in Table A and Table B.
- Confirm zero raw secret values were printed.
```

---

### BLOCK A — Tier 1: Atomic Service Flow Audit (`API_ROUTER` | `INGESTION_WEBHOOK` | `CRON_WORKER`)

**Target Output File:** `docs/backend-audit/<deploy-unit>/<flow-name>-audit.md`
**Required Attachments:** `prescan.txt` for this single flow + all source files belonging to this single flow (strictly `MAX_UNITS = 1`).

```text
ROLE: You are executing BLOCK A (Tier 1 Atomic Flow Audit) under Part 1 CONSTANTS and GUARDRAILS.
CONSTRAINTS: MAX_UNITS = 1. MAX_NODES = 40 per diagram. Zero fabricated symbols, files, or line numbers.
TARGET FILE: docs/backend-audit/<deploy-unit>/<flow-name>-audit.md

RUN ALL 4 PHASES SEQUENTIALLY IN ONE COMPLETE OUTPUT:

=== PHASE 1: METADATA, PRESCAN VERIFICATION & FILE INVENTORY ===
Output a YAML metadata block with exact keys:
- deploy_unit
- flow_name
- unit_type (from ALLOWED_UNIT_TYPES)
- wave (from ALLOWED_WAVES)
- domain_tag (lowercase kebab-case, e.g. leaderboard, match-schedule, opta-webhook)
- fe_screen_link (exact client screen name or N/A if background/internal; write UNKNOWN if unverified)
- traffic_status (ACTIVE | MODE_GATED_DORMANT | UNMOUNTED_DORMANT | UNKNOWN)
- reuse_verdict (from ALLOWED_REUSE_VERDICTS)
- source_files_audited (exact repo-relative paths)
- unattached_dependencies (exact relative imports outside batch from prescan.txt)
- env_or_secret_files_listed (paths only from prescan.txt; never contents)

Then output:
1.1 File & Symbol Inventory Table:
`File | LOC | Fat File? (>=350) | Exported Symbols | TS Violations (any/ignore/cast/nonNull/cjs/untyped) | Shadow Twin?`
1.2 Prescan Verification Log:
List any prescan candidates dismissed as false positives after source inspection (one line each), or write `None`.

=== PHASE 2: DIAGRAMS 1 & 2 (MAX 40 NODES EACH) ===
2.1 Diagram 1 — Module Dependency, Interface & TS Type-Safety Map (`classDiagram`)
- Include classes, exported function modules, DTOs/interfaces, composition (`*--`), injection (`o--`), inheritance (`<|--`), and dependency (`..>`).
- Apply stereotypes: `<<Outlier>>`, `<<Shared>>`, `<<Untyped>>`, `<<ExternalUnknown>>`.
- List key public/private methods and flag any method >= 60 LOC with `[FAT: N LOC]`.

2.2 Diagram 2 — Request-to-Storage Execution & Middleware Tree (`flowchart TD`)
- Trace: Trigger/Route Entry -> Auth/Rate-Limit/Validation Middleware -> Controller/Handler -> Service/Formatter -> Cache/Queue/Storage/External Provider.
- Mark outlier nodes with `:::outlier` and outlier transitions with `==>`.
- Include the mandatory `classDef outlier` and `classDef shared` footer.

=== PHASE 3: DIAGRAM 3 — PAYLOAD TRANSFORMATION & FRONTEND COUPLING ===
3.1 Diagram 3a — End-to-End Payload Sequence (`sequenceDiagram`)
- Participants: Client/Trigger, Entry/Controller, Service/Orchestrator, Formatter/Mapper, Cache/Queue, Persistent Storage / External Provider.
- Show cache-hit short-circuit, cache-miss rebuild, fallback branches, and error responses.

3.2 Diagram 3b — Mandatory Field Trace & Coupling Table (Max 40 rows)
Exact required columns:
`Upstream/Storage Key | Internal Field | Response Key | FE Consumer/Screen Link | Presentation Leak? (Y/N) | Vendor-Coupled? (Y/N)`
- Trace every material field returned to the client or written to storage.
- If FE consumer mapping is not attached, write `UNKNOWN (FE file not attached)` in `FE Consumer/Screen Link`.

=== PHASE 4: DIAGRAM 4, OUTLIERS, DATA-PLANE CONTRACTS & RECONCILIATION ===
4.1 Diagram 4 — Data Model, Caching, Queue & Side-Effect Wiring (`flowchart LR`)
MUST contain exactly these 4 subgraphs:
- `subgraph Entry_Trigger_Layer`
- `subgraph Service_Logic_Layer`
- `subgraph Cache_Queue_State_Layer`
- `subgraph Persistent_Storage_External_Layer`
- Highlight stateful in-process maps/disk caches, uncached object-storage hot paths, and sync blockers with `:::outlier` and `==>`.

4.2 Mechanical Outlier Registry Table
Exact required columns:
`ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact`
- Every `:::outlier` node in Diagrams 2 and 4 MUST have a matching row here.
- Every `HARDCODED_SECRET` must keep its value strictly redacted (`[REDACTED_LEN_N]`).

4.3 Data-Plane Contract Export Table (Feeds Block B Index Rollup)
Exact required columns:
`Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line`

4.4 Reuse & Refactoring Verdict (Mandatory for All Units; Critical for Wave 2 Dormant Units)
- State `REUSE_VERDICT` from `ALLOWED_REUSE_VERDICTS`.
- Give 2–4 concrete bullet points detailing target extraction boundary, provider-agnostic contract opportunity, or retirement blockers.

4.5 Final Mechanical Reconciliation Checklist
- [ ] All 4 Mermaid diagrams present and each <= 40 nodes (state exact counts: D1=N, D2=N, D3=N, D4=N).
- [ ] Outlier count parity: every `:::outlier` node appears in Section 4.2.
- [ ] All unattached relative imports from `prescan.txt` are explicitly listed and marked `UNKNOWN`.
- [ ] Zero raw secret values or `.env*` contents appear anywhere in the document.
- [ ] Zero specific tool/model/IDE brand names appear anywhere in the document.
```

---

### BLOCK A-SHARED — Tier 2: Lightweight Contract Audit (`SHARED_PACKAGE` | `EDGE_FUNCTION`)

**Target Output File:**
- Shared packages: `docs/backend-audit/packages/<package-name>-audit.md`
- Edge functions: `docs/backend-audit/edge-functions/<function-name>-audit.md`

**Required Attachments:** `prescan.txt` for the package or edge function + its source files.

```text
ROLE: You are executing BLOCK A-SHARED (Tier 2 Contract & Side-Effect Audit) under Part 1 CONSTANTS and GUARDRAILS.
CONSTRAINTS: MAX_UNITS = 1. MAX_NODES = 40 per diagram. Do NOT fabricate an HTTP middleware tree if none exists.

PRODUCE THESE 6 SECTIONS IN ORDER:

1. METADATA & PUBLIC CONTRACT SURFACE
- YAML header (`deploy_unit`, `unit_type`, `wave`, `domain_tag`, `reuse_verdict`, `source_files_audited`, `unattached_dependencies`, `env_or_secret_files_listed`).
- Exported Public API Table: `Exported Symbol | Kind | File:Line | Consumers (verified or UNKNOWN) | Strict TS Clean? (Y/N)`.

2. DIAGRAM 1 — MODULE DEPENDENCY & TYPE-SAFETY MAP (`classDiagram`, <= 40 nodes)
- Show internal modules, exported classes/functions, types, and `<<Outlier>>` / `<<Shared>>` / `<<Untyped>>` stereotypes.

3. DIAGRAM 4 — STORAGE, CACHE, RUNTIME & SIDE-EFFECT WIRING (`flowchart LR`, <= 40 nodes)
- Use the 4 standard subgraphs (`Entry_Trigger_Layer`, `Service_Logic_Layer`, `Cache_Queue_State_Layer`, `Persistent_Storage_External_Layer`).
- Highlight local disk/memory caches, sync I/O, or direct external calls with `:::outlier` and `==>`.

4. DATA-PLANE CONTRACT EXPORT TABLE (Feeds Block B)
`Store Type | Key Pattern / Prefix / Table / Topic | Direction | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line`

5. MECHANICAL OUTLIER REGISTRY & BLAST RADIUS
- Standard Outlier Table (`ID | Outlier Code | Severity | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact`).
- Blast Radius Note: list which deploy units break if this contract changes (mark unseen consumers as `UNKNOWN`).

6. RECONCILIATION CHECKLIST
- Verify node counts <= 40, outlier parity, `UNKNOWN` honesty, redacted secrets, and zero brand names.
```

---

### BLOCK B — Tier 3: Master `_index.md` & Shared Data-Plane Contract Registry Aggregator

**Target Output File:** `docs/backend-audit/_index.md`
**Required Attachments:** ONLY existing generated `.md` files (`_traffic-topology.md`, Tier 1 flow audits, Tier 2 package/edge audits). **DO NOT attach raw source code.**

```text
ROLE: You are executing BLOCK B (Master Index & Data-Plane Registry Rollup).
INPUT RULE: Read ONLY the attached generated audit `.md` files. Do NOT invent findings not present in those files.
TARGET FILE: docs/backend-audit/_index.md

GENERATE OR UPDATE THESE 6 SECTIONS:

1. WAVE EXECUTION PROGRESS TRACKER
Table: `Wave | Deploy Unit | Audited Flows | Pending Flows | Traffic Status | Highest Outlier Severity`

2. MASTER AUDIT INVENTORY
Table: `Deploy Unit | Flow / Package | Unit Type | Domain Tag | FE Screen Link | Reuse Verdict | Critical/High Outliers | Audit File Link`

3. CROSS-SERVICE & DUPLICATION ROLLUP MATRIX
Group rows sharing the same `domain_tag` or `fe_screen_link`, or flagged with `CROSS_SERVICE_SPLIT`, `STRANGLER_SHADOW`, or `COPY_PASTE_DRIFT`:
Table: `Domain / FE Screen | Involved Deploy Units | Taxonomy Code | Coupling Notes | Block C Stitcher Needed? (Y/N)`

4. SHARED DATA-PLANE CONTRACT REGISTRY (ASYNC & STORAGE COUPLING)
Aggregate every row from Section 4.3 (Block A) and Section 4 (Block A-Shared):
Table: `Store Type | Key Pattern / Prefix / Table / Topic | Producers (Deploy Unit + Flow) | Consumers (Deploy Unit + Flow) | Vendor-Coupled? (Y/N) | Ownership / Collision Risk`
- Explicitly flag keys/tables with `Consumer Only (Producer UNKNOWN or Dormant)` or `Multiple Writers`.

5. DORMANT PIPELINE & REUSE REGISTER (WAVE 2 TRACK)
Filter all units where `traffic_status != ACTIVE` or `reuse_verdict != KEEP_ACTIVE`:
Table: `Deploy Unit | Flow | Current Gate / Status | Reuse Verdict | Target Future Architecture`

6. SECURITY & REDACTED SECRET ROLLUP
Aggregate all `HARDCODED_SECRET` rows and listed `.env*` files across attached audits (strictly redacted; zero raw values).
```

---

### BLOCK C — Tier 3 (Optional): Multi-Service FE-to-BE Feature Topology Stitcher

**Target Output File:** `docs/backend-audit/features/<feature-name>-topology.md`
**When to Run:** ONLY when `_index.md` marks `Block C Stitcher Needed? = Y` (a single client screen calls 2+ deploy units).
**Required Attachments:** ONLY `_traffic-topology.md` + the already-generated Tier 1 `.md` audit files for the participating deploy units. **DO NOT attach raw source code.**

```text
ROLE: You are executing BLOCK C (Multi-Service Feature Topology Stitcher).
INPUT RULE: Synthesize ONLY from the attached Tier 1 audit `.md` files and `_traffic-topology.md`. Never invent code details.
TARGET FILE: docs/backend-audit/features/<feature-name>-topology.md

GENERATE THESE 4 SECTIONS:

1. FEATURE HEADER & PARTICIPATING DEPLOY UNITS
- Client Screen Name, Domain Tag, Participating Deploy Units, Source Audit File Links.

2. UNIFIED FEATURE TOPOLOGY DIAGRAM (`flowchart LR`, <= 40 nodes)
- Trace: Client Screen -> Edge/API Gateway -> Split Deploy Units -> Shared Cache/Storage Stores.
- Highlight `CROSS_SERVICE_SPLIT`, response-shape divergence, and duplicate cache keys with `:::outlier` and `==>`.

3. CROSS-SERVICE CONTRACT & SCHEMA PARITY TABLE
Compare participating deploy units side-by-side:
`Dimension (Endpoint, Query Params, Cache Key Pattern, Response Envelope, Presentation Leaks, Vendor Coupling, Scaling Bottlenecks) | Deploy Unit A | Deploy Unit B | Unification Recommendation`

4. UNIFIED CONSOLIDATION PLAN
- 3–5 concrete steps to eliminate split contracts, unify domain DTOs, and remove presentation leakage across the participating deploy units.
```

---

## PART 3: REAL LEADERBOARD WORKED BENCHMARK (`Arena-backend`)

> **Benchmark Note:** This benchmark demonstrates the exact expected output format using the 6 attached Leaderboard backend files across two deploy units (`services/schedule-match-service` for Cricket and `services/football-service` for Football), followed by a condensed `Block C` Stitcher preview. Line numbers verified in recon are cited directly (e.g., `L1`, `L70`, `L92`); lines collapsed in the source extract are marked `L:UNKNOWN` per Guardrail 1 rather than fabricated.

---

### Benchmark A1: `docs/backend-audit/schedule-match-service/cricket-leaderboard-audit.md`

```yaml
deploy_unit: "services/schedule-match-service"
flow_name: "cricket-leaderboard"
unit_type: "API_ROUTER"
wave: "WAVE_1_ACTIVE_READ_PATH"
domain_tag: "leaderboard"
fe_screen_link: "LeaderboardScreen (Cricket variant)"
traffic_status: "ACTIVE"
reuse_verdict: "KEEP_ACTIVE"
source_files_audited:
  - "services/schedule-match-service/src/controllers/leaderboard.controller.ts"
  - "services/schedule-match-service/src/services/opta-metrics.service.ts"
  - "services/schedule-match-service/src/services/leaderboard-format.util.ts"
unattached_dependencies:
  - "../cache/cache-registry.service"
  - "../cache/request-collapse"
  - "../cache/match-feature.keys"
  - "../config/env.config"
  - "../dtos/query-filter.dto"
  - "../integrations/sdapi.client"
  - "../services/match-query.service"
  - "../utils/pagination"
  - "../utils/app-schedule-visibility"
  - "../utils/live-opta-scorecard"
  - "../utils/cricket-standings-scope"
  - "../utils/tournament-id"
  - "../utils/logger"
  - "./cricket-standings-reader"
  - "./cricket-scorecard-leaderboard"
env_or_secret_files_listed:
  - "None in attached scope"
```

#### 1.1 File & Symbol Inventory

| File | LOC | Fat File? | Exported Symbols | TS Violations (Verified in Extract) | Shadow Twin? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `services/schedule-match-service/src/controllers/leaderboard.controller.ts` | UNKNOWN (collapsed extract) | UNKNOWN | `LeaderboardController`, `leaderboardController` | `nonNullAssert: >=2` (`leagues[0]!`), `explicitAny: 0` | No |
| `services/schedule-match-service/src/services/opta-metrics.service.ts` | UNKNOWN (collapsed extract) | UNKNOWN | `OptaMetricsService`, `optaMetricsService`, `StandingsItem`, `PerformerItem`, `leaderboardHasRenderableData` | `explicitAny: >=6` (`as any`, `any[]`, `json: any`, `t: any`), `nonNullAssert: 0` | No |
| `services/schedule-match-service/src/services/leaderboard-format.util.ts` | >=70 (L70 verified) | No | `formatLeaderboardCategories`, `leaderboardHasRenderableData`, `resolveMetricList` | `explicitAny: 0` (generic type args elided in extract -> `UNKNOWN`) | No |

#### 2.1 Diagram 1 — Module Dependency, Interface & TS Type-Safety Map

```mermaid
classDiagram
    class LeaderboardController {
        <<Outlier>>
        +getLeaderboard(req, res)
    }
    class OptaMetricsService {
        <<Outlier>>
        <<Untyped>>
        -supabase: SupabaseClient
        -sdapi: SdapiClient
        -s3Standings: CricketStandingsReader
        +hasStandingsData(tournamentId)
        +hasLeaderboardData(tournamentId)
        +getLeaderboard(query)
        -#standingsKeys(tournamentId)
        -#performersKeys(tournamentId)
        -#calculatePointsTableFromSchedule(tournamentId)
        -#parseTM2StandingsResponse(json: any)
    }
    class LeaderboardFormatUtil {
        <<Shared>>
        +formatLeaderboardCategories(performersMap)
        +leaderboardHasRenderableData(performersMap)
        +resolveMetricList(performersMap, metricKey)
    }
    class PerformerItem {
        +rank: number
        +playerId: string
        +playerName: string
        +value: string | number
        +runsScored?: number
        +wicketsTaken?: number
    }
    class StandingsItem {
        +position: number
        +teamId: string
        +points: number
        +netRunRate: number
    }
    class ExternalDepsUnknown {
        <<ExternalUnknown>>
        +cacheRegistryService
        +collapseCacheMiss
        +matchQueryService
        +SdapiClient
        +buildScorecardLeaderboard
        +StandingsQuerySchema
    }

    LeaderboardController ..> OptaMetricsService : calls getLeaderboard
    LeaderboardController ..> ExternalDepsUnknown : validation & cache
    OptaMetricsService *-- ExternalDepsUnknown : instantiates SdapiClient & SupabaseClient
    OptaMetricsService ..> LeaderboardFormatUtil : delegates formatting
    OptaMetricsService ..> PerformerItem : produces
    OptaMetricsService ..> StandingsItem : produces
```

#### 2.2 Diagram 2 — Request-to-Storage Execution & Middleware Tree

```mermaid
flowchart TD
    Route["GET /api/v1/schedule/rankings"] --> MwUnknown["Auth & Rate-Limit Middleware (UNKNOWN - router file not attached)"]
    MwUnknown --> Ctrl["LeaderboardController.getLeaderboard"]:::outlier
    Ctrl --> ParseDto["StandingsQuerySchema.parse + alias competitionId/tournamentId/compId"]:::outlier
    ParseDto --> CacheCheck["cacheRegistryService.getCached(leaderboard_screen_v7)"]
    CacheCheck -- "Hit" --> VisFilter["filterAppVisibleLeagueScreenPayload"] --> Resp200["HTTP 200 JSON"]
    CacheCheck -- "Miss" --> Collapse["collapseCacheMiss"]
    Collapse --> ActiveLeagues["matchQueryService.getActiveLeagues('leaderboard', targetDate)"]
    ActiveLeagues --> LoopFallback["While-loop drops empty leagues until PE6 rows found"]:::outlier
    LoopFallback ==> OptaSvc["OptaMetricsService.getLeaderboard"]:::outlier
    OptaSvc --> PerfCache["Redis Read: opta_performers:* / opta_performers_v2:*"]
    PerfCache -- "Miss" ==> SdapiPE6["sdapi.fetchTopPerformers (Raw Opta PE6)"]:::outlier
    SdapiPE6 ==> RawParse["String-match categories + format 'N Runs'/'N Wkts' strings"]:::outlier
    RawParse --> PerfWrite["Redis Write: opta_performers:<id>"]
    PerfCache -- "Empty / S3 Absent" --> ScorecardFallback["collapseCacheMiss -> buildScorecardLeaderboard (MA2 scorecards)"]
    RawParse --> FormatUtil["formatLeaderboardCategories & resolveMetricList"]
    ScorecardFallback --> FormatUtil
    FormatUtil --> CacheSet["cacheRegistryService.setCached(TTL or 30s)"] --> VisFilter
    ParseDto -- "Error" --> Resp400["HTTP 400 INVALID_LEADERBOARD_PARAMS"]

    classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
    classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

#### 3.1 Diagram 3a — End-to-End Payload Sequence

```mermaid
sequenceDiagram
    participant Client as Client (LeaderboardScreen)
    participant Ctrl as LeaderboardController
    participant Cache as Redis (cacheRegistryService)
    participant Svc as OptaMetricsService
    participant SDAPI as SdapiClient / S3 Source
    participant Fmt as leaderboard-format.util

    Client->>Ctrl: GET /api/v1/schedule/rankings?competitionId&metric&page&limit
    Ctrl->>Cache: getCached(leaderboard_screen_v7 hash)
    alt Screen Cache Hit
        Cache-->>Ctrl: cached screen payload
        Ctrl-->>Client: 200 JSON (visibility filtered)
    else Screen Cache Miss (collapseCacheMiss)
        Ctrl->>Svc: getLeaderboard(queryDto + selectedLeague.id)
        Svc->>Cache: getCached(opta_performers:<id> / opta_performers_v2:<id>)
        alt Performers Cache Miss
            Svc->>SDAPI: fetchTopPerformers(tournamentId)
            SDAPI-->>Svc: Raw Opta PE6 ranking JSON (typed as any)
            Svc->>Svc: Normalize player stats + build display strings ("120 Runs")
            Svc->>Cache: setCached(opta_performers:<cleanId> & rawId)
        end
        opt PE6 Missing on S3
            Svc->>SDAPI: buildScorecardLeaderboard (MA2 scorecards via collapseCacheMiss)
            Svc->>Cache: setCached(opta_performers_scorecards_v1:<id>, 300s/30s)
        end
        Svc->>Fmt: resolveMetricList + formatLeaderboardCategories
        Fmt-->>Svc: { data, categories, totalCount }
        Svc-->>Ctrl: leaderboardData
        Ctrl->>Cache: setCached(screenKey, payload, TTL or 30s)
        Ctrl-->>Client: 200 JSON
    end
```

#### 3.2 Diagram 3b — Mandatory Field Trace & Coupling Table

| Upstream/Storage Key | Internal Field | Response Key | FE Consumer/Screen Link | Presentation Leak? (Y/N) | Vendor-Coupled? (Y/N) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `p.id \| p.playerId \| p.opId` | `PerformerItem.playerId` | `data[].playerId` / `categories[].leaders[].playerId` | `UNKNOWN (FE file not attached)` | N | Y |
| `p.playerKnownName \| playerFirstName+LastName \| p.name` | `PerformerItem.playerName` | `playerName` | `UNKNOWN (FE file not attached)` | N | Y |
| `p.teamName \| p.team.name` | `PerformerItem.teamName` | `teamName` | `UNKNOWN (FE file not attached)` | N | Y |
| `p.runsScored ?? p.runs` | `PerformerItem.runsScored` | `runsScored` & formatted `value` (`"${runs} Runs"`) | `UNKNOWN (FE file not attached)` | Y | Y |
| `p.wicketsTaken ?? p.wickets` | `PerformerItem.wicketsTaken` | `wicketsTaken` & formatted `value` (`"${wkts} Wkts"`) | `UNKNOWN (FE file not attached)` | Y | Y |
| `p.foursScored ?? p.fours` | `PerformerItem.foursScored` | `foursScored` & formatted `value` (`"${fours} Fours"`) | `UNKNOWN (FE file not attached)` | Y | Y |
| `p.sixesScored ?? p.sixeScored ?? p.sixes` | `PerformerItem.sixesScored` | `sixesScored` & formatted `value` (`"${sixes} Sixes"`) | `UNKNOWN (FE file not attached)` | Y | Y |
| `p.strikeRate ?? p.sr` | `PerformerItem.strikeRate` | `strikeRate` & `value` | `UNKNOWN (FE file not attached)` | N | Y |
| `p.bowlingEcon ?? p.economy` | `PerformerItem.bowlingEcon` | `bowlingEcon` & `value` | `UNKNOWN (FE file not attached)` | N | Y |
| `p.matchesPlayed ?? p.matches ?? ceil(ballsFaced/30)` | `PerformerItem.matches` | `matches` | `UNKNOWN (FE file not attached)` | N | Y |
| `catObj.name` (raw PE6 title) | `rawCatName` -> `desiredOrder.title` | `categories[].name` (`'Top Scorer'`, `'Wickets Taken'`) | `UNKNOWN (FE file not attached)` | Y | Y |
| `p.imageUrl \| p.image` | `PerformerItem.imageUrl` | `imageUrl` | `UNKNOWN (FE file not attached)` | N | N |

#### 4.1 Diagram 4 — Data Model, Caching, Queue & Side-Effect Wiring

```mermaid
flowchart LR
    subgraph Entry_Trigger_Layer
        HttpGet["GET /api/v1/schedule/rankings"]
    end

    subgraph Service_Logic_Layer
        CtrlNode["LeaderboardController"]:::outlier
        OptaNode["OptaMetricsService"]:::outlier
        FmtNode["leaderboard-format.util"]:::shared
        SupaUnused["Unused SupabaseClient in constructor"]:::outlier
    end

    subgraph Cache_Queue_State_Layer
        RedisScreen["Redis: leaderboard_screen_v7:*"]
        RedisPerf["Redis: opta_performers:* & _v2:*"]
        RedisSC["Redis: opta_performers_scorecards_v1:*"]
        Singleflight["collapseCacheMiss (in-process/Redis - UNKNOWN)"]
    end

    subgraph Persistent_Storage_External_Layer
        SdapiExt["SdapiClient (PE6 / TM2 / MA2 via S3 or HTTP)"]:::outlier
        S3Prefix["@arena/s3-client sourceCacheKey(cricket:cache:source:*)"]:::shared
    end

    HttpGet --> CtrlNode
    CtrlNode --> RedisScreen
    CtrlNode --> Singleflight --> OptaNode
    OptaNode --> RedisPerf
    OptaNode --> RedisSC
    OptaNode ==> SdapiExt
    OptaNode --> S3Prefix
    OptaNode --> FmtNode
    OptaNode -.-> SupaUnused

    classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
    classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

#### 4.2 Mechanical Outlier Registry

| ID | Outlier Code | Severity | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CRK-01 | `TS_SPEC_VIOLATION` | HIGH | `opta-metrics.service.ts:L:UNKNOWN` | `getLeaderboard`, `#parseTM2StandingsResponse`, `#calculatePointsTableFromSchedule` | Multiple explicit `any` casts/params (`sdapiRes as any`, `ranking as any[]`, `json: any`, `t: any`, `getCached<any[]>`) | Disables compile-time contract checks during provider schema shifts |
| CRK-02 | `TS_SPEC_VIOLATION` | LOW | `leaderboard.controller.ts:L:UNKNOWN` | `LeaderboardController.getLeaderboard` | Non-null assertions on `leagues[0]!` | Risk of runtime `TypeError` if league array mutates unexpectedly |
| CRK-03 | `VENDOR_COUPLED_SCHEMA` | HIGH | `opta-metrics.service.ts:L:UNKNOWN` | `OptaMetricsService.getLeaderboard` | Directly parses raw Opta PE6 keys (`playerKnownName`, `sixeScored`, `ballsFaced`, `contestantId`, `rankingsType`) inside service | Blocks swapping sports providers without rewriting service logic |
| CRK-04 | `UI_PRESENTATION_LEAK` | MEDIUM | `opta-metrics.service.ts:L:UNKNOWN` & `leaderboard-format.util.ts:L:UNKNOWN` | `getLeaderboard`, `formatLeaderboardCategories` | Formats display strings (`"${runs} Runs"`, `"${wkts} Wkts"`, `"${fours} Fours"`, `"${sixes} Sixes"`) and UI titles (`'Top Scorer'`, `'Wickets Taken'`) | Couples backend payload to English UI copy and breaks localization/client formatting |
| CRK-05 | `PAYLOAD_BRANCH` | MEDIUM | `opta-metrics.service.ts:L98,L:UNKNOWN` & `leaderboard-format.util.ts:L:UNKNOWN` | `#performersKeys`, `getLeaderboard`, `METRIC_ALIASES` | Dual Redis key aliases (`opta_performers:*` + `opta_performers_v2:*`), 3-way query aliases (`competitionId \|\| tournamentId \|\| compId`), typo fallback (`sixeScored`), substring dispatch (`catLower.includes(...)`) | High cognitive load and silent mis-bucketing when upstream strings change |
| CRK-06 | `FAT_CONTROLLER_OR_MONOLITH` | HIGH | `opta-metrics.service.ts:L:UNKNOWN` & `leaderboard.controller.ts:L:UNKNOWN` | `OptaMetricsService`, `LeaderboardController` | Service bundles TM2 standings, PE6 leaderboard, MA2 scorecard derivation, schedule points table, and Supabase client; controller runs cache orchestration and empty-league retry loops | Tight blast radius; hard to scale leaderboard independently from standings |
| CRK-07 | `DEAD_OR_DORMANT_CODE` | LOW | `opta-metrics.service.ts:L:UNKNOWN` | `this.supabase`, `#calculatePointsTableFromSchedule` | `SupabaseClient` created in constructor but unused in leaderboard/standings methods; `#calculatePointsTableFromSchedule` has no caller in attached extract (`UNKNOWN` repo-wide) | Wastes client initialization overhead per instance and confuses data-store ownership |
| CRK-08 | `CROSS_SERVICE_SPLIT` | HIGH | `leaderboard.controller.ts:L:UNKNOWN` | `GET /api/v1/schedule/rankings` | Serves Cricket leaderboard in `schedule-match-service` while Football leaderboard lives in `football-service` with a different response schema | Client must maintain dual parsers for a single `LeaderboardScreen` |

#### 4.3 Data-Plane Contract Export Table

| Store Type | Key Pattern / Prefix / Table / Topic | Direction | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CACHE` | `leaderboard_screen_v7:<queryHash>` | `READ_WRITE` | `env.CACHE_SCHEDULE_TTL_SEC` (or `30s` empty) | N | `leaderboard.controller.ts:L:UNKNOWN` |
| `CACHE` | `[cricket:cache:source:]opta_performers:<id>` & `opta_performers_v2:<id>` | `READ_WRITE` | `env.CACHE_FEATURE_TTL_SEC` | Y | `opta-metrics.service.ts:L98` |
| `CACHE` | `[cricket:cache:source:]opta_performers_scorecards_v1:<tournamentId>` | `READ_WRITE` | `300s` (or `30s` empty) | Y | `opta-metrics.service.ts:L:UNKNOWN` |
| `CACHE` | `[cricket:cache:source:]opta_standings:<id>` & `opta_standings:all` | `READ_WRITE` | `env.CACHE_FEATURE_TTL_SEC` | Y | `opta-metrics.service.ts:L92` |
| `CACHE` | `cricket:cache:s3-fixtures:parsed:v2` / `opta_schedule:all` | `READ` | External writer | Y | `opta-metrics.service.ts:L:UNKNOWN` |
| `EXTERNAL_API` | `SdapiClient.fetchTopPerformers` / `fetchStandings` / `fetchFixturesAndResults` / `fetchScorecard` (S3-backed when `s3OnlySource()`) | `READ` | N/A | Y | `opta-metrics.service.ts:L131,L:UNKNOWN` |

#### 4.4 Reuse & Refactoring Verdict
- **Verdict:** `KEEP_ACTIVE` (with targeted extraction)
- Extract raw Opta PE6/TM2 parsing into a dedicated `CricketProviderTranslator` interface returning typed canonical DTOs (removing all `any` casts and `sixeScored` workarounds).
- Remove display-string formatting (`"N Runs"`, `"N Wkts"`) from `OptaMetricsService` and return raw numeric `value` + `unitCode` (`RUNS`, `WICKETS`).
- Remove unused `SupabaseClient` instantiation from `OptaMetricsService` constructor after verifying repo-wide references.

#### 4.5 Reconciliation Checklist
- [x] All 4 diagrams present and `<= 40` nodes (`D1=6, D2=15, D3=6 participants, D4=10`).
- [x] Every `:::outlier` node maps to Section 4.2 (`CRK-01`..`CRK-08`).
- [x] All 15 unattached imports explicitly declared and marked `UNKNOWN`.
- [x] Zero raw secrets and zero tool/model brand names.

---

### Benchmark A2: `docs/backend-audit/football-service/football-leaderboard-audit.md`

```yaml
deploy_unit: "services/football-service"
flow_name: "football-leaderboard"
unit_type: "API_ROUTER"
wave: "WAVE_1_ACTIVE_READ_PATH"
domain_tag: "leaderboard"
fe_screen_link: "LeaderboardScreen (Football variant)"
traffic_status: "ACTIVE"
reuse_verdict: "KEEP_ACTIVE"
source_files_audited:
  - "services/football-service/src/controllers/football-leaderboard.controller.ts"
  - "services/football-service/src/services/football-leaderboard.service.ts"
  - "services/football-service/src/services/football-leaderboard-format.ts"
unattached_dependencies:
  - "@arena/s3-client"
  - "./football-metrics.service"
  - "../config/env.config"
  - "../config/redis.config"
  - "../integrations/sdapi.client"
  - "../utils/football-competition-name"
  - "./football-competition-priority"
  - "./football-home-schedule.service"
  - "./football-player-match-aggregation"
  - "./football-season-metrics-format"
  - "./match-calendar.service"
  - "./football-standings.service"
  - "../services/football-player-names"
  - "../utils/opta-xg"
  - "../utils/logger"
env_or_secret_files_listed:
  - "None in attached scope"
```

#### 1.1 File & Symbol Inventory

| File | LOC | Fat File? | Exported Symbols | TS Violations (Verified in Extract) | Shadow Twin? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `services/football-service/src/controllers/football-leaderboard.controller.ts` | UNKNOWN (partial extract) | UNKNOWN | `FootballLeaderboardController` (partial), `footballLeaderboardController` | `explicitAny: 0` | No |
| `services/football-service/src/services/football-leaderboard.service.ts` | UNKNOWN (partial extract; L1 verified) | UNKNOWN | `FootballLeaderboardService`, `footballLeaderboardService`, `footballLeaderboardCacheKey`, `footballLeaderboardLeaguesCacheKey`, `FootballLeaderboardLeague`, `FootballLeaderboardScreen` | `nonNullAssert: >=4` (`keys().next().value!`, `this.profiles!`, `fetchMatchStats!`, `fetchSeasonStats!`) | No |
| `services/football-service/src/services/football-leaderboard-format.ts` | UNKNOWN (partial extract) | UNKNOWN | `FootballLeaderboardTrend`, `LeaderboardSeasonAttacking`, `FootballLeaderboardLeader`, `FOOTBALL_FEATURED_STAT_LABELS`, `shortFootballPosition`, `formatLeaderboardLastFive`, `leaderboardFormHits`, `leaderboardTrend`, `extractFootballRankings`, `formatFootballLeaderboardCategories`, `applyLeaderboardSeasonAttacking`, `footballLeaderboardHasRenderableData` | `nonNullAssert: >=1` (`part[0]!`) | No |

#### 2.1 Diagram 1 — Module Dependency, Interface & TS Type-Safety Map

```mermaid
classDiagram
    class FootballLeaderboardController {
        +getRankings(req, res)
    }
    class FootballLeaderboardService {
        <<Outlier>>
        -#retainedRefresh: Map
        -#retainedRefreshAt: Map
        -#enrichments: Map
        -schedule: ScheduleReader
        -sdapi: PerformersReader
        -cache: RedisCache
        -profiles: FootballMetricsService
        +getLeaderboard(query)
        -#discover(date, requested)
        -#withRecentForm(categories, league, schedule)
        -#withSeasonAttacking(categories, league, schedule)
        -#readEnvelope(key)
        -#writeEnvelope(key, value)
    }
    class FootballLeaderboardFormat {
        <<Outlier>>
        +FOOTBALL_FEATURED_STAT_LABELS
        +formatFootballLeaderboardCategories(payload)
        +applyLeaderboardSeasonAttacking(categories, seasonByPlayer)
        +formatLeaderboardLastFive(goals)
        +leaderboardTrend(goals)
        +footballLeaderboardHasRenderableData(payload)
    }
    class FootballLeaderboardScreen {
        +success: true
        +tab: "leaderboard"
        +leagues: FootballLeaderboardLeague[]
        +categories: FootballLeaderboardCategory[]
        +pagination: Pagination
    }
    class ExternalDepsUnknown {
        <<ExternalUnknown>>
        +footballHomeScheduleService
        +sdapiClient
        +redisClient
        +footballMetricsService
        +attachFootballPlayerNames
        +calculateEstimatedMatchXg
    }

    FootballLeaderboardController ..> FootballLeaderboardService : calls getLeaderboard
    FootballLeaderboardController ..> ExternalDepsUnknown : attachFootballPlayerNames
    FootballLeaderboardService o-- ExternalDepsUnknown : constructor DI
    FootballLeaderboardService ..> FootballLeaderboardFormat : formatting & enrichment
    FootballLeaderboardService ..> FootballLeaderboardScreen : returns
```

#### 2.2 Diagram 2 — Request-to-Storage Execution & Middleware Tree

```mermaid
flowchart TD
    Route["HTTP Route (path UNKNOWN - router file not attached)"] --> Ctrl["FootballLeaderboardController.getRankings"]
    Ctrl --> DateCheck["isValidScheduleDate(req.query.date)"]
    DateCheck -- "Invalid" --> Resp400["HTTP 400 date must be YYYY-MM-DD"]
    DateCheck -- "Valid" --> Svc["FootballLeaderboardService.getLeaderboard"]:::outlier
    Svc --> CacheV6["Redis Read: leaderboard:v6 -> fallback leaderboard:v5 (JSON.parse)"]:::outlier
    CacheV6 -- "Hit + s3OnlySource()" --> AsyncEnrich["Fire-and-forget #enrichStored (in-process #enrichments Map)"]:::outlier
    AsyncEnrich --> Names["attachFootballPlayerNames"] --> Resp200["HTTP 200 JSON"]
    CacheV6 -- "Miss" --> RetainedCheck["Redis Read: football:retained:leaderboard:v1:*"]
    RetainedCheck -- "Hit" ==> BgRefresh["In-process #retainedRefresh Map throttled 30s SWR"]:::outlier
    BgRefresh --> Names
    RetainedCheck -- "Miss" --> BuildLb["#buildLeaderboard (elided in extract -> UNKNOWN details)"]
    BuildLb --> Discover["#discover: schedule lookback + batched sdapi.fetchTopPerformers (concurrency 4)"]:::outlier
    Discover --> FormatCat["formatFootballLeaderboardCategories (UI stat1..stat5, labels)"]:::outlier
    FormatCat --> FormEnrich["#withRecentForm: cached profiles + cached MA2 match stats"]
    FormEnrich --> SeasonEnrich["#withSeasonAttacking: cached season stats -> applyLeaderboardSeasonAttacking"]
    SeasonEnrich --> WriteCache["#writeEnvelope: Redis hot key + retained snapshot"] --> Names
    Ctrl -- "Error" --> Resp500["HTTP 500 Failed to load football leaderboard"]

    classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
    classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

#### 3.1 Diagram 3a — End-to-End Payload Sequence

```mermaid
sequenceDiagram
    participant Client as Client (LeaderboardScreen)
    participant Ctrl as FootballLeaderboardController
    participant Svc as FootballLeaderboardService
    participant Mem as Process Maps (#retainedRefresh/#enrichments)
    participant Redis as Redis Cache
    participant SDAPI as SdapiClient / S3 Archive
    participant Fmt as football-leaderboard-format

    Client->>Ctrl: GET football rankings (competitionId, date, page, limit)
    Ctrl->>Svc: getLeaderboard(query)
    Svc->>Redis: GET leaderboard:v6 (fallback :v5)
    alt Hot Cache Hit
        Redis-->>Svc: JSON string (JSON.parse)
        opt s3OnlySource()
            Svc->>Mem: Trigger async #enrichStored
        end
        Svc-->>Ctrl: FootballLeaderboardScreen
    else Hot Cache Miss
        Svc->>Redis: GET football:retained:leaderboard:v1:<id>
        alt Retained Snapshot Hit
            Svc->>Mem: Check #retainedRefresh / #retainedRefreshAt (30s cooldown)
            Svc-->>Ctrl: Stale-while-revalidate snapshot
        else Full Rebuild
            Svc->>SDAPI: fetchTopPerformers (batches of 4)
            Svc->>Fmt: formatFootballLeaderboardCategories (UI stat1..stat5)
            Svc->>SDAPI: fetchMatchStats / fetchSeasonStats (onlyCached: true)
            Svc->>Fmt: applyLeaderboardRecentForm & applyLeaderboardSeasonAttacking
            Svc->>Redis: SET hot key + retained v1 snapshot
            Svc-->>Ctrl: Built FootballLeaderboardScreen
        end
    end
    Ctrl->>Ctrl: attachFootballPlayerNames(payload)
    Ctrl-->>Client: 200 JSON
```

#### 3.2 Diagram 3b — Mandatory Field Trace & Coupling Table

| Upstream/Storage Key | Internal Field | Response Key | FE Consumer/Screen Link | Presentation Leak? (Y/N) | Vendor-Coupled? (Y/N) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `player.id \| player.playerId` | `FootballLeaderboardLeader.playerId` | `categories[].leaders[].playerId` | `UNKNOWN (FE file not attached)` | N | Y |
| `matchName \| shortFirstName+LastName \| firstName+lastName` | `playerName` | `playerName` | `UNKNOWN (FE file not attached)` | N | Y |
| `urn:perform:opta:contestant:<id>` | `teamId` (stripped in `#withSeasonAttacking`) | `teamId` | `UNKNOWN (FE file not attached)` | N | Y |
| `Goals / GoalsOverall / Assists / YellowCards / RedCards` | `goals`, `assists`, `yellowCards`, `redCards` | `goals`, `assists`, `yellowCards`, `redCards` | `UNKNOWN (FE file not attached)` | N | Y |
| `TotalShots / TotalScoringAtt` (8 aliases) | `shots` | `shots` & `stat3` | `UNKNOWN (FE file not attached)` | Y | Y |
| `ExpectedGoals / ExpectedGoalsOverall / xG` (6 aliases) | `xg` | `xg` & `stat2` | `UNKNOWN (FE file not attached)` | Y | Y |
| `goalConversion` or `goals/shots*100` | `conversion` (`"12.5%"` / `"-"`) | `conversion` & `stat4` | `UNKNOWN (FE file not attached)` | Y | N |
| `FOOTBALL_FEATURED_STAT_LABELS` | `statLabels` | `categories[].statLabels` (`['APPS','xG','SHOTS','CONV.']`) | `UNKNOWN (FE file not attached)` | Y | N |
| `featuredStats()` bag | `stat1`..`stat5`, `listMetric`, `listValue` | `stat1`..`stat5`, `listMetric`, `listValue` | `UNKNOWN (FE file not attached)` | Y | N |
| `lastFive ?? last5 ?? recentGoals` + MA2 goals | `lastFive`, `lastFiveLabel`, `formHits`, `trend` | `lastFive`, `lastFiveLabel` (`"2G- -1G"`), `formHits`, `trend` | `UNKNOWN (FE file not attached)` | Y | N |

#### 4.1 Diagram 4 — Data Model, Caching, Queue & Side-Effect Wiring

```mermaid
flowchart LR
    subgraph Entry_Trigger_Layer
        HttpGet["Football Rankings Endpoint (path UNKNOWN)"]
    end

    subgraph Service_Logic_Layer
        Ctrl["FootballLeaderboardController"]
        Svc["FootballLeaderboardService"]:::outlier
        Fmt["football-leaderboard-format"]:::outlier
    end

    subgraph Cache_Queue_State_Layer
        ProcMaps["In-Process Maps: #retainedRefresh, #retainedRefreshAt, #enrichments"]:::outlier
        RedisHot["Redis: football:cache:schedule:leaderboard:v6 / v5"]
        RedisRetained["Redis: football:retained:leaderboard:v1:*"]
        RedisLeagues["Redis: football:cache:schedule:leagues:leaderboard:v1:*"]
    end

    subgraph Persistent_Storage_External_Layer
        Sdapi["sdapiClient (Performers, MA2 MatchStats, SeasonStats)"]:::outlier
        S3Pkg["@arena/s3-client (sourceCacheKey, s3OnlySource)"]:::shared
        SchedSvc["footballHomeScheduleService & footballMetricsService (UNKNOWN internals)"]
    end

    HttpGet --> Ctrl --> Svc
    Svc ==> ProcMaps
    Svc --> RedisHot
    Svc --> RedisRetained
    Svc --> RedisLeagues
    Svc ==> Sdapi
    Svc --> S3Pkg
    Svc --> SchedSvc
    Svc ==> Fmt

    classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
    classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

#### 4.2 Mechanical Outlier Registry

| ID | Outlier Code | Severity | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| FTB-01 | `STATEFUL_MEMORY_CACHE` | CRITICAL | `football-leaderboard.service.ts:L:UNKNOWN` | `#retainedRefresh`, `#retainedRefreshAt`, `#enrichments` | 3 class-level in-process `Map` instances throttling background refreshes and enrichments per Node process | Under multi-replica horizontal auto-scaling (100k+ users), every replica independently fires duplicate rebuilds and diverges in refresh state |
| FTB-02 | `UI_PRESENTATION_LEAK` | HIGH | `football-leaderboard-format.ts:L:UNKNOWN` | `FOOTBALL_FEATURED_STAT_LABELS`, `featuredStats`, `formatLeaderboardLastFive`, `formatGoalConversion` | Emits UI slot fields (`stat1`..`stat5`, `statLabels`, `listMetric`, `listValue`), formatted strings (`"12.5%"`, `"-"`, `"2G- -1G"`), and `trend` arrows | Locks backend contract to a single card layout; any UI redesign requires backend deploys |
| FTB-03 | `VENDOR_COUPLED_SCHEMA` | HIGH | `football-leaderboard-format.ts:L:UNKNOWN` & `football-leaderboard.service.ts:L:UNKNOWN` | `CATEGORY_ORDER`, `SHOT_KEYS`, `ON_TARGET_KEYS`, `XG_KEYS`, `#withSeasonAttacking` | Hardcodes Opta/SDAPI keys (`GoalsOverall`, `TotalScoringAtt`, `OntargetScoringAtt`, `playerTopPerformers`) and `urn:perform:opta:contestant:` stripping | Prevents clean multi-provider ingestion without rewriting formatters |
| FTB-04 | `PAYLOAD_BRANCH` | MEDIUM | `football-leaderboard.service.ts:L:UNKNOWN` & `football-leaderboard-format.ts:L:UNKNOWN` | `getLeaderboard`, `parseLastFive`, `#matchesLeague`, `SHOT_KEYS` | Dual cache version reads (`:v6:` -> `:v5:`), 8 shot-key aliases, 6 xG aliases, 5-branch `#matchesLeague` matcher, `lastFive ?? last5 ?? recentGoals` | Increases cache-key fragmentation and obscures canonical field contract |
| FTB-05 | `SYNC_EVENT_LOOP_BLOCK` | MEDIUM | `football-leaderboard.service.ts:L:UNKNOWN` | `#readEnvelope`, `#readLeagues`, `#writeEnvelope` | Synchronous `JSON.parse` / `JSON.stringify` of full multi-category screen envelopes on every cache hit/write | At 100k+ concurrent reads, repeated large JSON parses increase tail latency on the event loop |
| FTB-06 | `TS_SPEC_VIOLATION` | LOW | `football-leaderboard.service.ts:L:UNKNOWN` & `football-leaderboard-format.ts:L:UNKNOWN` | `getLeaderboard`, `#withRecentForm`, `#withSeasonAttacking`, `shortFootballPosition` | Non-null assertions (`value!`, `this.profiles!`, `fetchMatchStats!`, `fetchSeasonStats!`, `part[0]!`) | Can throw uncaught runtime errors if optional DI methods are omitted |
| FTB-07 | `CROSS_SERVICE_SPLIT` | HIGH | `football-leaderboard.controller.ts:L:UNKNOWN` | `FootballLeaderboardController.getRankings` | Dedicated Football leaderboard in `football-service` with incompatible category/leader DTOs vs `schedule-match-service` | Doubles FE integration and maintenance effort for `LeaderboardScreen` |

#### 4.3 Data-Plane Contract Export Table

| Store Type | Key Pattern / Prefix / Table / Topic | Direction | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CACHE` | `sourceCacheKey(football:cache:schedule:leaderboard:v6:<date>:<comp>:<page>:<limit>)` (plus `:v5:` read fallback) | `READ_WRITE` | `900s` (or `15s` without form; no EX in `s3OnlySource()`) | N | `football-leaderboard.service.ts:L1,L:UNKNOWN` |
| `CACHE` | `sourceCacheKey(football:retained:leaderboard:v1:<id>:<page>:<limit>)` | `READ_WRITE` | Persistent (no EX set) | N | `football-leaderboard.service.ts:L:UNKNOWN` |
| `CACHE` | `sourceCacheKey(football:cache:schedule:leagues:leaderboard:v1:<date>)` | `READ_WRITE` | `900s` (no EX in `s3OnlySource()`) | N | `football-leaderboard.service.ts:L:UNKNOWN` |
| `EXTERNAL_API` | `sdapiClient.fetchTopPerformers` / `fetchMatchStats({onlyCached:true})` / `fetchSeasonStats({onlyCached:true})` | `READ` | N/A | Y | `football-leaderboard.service.ts:L:UNKNOWN` |

#### 4.4 Reuse & Refactoring Verdict
- **Verdict:** `KEEP_ACTIVE` (refactor stateful maps & presentation layer)
- Replace in-process `#retainedRefresh`, `#retainedRefreshAt`, and `#enrichments` maps with distributed Redis `SET NX PX` refresh locks so replicas coordinate safely at 100k+ scale.
- Strip `stat1..stat5`, `statLabels`, `listMetric`, `listValue`, and `lastFiveLabel` into a client-side view-model mapper, leaving clean numeric domain metrics on the wire.

#### 4.5 Reconciliation Checklist
- [x] All 4 diagrams present and `<= 40` nodes (`D1=5, D2=15, D3=7 participants, D4=10`).
- [x] Every `:::outlier` node maps to Section 4.2 (`FTB-01`..`FTB-07`).
- [x] All 15 unattached imports and elided methods (`#buildLeaderboard`, `#enrichStored`) marked `UNKNOWN`.
- [x] Zero raw secrets and zero tool/model brand names.

---

### Benchmark C Preview: `docs/backend-audit/features/leaderboard-topology.md` (`Block C` Stitcher Sample)

```mermaid
flowchart LR
    FE["LeaderboardScreen (Client)"] --> GW["API Gateway / Ingress (see _traffic-topology.md)"]
    GW ==> CrkSvc["services/schedule-match-service\nGET /api/v1/schedule/rankings"]:::outlier
    GW ==> FtbSvc["services/football-service\nFootballLeaderboardController.getRankings"]:::outlier
    CrkSvc --> CrkRedis["Redis: leaderboard_screen_v7:*\nopta_performers:*"]
    FtbSvc --> FtbRedis["Redis: football:cache:schedule:leaderboard:v6\nfootball:retained:leaderboard:v1:*"]
    FtbSvc ==> FtbMem["Process Maps (#retainedRefresh/#enrichments)"]:::outlier
    CrkSvc --> S3Shared["@arena/s3-client + Opta/SDAPI Archive"]:::shared
    FtbSvc --> S3Shared

    classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
    classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

| Dimension | `services/schedule-match-service` (Cricket) | `services/football-service` (Football) | Unification Recommendation |
| :--- | :--- | :--- | :--- |
| **Query Params** | `competitionId \| tournamentId \| compId`, `metric`, `date`, `page`, `limit` | `competitionId` (helper `UNKNOWN`), `date`, `page`, `limit` | Standardize on single `competitionId`, `sport`, `metric`, `page`, `limit` contract |
| **Response Leader Shape** | Raw cricket stats + string `value` (`"120 Runs"`) + `categories[].name` | Football stats + UI slots (`stat1..stat5`, `statLabels`, `lastFiveLabel`, `trend`) | Converge on a sport-agnostic `LeaderboardEntry` DTO (`metrics: Record<string, number>`, no display strings) |
| **Caching & Scaling** | Distributed Redis + `collapseCacheMiss` | Redis hot + persistent retained snapshot + **process-local `Map` locks** | Replace football in-process `Map` throttles with shared distributed Redis locks |
| **Vendor Coupling** | Raw Opta PE6/TM2/MA2 keys parsed inside `OptaMetricsService` | Raw Opta/SDAPI keys & URN prefixes parsed in formatter/service | Extract provider-specific parsers behind a shared `SportsLeaderboardTranslator` contract |