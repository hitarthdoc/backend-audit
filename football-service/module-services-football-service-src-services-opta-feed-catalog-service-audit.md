# opta-feed-catalog.service.ts — services/football-service audit

```yaml
deploy_unit: "services/football-service"
flow_name: "module-services-football-service-src-services-opta-feed-catalog-service"
unit_type: SHARED_PACKAGE
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: catalog-assets
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "services/football-service/src/services/opta-feed-catalog.service.ts"
unattached_dependencies:
  - "services/football-service/src/services/opta-feed-catalog.service.ts:L1 \u2192 ./opta-f50-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-feed-catalog.service.ts:L2 \u2192 ./opta-f24-parser.service \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-feed-catalog.service.ts:L3 \u2192 ./f24-completion \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-feed-catalog.service.ts:L6 \u2192 ../config/env.config \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-feed-catalog.service.ts:L7 \u2192 ../dtos/opta-archive.dto \u2014 UNKNOWN (file not attached)"
  - "services/football-service/src/services/opta-feed-catalog.service.ts:L11 \u2192 ../integrations/opta-archive-source \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [football-service--module-services-football-service-src-services-opta-feed-catalog-service-audit.txt](../evidence/football-service--module-services-football-service-src-services-opta-feed-catalog-service-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/football-service/src/services/opta-feed-catalog.service.ts | 277 | N | L38 \| class \| OptaFeedCatalogService; L242 \| function \| detectFeedFromKey; L248 \| function \| detectFixtureIdsFromKey; L253 \| function \| detectFeed; L264 \| function \| detectFixtureIds; L276 \| const \| optaFeedCatalogService | 0/0/0/1/0/0 | N |

## 1.2 Pre-flight verification log

- services/football-service/src/services/opta-feed-catalog.service.ts:L16 knownFeeds: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/opta-feed-catalog.service.ts:L21 replayFeeds: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/football-service/src/services/opta-feed-catalog.service.ts:L26 latestOnlyFeeds: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["opta-feed-catalog.service.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +selectReplayObjects()
  +detectFixtureIds()
  +detectFeed()
  +sampleTimeline()
 }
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
 Module["opta-feed-catalog.service.ts"]:::outlier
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

## 4. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | this.availabilityCache.get(fixtureId) | READ | UNKNOWN (file not attached) | N | services/football-service/src/services/opta-feed-catalog.service.ts:L56 |
| CACHE | this.availabilityCache.set(fixtureId) | WRITE | UNKNOWN (file not attached) | N | services/football-service/src/services/opta-feed-catalog.service.ts:L65 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A233-01 | TS_SPEC_VIOLATION | LOW | services/football-service/src/services/opta-feed-catalog.service.ts:L225 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A233-02 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/opta-feed-catalog.service.ts:L28 | firstAndLatestFeeds, availabilityCache, availabilityChecks | 3 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |

Diagram outlier parity: Module/Logic maps to A233-01, A233-02. State maps to A233-02.

## 5.1. Reuse and refactoring verdict

REUSE_VERDICT: `N/A`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 6. Reconciliation

- [x] Diagram nodes: D1=2, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/football-service/src/services/opta-feed-catalog.service.ts | 4b2f87b32f237942d203631e472ec8752c58f3cdc693385084dc3a45306e318c |
