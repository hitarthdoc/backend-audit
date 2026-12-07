# notification-publisher.ts — services/ingestion-service audit

```yaml
deploy_unit: "services/ingestion-service"
flow_name: "module-services-ingestion-service-src-services-notifications-notification-publisher"
unit_type: SHARED_PACKAGE
wave: WAVE_2_DORMANT_INGESTION
domain_tag: notification-publisher
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "services/ingestion-service/src/services/notifications/notification-publisher.ts"
unattached_dependencies:
  - "services/ingestion-service/src/services/notifications/notification-publisher.ts:L1 \u2192 ../cache/redis.client.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/notifications/notification-publisher.ts:L2 \u2192 ./notification-state.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/notifications/notification-publisher.ts:L3 \u2192 ./notification-event.types.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/notifications/notification-publisher.ts:L4 \u2192 ../opta/parsers/c1-fixtures-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/notifications/notification-publisher.ts:L5 \u2192 ../opta/opta.types.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/notifications/notification-publisher.ts:L6 \u2192 ../opta/opta-status-map.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/notifications/notification-publisher.ts:L7 \u2192 ../opta/scorecard.types.js \u2014 UNKNOWN (file not attached)"
  - "services/ingestion-service/src/services/notifications/notification-publisher.ts:L8 \u2192 ../../config/logger.js \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [ingestion-service--module-services-ingestion-service-src-services-notifications-notification-publisher-audit.txt](../evidence/ingestion-service--module-services-ingestion-service-src-services-notifications-notification-publisher-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/ingestion-service/src/services/notifications/notification-publisher.ts | 280 | N | L42 \| function \| publish; L67 \| function \| checkC14Notifications; L179 \| function \| checkC1Notifications; L204 \| function \| checkC50Notifications | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/ingestion-service/src/services/notifications/notification-publisher.ts:L12 NOTIFIABLE_STATUSES: populated const Set treated as lookup data, not an authoritative cross-request cache.
- services/ingestion-service/src/services/notifications/notification-publisher.ts:L32 PRE_MATCH_NOTIFIABLE: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["notification-publisher.ts"]
 class M0 {
  <<Outlier>>
  +checkC14Notifications() FAT_111_LOC
  +checkC50Notifications() FAT_76_LOC
  +checkC1Notifications()
  +enrichAudienceFields()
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
 Module["notification-publisher.ts"]:::outlier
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
| CACHE | pubRedis.publish(cacheKey.notificationEvents()) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/notifications/notification-publisher.ts:L44 |
| CACHE | redis.del(htKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/notifications/notification-publisher.ts:L240 |
| CACHE | redis.del(htKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/notifications/notification-publisher.ts:L247 |
| CACHE | redis.del(htKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/notifications/notification-publisher.ts:L257 |
| CACHE | redis.del(htKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/notifications/notification-publisher.ts:L260 |
| CACHE | redis.set(maidenKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/notifications/notification-publisher.ts:L268 |
| CACHE | redis.get(maidenKey) | READ | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/notifications/notification-publisher.ts:L273 |
| CACHE | redis.del(maidenKey) | WRITE | UNKNOWN (file not attached) | N | services/ingestion-service/src/services/notifications/notification-publisher.ts:L277 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A336-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ingestion-service/src/services/notifications/notification-publisher.ts:L67 | checkC14Notifications | 111 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |

Diagram outlier parity: Module/Logic maps to A336-01. 

## 5.1. Reuse and refactoring verdict

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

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
| services/ingestion-service/src/services/notifications/notification-publisher.ts | 781d68efc9e01308a33fd6ff7507a22060ac553ee14b7ca5b0c7b59843b3df27 |
