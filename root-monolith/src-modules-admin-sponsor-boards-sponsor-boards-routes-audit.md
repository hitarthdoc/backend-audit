# sponsor-boards.routes.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-modules-admin-sponsor-boards-sponsor-boards-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: sponsor-boards-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/modules/admin/sponsor-boards/sponsor-boards.routes.ts"
  - "src/config/logger.ts"
  - "src/middlewares/validation.middleware.ts"
  - "src/modules/admin/sponsor-boards/sponsor-boards.controller.ts"
  - "src/modules/admin/sponsor-boards/sponsor-boards.service.ts"
  - "src/modules/admin/sponsor-boards/sponsor-boards.validators.ts"
  - "src/modules/sports/sports.ts"
  - "src/services/s3/client.ts"
  - "src/services/supabase/client.ts"
  - "src/utils/api-error.ts"
  - "src/utils/async-handler.ts"
  - "src/utils/response.ts"
  - "src/utils/svg-optimizer.ts"
unattached_dependencies:
  - "src/config/logger.ts:L4 \u2192 ./env \u2014 UNKNOWN (file not attached)"
  - "src/services/s3/client.ts:L5 \u2192 ../../config/env \u2014 UNKNOWN (file not attached)"
  - "src/services/supabase/client.ts:L3 \u2192 ../../config/env \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-modules-admin-sponsor-boards-sponsor-boards-routes-audit.txt](../evidence/root-monolith--src-modules-admin-sponsor-boards-sponsor-boards-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/modules/admin/sponsor-boards/sponsor-boards.routes.ts | 239 | N | L238 \| const \| adminSponsorBoardsRoutes | 0/0/0/0/0/0 | N |
| src/config/logger.ts | 29 | N | L18 \| const \| logger; L24 \| const \| morganStream | 0/0/0/0/0/0 | N |
| src/middlewares/validation.middleware.ts | 10 | N | L4 \| const \| validate | 0/0/0/0/0/0 | N |
| src/modules/admin/sponsor-boards/sponsor-boards.controller.ts | 61 | N | L13 \| class \| AdminSponsorBoardsController; L60 \| const \| adminSponsorBoardsController | 0/0/1/3/0/0 | N |
| src/modules/admin/sponsor-boards/sponsor-boards.service.ts | 161 | N | L21 \| class \| AdminSponsorBoardsService; L160 \| const \| adminSponsorBoardsService | 0/0/0/0/0/0 | N |
| src/modules/admin/sponsor-boards/sponsor-boards.validators.ts | 101 | N | L8 \| const \| SPONSOR_BOARD_POSITIONS; L43 \| type \| SponsorBoardPosition; L45 \| const \| SPONSOR_BOARD_SCREENS; L53 \| type \| SponsorBoardScreen; L55 \| const \| sponsorBoardIdParamSchema; L59 \| const \| listSponsorBoardsQuerySchema; L70 \| const \| createSponsorBoardSchema; L86 \| const \| updateSponsorBoardSchema | 0/0/0/0/0/0 | N |
| src/modules/sports/sports.ts | 29 | N | L1 \| const \| SPORT_SLUGS; L2 \| type \| SportSlug; L4 \| const \| SPORT_IDS; L9 \| function \| isSportSlug; L13 \| function \| sportIdFor; L17 \| function \| assertSportRecord | 0/0/0/0/0/0 | N |
| src/services/s3/client.ts | 104 | N | L13 \| function \| uploadFile; L48 \| function \| uploadBuffer; L66 \| function \| uploadContent; L82 \| function \| generatePresignedUploadUrl; L97 \| function \| deleteFile | 0/0/0/0/0/0 | N |
| src/services/supabase/client.ts | 18 | N | L5 \| const \| supabaseAnonClient; L12 \| const \| supabaseAdminClient | 0/0/0/0/0/0 | N |
| src/utils/api-error.ts | 33 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| src/utils/async-handler.ts | 8 | N | L3 \| const \| asyncHandler | 0/0/0/0/0/0 | N |
| src/utils/response.ts | 33 | N | L14 \| const \| sendSuccess; L24 \| const \| sendError | 0/0/0/0/0/0 | N |
| src/utils/svg-optimizer.ts | 15 | N | L3 \| function \| optimizeSvgBuffer | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 75 | GET | / | validate(listSponsorBoardsQuerySchema, 'query'); asyncHandler(adminSponsorBoardsController.listSponsorBoards) |
| 98 | GET | /:id | validate(sponsorBoardIdParamSchema, 'params'); asyncHandler(adminSponsorBoardsController.getSponsorBoard) |
| 147 | POST | / | handleLogoUpload; validate(createSponsorBoardSchema); asyncHandler(adminSponsorBoardsController.createSponsorBoard) |
| 207 | PATCH | /:id | validate(sponsorBoardIdParamSchema, 'params'); handleLogoUpload; validate(updateSponsorBoardSchema); asyncHandler(adminSponsorBoardsController.updateSponsorBoard) |
| 232 | DELETE | /:id | validate(sponsorBoardIdParamSchema, 'params'); asyncHandler(adminSponsorBoardsController.deleteSponsorBoard) |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["sponsor-boards.routes.ts"]
 class M0 {
  +handleLogoUpload()
 }
 class M1["logger.ts"]
 class M1 {
 }
 class M2["validation.middleware.ts"]
 class M2 {
  +validate()
 }
 class M3["sponsor-boards.controller.ts"]
 class M3 {
  <<Outlier>>
  <<Untyped>>
 }
 class M4["sponsor-boards.service.ts"]
 class M4 {
 }
 class M5["sponsor-boards.validators.ts"]
 class M5 {
  +datesRefinement()
 }
 class M6["sports.ts"]
 class M6 {
  +assertSportRecord()
  +isSportSlug()
  +sportIdFor()
 }
 class M7["client.ts"]
 class M7 {
  +uploadFile()
  +uploadBuffer()
  +uploadContent()
  +generatePresignedUploadUrl()
 }
 class M8["client.ts"]
 class M8 {
 }
 class M9["api-error.ts"]
 class M9 {
  +statusCodeToErrorCode()
 }
 class M10["async-handler.ts"]
 class M10 {
  +asyncHandler()
 }
 class M11["response.ts"]
 class M11 {
  +sendSuccess()
  +sendError()
 }
 class M12["svg-optimizer.ts"]
 class M12 {
  +optimizeSvgBuffer()
 }
 M0 ..> M10 : import L5
 M0 ..> M2 : import L6
 M0 ..> M9 : import L7
 M0 ..> M3 : import L8
 M0 ..> M5 : import L9
 M3 ..> M9 : import L4
 M3 ..> M11 : import L5
 M3 ..> M4 : import L6
 M3 ..> M5 : import L7
 M4 ..> M1 : import L3
 M4 ..> M8 : import L4
 M4 ..> M7 : import L5
 M4 ..> M9 : import L6
 M4 ..> M12 : import L7
 M4 ..> M5 : import L8
 M4 ..> M6 : import L13
 M7 ..> M1 : import L6
 M7 ..> M9 : import L7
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
 Logic["Inspected orchestration - A078"]:::outlier
 Reply["Response or background completion"]
 External["Unattached dependency behavior UNKNOWN"]
 Entry --> Guard
 Guard ==> Logic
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
| `true` at src/utils/response.ts:L18 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `data` at src/utils/response.ts:L19 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `message` at src/utils/response.ts:L20 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `false` at src/utils/response.ts:L28 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `null` at src/utils/response.ts:L29 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["sponsor-boards.routes.ts"]:::outlier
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

