# Backend Developer Execution & Diagram Reading Guide

This manual explains how to run the automated Backend Architecture Audit Pipeline locally, verify each generated Markdown audit before committing, and read the 4 standardized Mermaid diagrams and outlier codes.

---

## 1. Prerequisites & Repo-Root Invocation Rule

1. **Always run commands from the repository root** (`Arena-backend/`). Running `tools/backend_prescan.ts` from inside an individual service subfolder can fail `typescript` module resolution because services mix CommonJS and ESM configurations.
2. **Zero external dependencies:** `tools/backend_prescan.ts` uses only Node.js built-ins (`node:fs`, `node:path`) and the repository's installed `typescript` compiler API. No extra installation is required.
3. **Never inspect or paste `.env*` file contents** into any chat window or commit. The pre-scanner lists `.env*` file paths without opening them and automatically redacts suspected hardcoded credentials as `[REDACTED_LEN_N]`.

---

## 2. Recommended Execution Workflow (Wave 0 -> Wave 1 -> Wave 2 -> Rollup)

Execute audits in this order so every downstream audit has ground-truth traffic and shared-package context:

| Wave | Scope | Prompt Block | Output Path |
| :--- | :--- | :--- | :--- |
| **Wave 0 (Foundation)** | Ingress configs (`infra/nginx`) + `services/api-gateway` | `Block W0` | `docs/backend-audit/_traffic-topology.md` |
| **Wave 0 (Shared Core)** | `packages/s3-client`, `shared/*` | `Block A-Shared` | `docs/backend-audit/packages/<pkg>-audit.md` |
| **Wave 1 (Active Read Path)** | Active user-facing flows across `football-service`, `schedule-match-service`, `core-data-service`, `search-analytics-service`, `chat-community-service`, `realtime-sse-service`, `live-push-service`, `ai-gen-service` | `Block A` | `docs/backend-audit/<deploy-unit>/<flow>-audit.md` |
| **Wave 2 (Dormant / Ingestion)** | Paused webhooks, cron workers, `ingestion-service`, `ingestion-service-legacy`, root `src/` monolith, `arena-edge-functions` | `Block A` or `Block A-Shared` | `docs/backend-audit/<deploy-unit>/<flow>-audit.md` or `docs/backend-audit/edge-functions/<fn>-audit.md` |
| **Tier 3 (Master Rollup)** | Run after every completed batch of 3–5 audits | `Block B` | `docs/backend-audit/_index.md` |
| **Tier 3 (Feature Stitch)** | Run ONLY for client screens spanning 2+ deploy units (e.g., Leaderboard, Home Schedule, Live Match) | `Block C` | `docs/backend-audit/features/<feature>-topology.md` |

---

## 3. Step-by-Step Developer Execution

### Step 1: Run `tools/backend_prescan.ts` on One Flow
Pass only the files or module folder belonging to **one flow in one deploy unit** (`MAX_UNITS = 1`):

```bash
# Example: Cricket Leaderboard flow inside schedule-match-service
npx tsx tools/backend_prescan.ts \
  services/schedule-match-service/src/controllers/leaderboard.controller.ts \
  services/schedule-match-service/src/services/opta-metrics.service.ts \
  services/schedule-match-service/src/services/leaderboard-format.util.ts \
  --out prescan.txt

# Example: Shared package scan
npx tsx tools/backend_prescan.ts packages/s3-client/src --out prescan.txt

# Example: Print directly to terminal instead of writing a file
npx tsx tools/backend_prescan.ts services/api-gateway/src/routes --stdout
```

**Supported CLI Flags:**
- `--out <path>`: Write UTF-8 report to `<path>` (default: `prescan.txt`).
- `--stdout`: Write report to standard output instead of a file.
- `--include-tests`: Include `*.test.*`, `*.spec.*`, and `tests/**` files (excluded by default).
- `--root <dir>`: Override repository root for relative path reporting (default: current working directory).

### Step 2: Check Missing Relative Imports
Open `prescan.txt` and inspect `BATCH_CROSS_FILE_IMPORTS -> Relative Imports Outside Scanned Batch`.
- If a critical collaborator (e.g., a formatter or repository called directly in the hot path) is listed there, add it to the command and re-run `backend_prescan.ts`.
- Leave distant shared utilities or unrelated services unattached; the prompt template will mechanically mark them as `UNKNOWN (file not attached)` instead of guessing.

