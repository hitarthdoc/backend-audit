# ai.routes.ts — services/ai-gen-service audit

```yaml
deploy_unit: "services/ai-gen-service"
flow_name: "routes-ai-routes"
unit_type: API_ROUTER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: ai-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - "services/ai-gen-service/src/routes/ai.routes.ts"
  - "services/ai-gen-service/src/cache/ai-cache.service.ts"
  - "services/ai-gen-service/src/config/env.config.ts"
  - "services/ai-gen-service/src/config/redis.config.ts"
  - "services/ai-gen-service/src/controllers/ai.controller.ts"
  - "services/ai-gen-service/src/dtos/ai.dto.ts"
  - "services/ai-gen-service/src/middleware/ai-user-quota.middleware.ts"
  - "services/ai-gen-service/src/services/article.service.ts"
  - "services/ai-gen-service/src/services/ask-arena.service.ts"
  - "services/ai-gen-service/src/services/llm-router.service.ts"
  - "services/ai-gen-service/src/services/trivia.service.ts"
  - "services/ai-gen-service/src/utils/logger.ts"
unattached_dependencies:
  - "services/ai-gen-service/src/services/llm-router.service.ts:L2 \u2192 ../config/openai.config \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [ai-gen-service--routes-ai-routes-audit.txt](../evidence/ai-gen-service--routes-ai-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| services/ai-gen-service/src/routes/ai.routes.ts | 30 | N | L29 \| const \| aiRoutes | 0/0/0/0/0/0 | N |
| services/ai-gen-service/src/cache/ai-cache.service.ts | 48 | N | L5 \| class \| AiCacheService; L47 \| const \| aiCacheService | 0/0/0/0/0/0 | N |
| services/ai-gen-service/src/config/env.config.ts | 55 | N | L54 \| const \| env | 0/0/0/0/0/0 | N |
| services/ai-gen-service/src/config/redis.config.ts | 19 | N | L4 \| const \| redisClient | 0/0/0/0/0/0 | N |
| services/ai-gen-service/src/controllers/ai.controller.ts | 130 | N | L7 \| class \| AiController; L129 \| const \| aiController | 0/0/0/0/0/0 | N |
| services/ai-gen-service/src/dtos/ai.dto.ts | 38 | N | L3 \| const \| TriviaQuerySchema; L13 \| const \| AskArenaQuerySchema; L19 \| const \| ArticleQuerySchema; L24 \| const \| ChatMessageSchema; L29 \| const \| ChatCompletionQuerySchema; L34 \| type \| TriviaQueryDTO; L35 \| type \| AskArenaQueryDTO; L36 \| type \| ArticleQueryDTO; L37 \| type \| ChatCompletionQueryDTO | 0/0/0/0/0/0 | N |
| services/ai-gen-service/src/middleware/ai-user-quota.middleware.ts | 58 | N | L10 \| const \| aiUserQuotaMiddleware | 0/0/0/0/0/0 | N |
| services/ai-gen-service/src/services/article.service.ts | 253 | N | L6 \| type \| ArticleResponse; L20 \| class \| ArticleService; L236 \| type \| ReelResponse; L252 \| const \| articleService | 1/0/0/0/0/0 | N |
| services/ai-gen-service/src/services/ask-arena.service.ts | 87 | N | L6 \| type \| AskArenaResponse; L14 \| class \| AskArenaService; L86 \| const \| askArenaService | 0/0/0/0/0/0 | N |
| services/ai-gen-service/src/services/llm-router.service.ts | 113 | N | L5 \| type \| LlmCompletionRequest; L12 \| class \| LlmRouterService; L112 \| const \| llmRouterService | 0/0/0/0/0/0 | N |
| services/ai-gen-service/src/services/trivia.service.ts | 240 | N | L7 \| type \| TriviaQuizResponse; L127 \| function \| triviaSportSlug; L131 \| function \| triviaContentForSport; L137 \| class \| TriviaService; L239 \| const \| triviaService | 1/0/0/0/0/0 | N |
| services/ai-gen-service/src/utils/logger.ts | 17 | N | L4 \| const \| logger | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 9 | POST | /ai/trivia | aiUserQuotaMiddleware; inline-handler |
| 12 | POST | /ai/ask-arena | aiUserQuotaMiddleware; inline-handler |
| 13 | POST | /ask-arena | aiUserQuotaMiddleware; inline-handler |
| 16 | POST | /ai/chat | aiUserQuotaMiddleware; inline-handler |
| 17 | POST | /chat | aiUserQuotaMiddleware; inline-handler |
| 20 | GET | /ai/articles | inline-handler |
| 21 | GET | /articles | inline-handler |
| 22 | POST | /ai/articles | aiUserQuotaMiddleware; inline-handler |
| 23 | POST | /articles | aiUserQuotaMiddleware; inline-handler |
| 26 | GET | /ai/reels | inline-handler |
| 27 | GET | /reels | inline-handler |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["ai.routes.ts"]
 class M0 {
 }
 class M1["ai-cache.service.ts"]
 class M1 {
 }
 class M2["env.config.ts"]
 class M2 {
  <<Outlier>>
 }
 class M3["redis.config.ts"]
 class M3 {
 }
 class M4["ai.controller.ts"]
 class M4 {
 }
 class M5["ai.dto.ts"]
 class M5 {
 }
 class M6["ai-user-quota.middleware.ts"]
 class M6 {
  +aiUserQuotaMiddleware()
 }
 class M7["article.service.ts"]
 class M7 {
  <<Outlier>>
  <<Untyped>>
 }
 class M8["ask-arena.service.ts"]
 class M8 {
 }
 class M9["llm-router.service.ts"]
 class M9 {
 }
 class M10["trivia.service.ts"]
 class M10 {
  <<Outlier>>
  <<Untyped>>
  +triviaContentForSport()
  +triviaSportSlug()
 }
 class M11["logger.ts"]
 class M11 {
 }
 M0 ..> M4 : import L2
 M0 ..> M6 : import L3
 M1 ..> M2 : import L1
 M1 ..> M3 : import L2
 M1 ..> M11 : import L3
 M3 ..> M2 : import L2
 M4 ..> M5 : import L2
 M4 ..> M7 : import L3
 M4 ..> M8 : import L4
 M4 ..> M10 : import L5
 M6 ..> M2 : import L2
 M6 ..> M3 : import L3
 M7 ..> M1 : import L1
 M7 ..> M5 : import L2
 M7 ..> M11 : import L3
 M7 ..> M9 : import L4
 M8 ..> M1 : import L1
 M8 ..> M5 : import L2
 M8 ..> M11 : import L3
 M8 ..> M9 : import L4
 M9 ..> M2 : import L1
 M9 ..> M11 : import L3
 M10 ..> M1 : import L1
 M10 ..> M2 : import L2
 M10 ..> M5 : import L3
 M10 ..> M11 : import L4
 M10 ..> M9 : import L5
 M11 ..> M2 : import L2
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
 Logic["Inspected orchestration - A004"]:::outlier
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
| `true` at services/ai-gen-service/src/controllers/ai.controller.ts:L16 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `quiz` at services/ai-gen-service/src/controllers/ai.controller.ts:L16 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/ai-gen-service/src/controllers/ai.controller.ts:L20 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INVALID_TRIVIA_REQUEST', message: 'Invalid trivia request' }` at services/ai-gen-service/src/controllers/ai.controller.ts:L21 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `response` at services/ai-gen-service/src/controllers/ai.controller.ts:L34 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INVALID_ASK_REQUEST', message: 'Invalid ask request' }` at services/ai-gen-service/src/controllers/ai.controller.ts:L39 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `articles` at services/ai-gen-service/src/controllers/ai.controller.ts:L53 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INTERNAL_ERROR', message: 'Failed to list articles' }` at services/ai-gen-service/src/controllers/ai.controller.ts:L58 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `reels` at services/ai-gen-service/src/controllers/ai.controller.ts:L70 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INTERNAL_ERROR', message: 'Failed to list reels' }` at services/ai-gen-service/src/controllers/ai.controller.ts:L75 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `article` at services/ai-gen-service/src/controllers/ai.controller.ts:L88 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INVALID_ARTICLE_REQUEST', message: 'Invalid article request' }` at services/ai-gen-service/src/controllers/ai.controller.ts:L93 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ reply, sources: ['ai_sports_rag', 'live_cricket_engine'] }` at services/ai-gen-service/src/controllers/ai.controller.ts:L114 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'INVALID_CHAT_REQUEST', message: 'Invalid AI chat request' }` at services/ai-gen-service/src/controllers/ai.controller.ts:L123 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `false` at services/ai-gen-service/src/middleware/ai-user-quota.middleware.ts:L14 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'UNAUTHORIZED', message: 'Missing gateway user identity (X-User-ID)' }` at services/ai-gen-service/src/middleware/ai-user-quota.middleware.ts:L15 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'AI_RATE_LIMIT_RPM', message: 'AI request limit per minute exceeded' }` at services/ai-gen-service/src/middleware/ai-user-quota.middleware.ts:L31 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'AI_RATE_LIMIT_RPD', message: 'AI daily request limit exceeded' }` at services/ai-gen-service/src/middleware/ai-user-quota.middleware.ts:L43 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |
| `{ code: 'AI_QUOTA_UNAVAILABLE', message: 'AI quota store temporarily unavailable' }` at services/ai-gen-service/src/middleware/ai-user-quota.middleware.ts:L54 | Serializer expression; upstream mapping UNKNOWN if not literal | `error` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["ai.routes.ts"]:::outlier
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
| A004-01 | HARDCODED_SECRET | MEDIUM | services/ai-gen-service/src/config/env.config.ts:L21 | development config default | L21 \| High-Confidence Secret Signature \| Value: [REDACTED_LEN_39] | Credential-shaped default is source-verified; live credential validity and exposure are UNKNOWN. No authentication was attempted. |
| A004-02 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ai-gen-service/src/services/article.service.ts:L24 | ArticleService.generateArticle | 64 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A004-03 | TS_SPEC_VIOLATION | LOW | services/ai-gen-service/src/services/article.service.ts:L44 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A004-04 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ai-gen-service/src/services/trivia.service.ts:L141 | TriviaService.getMatchTrivia | 96 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A004-05 | TS_SPEC_VIOLATION | LOW | services/ai-gen-service/src/services/trivia.service.ts:L180 | source type boundary | EXPLICIT_ANY=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A004-01, A004-02, A004-03, A004-04, A004-05. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| CACHE | redisClient.get(key) | READ | UNKNOWN (file not attached) | N | services/ai-gen-service/src/cache/ai-cache.service.ts:L11 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ai-gen-service/src/cache/ai-cache.service.ts:L28 |
| CACHE | redisClient.set(key) | WRITE | UNKNOWN (file not attached) | N | services/ai-gen-service/src/cache/ai-cache.service.ts:L40 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `KEEP_ACTIVE`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=13, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| services/ai-gen-service/src/routes/ai.routes.ts | f25a82dcf4b1d26f9561974fceaa90055e64490303bb5726d2858e40ef797143 |
| services/ai-gen-service/src/cache/ai-cache.service.ts | 6042ca7688233d90df205472b88381e6bddeeb7024fef3f247fc27bf55472bca |
| services/ai-gen-service/src/config/env.config.ts | 6b6913d068d76f11108e3b813ee585e8a4a050c36ae5709804910b0e922f7671 |
| services/ai-gen-service/src/config/redis.config.ts | ee2b5898c17af9d462fceabd062f1e8dd20fb2481953fdb4cf5fdc2323567016 |
| services/ai-gen-service/src/controllers/ai.controller.ts | bcd3fb7d3393604cfcc69783b23a00c56be8942b61025a9ab8c54aa9e7de2631 |
| services/ai-gen-service/src/dtos/ai.dto.ts | 8b89493b4d8ebd8aea2ca80cb3def74c3b382761073a80687e769c906afb51c5 |
| services/ai-gen-service/src/middleware/ai-user-quota.middleware.ts | f07836bd1f3365242a0dd62aec7db2681be7c1ad7ee2a3091473ecd1a9b2034f |
| services/ai-gen-service/src/services/article.service.ts | 28f30678b11e92f77d879e2659748441e96ef788db88975c06adc28b8090f4bd |
| services/ai-gen-service/src/services/ask-arena.service.ts | 7ae244341ac0f9da55f1959ae6535588bb247515f2ce371b9fa6e8e8ec802ffd |
| services/ai-gen-service/src/services/llm-router.service.ts | ab4fe825a39dab7c0b65ea2176afac6dd6a34cc711290764fbe7f98f3ca0d1d1 |
| services/ai-gen-service/src/services/trivia.service.ts | 3a5bcb2fbe7aab5ab27e850b0945ddd5f4d5cf0b7ca3c67f0b99fcd94a8a9398 |
| services/ai-gen-service/src/utils/logger.ts | 653196816b10f4b94f17e325ba427643def05cafbf73c42c1a594727a2918d37 |
