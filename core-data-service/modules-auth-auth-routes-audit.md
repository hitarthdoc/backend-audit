# auth.routes.ts — services/core-data-service audit

```yaml
deploy_unit: "services/core-data-service"
flow_name: "modules-auth-auth-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: authentication
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/core-data-service/src/modules/auth/auth.routes.ts"
  - "services/core-data-service/src/config/env.config.ts"
  - "services/core-data-service/src/config/redis.config.ts"
  - "services/core-data-service/src/config/supabase.config.ts"
  - "services/core-data-service/src/http/api-error.ts"
  - "services/core-data-service/src/http/api-response.ts"
  - "services/core-data-service/src/http/async-handler.ts"
  - "services/core-data-service/src/middleware/require-bearer.ts"
  - "services/core-data-service/src/modules/auth/auth.controller.ts"
  - "services/core-data-service/src/modules/auth/auth.service.ts"
  - "services/core-data-service/src/modules/auth/auth.validators.ts"
  - "services/core-data-service/src/modules/onboarding/onboarding.service.ts"
  - "services/core-data-service/src/modules/profile/avatar.service.ts"
  - "services/core-data-service/src/modules/profile/profile.mapper.ts"
  - "services/core-data-service/src/utils/logger.ts"
unattached_dependencies:
  - "services/core-data-service/src/modules/onboarding/onboarding.service.ts:L4 \u2192 ./onboarding.state \u2014 UNKNOWN (file not attached)"
  - "services/core-data-service/src/modules/profile/profile.mapper.ts:L2 \u2192 ../../utils/s3-url \u2014 UNKNOWN (file not attached)"
  - "services/core-data-service/src/modules/profile/profile.mapper.ts:L3 \u2192 ../onboarding/onboarding.state \u2014 UNKNOWN (file not attached)"
  - "services/core-data-service/src/modules/profile/profile.mapper.ts:L4 \u2192 ../onboarding/onboarding.state \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [core-data-service--modules-auth-auth-routes-audit.txt](../evidence/core-data-service--modules-auth-auth-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/core-data-service/src/modules/auth/auth.routes.ts | 30 | N | L29 \| const \| authRoutes | 0/0/0/0/0/0 | N |
| services/core-data-service/src/config/env.config.ts | 67 | N | L65 \| const \| env; L66 \| const \| isProdLikeEnv | 0/0/0/0/0/0 | N |
| services/core-data-service/src/config/redis.config.ts | 16 | N | L5 \| const \| redisClient | 0/0/0/0/0/0 | N |
| services/core-data-service/src/config/supabase.config.ts | 28 | N | L12 \| const \| supabaseAdmin; L19 \| const \| supabaseAnon; L26 \| const \| createEphemeralAnonClient | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/api-error.ts | 12 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/api-response.ts | 14 | N | L3 \| function \| sendSuccess; L7 \| function \| sendError; L11 \| function \| sendInternalError | 0/0/0/0/0/0 | N |
| services/core-data-service/src/http/async-handler.ts | 9 | N | L5 \| const \| asyncHandler | 0/0/0/0/0/0 | N |
| services/core-data-service/src/middleware/require-bearer.ts | 74 | N | L10 \| const \| blacklistKeyForToken; L39 \| const \| requireBearerUser | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/auth/auth.controller.ts | 122 | N | L19 \| const \| avatarUpload; L24 \| const \| mapMulterError; L34 \| class \| AuthController; L121 \| const \| authController | 0/0/0/4/0/0 | N |
| services/core-data-service/src/modules/auth/auth.service.ts | 377 | Y | L59 \| class \| AuthService; L376 \| const \| authService | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/auth/auth.validators.ts | 78 | N | L3 \| const \| signupMetadataSchema; L12 \| const \| signupSchema; L21 \| const \| loginSchema; L28 \| const \| emailCodeSchema; L35 \| const \| emailOnlySchema; L41 \| const \| refreshSchema; L47 \| const \| logoutSchema; L53 \| const \| resetPasswordSchema; L60 \| const \| changePasswordSchema; L67 \| const \| profileFieldsSchema | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/onboarding/onboarding.service.ts | 155 | N | L11 \| class \| OnboardingService; L153 \| const \| onboardingService; L154 \| re-export \| ./onboarding.state | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/profile/avatar.service.ts | 223 | N | L106 \| const \| getSignedAvatarUrl; L200 \| const \| uploadAvatar | 0/0/0/0/0/0 | N |
| services/core-data-service/src/modules/profile/profile.mapper.ts | 72 | N | L6 \| type \| PublicUser; L29 \| const \| mapAuthUser; L60 \| const \| mapSession | 0/0/0/0/0/0 | N |
| services/core-data-service/src/utils/logger.ts | 11 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

- services/core-data-service/src/modules/auth/auth.service.ts:L15 ALLOWED_SIGNUP_METADATA: populated const Set treated as lookup data, not an authoritative cross-request cache.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 8 | POST | /signup | asyncHandler(authController.signup) |
| 9 | POST | /login | asyncHandler(authController.login) |
| 10 | POST | /refresh | asyncHandler(authController.refresh) |
| 11 | POST | /verify-email | asyncHandler(authController.verifyEmail) |
| 12 | POST | /resend-verification | asyncHandler(authController.resendVerification) |
| 13 | POST | /forgot-password | asyncHandler(authController.forgotPassword) |
| 14 | POST | /verify-recovery-code | asyncHandler(authController.verifyRecoveryCode) |
| 15 | POST | /reset-password | asyncHandler(authController.resetPassword) |
| 17 | POST | /logout | requireBearerUser; asyncHandler(authController.logout) |
| 18 | POST | /change-password | requireBearerUser; asyncHandler(authController.changePassword) |
| 19 | GET | /me | requireBearerUser; asyncHandler(authController.me) |
| 20 | PATCH | /profile | requireBearerUser; avatarUpload.single('avatar'); mapMulterError; asyncHandler(authController.updateProfile) |
| 27 | DELETE | /account | requireBearerUser; asyncHandler(authController.deleteAccount) |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["auth.routes.ts"]
 class M0 {
 }
 class M1["env.config.ts"]
 class M1 {
 }
 class M2["redis.config.ts"]
 class M2 {
 }
 class M3["supabase.config.ts"]
 class M3 {
  +createEphemeralAnonClient()
 }
 class M4["api-error.ts"]
 class M4 {
 }
 class M5["api-response.ts"]
 class M5 {
  +sendSuccess()
  +sendError()
  +sendInternalError()
 }
 class M6["async-handler.ts"]
 class M6 {
  +asyncHandler()
 }
 class M7["require-bearer.ts"]
 class M7 {
  +requireBearerUser()
  +verifySupabaseToken()
  +getRemoteJwks()
  +getHs256Key()
 }
 class M8["auth.controller.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
  +mapMulterError()
 }
 class M9["auth.service.ts"]
 class M9 {
  <<Outlier>>
  +sanitizeSignupMetadata()
  +globalSignOut()
  +isTokenBlacklisted()
  +isDuplicateEmailSignupResponse()
 }
 class M10["auth.validators.ts"]
 class M10 {
 }
 class M11["onboarding.service.ts"]
 class M11 {
 }
 class M12["avatar.service.ts"]
 class M12 {
  +uploadToS3()
  +detectImage()
  +getSignedAvatarUrl()
  +ensureAvatarBucket()
 }
 class M13["profile.mapper.ts"]
 class M13 {
  +mapAuthUser()
  +mapSession()
 }
 class M14["logger.ts"]
 class M14 {
 }
 M0 ..> M6 : import L2
 M0 ..> M7 : import L3
 M0 ..> M8 : import L4
 M2 ..> M1 : import L2
 M2 ..> M14 : import L3
 M3 ..> M1 : import L2
 M7 ..> M1 : import L4
 M7 ..> M2 : import L5
 M7 ..> M4 : import L6
 M8 ..> M1 : import L3
 M8 ..> M4 : import L4
 M8 ..> M5 : import L5
 M8 ..> M9 : import L6
 M8 ..> M10 : import L7
 M9 ..> M3 : import L2
 M9 ..> M2 : import L3
 M9 ..> M4 : import L4
 M9 ..> M7 : import L5
 M9 ..> M14 : import L6
 M9 ..> M11 : import L7
 M9 ..> M12 : import L8
 M9 ..> M13 : import L9
 M11 ..> M3 : import L1
 M11 ..> M4 : import L2
 M11 ..> M14 : import L3
 M12 ..> M1 : import L6
 M12 ..> M3 : import L7
 M12 ..> M4 : import L8
 M14 ..> M1 : import L2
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
 Logic["Inspected orchestration - A013"]:::outlier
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
| `false` at services/core-data-service/src/http/api-response.ts:L8 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code, message }` at services/core-data-service/src/http/api-response.ts:L8 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["auth.routes.ts"]:::outlier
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
| A013-01 | TS_SPEC_VIOLATION | LOW | services/core-data-service/src/modules/auth/auth.controller.ts:L99 | source type boundary | NON_NULL_ASSERT=4 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A013-02 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/core-data-service/src/modules/auth/auth.service.ts:L1 | auth.service.ts | 377 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |

