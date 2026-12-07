# venues.routes.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-modules-admin-venues-venues-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: venues-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/modules/admin/venues/venues.routes.ts"
  - "src/config/env.ts"
  - "src/config/logger.ts"
  - "src/middlewares/validation.middleware.ts"
  - "src/modules/admin/venues/venues.controller.ts"
  - "src/modules/admin/venues/venues.service.ts"
  - "src/modules/admin/venues/venues.validators.ts"
  - "src/modules/sports/sports.ts"
  - "src/services/s3/client.ts"
  - "src/services/supabase/client.ts"
  - "src/utils/api-error.ts"
  - "src/utils/async-handler.ts"
  - "src/utils/response.ts"
  - "src/utils/s3.ts"
unattached_dependencies:
  - "src/config/env.ts:L4 \u2192 ./mail-from \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-modules-admin-venues-venues-routes-audit.txt](../evidence/root-monolith--src-modules-admin-venues-venues-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/modules/admin/venues/venues.routes.ts | 226 | N | L225 \| const \| adminVenuesRoutes | 0/0/0/0/0/0 | N |
| src/config/env.ts | 98 | N | L96 \| const \| env; L97 \| const \| corsOrigins | 0/0/0/0/0/0 | N |
| src/config/logger.ts | 29 | N | L18 \| const \| logger; L24 \| const \| morganStream | 0/0/0/0/0/0 | N |
| src/middlewares/validation.middleware.ts | 10 | N | L4 \| const \| validate | 0/0/0/0/0/0 | N |
| src/modules/admin/venues/venues.controller.ts | 54 | N | L13 \| class \| AdminVenuesController; L53 \| const \| adminVenuesController | 0/0/1/4/0/0 | N |
| src/modules/admin/venues/venues.service.ts | 207 | N | L82 \| class \| AdminVenuesService; L206 \| const \| adminVenuesService | 1/0/0/0/0/0 | N |
| src/modules/admin/venues/venues.validators.ts | 45 | N | L3 \| const \| venueIdParamSchema; L7 \| const \| listVenuesQuerySchema; L13 \| const \| createVenueSchema; L23 \| const \| updateVenueSchema; L34 \| const \| uploadUrlsRequestSchema | 0/0/0/0/0/0 | N |
| src/modules/sports/sports.ts | 29 | N | L1 \| const \| SPORT_SLUGS; L2 \| type \| SportSlug; L4 \| const \| SPORT_IDS; L9 \| function \| isSportSlug; L13 \| function \| sportIdFor; L17 \| function \| assertSportRecord | 0/0/0/0/0/0 | N |
| src/services/s3/client.ts | 104 | N | L13 \| function \| uploadFile; L48 \| function \| uploadBuffer; L66 \| function \| uploadContent; L82 \| function \| generatePresignedUploadUrl; L97 \| function \| deleteFile | 0/0/0/0/0/0 | N |
| src/services/supabase/client.ts | 18 | N | L5 \| const \| supabaseAnonClient; L12 \| const \| supabaseAdminClient | 0/0/0/0/0/0 | N |
| src/utils/api-error.ts | 33 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| src/utils/async-handler.ts | 8 | N | L3 \| const \| asyncHandler | 0/0/0/0/0/0 | N |
| src/utils/response.ts | 33 | N | L14 \| const \| sendSuccess; L24 \| const \| sendError | 0/0/0/0/0/0 | N |
| src/utils/s3.ts | 9 | N | L3 \| function \| s3Url | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 39 | GET | / | validate(listVenuesQuerySchema, 'query'); asyncHandler(adminVenuesController.listVenues) |
| 60 | GET | /:venueId | validate(venueIdParamSchema, 'params'); asyncHandler(adminVenuesController.getVenue) |
| 95 | POST | / | validate(createVenueSchema); asyncHandler(adminVenuesController.createVenue) |
| 150 | POST | /:venueId/images/upload-urls | validate(venueIdParamSchema, 'params'); validate(uploadUrlsRequestSchema); asyncHandler(adminVenuesController.generateUploadUrls) |
| 197 | PATCH | /:venueId | validate(venueIdParamSchema, 'params'); validate(updateVenueSchema); asyncHandler(adminVenuesController.updateVenue) |
| 223 | DELETE | /:venueId | validate(venueIdParamSchema, 'params'); asyncHandler(adminVenuesController.deleteVenue) |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["venues.routes.ts"]
 class M0 {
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
 class M4["venues.controller.ts"]
 class M4 {
  <<Outlier>>
  <<Untyped>>
 }
 class M5["venues.service.ts"]
 class M5 {
  <<Outlier>>
  <<Untyped>>
  +resolveImageToKey()
  +formatVenue()
 }
 class M6["venues.validators.ts"]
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
 class M13["s3.ts"]
 class M13 {
  +s3Url()
 }
 M0 ..> M3 : import L3
 M0 ..> M11 : import L4
 M0 ..> M4 : import L5
 M0 ..> M6 : import L6
 M2 ..> M1 : import L4
 M4 ..> M12 : import L4
 M4 ..> M5 : import L5
 M4 ..> M6 : import L6
 M5 ..> M1 : import L4
 M5 ..> M7 : import L5
 M5 ..> M2 : import L6
 M5 ..> M8 : import L7
 M5 ..> M9 : import L8
 M5 ..> M10 : import L9
 M5 ..> M13 : import L10
 M5 ..> M6 : import L11
 M8 ..> M1 : import L5
 M8 ..> M2 : import L6
 M8 ..> M10 : import L7
 M9 ..> M1 : import L3
 M13 ..> M1 : import L1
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
 Logic["Inspected orchestration - A084"]:::outlier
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
 Module["venues.routes.ts"]:::outlier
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
| A084-01 | TS_SPEC_VIOLATION | LOW | src/modules/admin/venues/venues.controller.ts:L15 | source type boundary | DOUBLE_CAST=1; NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A084-02 | TS_SPEC_VIOLATION | LOW | src/modules/admin/venues/venues.service.ts:L37 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A084-01, A084-02. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | supabaseAdminClient.from('venues') | READ | UNKNOWN (file not attached) | N | src/modules/admin/venues/venues.service.ts:L88 |
| RELATIONAL_DB | supabaseAdminClient.from('venues') | READ | UNKNOWN (file not attached) | N | src/modules/admin/venues/venues.service.ts:L110 |
| RELATIONAL_DB | supabaseAdminClient.from('venues') | READ | UNKNOWN (file not attached) | N | src/modules/admin/venues/venues.service.ts:L125 |
| RELATIONAL_DB | supabaseAdminClient.from('venues') | READ | UNKNOWN (file not attached) | N | src/modules/admin/venues/venues.service.ts:L160 |
| RELATIONAL_DB | supabaseAdminClient.from('venues') | READ | UNKNOWN (file not attached) | N | src/modules/admin/venues/venues.service.ts:L180 |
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

- [x] Diagram nodes: D1=15, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| src/modules/admin/venues/venues.routes.ts | 4b90ee8ebe2dcf1ddae6edb9f8addf1e6fb008b55753fed199e707da85a640e0 |
| src/config/env.ts | c5a23c9f66058d26f4acbbe8c5bbaf6de669fe84b15242c35d8d23c1d5287b35 |
| src/config/logger.ts | bc14591fdbe77874e71ad5e773352ff2b2353725c4c995d5583325f558dcbd8d |
| src/middlewares/validation.middleware.ts | 59f93868f581752a8a11d49e44dca06d98cbe3b249be4dee5b4cec7c6da62999 |
| src/modules/admin/venues/venues.controller.ts | e6d88a9e6e30871326edf2d25f0b9e0f0c91562bb54fbf68caf1c21543e05ae3 |
| src/modules/admin/venues/venues.service.ts | 6b92bd95fd161de2b2aecf4204f5c2bf4203a771b470f41f4eb78154c51666e3 |
| src/modules/admin/venues/venues.validators.ts | 8f1ad2b0c7e0413e19dbb42f76a3225382455d7953569a0b909ffa29e7839670 |
| src/modules/sports/sports.ts | 0dcdf09da4b7301f8146a1e0e09773e10405ae894fc532fa23d20aea402170df |
| src/services/s3/client.ts | 8aa2e8a9aef8c60d43556cf22edd6ae2d9e26547d6842bb0ba253f70fb4838f9 |
| src/services/supabase/client.ts | 2137057ffd6a55f05a8b6a7c1af97c0c9e42fd758774208705c2b17d43a88dfa |
| src/utils/api-error.ts | debd4ceee36ee64d3d5beec890cf1076f6a81237a73f40ac6f830b7ff9e2ac8e |
| src/utils/async-handler.ts | d4d9b8d3d0f2e1b898501d9ddfa802a1101a663602c3d9dce5ead0f94a9d64d6 |
| src/utils/response.ts | ef2ef333c608e0c2b5453eb7d03a69004d0af7392c901c093df7866af72668aa |
| src/utils/s3.ts | ff53126543c6b33749785125e2100f1de8e8f6255fc83606f6a7170854609d68 |
