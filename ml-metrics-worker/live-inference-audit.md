# Live inference — Python runtime supplement

```yaml
deploy_unit: services/ml-metrics-worker
flow_name: live-inference
unit_type: CRON_WORKER
wave: WAVE_1_ACTIVE_READ_PATH
domain_tag: live-stream
fe_screen_link: N/A
traffic_status: UNKNOWN
reuse_verdict: KEEP_ACTIVE
source_files_audited:
  - services/ml-metrics-worker/src/main.py
unattached_dependencies:
  - sd_live_features — UNKNOWN (file not attached to this flow)
  - model and encoding artifact schemas — UNKNOWN (file not attached)
env_or_secret_files_listed: []
```

This is an event-driven background worker with HTTP inference entry points. CRON_WORKER is the template's closest background-runtime category; no periodic cron schedule is claimed. The supplied JS/TS prescanner reports zero Python code files, so its TS violation counts do not apply. This supplement is grounded in direct source inspection of main.py, not a fabricated TypeScript prescan. Deployment configuration values and model accuracy remain unverified.

## 1.1 Inventory

`main.py` defines `get_predictions`, `process_ball`, `inference_worker`, `redis_listener`, startup/shutdown hooks, internal gateway middleware, health and prediction handlers. See the source for exact Python annotations; TS violations are N/A. The file exceeds the 350 raw-line threshold.

## 1.2 Verification log

- The optional secondary service-token test is not the entire HTTP auth boundary. `require_internal_gateway` at lines 68–83 already rejects missing/incorrect gateway credentials outside health.
- Queue size is bounded at startup. It is not an unbounded work queue.
- Win-probability predictions use `asyncio.to_thread` at lines 230 and 246, while the primary predictions at lines 174–186 execute synchronously.
- Environment values and model files were not opened. Model loading calls are visible in source; runtime artifacts and inference quality are not certified.

## 2.1 Diagram 1 — dependency and type-safety map

```mermaid
classDiagram
 class Runtime {
  <<Outlier>>
  +startup_event()
  +shutdown_event()
  +predict_ball()
 }
 class Inference {
  <<Outlier>>
  +get_predictions()
  +process_ball()
 }
 class RedisBoundary {
  <<ExternalUnknown>>
 }
 class Models {
  <<ExternalUnknown>>
 }
 Runtime ..> Inference : HTTP and queue workers
 Inference ..> RedisBoundary : baselines and match state
 Inference ..> Models : predictions
```

## 2.2 Diagram 2 — entry and storage execution

```mermaid
flowchart TD
 HTTP["Prediction HTTP request"] --> Auth["Gateway token middleware"]
 Auth -- "Missing or invalid" --> Error["HTTP 503 or 401"]
 Auth -- "Authorized" --> Infer["get_predictions"]:::outlier
 PubSub["Timeline subscription"] --> Parse["JSON and delivery admission"]
 Parse --> Queue["Bounded local inference queue"]:::outlier
 Queue --> Claim["Redis delivery claim NX with expiry"]
 Claim -- "New delivery" --> Infer
 Infer --> State["Read baselines and update match state"]
 Infer --> Model["Primary synchronous model calls"]:::outlier
 Model --> Result["HTTP result or advanced metrics publication"]
 classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
 classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

## 3.1 Diagram 3a — inference payload sequence

```mermaid
sequenceDiagram
 participant Feed as Timeline publisher
 participant Runtime
 participant Queue
 participant Redis
 participant Models
 Feed->>Runtime: JSON delivery event
 Runtime->>Queue: put_nowait after shape admission
 alt Queue full
 Runtime->>Runtime: Log delivery drop
 else Admitted
 Queue->>Runtime: game_id and event_data
 Runtime->>Redis: SET processed key NX with TTL
 alt Already claimed
 Redis-->>Runtime: Skip duplicate
 else Claimed
 Runtime->>Redis: Read baselines and match state
 Runtime->>Models: Build features and predict
 Models-->>Runtime: xR xER xW and probability fields
 Runtime->>Redis: Publish advanced_metrics
 end
 end
