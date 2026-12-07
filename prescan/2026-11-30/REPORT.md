# Backend prescan report — 30 November 2026

Historical prescan-only report. The structured architecture audit is now available in [the master index](../../_index.md).

## Scope and evidence

Repository snapshot: `a629878a66efa232785e2969427c93860a636609` on `codex/deploy-football-banner`, including existing uncommitted working-tree changes. This is the current workspace, not a checkout of the latest deployed dev branch. In particular, the unified player-card API developed in the separate worktree is not present in this snapshot.

All 20 requested directory/root-file scopes completed successfully. Tests were excluded by the supplied scanner default. Generated source is included. Dependencies, build output and other scanner ignore directories are excluded. Python, SQL, YAML, shell and Nginx files are not parsed by this JS/TS scanner; selected ingress configuration was read separately. No production request, load test or database mutation was performed. Environment/secret files were listed by path without reading their contents.

**This is a complete mechanical prescan of the listed scopes, with selected source verification. It is not a completed flow-by-flow architecture audit under Blocks A/A-Shared/B/C. Candidate counts are not bug counts.**

## Totals

- 1,058 code files and 172,500 raw lines.
- 100 files at least 350 raw lines; 390 function/method candidates at least 60 lines.
- 421 process-state candidates, including legitimate constant sets and bounded caches.
- 2,045 type-safety candidate occurrences: EXPLICIT_ANY=1083; NON_NULL_ASSERT=790; DOUBLE_CAST=49; TS_IGNORE=2; UNTYPED_PARAMS=119; CJS_IN_TS=2.
- 4 TS/JS same-stem candidates; 5 redacted secret candidates; 10 secret-file paths.

## Per-scope results

| Scope | Files | Raw lines | Large files | Large functions | Type candidates | State candidates |
|---|---:|---:|---:|---:|---:|---:|
| services/ai-gen-service | 16 | 1187 | 0 | 4 | 2 | 0 |
| services/api-gateway | 22 | 1995 | 0 | 6 | 6 | 2 |
| services/chat-community-service | 22 | 1558 | 1 | 1 | 1 | 2 |
| services/core-data-service | 52 | 4951 | 3 | 7 | 40 | 9 |
| services/football-service | 227 | 61669 | 45 | 150 | 926 | 182 |
| services/ingestion-service | 183 | 25104 | 11 | 62 | 155 | 28 |
| services/ingestion-service-legacy | 66 | 6822 | 1 | 19 | 61 | 0 |
| services/live-push-service | 11 | 940 | 0 | 1 | 10 | 1 |
| services/ml-metrics-worker | 0 | 0 | 0 | 0 | 0 | 0 |
| services/realtime-sse-service | 11 | 1079 | 0 | 1 | 3 | 7 |
| services/schedule-match-service | 161 | 30592 | 20 | 80 | 542 | 110 |
| services/search-analytics-service | 25 | 2027 | 1 | 4 | 8 | 8 |
| packages/s3-client | 17 | 2105 | 2 | 3 | 61 | 22 |
| shared | 2 | 20 | 0 | 0 | 0 | 0 |
| src | 195 | 23092 | 10 | 34 | 196 | 27 |
| arena-edge-functions | 13 | 1582 | 0 | 1 | 13 | 0 |
| infra | 0 | 0 | 0 | 0 | 0 | 0 |
| tools | 1 | 1113 | 1 | 4 | 7 | 5 |
| scripts | 33 | 6639 | 5 | 13 | 14 | 18 |
| root-files | 1 | 25 | 0 | 0 | 0 | 0 |

## Source-verified observations and priorities

1. **P1 — Credential-shaped development defaults need review.** ai-gen `src/config/env.config.ts:19–21` contains a credential-shaped fallback for non-production-like environments. Validity was not tested; this is not proof of a leaked active key. chat-community `src/config/env.config.ts:47–49` has a credential-bearing loopback Redis default, also gated to non-production-like environments. Prefer explicit local configuration and fail-fast behavior. Confirm whether either literal is ever reused outside local development before deciding rotation.
2. **P1 — Ingestion has four source-tree TS/JS filename pairs.** The scanner proves their coexistence, not that stale JavaScript executes. `services/ingestion-service/package.json:10–14` uses tsx for development and compiled dist for start; its `tsconfig.json` uses NodeNext and includes TS. `src/server.ts:2–3` imports `.js` specifiers, which can be correct NodeNext syntax. Verify actual resolver/build behavior before deleting twins.
3. **P2 — Concentrate maintainability work on football and schedule-match.** Football has 45 large files and schedule-match has 20 in this snapshot. Their metrics, replay and formatting modules deserve atomic flow audits. Size alone does not establish a functional defect.
4. **P2 — Process state requires classification, not blanket removal.** `packages/s3-client/src/read-priority.ts:26–85` is a process-local concurrency limiter with reserved interactive slots, not authoritative shared match state. `services/football-service/src/services/opta-archive-gev.service.ts:145,225` contains cross-request maps. Check bounds, expiry and shared-cache coordination for each actual request path. Local L1 caches are compatible with horizontal scaling when shared correctness and invalidation are designed explicitly.
5. **P2 — Presentation and provider coupling are visible in card metrics.** `services/football-service/src/services/football-driver-card-metrics.ts:27–53` accepts `profile:any`, reads nested season fields and returns position-specific metrics with profile/simulated provenance. Deterministic demo fallback is existing approved behavior, not a newly discovered random-value bug. Preserve provenance and normalize source schemas before further UI variants.
6. **P2 — Routing is transitional and runtime-conditional.** Gateway route targets depend on deployment settings. Source configuration proves possible routes, not which flags are enabled on staging. Football bypasses the generic gateway cache by design (`gateway-cache-path.ts:14–23`), so service caching must be audited at that service.

