# 7. Dispatch Algorithm Specification

## Objective
Select the best available ambulance using ETA, distance, traffic, capability and operational factors while enforcing hard constraints.

## Hard Constraints

```text
status == AVAILABLE
AND driver == AVAILABLE
AND ambulance is operational
AND all mandatory capabilities match
AND location data is sufficiently fresh
```

## Candidate Generation
1. Query nearby ambulances with PostGIS.
2. Apply configurable radius.
3. Filter capabilities.
4. Filter operational status.
5. Filter driver availability.
6. Apply rejection/retry policy.
7. Obtain routing ETA.

## Example Score

```text
Score =
    0.40 * ETA_Score
  + 0.20 * Distance_Score
  + 0.15 * Traffic_Score
  + 0.15 * Capability_Score
  + 0.10 * Operational_Score
```

Higher is better.

### Severity Priority

| Severity | Priority |
|---|---:|
| CRITICAL | 100 |
| HIGH | 80 |
| MEDIUM | 50 |
| LOW | 20 |

Critical cases can use faster retry cycles and broader candidate searches.

## Dispatch Flow

```mermaid
flowchart TD
    A[Emergency] --> B[Read Requirements]
    B --> C[Find Nearby Ambulances]
    C --> D[Apply Hard Constraints]
    D --> E{Candidates?}
    E -- No --> F[Expand Search / Alert Dispatcher]
    E -- Yes --> G[Get ETA]
    G --> H[Calculate Score]
    H --> I[Rank Candidates]
    I --> J[Reserve Candidate]
    J --> K[Notify Driver]
    K --> L{Accepted?}
    L -- Yes --> M[Dispatch]
    L -- No --> N[Record Rejection]
    N --> I
```

## Concurrency

Use a transaction and row-level locking or optimistic locking.

```text
AVAILABLE -> RESERVED -> DISPATCHED -> ON_TRIP
```

Only one emergency may reserve an ambulance at a time.

## Driver Rejection
- Record assignment as rejected.
- Store reason.
- Release ambulance.
- Temporarily exclude candidate.
- Try next candidate.
- Alert dispatcher after retry threshold.

## No Ambulance
```text
Local radius
   ↓
Expanded radius
   ↓
Nearby zones
   ↓
Dispatcher alert
   ↓
Manual escalation
```

## Hospital Selection

Hard constraints:
- Required capability
- Accepting emergency cases
- Operational

Ranking:
- transport ETA
- capability match
- capacity
- traffic
- distance

## ML Integration

ML may predict ETA, but cannot bypass hard safety constraints.

Possible features:
- distance
- road class
- time
- traffic
- weather
- historical travel time
- ambulance type
- speed
- zone

## Explainability

Store decision metadata:

```json
{
  "ambulanceId": "uuid",
  "score": 0.91,
  "etaMinutes": 6.4,
  "distanceKm": 2.8,
  "capabilityScore": 1.0,
  "reason": "Lowest predicted arrival time with required capability"
}
```