### Step 3: Run the Appropriate Prompt Block
1. Open `01-Backend-AI-Audit-Prompt-Template.md`.
2. Copy **Part 1 (Constants & Guardrails)** + the single block you need (`Block W0`, `Block A`, `Block A-Shared`, `Block B`, or `Block C`).
3. Attach `prescan.txt` and the exact source files scanned in Step 1 (for `Block B` and `Block C`, attach ONLY existing audit `.md` files—never raw code).
4. Save the output to the exact target path under `docs/backend-audit/`.

### Step 4: Pre-Commit Verification Checklist
Before opening a pull request with a new audit `.md` file, verify all 6 items:
1. **Mermaid Renders Cleanly:** Preview the `.md` file in your Markdown viewer and confirm all 4 diagrams render with zero syntax errors.
2. **Node Cap Respected:** Every diagram has `<= 40` nodes.
3. **Outlier Parity:** Every red `:::outlier` node in Diagrams 2 and 4 has a corresponding row in Section 4.2 (`Mechanical Outlier Registry`).
4. **Honest `UNKNOWN` Labels:** Unattached files are marked `UNKNOWN (file not attached)` with zero guessed table names or method behaviors.
5. **Secret Safety:** Zero raw API keys, JWTs, passwords, or `.env*` values appear anywhere in the `.md` file; every `HARDCODED_SECRET` shows `[REDACTED_LEN_N]`.
6. **Index Updated:** Run `Block B` after your batch so `_index.md` reflects the new audit and its Data-Plane Contract rows.

---

## 4. Plain-English Anatomy of the 4 Standardized Diagrams

### Diagram 1: Module Dependency, Interface & TS Type-Safety Map (`classDiagram`)
Shows **code structure and typing health**—who depends on whom and where type safety breaks down.

| Visual Element | Meaning |
| :--- | :--- |
| `A *-- B` | **Composition:** `A` instantiates and owns `B` internally (tight coupling). |
| `A o-- B` | **Injection:** `B` is passed into `A` via constructor/parameter (easier to test/swap). |
| `A <|-- B` | **Inheritance / Implementation:** `B` extends or implements `A`. |
| `A ..> B` | **Dependency / Call:** `A` invokes functions or reads types from `B`. |
| `<<Outlier>>` | Module contains one or more architectural or scaling violations. |
| `<<Shared>>` | Reusable formatter, helper, or shared workspace package. |
| `<<Untyped>>` | Contains explicit `any`, double casts, or suppressed type checks. |
| `<<ExternalUnknown>>` | Referenced import was outside the scanned batch (`UNKNOWN`). |

### Diagram 2: Request-to-Storage Execution & Middleware Tree (`flowchart TD`)
Reads **top to bottom**—tracks how a request, webhook, or scheduled tick enters the deploy unit, passes through guards, and hits downstream stores.

| Visual Element | Meaning |
| :--- | :--- |
| Normal arrow (`-->`) | Standard control flow or normal read/write call. |
| Thick arrow (`==>`) | **Hot-path outlier transition** (e.g., uncached object-storage read, stateful map lock, vendor-coupled parse). |
| Red box (`:::outlier`) | Component with a logged violation in Section 4.2. |
| Blue box (`:::shared`) | Clean shared package or reusable utility boundary. |

### Diagram 3: Payload Transformation & Frontend Coupling (`sequenceDiagram` + Table 3b)
Tracks **data shape changes over time** across caches, providers, and formatters, paired with the **3b Field Trace Table**.
- **How to use Table 3b:** Scan the last two columns first (`Presentation Leak?` and `Vendor-Coupled?`).
  - `Presentation Leak? = Y` means the backend is doing client UI work (formatting `"120 Runs"`, `"12.5%"`, `stat1..stat5`, or hex/gradient colors).
  - `Vendor-Coupled? = Y` means raw external provider keys or URNs are leaking past the ingestion boundary instead of passing through a canonical translator.

### Diagram 4: Data Model, Caching, Queue & Side-Effect Wiring (`flowchart LR`)
Reads **left to right** across 4 fixed architectural swimlanes designed to expose **100k+ concurrent-user scaling bottlenecks**:
1. **`Entry_Trigger_Layer`:** HTTP endpoints, webhooks, cron timers, queue consumers, or edge triggers.
2. **`Service_Logic_Layer`:** Controllers, orchestrators, formatters, and domain services.
3. **`Cache_Queue_State_Layer`:** Distributed caches, message queues, **and process-local memory/disk caches** (flagged red because they break multi-replica auto-scaling).
4. **`Persistent_Storage_External_Layer`:** Object storage buckets, relational databases, and third-party APIs.

