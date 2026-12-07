# parser.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "module-services-football-service-src-services-gev-engine-parser"
unit_type: SHARED_PACKAGE
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: gev-playback
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "services/football-service/src/services/gev-engine/parser.ts"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--module-services-football-service-src-services-gev-engine-parser-audit.txt](../evidence/football-service--module-services-football-service-src-services-gev-engine-parser-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/services/gev-engine/parser.ts | 178 | N | L7 \| const \| PITCH_LENGTH; L8 \| const \| PITCH_WIDTH; L9 \| const \| PITCH_HALF_LENGTH; L10 \| const \| PITCH_HALF_WIDTH; L12 \| const \| QUAL_LONG_BALL; L13 \| const \| QUAL_CHIPPED; L14 \| const \| QUAL_OWN_GOAL; L15 \| const \| QUAL_OWN_GOAL_FLAG; L16 \| const \| QUAL_DIR; L17 \| const \| QUAL_TARGET_X; L18 \| const \| QUAL_TARGET_Y; L19 \| const \| QUAL_LINEUP_PLAYERS; L20 \| const \| QUAL_LINEUP_POSITIONS; L21 \| const \| QUAL_LINEUP_SHIRTS; L22 \| const \| QUAL_LINEUP_SLOTS; L24 \| const \| EVENT_TYPE_PASS; L25 \| const \| EVENT_TYPE_FOUL; L26 \| const \| EVENT_TYPE_OUT; L27 \| const \| EVENT_TYPE_CORNER; L28 \| const \| EVENT_TYPE_GOAL; L29 \| const \| EVENT_TYPE_AERIAL; L30 \| const \| EVENT_TYPE_CARD; L31 \| const \| EVENT_TYPE_PLAYER_OFF; L32 \| const \| EVENT_TYPE_PLAYER_ON; L33 \| const \| EVENT_TYPE_CONDITION_CHANGE; L34 \| const \| EVENT_TYPE_PERIOD_END; L35 \| const \| EVENT_TYPE_PERIOD_START; L36 \| const \| EVENT_TYPE_TEAM_SETUP; L37 \| const \| EVENT_TYPE_COLLECTION_END; L38 \| const \| EVENT_TYPE_FORMATION_CHANGE; L39 \| const \| EVENT_TYPE_DELETED; L40 \| const \| EVENT_TYPE_INJURY_TIME; L42 \| const \| PERIOD_PREMATCH; L45 \| function \| isGameplayEvent; L72 \| function \| eventTypeName; L78 \| function \| isBallEvent; L83 \| function \| isDeadBallEvent; L88 \| function \| isNotableEvent; L92 \| type \| AttackDirection; L94 \| function \| attackDirectionFromOpta; L101 \| type \| NormalizedEvent; L120 \| function \| hasTarget; L124 \| type \| LineupPlayer; L133 \| function \| isStarter; L137 \| type \| MatchContext; L159 \| function \| normalizeCoord; L171 \| function \| canonicalDirection; L175 \| function \| startingXi | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/football-service/src/services/gev-engine/parser.ts:L76 BALL_EVENTS: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/gev-engine/parser.ts:L87 NOTABLE_EVENTS: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["parser.ts"]
 class M0 {
  +isGameplayEvent()
  +normalizeCoord()
  +attackDirectionFromOpta()
  +eventTypeName()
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
 Module["parser.ts"]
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

## 4. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| EXTERNAL_API | UNKNOWN (file not attached); no direct store call established | READ | N/A | N | N/A |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| None | N/A | N/A | N/A | N/A | No verified structural outlier in this scope | Runtime behavior not certified |

Diagram outlier parity: No outlier nodes. 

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
| services/football-service/src/services/gev-engine/parser.ts | c6218573b84d1c7a871007a2aba80b9f0540c11cf716ce964b4e98cb6e465b08 |
