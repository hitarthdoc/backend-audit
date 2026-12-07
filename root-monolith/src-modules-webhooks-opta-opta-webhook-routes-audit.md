# opta-webhook.routes.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-modules-webhooks-opta-opta-webhook-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: opta-webhook-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/modules/webhooks/opta/opta-webhook.routes.ts"
  - "src/config/env.ts"
  - "src/config/logger.ts"
  - "src/config/mail-from.ts"
  - "src/modules/webhooks/opta/opta-f24.ts"
  - "src/modules/webhooks/opta/opta-logger.ts"
  - "src/modules/webhooks/opta/opta-webhook.controller.ts"
  - "src/modules/webhooks/opta/opta-webhook.service.ts"
  - "src/services/redis/client.ts"
  - "src/services/s3/client.ts"
unattached_dependencies:
  - "src/services/s3/client.ts:L7 \u2192 ../../utils/api-error \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-modules-webhooks-opta-opta-webhook-routes-audit.txt](../evidence/root-monolith--src-modules-webhooks-opta-opta-webhook-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/modules/webhooks/opta/opta-webhook.routes.ts | 57 | N | L49 \| const \| optaWebhookRouter; L56 \| const \| optaPublicWebhookRouter | 0/0/0/0/0/0 | N |
| src/config/env.ts | 98 | N | L96 \| const \| env; L97 \| const \| corsOrigins | 0/0/0/0/0/0 | N |
| src/config/logger.ts | 29 | N | L18 \| const \| logger; L24 \| const \| morganStream | 0/0/0/0/0/0 | N |
| src/config/mail-from.ts | 21 | N | L14 \| function \| resolveMailFromEmail; L18 \| function \| resolveMailFromName | 0/0/0/0/0/0 | N |
| src/modules/webhooks/opta/opta-f24.ts | 16 | N | L2 \| function \| isOptaFootballFeed; L10 \| function \| isOptaFootballF24Feed | 0/0/0/0/0/0 | N |
| src/modules/webhooks/opta/opta-logger.ts | 28 | N | L27 \| const \| optaLogger | 0/0/0/0/0/0 | N |
| src/modules/webhooks/opta/opta-webhook.controller.ts | 132 | N | L8 \| type \| OptaFeedMeta; L37 \| function \| handleOptaWebhook | 0/0/0/0/0/0 | N |
| src/modules/webhooks/opta/opta-webhook.service.ts | 99 | N | L8 \| function \| saveFeed | 0/0/0/0/0/0 | N |
| src/services/redis/client.ts | 86 | N | L8 \| function \| getRedisClient; L29 \| function \| closeRedis; L39 \| const \| cacheKey | 0/0/0/0/0/0 | N |
| src/services/s3/client.ts | 104 | N | L13 \| function \| uploadFile; L48 \| function \| uploadBuffer; L66 \| function \| uploadContent; L82 \| function \| generatePresignedUploadUrl; L97 \| function \| deleteFile | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 32 | POST | / | ...middleware; inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["opta-webhook.routes.ts"]
 class M0 {
  +createOptaWebhookRouter()
  +optaApiKeyMiddleware()
 }
 class M1["env.ts"]
 class M1 {
 }
 class M2["logger.ts"]
 class M2 {
 }
 class M3["mail-from.ts"]
 class M3 {
  +firstDefined()
  +resolveMailFromEmail()
  +resolveMailFromName()
 }
 class M4["opta-f24.ts"]
 class M4 {
  +isOptaFootballFeed()
  +isOptaFootballF24Feed()
 }
 class M5["opta-logger.ts"]
 class M5 {
  +createOptaLogger()
 }
 class M6["opta-webhook.controller.ts"]
 class M6 {
  +handleOptaWebhook()
  +forwardF24ToFootballService()
  +detectFormat()
 }
 class M7["opta-webhook.service.ts"]
 class M7 {
  +saveFeed()
  +notifyIngestion()
 }
 class M8["client.ts"]
 class M8 {
  +getRedisClient()
  +closeRedis()
 }
 class M9["client.ts"]
 class M9 {
  +uploadFile()
  +uploadBuffer()
  +uploadContent()
  +generatePresignedUploadUrl()
 }
 M0 ..> M1 : import L4
 M0 ..> M6 : import L5
 M1 ..> M3 : import L4
 M2 ..> M1 : import L4
 M5 ..> M2 : import L5
 M6 ..> M1 : import L3
 M6 ..> M4 : import L4
 M6 ..> M7 : import L5
 M6 ..> M5 : import L6
 M7 ..> M1 : import L3
 M7 ..> M8 : import L4
 M7 ..> M9 : import L5
 M7 ..> M5 : import L6
 M8 ..> M1 : import L3
 M8 ..> M2 : import L4
 M9 ..> M1 : import L5
 M9 ..> M2 : import L6
 class ExternalUnknown {
  <<ExternalUnknown>>
 }
 M0 ..> ExternalUnknown : external or unattached contracts
```

Dependency nodes correspond to actual source files. Composition/injection is not inferred from import syntax. Exported methods and source line/LOC ranges are retained verbatim in the isolated prescan.

## 2.2 Diagram 2 — entry and request-to-storage tree

```mermaid
flowchart TD
 Entry["Declared route or timer entry"]
 Guard["Registered guards and validation - see entry table"]
 Logic["Inspected orchestration - A102"]
 Reply["Response or background completion"]
 External["Unattached dependency behavior UNKNOWN"]
 Entry --> Guard
 Guard --> Logic
 Logic --> Reply
 Logic --> External
 Store["Source storage calls - see contract registry"]
 Logic --> Store
classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

No cache hit/miss order is inferred from import order. Handler guards are the exact registrations above; global mount guards must be checked in the application audit and W0.

## 3.1 Diagram 3a — payload and branch boundaries

```mermaid
sequenceDiagram
 participant Trigger as Client or timer
 participant Entry as Entry handler
 participant Logic as Inspected service collaborators
 participant State as Cache or provider boundary
 Trigger->>Entry: Declared route input or timer invocation
 Entry->>Logic: Imported handler or inline logic
 opt Source contains storage calls - branch order not inferred
 Logic->>State: Symbolic call sites from contract registry
 State-->>Logic: Value or failure - return schema UNKNOWN
 end
 Logic-->>Entry: Serializer inputs shown in field trace
 Entry-->>Trigger: Response or completion
 Note over Entry,State: Cache short-circuit and fallback semantics require method-level source branch review
```

## 3.2 Diagram 3b — field trace and frontend coupling

| Upstream/Storage Key | Internal Field | Response Key | FE Consumer/Screen Link | Presentation Leak? (Y/N) | Vendor-Coupled? (Y/N) |
|---|---|---|---|---|---|
| `false` at src/modules/webhooks/opta/opta-webhook.routes.ts:L17 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'Unauthorized'` at src/modules/webhooks/opta/opta-webhook.routes.ts:L17 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `'Only S3 sports data is enabled'` at src/modules/webhooks/opta/opta-webhook.routes.ts:L37 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `'Internal server error'` at src/modules/webhooks/opta/opta-webhook.routes.ts:L40 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `false` at src/modules/webhooks/opta/opta-webhook.controller.ts:L79 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to forward football F-feed to football-service'` at src/modules/webhooks/opta/opta-webhook.controller.ts:L80 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `true` at src/modules/webhooks/opta/opta-webhook.controller.ts:L88 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `filepath` at src/modules/webhooks/opta/opta-webhook.controller.ts:L88 | Serializer expression; upstream mapping UNKNOWN if not literal | `filepath` | UNKNOWN (FE file not attached) | N | N |
| `messageDigest` at src/modules/webhooks/opta/opta-webhook.controller.ts:L88 | Serializer expression; upstream mapping UNKNOWN if not literal | `messageDigest` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["opta-webhook.routes.ts"]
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

## 4.2. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| None | N/A | N/A | N/A | N/A | No verified structural outlier in this scope | Runtime behavior not certified |

Diagram outlier parity: No outlier nodes. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| OBJECT_STORE | s3.send(new PutObjectCommand({ Bucket: env.S3_BUCKET, Key: key, Body: file.buffer, ContentType: file.mimetype })) | READ | UNKNOWN (file not attached) | N | src/services/s3/client.ts:L21 |
| OBJECT_STORE | s3.send(new PutObjectCommand({ Bucket: env.S3_BUCKET, Key: key, Body: buffer, ContentType: contentType })) | READ | UNKNOWN (file not attached) | N | src/services/s3/client.ts:L53 |
| OBJECT_STORE | s3.send(new PutObjectCommand({ Bucket: env.S3_BUCKET, Key: key, Body: body, ContentType: contentType })) | READ | UNKNOWN (file not attached) | N | src/services/s3/client.ts:L71 |
| OBJECT_STORE | s3.send(new DeleteObjectCommand({ Bucket: env.S3_BUCKET, Key: key })) | READ | UNKNOWN (file not attached) | N | src/services/s3/client.ts:L99 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=11, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| src/modules/webhooks/opta/opta-webhook.routes.ts | c131dc13e07f0f15294e05df7e01e1d91eb8efd14842e404aa990cecfafc1119 |
| src/config/env.ts | c5a23c9f66058d26f4acbbe8c5bbaf6de669fe84b15242c35d8d23c1d5287b35 |
| src/config/logger.ts | bc14591fdbe77874e71ad5e773352ff2b2353725c4c995d5583325f558dcbd8d |
| src/config/mail-from.ts | ed7faf611ee4ff5d49460221c1d3a5548e8389cb5ffd8c007e3f7fbf595f9aa6 |
| src/modules/webhooks/opta/opta-f24.ts | 72af385ab7664f75c84053cac4322c515b9c3d3b5f3dce19d6d486afe6a2fe2b |
| src/modules/webhooks/opta/opta-logger.ts | c0ace54f22f9e78ddb87ed7d3d4cf836a9fd91439546689f4c2711f24cc21de8 |
| src/modules/webhooks/opta/opta-webhook.controller.ts | dc3362c5f7ca681b90e591b08d752efcb9c7763fcb7fd5bbb7bc08afc9649351 |
| src/modules/webhooks/opta/opta-webhook.service.ts | 0133bafd052942714fa074b3a8aca45982ea38d956b76a5d844cdc69c2f822f3 |
| src/services/redis/client.ts | d2d5387f12333cefd8f1ec236dea1f8408a8f5e763f807e5db5d5bf4469e66d5 |
| src/services/s3/client.ts | 8aa2e8a9aef8c60d43556cf22edd6ae2d9e26547d6842bb0ba253f70fb4838f9 |
