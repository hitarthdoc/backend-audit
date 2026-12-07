# contact.routes.ts — src audit

```yaml
deploy_unit: "src"
flow_name: "src-modules-contact-contact-routes"
unit_type: API_ROUTER
wave: WAVE_2_DORMANT_INGESTION
domain_tag: contact-routes
fe_screen_link: "UNKNOWN (FE file not attached)"
traffic_status: UNKNOWN
reuse_verdict: REFACTOR_TO_TRANSLATOR
source_files_audited:
  - "src/modules/contact/contact.routes.ts"
  - "src/lib/emailTemplates.ts"
  - "src/lib/mailer.ts"
  - "src/modules/contact/contact.controller.ts"
  - "src/modules/contact/contact.service.ts"
  - "src/modules/contact/contact.validators.ts"
  - "src/services/supabase/client.ts"
unattached_dependencies:
  - "src/lib/mailer.ts:L1 \u2192 ../config/env \u2014 UNKNOWN (file not attached)"
  - "src/lib/mailer.ts:L2 \u2192 ./providers/mail-provider.interface \u2014 UNKNOWN (file not attached)"
  - "src/lib/mailer.ts:L3 \u2192 ./providers/ses.provider \u2014 UNKNOWN (file not attached)"
  - "src/lib/mailer.ts:L4 \u2192 ./providers/sendgrid.provider \u2014 UNKNOWN (file not attached)"
  - "src/services/supabase/client.ts:L3 \u2192 ../../config/env \u2014 UNKNOWN (file not attached)"
env_or_secret_files_listed:
  - "None in isolated scope"
```

Source snapshot: a629878a plus existing working-tree edits. Isolated evidence: [root-monolith--src-modules-contact-contact-routes-audit.txt](../evidence/root-monolith--src-modules-contact-contact-routes-audit.txt).

**Audit boundary:** one route family or timer/module entry and its listed collaborators. Findings concern inspected source modules; a module shared by other flows is not assumed to execute every method for this entry. Imports show structural dependencies, not guaranteed runtime call order. Dynamic targets, runtime feature flags and response fields outside inspected serializers remain UNKNOWN (file not attached).

## 1.1 File and symbol inventory

| File | LOC | Fat file | Exported symbols | TS counts any/ignore/cast/nonNull/cjs/untyped | Shadow twin |
|---|---:|---|---|---|---|
| src/modules/contact/contact.routes.ts | 182 | N | L181 \| const \| contactUsRoutes | 0/0/0/0/0/0 | N |
| src/lib/emailTemplates.ts | 330 | N | L1 \| type \| ContactInput; L9 \| type \| SubmissionResult; L80 \| const \| teamNotificationTemplate; L184 \| const \| autoReplyTemplate | 0/0/0/0/0/0 | N |
| src/lib/mailer.ts | 33 | N | L6 \| type \| MailOptions; L26 \| function \| sendMail; L30 \| function \| verifyMailer | 0/0/0/0/0/0 | N |
| src/modules/contact/contact.controller.ts | 52 | N | L7 \| const \| submitContact; L36 \| const \| getContacts | 0/0/0/0/0/0 | N |
| src/modules/contact/contact.service.ts | 55 | N | L5 \| type \| ContactInput; L13 \| const \| createContactSubmission; L45 \| const \| getAllContactSubmissions | 0/0/0/1/0/0 | N |
| src/modules/contact/contact.validators.ts | 35 | N | L4 \| const \| contactSchema; L34 \| type \| ContactInput | 0/0/0/0/0/0 | N |
| src/services/supabase/client.ts | 18 | N | L5 \| const \| supabaseAnonClient; L12 \| const \| supabaseAdminClient | 0/0/0/0/0/0 | N |

## 1.2 Pre-flight verification log

None dismissed from this isolated scope.

HTTP and middleware declarations below are source registrations, not evidence of live traffic. A timer declaration is not proof that a scheduler is enabled.

| Entry file line | Method / trigger | Path / interval expression | Handler / middleware |
|---|---|---|---|
| 110 | POST | / | submitContact |
| 179 | GET | / | getContacts |

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class M0["contact.routes.ts"]
 class M0 {
 }
 class M1["emailTemplates.ts"]
 class M1 {
  <<Outlier>>
  +autoReplyTemplate() FAT_146_LOC
  +teamNotificationTemplate() FAT_103_LOC
  +baseWrapper() FAT_66_LOC
 }
 class M2["mailer.ts"]
 class M2 {
  +createProvider()
  +sendMail()
  +verifyMailer()
 }
 class M3["contact.controller.ts"]
 class M3 {
  +submitContact()
  +getContacts()
 }
 class M4["contact.service.ts"]
 class M4 {
  <<Outlier>>
  <<Untyped>>
  +createContactSubmission()
  +getAllContactSubmissions()
 }
 class M5["contact.validators.ts"]
 class M5 {
 }
 class M6["client.ts"]
 class M6 {
 }
 M0 ..> M3 : import L3
 M3 ..> M5 : import L4
 M3 ..> M4 : import L5
 M4 ..> M1 : import L1
 M4 ..> M2 : import L2
 M4 ..> M6 : import L3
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
 Logic["Inspected orchestration - A088"]:::outlier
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
| `false` at src/modules/contact/contact.controller.ts:L13 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `null` at src/modules/contact/contact.controller.ts:L14 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `Object.values(errors).flat().join(', ')` at src/modules/contact/contact.controller.ts:L15 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `true` at src/modules/contact/contact.controller.ts:L22 | Serializer expression; upstream mapping UNKNOWN if not literal | `success` | UNKNOWN (FE file not attached) | N | N |
| `{ id: submission.id }` at src/modules/contact/contact.controller.ts:L23 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `null` at src/modules/contact/contact.controller.ts:L24 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to save contact submission'` at src/modules/contact/contact.controller.ts:L31 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |
| `submissions` at src/modules/contact/contact.controller.ts:L41 | Serializer expression; upstream mapping UNKNOWN if not literal | `data` | UNKNOWN (FE file not attached) | N | N |
| `'Failed to fetch contact submissions'` at src/modules/contact/contact.controller.ts:L48 | Serializer expression; upstream mapping UNKNOWN if not literal | `message` | UNKNOWN (FE file not attached) | N | N |