```

## 3.2 Diagram 3b — field trace

| Upstream/Storage Key | Internal Field | Response Key | FE Consumer/Screen Link | Presentation Leak? (Y/N) | Vendor-Coupled? (Y/N) |
|---|---|---|---|---|---|
| Timeline channel suffix | game_id | matchId | UNKNOWN (FE file not attached) | N | Y |
| event_data.id | event identity | ballId | UNKNOWN (FE file not attached) | N | Y |
| inning / overNumber / ballNumber | delivery context | inningsId / overNumber / ballNumber | UNKNOWN (FE file not attached) | N | Y |
| batting.striker.id / bowling.bowler.id | feature identity | batterId / bowlerId | UNKNOWN (FE file not attached) | N | Y |
| model outputs | predictions | xR / xB / xRun / xER / xW / wpDelta | UNKNOWN (FE file not attached) | N | N |
| boundary probabilities and chase state | derived metrics | probBoundary / expectedBallsPerBoundary / requiredRunRate | UNKNOWN (FE file not attached) | N | N |
| batting.runsOnDelivery and delivery.extraRuns | actual outcome | actualRuns / actualRunsConceded / isDotBall | UNKNOWN (FE file not attached) | N | Y |
| isBoundary / isWicket | recorded outcome | isBoundary / isWicket | UNKNOWN (FE file not attached) | N | Y |

The HTTP endpoint returns the prediction dictionary directly. Nested feature construction is UNKNOWN (file not attached), not assumed to match the published event DTO exactly.

## 4.1 Diagram 4 — data-plane wiring

```mermaid
flowchart LR
 subgraph Entry_Trigger_Layer
 Trigger["HTTP or timeline subscription"]
 end
 subgraph Service_Logic_Layer
 Predict["Feature construction and inference"]:::outlier
 end
 subgraph Cache_Queue_State_Layer
 Queue["Bounded local asyncio queue"]:::outlier
 Redis["Redis claims state and pubsub"]
 end
 subgraph Persistent_Storage_External_Layer
 Models["Local model artifacts - schema UNKNOWN"]
 end
 Trigger --> Queue
 Queue ==> Predict
 Predict --> Redis
 Predict --> Models
 classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
 classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

## 4.2 Outlier registry

| ID | Outlier Code | Severity (CRITICAL/HIGH/MEDIUM/LOW) | File:Line | Symbol | Evidence | 100k+ Scale / Maintenance Impact |
|---|---|---|---|---|---|---|
| PY-01 | SYNC_EVENT_LOOP_BLOCK | MEDIUM | services/ml-metrics-worker/src/main.py:174–186 | get_predictions | Primary predict/predict_proba calls execute directly inside an async function, unlike the offloaded win-probability calls | Model calls occupy the asyncio loop while they execute; duration and load impact need measurement before choosing executor isolation |
| PY-02 | STATEFUL_MEMORY_CACHE | MEDIUM | services/ml-metrics-worker/src/main.py:378–384,410–415 | inference queue | Bounded process-local queue; overflow logs and drops the event | Redis pubsub delivery is not a durable replay queue. Recovery/re-delivery guarantees are not established by this source |
| PY-03 | FAT_CONTROLLER_OR_MONOLITH | MEDIUM | services/ml-metrics-worker/src/main.py:1 | main runtime module | HTTP, subscription, model setup, state updates and feature orchestration share one file | Separate transport, delivery admission and inference contracts while preserving order/idempotency |

Red nodes Infer/Model/Predict map to PY-01/PY-03; Queue maps to PY-02.

## 4.3 Data-plane contracts

| Store Type (CACHE/OBJECT_STORE/RELATIONAL_DB/QUEUE/PUBSUB/EXTERNAL_API) | Key Pattern / Prefix / Table / Topic | Direction (READ/WRITE/READ_WRITE) | TTL / Retention | Vendor-Coupled? (Y/N) | File:Line |
|---|---|---|---|---|---|
| PUBSUB | opta:timeline:* / mock:timeline:* | READ | Pubsub has no durable retention here | Y | services/ml-metrics-worker/src/main.py:352 |
| PUBSUB | arena:opta:advanced_metrics:game_id | WRITE | Pubsub; downstream retention UNKNOWN | Y | services/ml-metrics-worker/src/main.py:320 |
| CACHE | arena:ml:processed:game_id:event_id | READ_WRITE | ML_DEDUPE_TTL_SEC; runtime value UNKNOWN | N | services/ml-metrics-worker/src/main.py:282–283,325 |
| CACHE | arena:opta_player_baselines:player_id | READ | External writer/TTL UNKNOWN | Y | services/ml-metrics-worker/src/main.py:105–106 |
| CACHE | arena:sd_match_state:game_id / arena:match_state:game_id | READ_WRITE | Writes visible with 86400s TTL | Y | services/ml-metrics-worker/src/main.py:130,198,204,250 |

## 4.4 Reuse verdict

REUSE_VERDICT: KEEP_ACTIVE

- Keep the prediction and delivery identity contracts stable.
- Measure primary model-call time and isolate CPU execution consistently if it blocks the event loop materially.
- Decide whether best-effort pubsub loss on restart/overflow is acceptable or whether a durable delivery queue is required.
- Verify feature schema and model versions before treating inference quality as audited.

## 4.5 Reconciliation

- [x] Four diagrams: D1=4, D2=11, D3=5 participants, D4=5; all below 40.
- [x] Every red node maps to a registry row.
- [x] Uninspected feature/model contracts marked UNKNOWN.
- [x] No secret values or environment-file contents included.
- [ ] Queue overflow/restart recovery and actual live metrics were not exercised.
