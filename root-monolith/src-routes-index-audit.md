# index.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-routes-index"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: index
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/routes/index.ts"
  - "src/config/env.ts"
  - "src/config/logger.ts"
  - "src/config/mail-from.ts"
  - "src/middlewares/auth.middleware.ts"
  - "src/middlewares/role.middleware.ts"
  - "src/modules/admin/settings/settings.controller.ts"
  - "src/modules/admin/settings/settings.service.ts"
  - "src/modules/admin/users/users.service.ts"
  - "src/modules/admin/users/users.validators.ts"
  - "src/modules/admin/vdr/vdr.controller.ts"
  - "src/modules/admin/vdr/vdr.service.ts"
  - "src/modules/admin/vdr/vdr.validators.ts"
  - "src/services/prisma/client.ts"
  - "src/services/s3/client.ts"
  - "src/services/supabase/client.ts"
  - "src/utils/api-error.ts"
  - "src/utils/async-handler.ts"
  - "src/utils/response.ts"
unattached_dependencies:
  - "src/routes/index.ts:L4 \u2192 ../constants/app \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L7 \u2192 ../modules/admin/admin.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L8 \u2192 ../modules/auth/auth.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L9 \u2192 ../modules/follows/follows.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L10 \u2192 ../modules/matches/matches.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L11 \u2192 ../modules/players/players.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L12 \u2192 ../modules/schedule/schedule.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L13 \u2192 ../modules/teams/teams.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L14 \u2192 ../modules/user/user.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L15 \u2192 ../modules/contact/contact.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L16 \u2192 ../modules/providers/providers.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L17 \u2192 ../modules/sponsors/sponsors.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L18 \u2192 ../modules/search/search.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L19 \u2192 ../modules/notifications/notifications.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L20 \u2192 ../modules/chat/chat.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L21 \u2192 ../modules/ai/ai.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L22 \u2192 ../modules/football/football.routes \u2014 UNKNOWN (file not attached)"
  - "src/routes/index.ts:L23 \u2192 ../modules/diagnostics/diagnostics.routes \u2014 UNKNOWN (file not attached)"
  - "src/middlewares/auth.middleware.ts:L6 \u2192 ../types \u2014 UNKNOWN (file not attached)"
  - "src/middlewares/role.middleware.ts:L3 \u2192 ../types \u2014 UNKNOWN (file not attached)"
  - "src/modules/admin/users/users.service.ts:L5 \u2192 ../../../types \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-routes-index-audit.txt](../evidence/root-monolith--src-routes-index-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/routes/index.ts | 80 | N | L31 \| const \| healthHandler; L79 \| const \| apiRouter | 0/0/0/0/0/0 | N |
