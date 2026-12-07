# Focused source review and remediation priorities

These findings supplement the per-flow structural audits. They are grounded in inspected code. Severity is a review priority, not evidence of exploitation or production failure. Source snapshot a629878a plus existing local edits; no runtime flags or secrets were read.

| ID | Code | Priority | Source | Observation and consequence |
|---|---|---|---|---|
| VER-01 | COPY_PASTE_DRIFT | HIGH | services/schedule-match-service/src/cache/request-collapse.ts:75–80 | Token ownership is checked with GET and released with a separate DEL. The same pattern exists in services/core-data-service/src/cache/cache-aside.ts:97–100. A lease can expire and be acquired by another owner between those operations. A late owner can delete the next owner’s lease and permit overlapping rebuilds. Replace the copied sequence with a shared atomic compare-and-delete primitive; preserve TTL/fail-open semantics intentionally. |
| VER-02 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/schedule-match-service/src/controllers/leaderboard.controller.ts:16–120 | One catch encloses schema parsing, active-league discovery, performer reads and cache writes, then reports every exception as HTTP 400 INVALID_LEADERBOARD_PARAMS. Operational/provider/cache failures can be presented as invalid client input. Separate validation exceptions from service failures and trace the operational cause. No production failure frequency was measured. |
| VER-03 | STATEFUL_MEMORY_CACHE | MEDIUM | services/football-service/src/services/football-leaderboard.service.ts:111–112,178–184,248–264 | Refresh and enrichment coalescing use process-local maps. retainedRefreshAt is capped at 128; jobs are removed on completion. Shared response data is cached separately. Local jobs coalesce within a process, not necessarily across replicas. Audit lease ownership before widening replicas. This is not proof that response data is process-local or that bounded L1 caching must be removed. |
| VER-04 | PAYLOAD_BRANCH | MEDIUM | services/football-service/src/services/football-leaderboard.service.ts:152–168,173–198 | Reads a v6 envelope then v5 fallback; returns/repairs a hot snapshot or tries a retained key before a full rebuild. Date, requested competition and source mode affect the chosen branch. Migration aliases need explicit compatibility tests and a retirement criterion. They are intentional fallback behavior, not automatically stale-data bugs. |
| VER-05 | UI_PRESENTATION_LEAK | MEDIUM | services/football-service/src/services/football-leaderboard-format.ts:488–499,534 | The serialized leader includes stat1/stat2 slots, conversion display strings and lastFiveLabel. Category records carry statLabels. UI slot definitions couple backend contracts to current card layouts. Keep numeric metrics alongside compatibility fields and version any future migration; do not silently remove existing fields. |
| VER-06 | VENDOR_COUPLED_SCHEMA | MEDIUM | services/schedule-match-service/src/services/opta-metrics.service.ts:321–335,372 | The service interprets ranking, seasonTopPerformers.ranking, performers and sixesScored/sixeScored/sixes directly. Provider schema aliases span application business logic. Extract a typed adapter and preserve known aliases with fixture tests. |
| VER-07 | STATEFUL_MEMORY_CACHE | MEDIUM | packages/s3-client/src/read-priority.ts:26–61 | Active concurrency is bounded and interactive slots are reserved. Waiting arrays have no length cap or per-waiter cancellation in this class. Sustained arrivals can accumulate waiters despite bounded active I/O. Add admission/cancellation at this boundary or establish that every caller provides an upstream bound. No overload or queue-memory benchmark was run. |

## Important non-findings

- Network socket/client registries must remain process-local. The realtime connection manager includes replica/match/user admission checks; per-replica counters do not establish a global per-user cap. A distributed aggregate is needed only if that global cap is required.
- Shared request collapse already uses Redis NX leases in core-data and schedule-match; the local Map is an optimization. The issue in VER-01 is release atomicity, not absence of distributed locking.
- The native push worker has Redis admission/claim/release scripts and a bounded in-process queue. Do not label the entire push pipeline non-durable solely because one queue object is local; recovery and subscriber semantics need separate failure testing.
- Four ingestion TS/JS twins are confirmed file pairs. Which file executes in development vs compiled production is not established by a twin flag. NodeNext .js import specifiers can be correct.
- Credential-shaped source defaults were not authenticated or tested. The raw prescan’s verification tokens and URI validation text were triaged separately.

## Deterministic lease-release interleaving

1. Owner A reads its token before releasing a lease.
2. The lease expires, then owner B acquires the same key.
3. Owner A issues DEL after its earlier comparison and removes B’s lease.

This is an ordering argument from the two-command implementation, not a claim that the race was observed on staging. An atomic compare-and-delete removes the interval.

No code changes, credential rotations, pushes or deployments were made during this audit.