Field rows enumerate inspected object-literal HTTP serializers across the listed files. N means no direct presentation/provider marker in that property expression, not a proof that an unseen DTO is provider-independent. Forwarded DTOs and nested fields require the exact DTO/schema contract; they are not invented here.

## 4.1. Diagram 4 — storage, runtime and side-effect wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["Declared route or timer"]
 end
 subgraph Service_Logic_Layer
 Module["contact.routes.ts"]:::outlier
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
| A088-01 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | src/lib/emailTemplates.ts:L13 | baseWrapper | 66 raw lines in function; threshold 60. | Extract responsibilities only after preserving behavior; length is not a performance measurement. |
| A088-02 | TS_SPEC_VIOLATION | LOW | src/modules/contact/contact.service.ts:L32 | source type boundary | NON_NULL_ASSERT=1 | Static type escape/assertion occurrence. Non-null assertion alone is not proof of a runtime crash. |

Diagram outlier parity: Module/Logic maps to A088-01, A088-02. 

## 4.3. Data-plane contract export

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| RELATIONAL_DB | supabaseAnonClient.from('contact_submissions') | READ | UNKNOWN (file not attached) | N | src/modules/contact/contact.service.ts:L14 |
| RELATIONAL_DB | supabaseAnonClient.from('contact_submissions') | READ | UNKNOWN (file not attached) | N | src/modules/contact/contact.service.ts:L46 |

A `.get` or `.set` on a local object is not automatically a remote store: the receiver name is structural evidence, and constructor/configuration ownership must be resolved before treating it as a shared data-plane resource. Computed keys remain expressions. Do not equate two resources based only on the same variable name.

## 4.4. Reuse and refactoring verdict

REUSE_VERDICT: `REFACTOR_TO_TRANSLATOR`

- Keep public contracts stable while separating transport validation, canonical mapping and data access.
- Resolve the listed UNKNOWN dependencies before changing cache ownership or retiring an invocation path.
- Preserve distributed correctness; bounded local acceleration is not a replacement for shared deduplication or invalidation.
- Retirement blockers: source declarations do not establish actual deployment traffic or scheduler enablement.

## 4.5. Reconciliation

- [x] Diagram nodes: D1=8, D2=6, D3=4 participants, D4=4. Each is below 40.
- [x] Every red diagram node maps to an outlier row above.
- [x] All relative imports outside the isolated batch are listed as UNKNOWN.
- [x] No environment-file contents included; credential-shaped candidates remain redacted.
- [ ] Runtime route/cron enablement independently verified. Not established by this static audit.
- [ ] Complete material DTO lineage proven for forwarded/nested objects. Unknown boundaries are stated, not fabricated.
- [ ] Mermaid browser rendering verified. Syntax and structural validation are performed separately in the validation report.

## Source evidence and integrity

| File | SHA-256 of inspected bytes |
|---|---|
| src/modules/contact/contact.routes.ts | 54c0b1c905b36240c21794df760be23f642ba42b02a94872ad539ec9d1dd0601 |
| src/lib/emailTemplates.ts | 6efdb4e739bfe46c9477578725fd0c7d2da7eeeb8f00ab91704f836058ae0e58 |
| src/lib/mailer.ts | 9a8790bdbf1d5742913911fa120708ff471e07c7585f1bcca3ba957d6749b39b |
| src/modules/contact/contact.controller.ts | d65b3656b04d0d49e2eaed5276aaed5414017a12c3dce9606a57de1dc626bf88 |
| src/modules/contact/contact.service.ts | 60c6bd79bec7f45a6ff88c7db1e05145912745b3a0fb5fea750c04ef59cc52bb |
| src/modules/contact/contact.validators.ts | c23eaed83a3dc9b1a7e4990ec30588b8b5bd830cdf84845d6a56ae7aef890844 |
| src/services/supabase/client.ts | 2137057ffd6a55f05a8b6a7c1af97c0c9e42fd758774208705c2b17d43a88dfa |
