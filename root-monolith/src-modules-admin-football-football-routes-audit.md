# football.routes.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-modules-admin-football-football-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: football-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/modules/admin/football/football.routes.ts"
  - "src/config/env.ts"
  - "src/config/logger.ts"
  - "src/middlewares/validation.middleware.ts"
  - "src/modules/admin/admin-team-search.ts"
  - "src/modules/admin/football/football-team-logo-bulk.service.ts"
  - "src/modules/admin/football/football-team-logo-matching.ts"
  - "src/modules/admin/football/football.constants.ts"
  - "src/modules/admin/football/football.controller.ts"
  - "src/modules/admin/football/football.service.ts"
  - "src/modules/admin/football/football.validators.ts"
  - "src/modules/admin/football/opta-football-catalog.ts"
  - "src/modules/sports/sports.ts"
  - "src/services/cache/catalog-assets-cache.ts"
  - "src/services/s3/client.ts"
  - "src/services/supabase/client.ts"
  - "src/utils/api-error.ts"
  - "src/utils/async-handler.ts"
  - "src/utils/response.ts"
  - "src/utils/s3.ts"
  - "src/utils/svg-optimizer.ts"
unattached_dependencies:
  - "src/config/env.ts:L4 \u2192 ./mail-from \u2014 UNKNOWN (file not attached)"
  - "src/services/cache/catalog-assets-cache.ts:L1 \u2192 ../redis/client \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-modules-admin-football-football-routes-audit.txt](../evidence/root-monolith--src-modules-admin-football-football-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/modules/admin/football/football.routes.ts | 246 | N | L245 \| const \| adminFootballRoutes | 0/0/0/0/0/0 | N |
