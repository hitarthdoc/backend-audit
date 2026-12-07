# tournaments.routes.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-modules-admin-tournaments-tournaments-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: tournaments-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/modules/admin/tournaments/tournaments.routes.ts"
  - "src/config/env.ts"
  - "src/config/logger.ts"
  - "src/middlewares/validation.middleware.ts"
  - "src/modules/admin/tournaments/tournaments.controller.ts"
  - "src/modules/admin/tournaments/tournaments.service.ts"
  - "src/modules/admin/tournaments/tournaments.validators.ts"
  - "src/modules/sports/sports.ts"
  - "src/services/s3/client.ts"
  - "src/services/supabase/client.ts"
  - "src/utils/api-error.ts"
  - "src/utils/async-handler.ts"
  - "src/utils/response.ts"
unattached_dependencies:
  - "src/config/env.ts:L4 \u2192 ./mail-from \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-modules-admin-tournaments-tournaments-routes-audit.txt](../evidence/root-monolith--src-modules-admin-tournaments-tournaments-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/modules/admin/tournaments/tournaments.routes.ts | 235 | N | L234 \| const \| adminTournamentsRoutes | 0/0/0/0/0/0 | N |
| src/config/env.ts | 98 | N | L96 \| const \| env; L97 \| const \| corsOrigins | 0/0/0/0/0/0 | N |
| src/config/logger.ts | 29 | N | L18 \| const \| logger; L24 \| const \| morganStream | 0/0/0/0/0/0 | N |
| src/middlewares/validation.middleware.ts | 10 | N | L4 \| const \| validate | 0/0/0/0/0/0 | N |
| src/modules/admin/tournaments/tournaments.controller.ts | 42 | N | L12 \| class \| AdminTournamentsController; L41 \| const \| adminTournamentsController | 0/0/1/1/0/0 | N |
| src/modules/admin/tournaments/tournaments.service.ts | 187 | N | L64 \| class \| AdminTournamentsService; L186 \| const \| adminTournamentsService | 0/0/0/0/0/0 | N |
| src/modules/admin/tournaments/tournaments.validators.ts | 30 | N | L3 \| const \| listSeasonsQuerySchema; L11 \| const \| listTournamentsSchema; L21 \| const \| tournamentIdParamSchema; L27 \| const \| updateTournamentSchema | 0/0/0/0/0/0 | N |
| src/modules/sports/sports.ts | 29 | N | L1 \| const \| SPORT_SLUGS; L2 \| type \| SportSlug; L4 \| const \| SPORT_IDS; L9 \| function \| isSportSlug; L13 \| function \| sportIdFor; L17 \| function \| assertSportRecord | 0/0/0/0/0/0 | N |
| src/services/s3/client.ts | 104 | N | L13 \| function \| uploadFile; L48 \| function \| uploadBuffer; L66 \| function \| uploadContent; L82 \| function \| generatePresignedUploadUrl; L97 \| function \| deleteFile | 0/0/0/0/0/0 | N |
| src/services/supabase/client.ts | 18 | N | L5 \| const \| supabaseAnonClient; L12 \| const \| supabaseAdminClient | 0/0/0/0/0/0 | N |
| src/utils/api-error.ts | 33 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| src/utils/async-handler.ts | 8 | N | L3 \| const \| asyncHandler | 0/0/0/0/0/0 | N |
| src/utils/response.ts | 33 | N | L14 \| const \| sendSuccess; L24 \| const \| sendError | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 112 | POST | / | validate(listTournamentsSchema); asyncHandler(adminTournamentsController.listTournaments) |
| 184 | POST | / | validate(listTournamentsSchema); asyncHandler(adminTournamentsController.listTournaments) |
| 186 | GET | /seasons | validate(listSeasonsQuerySchema, 'query'); asyncHandler(adminTournamentsController.listSeasons) |
| 226 | PATCH | /:tournamentId | validate(tournamentIdParamSchema, 'params'); handleLogoUpload; validate(updateTournamentSchema); asyncHandler(adminTournamentsController.updateTournament) |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["tournaments.routes.ts"]
 class M0 {
  +handleLogoUpload()
 }
 class M1["env.ts"]
 class M1 {
 }
 class M2["logger.ts"]
 class M2 {
 }
 class M3["validation.middleware.ts"]
 class M3 {
  +validate()
 }
 class M4["tournaments.controller.ts"]
 class M4 {
  <<Outlier>>
  <<Untyped>>
 }
 class M5["tournaments.service.ts"]
 class M5 {
  +resolveLogoUrl()
 }
 class M6["tournaments.validators.ts"]
 class M6 {
 }
 class M7["sports.ts"]
 class M7 {
  +assertSportRecord()
  +isSportSlug()
  +sportIdFor()
 }
 class M8["client.ts"]
 class M8 {
  +uploadFile()
  +uploadBuffer()
  +uploadContent()
  +generatePresignedUploadUrl()
 }
 class M9["client.ts"]
 class M9 {
 }
 class M10["api-error.ts"]
 class M10 {
  +statusCodeToErrorCode()
 }
 class M11["async-handler.ts"]
 class M11 {
  +asyncHandler()
 }
 class M12["response.ts"]
 class M12 {
  +sendSuccess()
  +sendError()
 }
 M0 ..> M10 : import L5
 M0 ..> M3 : import L6
 M0 ..> M11 : import L7
 M0 ..> M4 : import L8
 M0 ..> M6 : import L9
 M2 ..> M1 : import L4
 M4 ..> M12 : import L4
 M4 ..> M5 : import L5
 M4 ..> M6 : import L6
 M5 ..> M1 : import L4
 M5 ..> M7 : import L5
 M5 ..> M2 : import L6
 M5 ..> M9 : import L7
 M5 ..> M8 : import L8
 M5 ..> M10 : import L9
 M5 ..> M6 : import L10
 M8 ..> M1 : import L5
 M8 ..> M2 : import L6
 M8 ..> M10 : import L7
 M9 ..> M1 : import L3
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
 Logic["Inspected orchestration - A080"]:::outlier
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
 Module["tournaments.routes.ts"]:::outlier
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
| A080-01 | TS_SPEC_VIOLATION | LOW | src/modules/admin/tournaments/tournaments.controller.ts:L22 | source type boundary | DOUBLE_CAST=1; NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A080-01. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | supabaseAdminClient.from('tournaments') | READ | UNKNOWN (file not attached) | N | src/modules/admin/tournaments/tournaments.service.ts:L71 |
| RELATIONAL_DB | supabaseAdminClient.from('seasons') | READ | UNKNOWN (file not attached) | N | src/modules/admin/tournaments/tournaments.service.ts:L115 |
| RELATIONAL_DB | supabaseAdminClient.from('tournaments') | READ | UNKNOWN (file not attached) | N | src/modules/admin/tournaments/tournaments.service.ts:L168 |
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
| src/modules/admin/tournaments/tournaments.routes.ts | c01278d12343516d968e88c2c8dd52a37029fb5a8930e8d77830010399459908 |
| src/config/env.ts | c5a23c9f66058d26f4acbbe8c5bbaf6de669fe84b15242c35d8d23c1d5287b35 |
| src/config/logger.ts | bc14591fdbe77874e71ad5e773352ff2b2353725c4c995d5583325f558dcbd8d |
| src/middlewares/validation.middleware.ts | 59f93868f581752a8a11d49e44dca06d98cbe3b249be4dee5b4cec7c6da62999 |
| src/modules/admin/tournaments/tournaments.controller.ts | 45b86b8e743c5283fe8250d1d235b284c3c68152719f6f271628f5e944fd60e1 |
| src/modules/admin/tournaments/tournaments.service.ts | f8dd5d5f38ad5fe1d83095131552ce16b8fd25fbab74e2cbaf83c327cd192e32 |
| src/modules/admin/tournaments/tournaments.validators.ts | 96137ccfe5cd5632c06ad0d8c420bb7f757c32325e7bd26200545c9504afc0bc |
| src/modules/sports/sports.ts | 0dcdf09da4b7301f8146a1e0e09773e10405ae894fc532fa23d20aea402170df |
| src/services/s3/client.ts | 8aa2e8a9aef8c60d43556cf22edd6ae2d9e26547d6842bb0ba253f70fb4838f9 |
| src/services/supabase/client.ts | 2137057ffd6a55f05a8b6a7c1af97c0c9e42fd758774208705c2b17d43a88dfa |
| src/utils/api-error.ts | debd4ceee36ee64d3d5beec890cf1076f6a81237a73f40ac6f830b7ff9e2ac8e |
| src/utils/async-handler.ts | d4d9b8d3d0f2e1b898501d9ddfa802a1101a663602c3d9dce5ead0f94a9d64d6 |
| src/utils/response.ts | ef2ef333c608e0c2b5453eb7d03a69004d0af7392c901c093df7866af72668aa |
