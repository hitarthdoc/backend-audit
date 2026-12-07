# LeaderboardScreen — cross-service topology

Block C synthesis uses only `_traffic-topology.md`, `football-service/leaderboard-detailed-audit.md` and `schedule-match-service/leaderboard-detailed-audit.md`. No additional implementation detail is inferred from raw code for this synthesis.

## 1. Feature and participating units

- Client: LeaderboardScreen and its shared repository, verified in the caller supplements of both audits.
- Domain: leaderboard.
- Units: football-service and schedule-match-service, with gateway/legacy routing conditions from W0.
- [Football audit](../football-service/leaderboard-detailed-audit.md), [cricket audit](../schedule-match-service/leaderboard-detailed-audit.md), [traffic topology](../_traffic-topology.md).
- Requests depend on the selected sport. The evidence does not imply concurrent requests to both services.

## 2. Unified topology

```mermaid
flowchart LR
 Client["LeaderboardScreen and shared repository"] --> Gateway["Edge and gateway"]
 Gateway ==>|Football selected| Football["Football rankings contract"]:::outlier
 Gateway ==>|Cricket selected and optimized route enabled| Cricket["Cricket rankings contract"]:::outlier
 Gateway --> Legacy["Legacy target when transition flag routes there"]
 Football --> FootballCache["Football hot and retained envelopes"]
 Cricket --> CricketCache["Cricket screen and performer source caches"]
 Football --> Provider["Provider boundary - physical archive internals UNKNOWN"]
 Cricket --> Provider
 classDef outlier fill:#ffe5e5,stroke:#d32f2f,stroke-width:2px,color:#7f0000;
 classDef shared fill:#e8f4fd,stroke:#1976d2,stroke-width:1.5px,color:#0d47a1;
```

Eight nodes. Football/Cricket red nodes correspond to CROSS_SERVICE_SPLIT: one reusable client screen consumes two sport-dependent contract families. This is verified client branching, not proof of a defect or simultaneous traffic.

## 3. Contract and schema parity

| Dimension | Football service | Schedule-match cricket flow | Recommendation |
|---|---|---|---|
| Endpoint | `/api/v1/football/schedule/rankings` | `/api/v1/schedule/rankings` through configured transition policy | Keep backward-compatible paths while standardizing envelope metadata |
| Query | competition aliases/date/page/limit; backend limit capped at 50 | competition aliases normalized into standings query DTO; metric/page/limit/date | Document canonical competitionId and explicit sport-specific filters |
| Cache | v6 screen, v5 compatibility read, eligible retained competition snapshot | leaderboard_screen_v7 hash and performer sources, with local+distributed request collapse | Share scope/version conventions rather than accidentally sharing incompatible cached DTOs |
| Response | categories/leaders/data/pagination plus UI compatibility slots | selected league/metric/categories/data/pagination and performer display values | Introduce typed raw metrics and units alongside existing compatibility fields |
| Presentation | stat slots/statLabels/conversion/lastFiveLabel | Display value strings | Version display-field retirement; preserve existing clients |
| Provider coupling | Performer discovery and category mapping | Provider ranking alternatives and sixes aliases | Place provider differences behind sport-specific canonical adapters |
| Coordination | Local refresh/enrichment maps plus distributed response storage | Local singleflight with Redis NX lease and two-command release | Use shared atomic lease primitives; retain bounded L1 acceleration |

## 4. Consolidation plan

1. Specify one versioned leaderboard envelope for league identity, selection, pagination, metric IDs, raw values and units. Preserve sport-specific eligibility and ranking conditions.
2. Keep provider translators sport-specific, then map to the common envelope. Do not equate cricket and football metrics just because the UI shares a screen.
3. Standardize scope keys and distributed lease helpers while retaining compatibility cache namespaces until migration tests pass.
4. Migrate client rendering through an explicit compatibility adapter and compare selected leagues/player order before removing old fields.
5. Verify actual gateway transition flags and cache-miss behavior under failure/load before changing ownership or retiring legacy routes.