| src/config/env.ts | 98 | N | L96 \| const \| env; L97 \| const \| corsOrigins | 0/0/0/0/0/0 | N |
| src/config/logger.ts | 29 | N | L18 \| const \| logger; L24 \| const \| morganStream | 0/0/0/0/0/0 | N |
| src/middlewares/validation.middleware.ts | 10 | N | L4 \| const \| validate | 0/0/0/0/0/0 | N |
| src/modules/admin/admin-team-search.ts | 12 | N | L5 \| function \| adminTeamSearchOr | 0/0/0/0/0/0 | N |
| src/modules/admin/football/football-team-logo-bulk.service.ts | 243 | N | L29 \| type \| FootballTeamLogoBulkResult; L126 \| function \| bulkUploadFootballTeamLogos | 0/0/0/2/0/0 | N |
| src/modules/admin/football/football-team-logo-matching.ts | 97 | N | L30 \| function \| normalizeFootballTeamLogoName; L52 \| function \| footballTeamNameFromLogoFilename; L64 \| type \| TeamLogoMatchCandidate; L69 \| type \| TeamLogoMatch; L74 \| function \| buildFootballTeamLogoIndex; L88 \| function \| matchFootballTeamLogo | 0/0/0/1/0/0 | N |
| src/modules/admin/football/football.constants.ts | 53 | N | L3 \| const \| FOOTBALL_SPORT_ID; L5 \| const \| FOOTBALL_UPLOAD_FOLDERS; L15 \| type \| FootballUploadFolder; L17 \| const \| FOOTBALL_SPONSOR_SCREENS; L18 \| const \| FOOTBALL_SPONSOR_POSITIONS; L34 \| const \| FOOTBALL_PLAYER_POSITIONS; L52 \| const \| FOOTBALL_PREFERRED_FEET | 0/0/0/0/0/0 | N |
| src/modules/admin/football/football.controller.ts | 265 | N | L32 \| class \| FootballAdminController; L264 \| const \| footballAdminController | 0/0/6/19/0/0 | N |
| src/modules/admin/football/football.service.ts | 1275 | Y | L122 \| class \| FootballAdminService; L1274 \| const \| footballAdminService | 0/0/0/0/0/0 | N |
| src/modules/admin/football/football.validators.ts | 265 | N | L11 \| const \| paginationQuerySchema; L17 \| const \| teamIdParamSchema; L21 \| const \| playerIdParamSchema; L25 \| const \| competitionIdParamSchema; L29 \| const \| matchIdParamSchema; L33 \| const \| venueIdParamSchema; L37 \| const \| sponsorIdParamSchema; L41 \| const \| listTeamsQuerySchema; L43 \| const \| createTeamSchema; L52 \| const \| updateTeamSchema; L64 \| const \| bulkShowInFollowSchema; L70 \| const \| listPlayersQuerySchema; L77 \| const \| createPlayerSchema; L96 \| const \| updatePlayerSchema; L115 \| const \| listCompetitionsQuerySchema; L124 \| const \| createCompetitionSchema; L134 \| const \| updateCompetitionSchema; L146 \| const \| syncActiveCompetitionsSchema; L150 \| const \| listMatchesQuerySchema; L155 \| const \| createMatchSchema; L166 \| const \| updateMatchSchema; L168 \| const \| listVenuesQuerySchema; L170 \| const \| createVenueSchema; L180 \| const \| updateVenueSchema; L191 \| const \| uploadUrlsRequestSchema; L213 \| const \| listSponsorsQuerySchema; L218 \| const \| createSponsorSchema; L240 \| const \| updateSponsorSchema; L262 \| const \| uploadFolderQuerySchema | 0/0/0/0/0/0 | N |
| src/modules/admin/football/opta-football-catalog.ts | 415 | Y | L10 \| type \| OptaFootballCatalogTeam; L20 \| type \| OptaFootballCatalogCompetition; L27 \| type \| OptaFootballCatalogVenue; L33 \| type \| OptaFootballCatalogMatch; L43 \| type \| OptaFootballCatalogPlayer; L56 \| type \| OptaFootballArchive; L68 \| function \| isOptaFootballTeamExternalId; L72 \| function \| isOptaFootballPlayerExternalId; L76 \| function \| isOptaFootballVenueExternalId; L80 \| function \| isOptaFootballMatchExternalId; L84 \| function \| isOptaFootballCompetitionExternalId; L88 \| function \| parseOptaFootballTeamsFromXml; L116 \| function \| parseOptaFootballCompetitionFromXml; L128 \| function \| parseOptaFootballVenuesFromXml; L145 \| function \| parseOptaFootballMatchesFromXml; L175 \| function \| parseOptaFootballPlayersFromXml; L212 \| function \| loadOptaFootballCatalog; L217 \| function \| loadOptaFootballArchive | 0/0/0/0/0/0 | N |
| src/modules/sports/sports.ts | 29 | N | L1 \| const \| SPORT_SLUGS; L2 \| type \| SportSlug; L4 \| const \| SPORT_IDS; L9 \| function \| isSportSlug; L13 \| function \| sportIdFor; L17 \| function \| assertSportRecord | 0/0/0/0/0/0 | N |
| src/services/cache/catalog-assets-cache.ts | 23 | N | L11 \| function \| bumpCatalogAssetsCacheVersion | 0/0/0/0/0/0 | N |
| src/services/s3/client.ts | 104 | N | L13 \| function \| uploadFile; L48 \| function \| uploadBuffer; L66 \| function \| uploadContent; L82 \| function \| generatePresignedUploadUrl; L97 \| function \| deleteFile | 0/0/0/0/0/0 | N |
| src/services/supabase/client.ts | 18 | N | L5 \| const \| supabaseAnonClient; L12 \| const \| supabaseAdminClient | 0/0/0/0/0/0 | N |
| src/utils/api-error.ts | 33 | N | L1 \| class \| ApiError | 0/0/0/0/0/0 | N |
| src/utils/async-handler.ts | 8 | N | L3 \| const \| asyncHandler | 0/0/0/0/0/0 | N |
| src/utils/response.ts | 33 | N | L14 \| const \| sendSuccess; L24 \| const \| sendError | 0/0/0/0/0/0 | N |
| src/utils/s3.ts | 9 | N | L3 \| function \| s3Url | 0/0/0/0/0/0 | N |
| src/utils/svg-optimizer.ts | 15 | N | L3 \| function \| optimizeSvgBuffer | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 101 | GET | /stats | asyncHandler(footballAdminController.getDashboardStats) |
| 103 | GET | /teams | validate(listTeamsQuerySchema, 'query'); asyncHandler(footballAdminController.listTeams) |
| 104 | POST | /teams | validate(createTeamSchema); asyncHandler(footballAdminController.createTeam) |
| 105 | POST | /sync | asyncHandler(footballAdminController.syncTeams) |
| 106 | POST | /teams/sync | asyncHandler(footballAdminController.syncTeams) |
| 107 | POST | /teams/bulk/show-in-follow | validate(bulkShowInFollowSchema); asyncHandler(footballAdminController.bulkSetTeamShowInFollow) |
| 112 | POST | /teams/bulk/logos | handleTeamLogoZipUpload; asyncHandler(footballAdminController.bulkUploadTeamLogos) |
| 117 | GET | /teams/:teamId | validate(teamIdParamSchema, 'params'); asyncHandler(footballAdminController.getTeam) |
| 118 | PATCH | /teams/:teamId | validate(teamIdParamSchema, 'params'); handleTeamUpload; validate(updateTeamSchema); asyncHandler(footballAdminController.updateTeam) |
| 125 | DELETE | /teams/:teamId | validate(teamIdParamSchema, 'params'); asyncHandler(footballAdminController.deleteTeam) |
| 127 | GET | /players | validate(listPlayersQuerySchema, 'query'); asyncHandler(footballAdminController.listPlayers) |
| 128 | POST | /players | validate(createPlayerSchema); asyncHandler(footballAdminController.createPlayer) |
| 129 | GET | /players/:playerId | validate(playerIdParamSchema, 'params'); asyncHandler(footballAdminController.getPlayer) |
| 134 | PATCH | /players/:playerId | validate(playerIdParamSchema, 'params'); handleImageUpload; validate(updatePlayerSchema); asyncHandler(footballAdminController.updatePlayer) |
| 141 | DELETE | /players/:playerId | validate(playerIdParamSchema, 'params'); asyncHandler(footballAdminController.deletePlayer) |
| 147 | GET | /competitions | validate(listCompetitionsQuerySchema, 'query'); asyncHandler(footballAdminController.listCompetitions) |
| 152 | POST | /competitions | validate(createCompetitionSchema); asyncHandler(footballAdminController.createCompetition) |
| 157 | GET | /competitions/active | asyncHandler(footballAdminController.getActiveCompetitions) |
| 158 | POST | /competitions/active | validate(syncActiveCompetitionsSchema); asyncHandler(footballAdminController.setActiveCompetitions) |
| 163 | GET | /competitions/:competitionId | validate(competitionIdParamSchema, 'params'); asyncHandler(footballAdminController.getCompetition) |
| 168 | PATCH | /competitions/:competitionId | validate(competitionIdParamSchema, 'params'); handleImageUpload; validate(updateCompetitionSchema); asyncHandler(footballAdminController.updateCompetition) |
| 175 | DELETE | /competitions/:competitionId | validate(competitionIdParamSchema, 'params'); asyncHandler(footballAdminController.deleteCompetition) |
| 181 | GET | /matches | validate(listMatchesQuerySchema, 'query'); asyncHandler(footballAdminController.listMatches) |
| 182 | POST | /matches | validate(createMatchSchema); asyncHandler(footballAdminController.createMatch) |
| 183 | GET | /matches/:matchId | validate(matchIdParamSchema, 'params'); asyncHandler(footballAdminController.getMatch) |
| 184 | PATCH | /matches/:matchId | validate(matchIdParamSchema, 'params'); validate(updateMatchSchema); asyncHandler(footballAdminController.updateMatch) |
| 190 | DELETE | /matches/:matchId | validate(matchIdParamSchema, 'params'); asyncHandler(footballAdminController.deleteMatch) |
| 196 | GET | /venues | validate(listVenuesQuerySchema, 'query'); asyncHandler(footballAdminController.listVenues) |
| 197 | POST | /venues | validate(createVenueSchema); asyncHandler(footballAdminController.createVenue) |
| 198 | GET | /venues/:venueId | validate(venueIdParamSchema, 'params'); asyncHandler(footballAdminController.getVenue) |
| 199 | POST | /venues/:venueId/images/upload-urls | validate(venueIdParamSchema, 'params'); validate(uploadUrlsRequestSchema); asyncHandler(footballAdminController.generateVenueUploadUrls) |
| 205 | PATCH | /venues/:venueId | validate(venueIdParamSchema, 'params'); validate(updateVenueSchema); asyncHandler(footballAdminController.updateVenue) |
| 211 | DELETE | /venues/:venueId | validate(venueIdParamSchema, 'params'); asyncHandler(footballAdminController.deleteVenue) |
| 217 | GET | /sponsors | validate(listSponsorsQuerySchema, 'query'); asyncHandler(footballAdminController.listSponsors) |
| 218 | POST | /sponsors | handleImageUpload; validate(createSponsorSchema); asyncHandler(footballAdminController.createSponsor) |
| 224 | GET | /sponsors/:id | validate(sponsorIdParamSchema, 'params'); asyncHandler(footballAdminController.getSponsor) |
| 225 | PATCH | /sponsors/:id | validate(sponsorIdParamSchema, 'params'); handleImageUpload; validate(updateSponsorSchema); asyncHandler(footballAdminController.updateSponsor) |
| 232 | DELETE | /sponsors/:id | validate(sponsorIdParamSchema, 'params'); asyncHandler(footballAdminController.deleteSponsor) |
| 238 | POST | /upload | handleImageUpload; validate(uploadFolderQuerySchema, 'query'); asyncHandler(footballAdminController.uploadFile) |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["football.routes.ts"]
 class M0 {
  +runUpload()
  +handleTeamUpload()
  +handleImageUpload()
  +handleTeamLogoZipUpload()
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
 class M4["admin-team-search.ts"]
 class M4 {
  +adminTeamSearchOr()
 }
 class M5["football-team-logo-bulk.service.ts"]
 class M5 {
  <<Outlier>>
  <<Untyped>>
  +bulkUploadFootballTeamLogos() FAT_117_LOC
  +validateImageBytes()
  +loadFootballTeams()
  +runWithConcurrency()
 }
 class M6["football-team-logo-matching.ts"]
 class M6 {
  <<Outlier>>
  <<Untyped>>
  +normalizeFootballTeamLogoName()
  +buildFootballTeamLogoIndex()
  +footballTeamNameFromLogoFilename()
  +matchFootballTeamLogo()
 }
 class M7["football.constants.ts"]
 class M7 {
 }
 class M8["football.controller.ts"]
 class M8 {
  <<Outlier>>
  <<Untyped>>
 }
 class M9["football.service.ts"]
 class M9 {
  <<Outlier>>
  +resolveImageUrl()
  +flattenPlayer()
  +formatVenue()
  +generatedExternalId()
 }
 class M10["football.validators.ts"]
 class M10 {
  +datesRefinement()
  +emptyToUndefined()
 }
 class M11["opta-football-catalog.ts"]
 class M11 {
  <<Outlier>>
  +loadOptaFootballArchive() FAT_68_LOC
  +parseOptaFootballPlayersFromXml()
  +parseOptaFootballMatchesFromXml()
  +findLatestFeedKey()
 }
 class M12["sports.ts"]
 class M12 {
  +assertSportRecord()
  +isSportSlug()
  +sportIdFor()
 }
 class M13["catalog-assets-cache.ts"]
 class M13 {
  +bumpCatalogAssetsCacheVersion()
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
 class M19["s3.ts"]
 class M19 {
  +s3Url()
 }
 class M20["svg-optimizer.ts"]
 class M20 {
  +optimizeSvgBuffer()
 }
 M0 ..> M3 : import L5
 M0 ..> M16 : import L6
 M0 ..> M17 : import L7
 M0 ..> M8 : import L8
 M0 ..> M10 : import L9
 M2 ..> M1 : import L4
 M5 ..> M2 : import L4
 M5 ..> M14 : import L5
 M5 ..> M15 : import L6
 M5 ..> M16 : import L7
 M5 ..> M7 : import L8
 M5 ..> M6 : import L9
 M7 ..> M12 : import L1
 M8 ..> M16 : import L4
 M8 ..> M18 : import L5
 M8 ..> M7 : import L6
 M8 ..> M9 : import L7
 M8 ..> M5 : import L8
 M8 ..> M10 : import L9
 M9 ..> M1 : import L4
 M9 ..> M2 : import L5
 M9 ..> M14 : import L6
 M9 ..> M13 : import L7
 M9 ..> M15 : import L8
 M9 ..> M16 : import L9
 M9 ..> M19 : import L10
 M9 ..> M20 : import L11
 M9 ..> M4 : import L12
 M9 ..> M7 : import L13
 M9 ..> M11 : import L14
 M9 ..> M10 : import L25
 M10 ..> M7 : import L3
 M11 ..> M1 : import L3
 M11 ..> M2 : import L4
 M11 ..> M16 : import L5
 M11 ..> M7 : import L6
 M13 ..> M2 : import L2
 M14 ..> M1 : import L5
 M14 ..> M2 : import L6
 M14 ..> M16 : import L7
 M15 ..> M1 : import L3
 M19 ..> M1 : import L1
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
 Logic["Inspected orchestration - A073"]:::outlier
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
 Module["football.routes.ts"]:::outlier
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

## 4.2. Mechanical outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| A073-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/admin/football/football-team-logo-bulk.service.ts:L126 | bulkUploadFootballTeamLogos | 117 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A073-02 | TS_SPEC_VIOLATION | LOW | src/modules/admin/football/football-team-logo-bulk.service.ts:L118 | source type boundary | NON_NULL_ASSERT=2 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A073-03 | TS_SPEC_VIOLATION | LOW | src/modules/admin/football/football-team-logo-matching.ts:L95 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A073-04 | STATEFUL_MEMORY_CACHE | MEDIUM | src/modules/admin/football/football-team-logo-matching.ts:L3 | TEAM_NAME_ALIASES | 1 mutable module/class state initializers. Immutable populated constant sets excluded. | Replica-local state must be classified as optimization, deduplication or correctness state; shared coordination/expiry is not established by presence alone. |
| A073-05 | TS_SPEC_VIOLATION | LOW | src/modules/admin/football/football.controller.ts:L39 | source type boundary | DOUBLE_CAST=6; NON_NULL_ASSERT=19 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |
| A073-06 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/admin/football/football.service.ts:L1 | football.service.ts | 1275 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |
| A073-07 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/modules/admin/football/opta-football-catalog.ts:L1 | opta-football-catalog.ts | 415 raw lines; threshold 350. Raw file size includes types and formatting, not just executable statements. | Higher review/refactor scope; no latency conclusion from file size alone. |

Diagram outlier parity: Module/Logic maps to A073-01, A073-02, A073-03, A073-04, A073-05, A073-06, A073-07. State maps to A073-04.

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | supabaseAdminClient.from('teams') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football-team-logo-bulk.service.ts:L85 |
| RELATIONAL_DB | supabaseAdminClient.from('teams') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football-team-logo-bulk.service.ts:L216 |
| RELATIONAL_DB | supabaseAdminClient.from('tournaments') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L131 |
| RELATIONAL_DB | supabaseAdminClient.from('players') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L135 |
| RELATIONAL_DB | supabaseAdminClient.from('teams') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L139 |
| RELATIONAL_DB | supabaseAdminClient.from('sponsor_boards') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L143 |
| RELATIONAL_DB | supabaseAdminClient.from('teams') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L173 |
| RELATIONAL_DB | supabaseAdminClient.from(table) | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L199 |
| RELATIONAL_DB | supabaseAdminClient.from('football_player_profiles').upsert(chunk) | WRITE | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L338 |
| RELATIONAL_DB | supabaseAdminClient.from('football_player_profiles') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L338 |
| RELATIONAL_DB | supabaseAdminClient.from(table) | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L383 |
| RELATIONAL_DB | supabaseAdminClient.from(table) | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L393 |
| RELATIONAL_DB | supabaseAdminClient.from(table) | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L413 |
| RELATIONAL_DB | supabaseAdminClient.from(table) | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L433 |
| RELATIONAL_DB | supabaseAdminClient.from(table) | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L449 |
| RELATIONAL_DB | supabaseAdminClient.from('teams') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L469 |
| RELATIONAL_DB | supabaseAdminClient.from('teams') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L480 |
| RELATIONAL_DB | supabaseAdminClient.from('teams') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L529 |
| RELATIONAL_DB | supabaseAdminClient.from('teams') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L550 |
| RELATIONAL_DB | supabaseAdminClient.from('teams') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L566 |
| RELATIONAL_DB | supabaseAdminClient.from('teams') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L573 |
| RELATIONAL_DB | supabaseAdminClient.from('players') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L596 |
| RELATIONAL_DB | supabaseAdminClient.from('players') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L634 |
| RELATIONAL_DB | supabaseAdminClient.from('players') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L678 |
| RELATIONAL_DB | supabaseAdminClient.from('football_player_profiles') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L705 |
| RELATIONAL_DB | supabaseAdminClient.from('players') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L732 |
| RELATIONAL_DB | supabaseAdminClient.from('football_player_profiles').upsert({ player_id: playerId, ...profile, updated_at: new Date().toISOString() }) | WRITE | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L749 |
| RELATIONAL_DB | supabaseAdminClient.from('football_player_profiles') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L749 |
| RELATIONAL_DB | supabaseAdminClient.from('players') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L768 |
| RELATIONAL_DB | supabaseAdminClient.from('tournaments') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L785 |
| RELATIONAL_DB | supabaseAdminClient.from('tournaments') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L804 |
| RELATIONAL_DB | supabaseAdminClient.from('tournaments') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L815 |
| RELATIONAL_DB | supabaseAdminClient.from('tournaments') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L856 |
| RELATIONAL_DB | supabaseAdminClient.from('tournaments') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L874 |
| RELATIONAL_DB | supabaseAdminClient.from('app_info') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L886 |
| RELATIONAL_DB | supabaseAdminClient.from('tournaments') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L901 |
| RELATIONAL_DB | supabaseAdminClient.from('app_info') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L916 |
| RELATIONAL_DB | supabaseAdminClient.from('matches') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L933 |
| RELATIONAL_DB | supabaseAdminClient.from('matches') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L951 |
| RELATIONAL_DB | supabaseAdminClient.from('teams') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L962 |
| RELATIONAL_DB | supabaseAdminClient.from('matches') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L977 |
| RELATIONAL_DB | supabaseAdminClient.from('matches') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L1001 |
| RELATIONAL_DB | supabaseAdminClient.from('matches') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L1019 |
| RELATIONAL_DB | supabaseAdminClient.from('venues') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L1036 |
| RELATIONAL_DB | supabaseAdminClient.from('venues') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L1053 |
| RELATIONAL_DB | supabaseAdminClient.from('venues') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L1064 |
| RELATIONAL_DB | supabaseAdminClient.from('venues') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L1101 |
| RELATIONAL_DB | supabaseAdminClient.from('venues') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L1119 |
| RELATIONAL_DB | supabaseAdminClient.from('sponsor_boards') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L1146 |
| RELATIONAL_DB | supabaseAdminClient.from('sponsor_boards') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L1165 |
| RELATIONAL_DB | supabaseAdminClient.from('sponsor_boards') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L1186 |
| RELATIONAL_DB | supabaseAdminClient.from('sponsor_boards') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L1235 |
| RELATIONAL_DB | supabaseAdminClient.from('sponsor_boards') | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/football.service.ts:L1252 |
| OBJECT_STORE | s3.send(new ListObjectsV2Command({ Bucket: env.S3_BUCKET, Prefix: prefix, Delimiter: '/', MaxKeys: 100 })) | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/opta-football-catalog.ts:L369 |
| OBJECT_STORE | s3.send(new ListObjectsV2Command({ Bucket: env.S3_BUCKET, Prefix: searchPrefix, ContinuationToken: token, MaxKeys: 250 })) | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/opta-football-catalog.ts:L387 |
| OBJECT_STORE | s3.send(new GetObjectCommand({ Bucket: env.S3_BUCKET, Key: key })) | READ | UNKNOWN (file not attached) | N | src/modules/admin/football/opta-football-catalog.ts:L410 |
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

- [x] Diagram nodes: D1=22, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| src/modules/admin/football/football.routes.ts | 6f49f26c1c4531dc3a3314c13356fce90f363ae1b36bc71424666e1d1c391ec0 |
| src/config/env.ts | c5a23c9f66058d26f4acbbe8c5bbaf6de669fe84b15242c35d8d23c1d5287b35 |
| src/config/logger.ts | bc14591fdbe77874e71ad5e773352ff2b2353725c4c995d5583325f558dcbd8d |
| src/middlewares/validation.middleware.ts | 59f93868f581752a8a11d49e44dca06d98cbe3b249be4dee5b4cec7c6da62999 |
| src/modules/admin/admin-team-search.ts | 4fed8036e411498443a0813c456866ea9baf1be1a0f1933fcc7f8cf9791f9cb6 |
| src/modules/admin/football/football-team-logo-bulk.service.ts | 173bcb56939ac90142f6470eeb79e7ca51b2ea13b8684d8567671ce029a50b27 |
| src/modules/admin/football/football-team-logo-matching.ts | eac32987d97e6c6bd1aed6bce6e7d5f5df22b1f7368359bf9dae3923aa2cd203 |
| src/modules/admin/football/football.constants.ts | 365e3f415f8480ca33ceb83240ef330dd54239ca15fda811be76f270d9d82060 |
| src/modules/admin/football/football.controller.ts | 30551f61db464f5c0649fb9894266321b3de7e480aa91f2085023972bc619d06 |
| src/modules/admin/football/football.service.ts | 0dc0593dd41b09a0bee1b627e0ff57cc45869bd2e75b9ef1e738e704cf13f1ee |
| src/modules/admin/football/football.validators.ts | ba5fbf8e765e1e643832b9bad3242ccb9b0c2eb592b8ed831c8681de22571087 |
| src/modules/admin/football/opta-football-catalog.ts | fbcb0f5a8bdbf214fb84472c7237462bc2bd5379361537abdfb859827438ab42 |
| src/modules/sports/sports.ts | 0dcdf09da4b7301f8146a1e0e09773e10405ae894fc532fa23d20aea402170df |
| src/services/cache/catalog-assets-cache.ts | c37e812896e36ab50836a52ff9fcede6aaba96d111e7af664aa34810cbe2db71 |
| src/services/s3/client.ts | 8aa2e8a9aef8c60d43556cf22edd6ae2d9e26547d6842bb0ba253f70fb4838f9 |
| src/services/supabase/client.ts | 2137057ffd6a55f05a8b6a7c1af97c0c9e42fd758774208705c2b17d43a88dfa |
| src/utils/api-error.ts | debd4ceee36ee64d3d5beec890cf1076f6a81237a73f40ac6f830b7ff9e2ac8e |
| src/utils/async-handler.ts | d4d9b8d3d0f2e1b898501d9ddfa802a1101a663602c3d9dce5ead0f94a9d64d6 |
| src/utils/response.ts | ef2ef333c608e0c2b5453eb7d03a69004d0af7392c901c093df7866af72668aa |
| src/utils/s3.ts | ff53126543c6b33749785125e2100f1de8e8f6255fc83606f6a7170854609d68 |
| src/utils/svg-optimizer.ts | 8aa136699548b1b7ec570dc52381cf7e81f00e66cea816e56ac76da17c6c796a |
