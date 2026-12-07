# run-staging-migration.cjs — scripts audit

```yaml
deploy_unit: "scripts"
flow_name: "module-scripts-cache-run-staging-migration"
unit_type: SHARED_PACKAGE
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: run-staging-migration
fe_screen_link: "N/A"
traffic_status: UNKNOWN
reuse_verdict: N/A
source_files_audited:
  - "scripts/cache/run-staging-migration.cjs"
unattached_dependencies:
  - "None"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [scripts--module-scripts-cache-run-staging-migration-audit.txt](../evidence/scripts--module-scripts-cache-run-staging-migration-audit.txt).

**Private library/module classification:** SHARED_PACKAGE here is the template’s lightweight code-contract category, not a claim that this file is a separately published package.

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| scripts/cache/run-staging-migration.cjs | 47 | N | None | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 29 | (async()=>{ acquired=await r.set(lock,owner,'NX','EX',300)==='OK';if(!acquired)throw Error('Migration already running'); timer=setInterval(()=>void r.eval("if redis.call('GET',KEYS[1])==ARGV[1] then return redis.call('EX | async()=>{clearInterval(timer);if(acquired)await r.eval("if redis.call('GET',KEYS[1])==ARGV[1] then return redis.call('DEL',KEYS[1]) else return 0 end",1,lock,owner).catch(()=>{});await r.quit();} | Invocation/enablement UNKNOWN |
| 29 | (async()=>{ acquired=await r.set(lock,owner,'NX','EX',300)==='OK';if(!acquired)throw Error('Migration already running'); timer=setInterval(()=>void r.eval("if redis.call('GET',KEYS[1])==ARGV[1] then return redis.call('EX | async error=>{state.phase='failed';state.error=error.name;await save().catch(()=>{});console.log(JSON.stringify(state));process.exitCode=1;} | Invocation/enablement UNKNOWN |
| 29 | (async()=>{ acquired=await r.set(lock,owner,'NX','EX',300)==='OK';if(!acquired)throw Error('Migration already running'); timer=setInterval(()=>void r.eval("if redis.call('GET',KEYS[1])==ARGV[1] then return redis.call('EX |  | Invocation/enablement UNKNOWN |
| 31 | setInterval | ()=>void r.eval("if redis.call('GET',KEYS[1])==ARGV[1] then return redis.call('EXPIRE',KEYS[1],300) else return 0 end",1,lock,owner).catch(()=>{}) | Invocation/enablement UNKNOWN |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["run-staging-migration.cjs"]
 class M0 {
  <<Outlier>>
  +processKey()
  +save()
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
 Module["run-staging-migration.cjs"]:::outlier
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
| OBJECT_STORE | archive.write(id) | WRITE | UNKNOWN (file not attached) | N | scripts/cache/run-staging-migration.cjs:L24 |
| OBJECT_STORE | archive.read(id) | READ | UNKNOWN (file not attached) | N | scripts/cache/run-staging-migration.cjs:L24 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 5. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A120-01 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | scripts/cache/run-staging-migration.cjs:L17 | gunzipSync(Buffer.from(value,'base64')).toString | 2 synchronous I/O/compression/process call sites in the inspected source. | Blocks the executing process while running; HTTP hot-path reachability and measured size/duration remain UNKNOWN unless shown by the entry call graph. |

Diagram outlier parity: Module/Logic maps to A120-01. 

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
| scripts/cache/run-staging-migration.cjs | e7df8a24f1b8cf248c415c8c7ae4873ff78fc4f4847beec79abbd4b5f8662c2b |