Diagram outlier parity: Module/Logic maps to A013-01, A013-02. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.get(blacklistKeyForToken(token)) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/middleware/require-bearer.ts:L52 |
| CACHE | redisClient.set(blacklistKeyForToken(token)) | WRITE | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/auth/auth.service.ts:L29 |
| CACHE | redisClient.get(blacklistKeyForToken(token)) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/auth/auth.service.ts:L34 |
| CACHE | redisClient.set(ˋ${RESET_KEY_PREFIX}${resetToken}ˋ) | WRITE | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/auth/auth.service.ts:L210 |
| CACHE | redisClient.get(key) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/auth/auth.service.ts:L224 |
| CACHE | redisClient.del(key) | WRITE | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/auth/auth.service.ts:L240 |
| RELATIONAL_DB | supabaseAdmin.from('user_device_tokens') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/auth/auth.service.ts:L369 |
| RELATIONAL_DB | supabaseAdmin.from('user_follows_teams') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/auth/auth.service.ts:L370 |
| RELATIONAL_DB | supabaseAdmin.from('user_follows_players') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/auth/auth.service.ts:L371 |
| RELATIONAL_DB | supabaseAdmin.from('user_onboarding') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/auth/auth.service.ts:L372 |
| RELATIONAL_DB | supabaseAdmin.from(TABLE).upsert({ supabase_id: userId, updated_at: new Date().toISOString() }) | WRITE | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L14 |
| RELATIONAL_DB | supabaseAdmin.from(TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L14 |
| RELATIONAL_DB | supabaseAdmin.from(TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L31 |
| RELATIONAL_DB | supabaseAdmin.from('user_follows_teams') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L48 |
| RELATIONAL_DB | supabaseAdmin.from('user_follows_players') | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L49 |
| RELATIONAL_DB | supabaseAdmin.from(TABLE).upsert(updateData) | WRITE | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L70 |
| RELATIONAL_DB | supabaseAdmin.from(TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L70 |
| RELATIONAL_DB | supabaseAdmin.from(TABLE) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/onboarding/onboarding.service.ts:L71 |
| RELATIONAL_DB | supabaseAdmin.storage.from(AVATAR_BUCKET) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/profile/avatar.service.ts:L101 |
| RELATIONAL_DB | supabaseAdmin.storage.from(AVATAR_BUCKET) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/profile/avatar.service.ts:L144 |
| OBJECT_STORE | getS3().send(new PutObjectCommand({ Bucket: legacyS3Bucket(), Key: key, Body: file.buffer, ContentType: detected.mime })) | READ | UNKNOWN (file not attached) | N | services/core-data-service/src/modules/profile/avatar.service.ts:L163 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=16, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/core-data-service/src/modules/auth/auth.routes.ts | 64e87e650204acff1f3c2f2423efb9ac7dcd3dec064dbb50388c8e9c0e7e7c2c |
| services/core-data-service/src/config/env.config.ts | 61f762294c74d44762da0a89756aa25e94aad83865bd2483c806cd76899a4d99 |
| services/core-data-service/src/config/redis.config.ts | 7f75345682aafbc592664fb99cc62607d2b8e38461ca59d333fc94dafdede9b7 |
| services/core-data-service/src/config/supabase.config.ts | f3dcc9e4920e8d0b2389d2ba9fd34566fc76fe0a77f54fc1d8d7b4311b3580ca |
| services/core-data-service/src/http/api-error.ts | 0ccb0ff72e69e7f1d59597160f596b441f6f1791797d8286571540b5a4229426 |
| services/core-data-service/src/http/api-response.ts | 90295bd523d049ab34962c86f3b56e6b3f95063ee4acc98c26b021171a6ba74b |
| services/core-data-service/src/http/async-handler.ts | 842b5caab3f1b8f68304f00a29e4f75658c10778b791570a6d61b40cc4fc4023 |
| services/core-data-service/src/middleware/require-bearer.ts | 1b090d3549ccd4c33cd078e92fedec98f704d6345c41d146ab7f47cc98c77718 |
| services/core-data-service/src/modules/auth/auth.controller.ts | c157e6ec434e80881fafc7b708693b7827e1cfa3902a9c2d90253735fa828318 |
| services/core-data-service/src/modules/auth/auth.service.ts | 50b8b0f207f8ca9ffef4769ac125e1c3d47ad55e7a255f261fc6757b871d0bfb |
| services/core-data-service/src/modules/auth/auth.validators.ts | 665032d1df764e30ff37bfc8e1d615e5bd6b05740d95018451dca540d05e524f |
| services/core-data-service/src/modules/onboarding/onboarding.service.ts | 00b76098c96cf87350a97ed9e45af65a21d1cb634a42ded5b95e4ff96e19a07a |
| services/core-data-service/src/modules/profile/avatar.service.ts | 8f533a3c4ad2cffd90ff07a1a4900268a375c7abc2c1703b0b1241482ed2805f |
| services/core-data-service/src/modules/profile/profile.mapper.ts | e3b1c87d88fb17704058e77e7fbc7d4cd417eeab07f2de96eca9d66a5a533924 |
| services/core-data-service/src/utils/logger.ts | e43f1e53eb94313e299645dae5f7837365f92abf8ceb28020f9a8c59db7f3c64 |
