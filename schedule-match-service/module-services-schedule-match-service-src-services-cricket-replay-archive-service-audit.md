# cricket-replay-archive.service.ts — services/schedule-match-service audit

```yaml
deploy_unit: "services/schedule-match-service"
flow_name: "module-services-schedule-match-service-src-services-cricket-replay-archive-service"
unit_type: SHARED_PACKAGE
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: cricket-replay-archive-service
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "services/schedule-match-service/src/services/cricket-replay-archive.service.ts"
unattached_dependencies:
  - "services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L1 \u2192 ./cricket-ads/source.js \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L3 \u2192 ../utils/cricket-replay-delivery.js \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L4 \u2192 ../integrations/opta-archive/c14-scorecard-parser.js \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L5 \u2192 ../utils/cricket-pre-gev.js \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L8 \u2192 ../config/env.config.js \u2014 UNKNOWN (file not attached)"
  - "services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L9 \u2192 ./cricket-replay-identity.js \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [schedule-match-service--module-services-schedule-match-service-src-services-cricket-replay-archive-service-audit.txt](../evidence/schedule-match-service--module-services-schedule-match-service-src-services-cricket-replay-archive-service-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/schedule-match-service/src/services/cricket-replay-archive.service.ts | 513 | Y | L18 \| type \| CricketArchiveStorage; L83 \| function \| parseArchivedCricketBall; L165 \| function \| archiveCommentaryFinished; L174 \| class \| CricketReplayArchiveService; L512 \| const \| cricketReplayArchiveService | 4/0/1/7/0/0 | N |

## 1.2 Pre-flight verification log

- services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L80 wicketIds: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["cricket-replay-archive.service.ts"]
 class M0 {
  <<Outlier>>
  <<Untyped>>
  +parseArchivedCricketBall()
  +mapLimited()
  +archiveCommentaryFinished()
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
 Module["cricket-replay-archive.service.ts"]:::outlier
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
| EXTERNAL_API | this.client.send(new ListObjectsV2Command({ Bucket: this.bucket, Prefix: prefix, Delimiter: '/', ContinuationToken: token })) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L32 |
| EXTERNAL_API | this.client.send(new GetObjectCommand({ Bucket: this.bucket, Key: key, Range: 'bytes=0-8191' })) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L46 |
| EXTERNAL_API | this.client.send(new ListObjectsV2Command({ Bucket: this.bucket, Prefix: prefix, ContinuationToken: token })) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L53 |
| EXTERNAL_API | this.client.send(new GetObjectCommand({ Bucket: this.bucket, Key: key })) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L70 |
| CACHE | redisClient.get(sourceCacheKey(ˋcricket:replay:provider-id:${id}ˋ)) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L193 |
| CACHE | this.cache.get(matchId) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L278 |
| CACHE | this.cache.set(matchId) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L286 |
| CACHE | this.informationCache.get(id) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L343 |
| CACHE | this.informationCache.set(id) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L354 |
| CACHE | this.commentaryCache.get(id) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L371 |
| CACHE | this.commentaryCache.set(id) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L375 |
| CACHE | this.commentaryCache.set(id) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L421 |
| CACHE | redisClient.get(sourceCacheKey(COMMENTARY_STORED_PREFIX + id)) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L444 |
| CACHE | redisClient.set(sourceCacheKey(COMMENTARY_STORED_PREFIX + id)) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L455 |
| CACHE | redisClient.get(sourceCacheKey(ˋcricket:replay:archive-folders:${matchId}ˋ)) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L466 |
| CACHE | this.objectsCache.get(e.key) | READ | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L497 |
| CACHE | this.objectsCache.set(e.key) | WRITE | UNKNOWN (file not attached) | N | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L502 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A421-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L1 | cricket-replay-archive.service.ts | 513 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A421-02 | TS_SPEC_VIOLATION | LOW | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L313 | source type boundary | EXPLICIT_ANY=4; DOUBLE_CAST=1; NON_NULL_ASSERT=7 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A421-03 | STATEFUL_MEMORY_CACHE | MEDIUM | services/schedule-match-service/src/services/cricket-replay-archive.service.ts:L175 | cache, objectsCache, pending, identities, matchFolders, summaryPending, informationCache, pendingInformation, commentaryObjects, commentaryCache, pendingCommentary | 11 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |

Diagram outlier parity: Module/Logic maps to A421-01, A421-02, A421-03. State maps to A421-03.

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
| services/schedule-match-service/src/services/cricket-replay-archive.service.ts | f834dd2baac1d3af31c9537fce9c82ae63f1037c5a3db6c38f2471f5c253e6f3 |