---

## 5. Mechanical Outlier Registry Reference

| Outlier Code | What It Detects | Why It Matters at 100k+ Scale | Typical Fix |
| :--- | :--- | :--- | :--- |
| `TS_SPEC_VIOLATION` | `any`, `@ts-ignore`, `as unknown as`, CJS in `.ts`, untyped params, `!.` | Silent runtime crashes during refactors and TS upgrades | Replace with strict interfaces/schemas and runtime guards |
| `SHADOW_JS_TS_TWIN` | Both `foo.ts` and `foo.js`/`.cjs`/`.mjs` in the same folder | Runtime executes stale `.js` instead of edited `.ts` | Delete obsolete `.js` twin and standardize build output |
| `S3_HOT_PATH_BLOCKER` | Uncached/unstreamed remote object-storage I/O inside user HTTP requests | High tail latency, bandwidth cost spikes, and throttling under load | Serve from distributed cache or pre-hydrated snapshots |
| `SYNC_EVENT_LOOP_BLOCK` | `*Sync` FS/zlib/process calls or large `JSON.parse` on main thread | Freezes Node event loop for all concurrent requests on the instance | Switch to async streaming APIs or worker threads |
| `VENDOR_COUPLED_SCHEMA` | Raw provider keys/URNs read in controllers/services or sent to clients | Locks entire platform to one sports data vendor | Introduce a provider-agnostic domain translator layer |
| `UI_PRESENTATION_LEAK` | Backend emitting `"N Runs"`, `stat1..stat6`, `gradient`, `lastFiveLabel` | Forces backend deploys for UI tweaks and breaks localization | Return typed raw metrics; format in client view-models |
| `STATEFUL_MEMORY_CACHE` | Module/class `Map`/`Set`/LRU or local disk cache in HTTP services | Inconsistent state and thundering herds across auto-scaled replicas | Move shared cache/locks to distributed Redis |
| `DEAD_OR_DORMANT_CODE` | Unmounted routes, mode-gated 409 endpoints, paused crons/webhooks | Hidden maintenance debt or reusable assets buried in monolith | Document fully and apply a Reuse Verdict (extract, refactor, or retire) |
| `FAT_CONTROLLER_OR_MONOLITH` | File `>= 350` LOC, function `>= 60` LOC, or mixed-concern controllers | High bug density and impossible independent scaling | Split transport, validation, orchestration, and data access |
| `PAYLOAD_BRANCH` | Multi-hop `??`/`\|\|` chains, `v5`/`v6` key swaps, substring dispatch | Fragile contracts and cache fragmentation | Normalize at ingestion edge into one versioned canonical schema |
| `HARDCODED_SECRET` | Suspected credentials, keys, or auth URIs in source (redacted) | Credential leakage via repo history or logs | Rotate secret immediately and inject via secrets manager / env |
| `CROSS_SERVICE_SPLIT` | 2+ active services serving the same FE screen with divergent schemas | Duplicated FE parsing and inconsistent caching | Align DTOs via `Block C` feature topology and converge contracts |
| `STRANGLER_SHADOW` | Legacy monolith or legacy service duplicating an extracted service | Confusing ownership and accidental fallback regressions | Verify via `_traffic-topology.md` and decommission legacy route |
| `COPY_PASTE_DRIFT` | Identical helpers duplicated across multiple deploy units | Bug fixes applied to one service silently miss others | Extract single source of truth into `packages/*` or `shared/*` |

---

## 6. Standard Output Folder Layout

```text
docs/backend-audit/
├── _index.md                                # Master rollup + Data-Plane Contract Registry (Block B)
├── _traffic-topology.md                     # Wave 0 Ingress & Gateway Traffic Map (Block W0)
├── templates/
│   ├── 01-Backend-AI-Audit-Prompt-Template.md
│   └── 02-Backend-Developer-Execution-and-Diagram-Guide.md
├── features/
│   └── <feature-name>-topology.md           # Optional multi-service FE-to-BE stitcher (Block C)
├── packages/
│   └── <package-name>-audit.md              # Shared workspace packages (Block A-Shared)
├── edge-functions/
│   └── <function-name>-audit.md             # Serverless edge functions (Block A-Shared)
└── <deploy-unit>/                           # e.g., football-service/, schedule-match-service/, root-monolith/
    └── <flow-name>-audit.md                 # Atomic Tier 1 flow audits (Block A)
```