| src/config/env.ts | 98 | N | L96 \| const \| env; L97 \| const \| corsOrigins | 0/0/0/0/0/0 | N |
| src/config/logger.ts | 29 | N | L18 \| const \| logger; L24 \| const \| morganStream | 0/0/0/0/0/0 | N |
| src/config/mail-from.ts | 21 | N | L14 \| function \| resolveMailFromEmail; L18 \| function \| resolveMailFromName | 0/0/0/0/0/0 | N |
| src/middlewares/auth.middleware.ts | 93 | N | L46 \| const \| authMiddleware | 0/0/0/0/0/0 | N |
| src/middlewares/role.middleware.ts | 36 | N | L21 \| const \| requireRole | 0/0/0/0/0/0 | N |
| src/modules/admin/settings/settings.controller.ts | 34 | N | L7 \| class \| AdminSettingsController; L33 \| const \| adminSettingsController | 0/0/0/0/0/0 | N |
| src/modules/admin/settings/settings.service.ts | 19 | N | L3 \| class \| AdminSettingsService; L18 \| const \| adminSettingsService | 0/0/0/0/0/0 | N |
| src/modules/admin/users/users.service.ts | 111 | N | L11 \| class \| AdminUsersService; L110 \| const \| adminUsersService | 0/0/0/0/0/0 | N |
| src/modules/admin/users/users.validators.ts | 19 | N | L3 \| const \| userIdParamSchema; L7 \| const \| assignRoleSchema; L13 \| const \| createUserSchema | 0/0/0/0/0/0 | N |
| src/modules/admin/vdr/vdr.controller.ts | 86 | N | L8 \| class \| AdminVdrController; L85 \| const \| adminVdrController | 4/0/0/3/0/0 | N |
| src/modules/admin/vdr/vdr.service.ts | 298 | N | L19 \| class \| AdminVdrService; L297 \| const \| adminVdrService | 5/0/0/0/0/0 | N |
| src/modules/admin/vdr/vdr.validators.ts | 19 | N | L3 \| const \| createVdrDocumentSchema; L9 \| const \| updateVdrDocumentSchema; L15 \| const \| listVdrDocumentsQuerySchema | 0/0/0/0/0/0 | N |
| src/services/prisma/client.ts | 6 | N | L3 \| const \| prisma | 0/0/0/0/0/0 | N |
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
| 35 | GET | /health | healthHandler |
| 38 | USE | /auth | authRoutes |
| 39 | USE | /contact | contactUsRoutes |
| 40 | USE | /diagnostics | diagnosticsRoutes |
| 41 | USE | /providers | providersRoutes |
| 42 | USE | /sponsors | sponsorsRoutes |
| 45 | USE | /users | authMiddleware; userRoutes |
| 46 | USE | /follows | authMiddleware; followsRoutes |
| 47 | USE | /matches | matchesRoutes |
| 48 | USE | /football | footballRoutes |
| 49 | USE | /schedule | authMiddleware; scheduleRoutes |
| 50 | USE | /teams | authMiddleware; teamsRoutes |
| 51 | USE | /players | authMiddleware; playersRoutes |
| 52 | USE | /search | authMiddleware; searchRoutes |
| 53 | USE | /notifications | authMiddleware; notificationsRoutes |
| 54 | USE | /chat | authMiddleware; chatRouter |
| 55 | USE | /ai | authMiddleware; aiRoutes |
| 58 | GET | / | asyncHandler(adminVdrController.listDocuments) |
| 59 | GET | /investors | asyncHandler(adminVdrController.listInvestors) |
| 60 | GET | /sidebar | asyncHandler(adminVdrController.getSidebarData) |
| 61 | POST | /sidebar/log | asyncHandler(adminVdrController.logActivity) |
| 62 | GET | /:id | asyncHandler(adminVdrController.getDocument) |
| 65 | USE | /vdr | authMiddleware; requireRole('investor'); investorVdrRouter |
| 68 | POST | / | upload.single('file'); asyncHandler(adminSettingsController.updateSetting) |
| 71 | USE | / | adminRoutes |
| 72 | USE | /settings | adminSettingsRouter |
| 75 | USE | /admin | authMiddleware; requireRole('admin'); adminRouter |
| 77 | GET | /settings | asyncHandler(adminSettingsController.getSettings) |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["index.ts"]
 class M0 {
  +healthHandler()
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
 class M4["auth.middleware.ts"]
 class M4 {
  +authMiddleware()
  +verifyToken()
  +getRemoteJwks()
  +extractAppRole()
 }
 class M5["role.middleware.ts"]
 class M5 {
  +requireRole()
 }
 class M6["settings.controller.ts"]
 class M6 {
 }
 class M7["settings.service.ts"]
 class M7 {
 }
 class M8["users.service.ts"]
 class M8 {
 }
 class M9["users.validators.ts"]
 class M9 {
 }
 class M10["vdr.controller.ts"]
 class M10 {
  <<Outlier>>
  <<Untyped>>
 }
 class M11["vdr.service.ts"]
 class M11 {
  <<Outlier>>
  <<Untyped>>
 }
 class M12["vdr.validators.ts"]
 class M12 {
 }
 class M13["client.ts"]
 class M13 {
 }
 class M14["client.ts"]
 class M14 {
  +uploadFile()
  +uploadBuffer()
  +uploadContent()
  +generatePresignedUploadUrl()
 }
 class M15["client.ts"]
 class M15 {
 }
 class M16["api-error.ts"]
 class M16 {
  +statusCodeToErrorCode()
 }
 class M17["async-handler.ts"]
 class M17 {
  +asyncHandler()
 }
 class M18["response.ts"]
 class M18 {
  +sendSuccess()
  +sendError()
 }
 M0 ..> M4 : import L5
 M0 ..> M5 : import L6
 M0 ..> M10 : import L24
 M0 ..> M6 : import L25
 M0 ..> M17 : import L27
 M1 ..> M3 : import L4
 M2 ..> M1 : import L4
 M4 ..> M1 : import L5
 M4 ..> M16 : import L7
 M5 ..> M16 : import L4
 M6 ..> M7 : import L3
 M6 ..> M18 : import L4
 M6 ..> M14 : import L5
 M7 ..> M13 : import L1
 M8 ..> M2 : import L3
 M8 ..> M15 : import L4
 M8 ..> M16 : import L6
 M8 ..> M9 : import L7
 M10 ..> M11 : import L3
 M10 ..> M8 : import L4
 M10 ..> M12 : import L5
 M10 ..> M18 : import L6
 M11 ..> M2 : import L3
 M11 ..> M15 : import L4
 M11 ..> M14 : import L5
 M11 ..> M16 : import L6
 M11 ..> M12 : import L7
 M14 ..> M1 : import L5
 M14 ..> M2 : import L6
 M14 ..> M16 : import L7
 M15 ..> M1 : import L3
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
 Logic["Inspected orchestration - A103"]:::outlier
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
| `APP_NAME` at src/routes/index.ts:L32 | Serializer expression; upstream mapping UNKNOWN if not literal | `service` | UNKNOWN (FE file not attached) | N | N |
| `'ok'` at src/routes/index.ts:L32 | Serializer expression; upstream mapping UNKNOWN if not literal | `status` | UNKNOWN (FE file not attached) | N | N |
| `new Date().toISOString()` at src/routes/index.ts:L32 | Serializer expression; upstream mapping UNKNOWN if not literal | `timestamp` | UNKNOWN (FE file not attached) | N | N |
| `false` at src/modules/admin/settings/settings.controller.ts:L25 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `'Value or file is required'` at src/modules/admin/settings/settings.controller.ts:L25 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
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
 Module["index.ts"]:::outlier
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
| A103-01 | TS_SPEC_VIOLATION | LOW | src/modules/admin/vdr/vdr.controller.ts:L11 | source type boundary | EXPLICIT_ANY=4; NON_NULL_ASSERT=3 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A103-02 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/admin/vdr/vdr.service.ts:L20 | AdminVdrService.listDocuments | 65 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A103-03 | TS_SPEC_VIOLATION | LOW | src/modules/admin/vdr/vdr.service.ts:L143 | source type boundary | EXPLICIT_ANY=5 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A103-01, A103-02, A103-03. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | prisma.site_settings.findMany({ where }) | READ | UNKNOWN (file not attached) | N | src/modules/admin/settings/settings.service.ts:L6 |
| RELATIONAL_DB | prisma.site_settings.upsert({ where: { key }, update: { value, updated_at: new Date() }, create: { key, value } }) | WRITE | UNKNOWN (file not attached) | N | src/modules/admin/settings/settings.service.ts:L10 |
| RELATIONAL_DB | supabaseAdminClient.from('vdr_documents') | READ | UNKNOWN (file not attached) | N | src/modules/admin/vdr/vdr.service.ts:L25 |
| RELATIONAL_DB | supabaseAdminClient.from('vdr_documents') | READ | UNKNOWN (file not attached) | N | src/modules/admin/vdr/vdr.service.ts:L87 |
| RELATIONAL_DB | supabaseAdminClient.from('vdr_documents') | READ | UNKNOWN (file not attached) | N | src/modules/admin/vdr/vdr.service.ts:L116 |
| RELATIONAL_DB | supabaseAdminClient.from('vdr_documents') | READ | UNKNOWN (file not attached) | N | src/modules/admin/vdr/vdr.service.ts:L162 |
| RELATIONAL_DB | supabaseAdminClient.from('vdr_documents') | READ | UNKNOWN (file not attached) | N | src/modules/admin/vdr/vdr.service.ts:L179 |
| RELATIONAL_DB | supabaseAdminClient.from('vdr_activity_logs') | READ | UNKNOWN (file not attached) | N | src/modules/admin/vdr/vdr.service.ts:L188 |
| RELATIONAL_DB | supabaseAdminClient.from('vdr_documents') | READ | UNKNOWN (file not attached) | N | src/modules/admin/vdr/vdr.service.ts:L200 |
| RELATIONAL_DB | supabaseAdminClient.from('vdr_activity_logs') | READ | UNKNOWN (file not attached) | N | src/modules/admin/vdr/vdr.service.ts:L281 |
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

- [x] Diagram nodes: D1=20, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| src/routes/index.ts | 8433137b027c0cc60b90702e8a69ffea49f9a5296744ecee0a10f97910215746 |
| src/config/env.ts | c5a23c9f66058d26f4acbbe8c5bbaf6de669fe84b15242c35d8d23c1d5287b35 |
| src/config/logger.ts | bc14591fdbe77874e71ad5e773352ff2b2353725c4c995d5583325f558dcbd8d |
| src/config/mail-from.ts | ed7faf611ee4ff5d49460221c1d3a5548e8389cb5ffd8c007e3f7fbf595f9aa6 |
| src/middlewares/auth.middleware.ts | 43a78ee6e5d39c10e11ed033652fbfafc4b2e4802217dfc3a11c1d42eb9a1315 |
| src/middlewares/role.middleware.ts | 2cd277742d4f53441a75903eafa987480e1081f9b2c081dedf74006b6d93eea5 |
| src/modules/admin/settings/settings.controller.ts | cc454035f3d2a5c25344a17e105aaf174eec961340498dbeb8f67ab394d81340 |
| src/modules/admin/settings/settings.service.ts | 5dd44c0faa81d8355d1e56bbfcc36090b10cffeb9679ec8fa5362795be8420d4 |
| src/modules/admin/users/users.service.ts | 70e31003b0fdfe9548691e14ad3b97ef165f394abe2d50eedaa1f2c2f731bcfa |
| src/modules/admin/users/users.validators.ts | 5d87318c38de07185470c2c90d468b323fa843ea0e63778af26e5cce67bc7d79 |
| src/modules/admin/vdr/vdr.controller.ts | 94cfd8cd3adb331140bdafa074d1347b2e8b5bbebce8a680e448aecf9b79904a |
| src/modules/admin/vdr/vdr.service.ts | 4fc6a569768b8760e7bbba6221751245f478f1233617f833d55e01f2a4bceef8 |
| src/modules/admin/vdr/vdr.validators.ts | 0075ab61fa7e55e16786eb135c58d22f7663c549aa59e129f0ffe2d80d876006 |
| src/services/prisma/client.ts | 24d61421cf20e7c94fae07459e5aa3b92182de7149454a77ff42d484968464d0 |
| src/services/s3/client.ts | 8aa2e8a9aef8c60d43556cf22edd6ae2d9e26547d6842bb0ba253f70fb4838f9 |
| src/services/supabase/client.ts | 2137057ffd6a55f05a8b6a7c1af97c0c9e42fd758774208705c2b17d43a88dfa |
| src/utils/api-error.ts | debd4ceee36ee64d3d5beec890cf1076f6a81237a73f40ac6f830b7ff9e2ac8e |
| src/utils/async-handler.ts | d4d9b8d3d0f2e1b898501d9ddfa802a1101a663602c3d9dce5ead0f94a9d64d6 |
| src/utils/response.ts | ef2ef333c608e0c2b5453eb7d03a69004d0af7392c901c093df7866af72668aa |
