# analysis.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "module-services-football-service-src-services-gev-reference-analysis"
unit_type: SHARED_PACKAGE
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: gev-playback
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "services/football-service/src/services/gev-reference/analysis.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--module-services-football-service-src-services-gev-reference-analysis-audit.txt](../evidence/football-service--module-services-football-service-src-services-gev-reference-analysis-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/services/gev-reference/analysis.ts | 1509 | Y | L14 \| const \| ROLE; L23 \| const \| PITCH; L30 \| const \| ANALYSIS; L93 \| function \| laneIndex; L102 \| function \| laneBand; L111 \| function \| laneCenterY; L124 \| function \| clamp01; L129 \| function \| distance; L136 \| function \| formationLabel; L163 \| function \| detectMidfieldBanks; L237 \| function \| detectMidfieldBank; L246 \| function \| attackingCandidates; L269 \| function \| selectCoverPair; L335 \| function \| selectCoverMarkers; L417 \| function \| passLaneClear; L432 \| function \| evaluateThreats; L514 \| function \| convexHull; L545 \| function \| polygonArea; L578 \| function \| buildDangerZone; L603 \| function \| isOnBall; L614 \| function \| xtAt; L625 \| function \| xtGain; L630 \| function \| shotXg; L641 \| function \| predictPosition; L651 \| function \| arrivalTime; L665 \| function \| passFan; L708 \| function \| corridorClearance; L735 \| function \| spaceControl; L758 \| function \| backLineStats; L784 \| function \| threatGrammar; L806 \| function \| crossZone; L824 \| function \| splitUnits; L860 \| function \| attackLaneState; L1010 \| function \| attackChannels; L1129 \| const \| VISION; L1169 \| function \| visionFalloff; L1177 \| function \| visionProfile; L1224 \| function \| visionBlockers; L1243 \| function \| visionCone; L1342 \| function \| raycastVision; L1447 \| const \| OFFSIDE; L1453 \| function \| offsideLineVisible; L1482 \| function \| applyRoles; L1489 \| function \| unitCentroid; L1501 \| function \| shapeTriangle | 2/1/0/0/0/103 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["analysis.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +attackLaneState() FAT_113_LOC
  +raycastVision() FAT_92_LOC
  +attackChannels() FAT_90_LOC
  +visionCone() FAT_82_LOC
 }
```

Dependency nodes correspond to actual source files. Composition/injection is not inferred from import syntax. Exported methods and source line/LOC ranges are retained verbatim in the isolated prescan.

## 3. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Shared API or edge invocation"]
 end
 subgraph Service_Logic_Layer
 Module["analysis.ts"]:::outlier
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
| EXTERNAL_API | UNKNOWN (file not attached); no direct store call established | READ | N/A | N | N/A |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A219-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/football-service/src/services/gev-reference/analysis.ts:L1 | analysis.ts | 1509 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A219-02 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/gev-reference/analysis.ts:L860 | source type boundary | EXPLICIT_ANY=2; TS_IGNORE=1; UNTYPED_PARAMS=103 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A219-01, A219-02. 

## 5.1. Reuse and refactoring verdict

REUSE_VERDICT: `N/A`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 6. Reconciliation

- [x] Diagram nodes: D1=1, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/football-service/src/services/gev-reference/analysis.ts | 920179fa6cbda16b40c2882ecfd9058c4f12a7544c1459e84ac0df131c4eaf81 |
