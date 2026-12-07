# build-scrape-catalog-overlay.cjs — scripts audit

```yaml
deploy_unit: "scripts"
flow_name: "module-scripts-build-scrape-catalog-overlay"
unit_type: SHARED_PACKAGE
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: catalog-assets
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "scripts/build-scrape-catalog-overlay.cjs"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [scripts--module-scripts-build-scrape-catalog-overlay-audit.txt](../evidence/scripts--module-scripts-build-scrape-catalog-overlay-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| scripts/build-scrape-catalog-overlay.cjs | 223 | N | None | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| N/A | Internal/shared contract | No fabricated HTTP route | Exported API above |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["build-scrape-catalog-overlay.cjs"]
 class M0 {
  <<Outlier>>
  +build() FAT_105_LOC
  +read()
  +listPrefix()
  +parallel()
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
 Module["build-scrape-catalog-overlay.cjs"]:::outlier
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
| EXTERNAL_API | client.send(new GetObjectCommand({ Bucket: bucket, Key: key })) | READ | UNKNOWN (file not attached) | N | scripts/build-scrape-catalog-overlay.cjs:L37 |
| EXTERNAL_API | client.send(new ListObjectsV2Command({ Bucket: bucket, Prefix: prefix, ContinuationToken: token })) | READ | UNKNOWN (file not attached) | N | scripts/build-scrape-catalog-overlay.cjs:L59 |
| EXTERNAL_API | client.send(new PutObjectCommand({ Bucket: processedBucket, Key: ˋ${key}.summary.jsonˋ, ContentType: 'application/json', Body: await fs.readFile(path.join(out, ˋ${sport}.summary.jsonˋ)), ServerSideEncryption: 'AES256' })) | READ | UNKNOWN (file not attached) | N | scripts/build-scrape-catalog-overlay.cjs:L189 |
| EXTERNAL_API | client.send(new PutObjectCommand({ Bucket: processedBucket, Key: ˋ${key}.json.gzˋ, ContentType: 'application/gzip', Body: await fs.readFile(path.join(out, ˋ${sport}.json.gzˋ)), ServerSideEncryption: 'AES256' })) | READ | UNKNOWN (file not attached) | N | scripts/build-scrape-catalog-overlay.cjs:L191 |
| EXTERNAL_API | client.send(new HeadObjectCommand({ Bucket: bucket, Key: ˋ${continuous}_state/cursor.jsonˋ })) | READ | UNKNOWN (file not attached) | N | scripts/build-scrape-catalog-overlay.cjs:L196 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A117-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | scripts/build-scrape-catalog-overlay.cjs:L77 | build | 105 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A117-02 | STATEFUL_MEMORY_CACHE | MEDIUM | scripts/build-scrape-catalog-overlay.cjs:L25 | objectVersions | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A117-03 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | scripts/build-scrape-catalog-overlay.cjs:L176 | gzipSync | 1 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |

Diagram outlier parity: Module/Logic maps to A117-01, A117-02, A117-03. State maps to A117-02.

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
| scripts/build-scrape-catalog-overlay.cjs | efef96f792dc337e30f65c35ef70b3e8f6500a3badb8b17b769461c353fa65ef |