## 4.2. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A078-01 | TS_SPEC_VIOLATION | LOW | src/modules/admin/sponsor-boards/sponsor-boards.controller.ts:L15 | source type boundary | DOUBLE_CAST=1; NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A078-01. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | supabaseAdminClient.from('sponsor_boards') | READ | UNKNOWN (file not attached) | N | src/modules/admin/sponsor-boards/sponsor-boards.service.ts:L27 |
| RELATIONAL_DB | supabaseAdminClient.from('sponsor_boards') | READ | UNKNOWN (file not attached) | N | src/modules/admin/sponsor-boards/sponsor-boards.service.ts:L47 |
| RELATIONAL_DB | supabaseAdminClient.from('sponsor_boards') | READ | UNKNOWN (file not attached) | N | src/modules/admin/sponsor-boards/sponsor-boards.service.ts:L72 |
| RELATIONAL_DB | supabaseAdminClient.from('sponsor_boards') | READ | UNKNOWN (file not attached) | N | src/modules/admin/sponsor-boards/sponsor-boards.service.ts:L125 |
| RELATIONAL_DB | supabaseAdminClient.from('sponsor_boards') | READ | UNKNOWN (file not attached) | N | src/modules/admin/sponsor-boards/sponsor-boards.service.ts:L147 |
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

- [x] Diagram nodes: D1=14, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| src/modules/admin/sponsor-boards/sponsor-boards.routes.ts | aa9d9e740676ea77237897364c536efbbcc6f103473bb288f9cc971c31f36109 |
| src/config/logger.ts | bc14591fdbe77874e71ad5e773352ff2b2353725c4c995d5583325f558dcbd8d |
| src/middlewares/validation.middleware.ts | 59f93868f581752a8a11d49e44dca06d98cbe3b249be4dee5b4cec7c6da62999 |
| src/modules/admin/sponsor-boards/sponsor-boards.controller.ts | 8c2db4f941e4ac9f026af0132a59d29656e3aea640b88fb5f087fc24f9255950 |
| src/modules/admin/sponsor-boards/sponsor-boards.service.ts | dc13e8640b9a5c896b6342b8fa9dcb202b34a8e1c3d04212703d6d68813cb051 |
| src/modules/admin/sponsor-boards/sponsor-boards.validators.ts | a47be2b1cadff374988fc6eae48478db38c9adc49fb903bbfed0bbc86e0041d5 |
| src/modules/sports/sports.ts | 0dcdf09da4b7301f8146a1e0e09773e10405ae894fc532fa23d20aea402170df |
| src/services/s3/client.ts | 8aa2e8a9aef8c60d43556cf22edd6ae2d9e26547d6842bb0ba253f70fb4838f9 |
| src/services/supabase/client.ts | 2137057ffd6a55f05a8b6a7c1af97c0c9e42fd758774208705c2b17d43a88dfa |
| src/utils/api-error.ts | debd4ceee36ee64d3d5beec890cf1076f6a81237a73f40ac6f830b7ff9e2ac8e |
| src/utils/async-handler.ts | d4d9b8d3d0f2e1b898501d9ddfa802a1101a663602c3d9dce5ead0f94a9d64d6 |
| src/utils/response.ts | ef2ef333c608e0c2b5453eb7d03a69004d0af7392c901c093df7866af72668aa |
| src/utils/svg-optimizer.ts | 8aa136699548b1b7ec570dc52381cf7e81f00e66cea816e56ac76da17c6c796a |