## Redacted secret candidate verification

| File | Scanner evidence | Verification |
|---|---|---|
| services/ai-gen-service/src/config/env.config.ts | L21 | High-Confidence Secret Signature | Value: [REDACTED_LEN_39] | Credential-shaped non-production default; active credential status UNKNOWN. |
| services/chat-community-service/src/config/env.config.ts | L49 | Hardcoded URL Credentials (redis://***:***@...) | Credential-bearing localhost development default; not proof of production exposure. |
| services/ingestion-service-legacy/src/config/env.config.ts | L162 | Hardcoded URL Credentials (redis://***:***@...) | False positive: validation error text describing authenticated Redis URI syntax. |
| scripts/verify-high-security.mjs | L20 | Identifier: INTERNAL_GATEWAY_TOKEN | Value: [REDACTED_LEN_26] | Verification subprocess fixture token; not established as a deployed credential. |
| scripts/verify-medium-security.mjs | L23 | Identifier: INTERNAL_GATEWAY_TOKEN | Value: [REDACTED_LEN_26] | Verification subprocess fixture token; not established as a deployed credential. |

## TS/JS filename pairs

- `services/ingestion-service/src/config/env (.js, .ts)`
- `services/ingestion-service/src/config/logger (.js, .ts)`
- `services/ingestion-service/src/services/cache/redis.client (.js, .ts)`
- `services/ingestion-service/src/services/opta/sdapi.client (.js, .ts)`

## Largest non-generated source files

| File | Raw lines |
|---|---:|
| services/football-service/src/services/football-metrics.service.ts | 4113 |
| services/football-service/src/services/opta-archive-gev.service.ts | 3220 |
| services/ingestion-service/src/services/opta/opta-ingestion.service.ts | 2631 |
| services/schedule-match-service/src/utils/cricket-team-metrics-format.ts | 2057 |
| services/football-service/src/services/gev-replay.service.ts | 1913 |
| services/football-service/src/integrations/sdapi.client.ts | 1598 |
| services/football-service/src/services/football-team-metrics-format.ts | 1522 |
| services/football-service/src/services/gev-reference/analysis.ts | 1509 |
| services/schedule-match-service/src/services/cricket-player-metrics.service.ts | 1509 |
| services/schedule-match-service/src/services/match-query.service.ts | 1456 |
| src/modules/admin/football/football.service.ts | 1275 |
| services/football-service/src/services/opta-archive-motion.service.ts | 1243 |
| scripts/contracts/capture-staging-contracts.ts | 1227 |
| services/football-service/src/services/football-home-schedule.service.ts | 1207 |
| services/football-service/src/services/football-season-metrics-format.ts | 1190 |
| services/football-service/src/services/live-opta-vision.service.ts | 1165 |
| services/football-service/src/services/football-player-arena-metrics.ts | 1155 |
| src/modules/matches/matches.controller.ts | 1150 |
| services/schedule-match-service/src/utils/cricket-player-metrics-format.ts | 1138 |
| services/schedule-match-service/src/services/cricket-team-metrics.service.ts | 1124 |

## Environment/secret paths — contents not read

- `.env.docker.example`
- `.env.example`
- `.env.production.example`
- `.env.staging.example`
- `services/football-service/.env.example`
- `services/ingestion-service/.env.example`
- `services/ingestion-service/.env.production.example`
- `services/ingestion-service/.env.staging.example`
- `services/ingestion-service/.env.test`
- `services/ml-metrics-worker/src/.env.example`

## Coverage limits and false positives

- The prescanner classifies its own regex strings as webhook/architecture candidates. CLI-only synchronous filesystem operations are not user-request event-loop blockers.
- A local immutable Set is not a distributed-state defect. An import unreferenced within one batch is not proof of dead code.
- Ordinary JSON.parse usage does not establish a large-payload bottleneck without payload-size and timing measurements.
- Route extraction counts declarations, not unique externally reachable endpoints or deployed traffic.
- No confirmed critical vulnerability, throughput capacity or 100k-user readiness claim follows from these counts.
- Full source-backed four-diagram audits for each individual flow and cross-service data-plane reconciliation remain separate work.

## Deliverables and reproduction

`manifest.json` records scope, command outcomes and snapshot. `summary.json` contains per-file counts and patterns; `files.csv` is the flat inventory. Each scope has a full `.txt` report containing declarations, import edges, line references and redacted candidates. `full-prescan.txt` concatenates all scope reports.

Run from the repository root:

```sh
npx tsx tools/backend_prescan.ts services/football-service --out football-prescan.txt
```

This workspace has no root TypeScript dependency installed. The executed scan resolved TypeScript using NODE_PATH pointing at the already installed football-service dependencies in the isolated worktree. No package manifests were changed.

No code fixes, pushes or deployments were performed for this report.
