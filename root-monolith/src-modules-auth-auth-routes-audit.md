# auth.routes.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-modules-auth-auth-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: authentication
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/modules/auth/auth.routes.ts"
  - "src/config/env.ts"
  - "src/config/logger.ts"
  - "src/config/mail-from.ts"
  - "src/middlewares/auth.middleware.ts"
  - "src/middlewares/rate-limit.middleware.ts"
  - "src/middlewares/validation.middleware.ts"
  - "src/modules/auth/auth.controller.ts"
  - "src/modules/auth/auth.service.ts"
  - "src/modules/auth/auth.validators.ts"
  - "src/services/supabase/client.ts"
  - "src/utils/api-error.ts"
  - "src/utils/async-handler.ts"
  - "src/utils/response.ts"
unattached_dependencies:
  - "src/middlewares/auth.middleware.ts:L6 \u2192 ../types \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-modules-auth-auth-routes-audit.txt](../evidence/root-monolith--src-modules-auth-auth-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/modules/auth/auth.routes.ts | 381 | Y | L380 \| const \| authRoutes | 0/0/0/0/0/0 | N |
| src/config/env.ts | 98 | N | L96 \| const \| env; L97 \| const \| corsOrigins | 0/0/0/0/0/0 | N |
| src/config/logger.ts | 29 | N | L18 \| const \| logger; L24 \| const \| morganStream | 0/0/0/0/0/0 | N |
| src/config/mail-from.ts | 21 | N | L14 \| function \| resolveMailFromEmail; L18 \| function \| resolveMailFromName | 0/0/0/0/0/0 | N |
| src/middlewares/auth.middleware.ts | 93 | N | L46 \| const \| authMiddleware | 0/0/0/0/0/0 | N |
| src/middlewares/rate-limit.middleware.ts | 78 | N | L6 \| const \| shouldApplyGlobalRateLimit; L9 \| const \| tokenRefreshLimiter; L23 \| const \| authLimiter; L43 \| const \| passwordResetRateLimitKey; L50 \| const \| passwordResetLimiter; L65 \| const \| resendVerificationLimiter | 0/0/0/0/0/0 | N |
| src/middlewares/validation.middleware.ts | 10 | N | L4 \| const \| validate | 0/0/0/0/0/0 | N |
| src/modules/auth/auth.controller.ts | 142 | N | L6 \| class \| AuthController; L141 \| const \| authController | 0/0/0/5/0/0 | N |
| src/modules/auth/auth.service.ts | 393 | Y | L11 \| class \| AuthService; L392 \| const \| authService | 0/0/0/0/0/0 | N |
| src/modules/auth/auth.validators.ts | 69 | N | L11 \| const \| signupSchema; L21 \| const \| loginSchema; L26 \| const \| refreshTokenSchema; L30 \| const \| verifyEmailSchema; L35 \| const \| resendVerificationSchema; L39 \| const \| forgotPasswordSchema; L43 \| const \| resetPasswordSchema; L48 \| const \| verifyRecoveryCodeSchema; L53 \| const \| changePasswordSchema; L58 \| const \| updateProfileSchema; L68 \| const \| deleteAccountSchema | 0/0/0/0/0/0 | N |
| src/services/supabase/client.ts | 18 | N | L5 \| const \| supabaseAnonClient; L12 \| const \| supabaseAdminClient | 0/0/0/0/0/0 | N |
| src/utils/api-error.ts | 33 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| src/utils/async-handler.ts | 8 | N | L3 \| const \| asyncHandler | 0/0/0/0/0/0 | N |
| src/utils/response.ts | 33 | N | L14 \| const \| sendSuccess; L24 \| const \| sendError | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 83 | POST | /signup | authLimiter; validate(signupSchema); asyncHandler(authController.signup) |
| 107 | POST | /login | authLimiter; validate(loginSchema); asyncHandler(authController.login) |
| 130 | POST | /refresh | tokenRefreshLimiter; validate(refreshTokenSchema); asyncHandler(authController.refreshToken) |
| 159 | POST | /verify-email | validate(verifyEmailSchema); asyncHandler(authController.verifyEmail) |
| 160 | POST | /verify-recovery-code | validate(verifyRecoveryCodeSchema); asyncHandler(authController.verifyRecoveryCode) |
| 181 | POST | /resend-verification | resendVerificationLimiter; validate(resendVerificationSchema); asyncHandler(authController.resendVerification) |
| 207 | POST | /forgot-password | passwordResetLimiter; validate(forgotPasswordSchema); asyncHandler(authController.forgotPassword) |
| 237 | POST | /reset-password | passwordResetLimiter; validate(resetPasswordSchema); asyncHandler(authController.resetPassword) |
| 260 | POST | /logout | authMiddleware; asyncHandler(authController.logout) |
| 286 | POST | /change-password | authMiddleware; validate(changePasswordSchema); asyncHandler(authController.changePassword) |
| 307 | GET | /me | authMiddleware; asyncHandler(authController.getMe) |
| 341 | PATCH | /profile | authMiddleware; handleAvatarUpload; validate(updateProfileSchema); asyncHandler(authController.updateProfile) |
| 373 | DELETE | /account | authMiddleware; validate(deleteAccountSchema); asyncHandler(authController.deleteAccount) |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["auth.routes.ts"]
 class M0 {
  <<Outlier>>
  +handleAvatarUpload()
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
 class M5["rate-limit.middleware.ts"]
 class M5 {
  +passwordResetRateLimitKey()
  +shouldApplyGlobalRateLimit()
 }
 class M6["validation.middleware.ts"]
 class M6 {
  +validate()
 }
 class M7["auth.controller.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
 }
 class M8["auth.service.ts"]
 class M8 {
  <<Outlier>>
  +buildAvatarUrl()
 }
 class M9["auth.validators.ts"]
 class M9 {
 }
 class M10["client.ts"]
 class M10 {
 }
 class M11["api-error.ts"]
 class M11 {
  +statusCodeToErrorCode()
 }
 class M12["async-handler.ts"]
 class M12 {
  +asyncHandler()
 }
 class M13["response.ts"]
 class M13 {
  +sendSuccess()
  +sendError()
 }
 M0 ..> M4 : import L5
 M0 ..> M11 : import L6
 M0 ..> M5 : import L7
 M0 ..> M6 : import L13
 M0 ..> M12 : import L14
 M0 ..> M7 : import L15
 M0 ..> M9 : import L16
 M1 ..> M3 : import L4
 M2 ..> M1 : import L4
 M4 ..> M1 : import L5
 M4 ..> M11 : import L7
 M5 ..> M1 : import L4
 M7 ..> M13 : import L3
 M7 ..> M8 : import L4
 M8 ..> M1 : import L1
 M8 ..> M2 : import L2
 M8 ..> M10 : import L3
 M8 ..> M11 : import L4
 M10 ..> M1 : import L3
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
 Logic["Inspected orchestration - A086"]:::outlier
 Reply["Response or background completion"]
 External["Unattached dependency behavior UNKNOWN"]
 Entry --> Guard
 Guard ==> Logic
 Logic --> Reply
 Logic --> External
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
| A086-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/auth/auth.routes.ts:L1 | auth.routes.ts | 381 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A086-02 | TS_SPEC_VIOLATION | LOW | src/modules/auth/auth.controller.ts:L42 | source type boundary | NON_NULL_ASSERT=5 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A086-03 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/auth/auth.service.ts:L1 | auth.service.ts | 393 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |

Diagram outlier parity: Module/Logic maps to A086-01, A086-02, A086-03. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| EXTERNAL_API | UNKNOWN (file not attached); no direct store call established | READ | N/A | N | N/A |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=15, D2=5, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| src/modules/auth/auth.routes.ts | ea4882967a736a5ba6bdff5993dcce4379432b0b3589b80b5c554ac64c33cdea |
| src/config/env.ts | c5a23c9f66058d26f4acbbe8c5bbaf6de669fe84b15242c35d8d23c1d5287b35 |
| src/config/logger.ts | bc14591fdbe77874e71ad5e773352ff2b2353725c4c995d5583325f558dcbd8d |
| src/config/mail-from.ts | ed7faf611ee4ff5d49460221c1d3a5548e8389cb5ffd8c007e3f7fbf595f9aa6 |
| src/middlewares/auth.middleware.ts | 43a78ee6e5d39c10e11ed033652fbfafc4b2e4802217dfc3a11c1d42eb9a1315 |
| src/middlewares/rate-limit.middleware.ts | eb42aceed432f9610bfc8a537f58fc86c0e652e8dd8fd9f3a676ad7517a7bbe0 |
| src/middlewares/validation.middleware.ts | 59f93868f581752a8a11d49e44dca06d98cbe3b249be4dee5b4cec7c6da62999 |
| src/modules/auth/auth.controller.ts | c6bc53d0093fca26ed29881d100d8a83ff37d026295bcdcbb76e80b614598af9 |
| src/modules/auth/auth.service.ts | 5499ae23aaa6237bae497293099bea7084700331b861b53d7fda28315af72ab3 |
| src/modules/auth/auth.validators.ts | 54f05824d9064334e8091ae81b27dc994b370ba8d87688e823cc974562fb3a0c |
| src/services/supabase/client.ts | 2137057ffd6a55f05a8b6a7c1af97c0c9e42fd758774208705c2b17d43a88dfa |
| src/utils/api-error.ts | debd4ceee36ee64d3d5beec890cf1076f6a81237a73f40ac6f830b7ff9e2ac8e |
| src/utils/async-handler.ts | d4d9b8d3d0f2e1b898501d9ddfa802a1101a663602c3d9dce5ead0f94a9d64d6 |
| src/utils/response.ts | ef2ef333c608e0c2b5453eb7d03a69004d0af7392c901c093df7866af72668aa |
