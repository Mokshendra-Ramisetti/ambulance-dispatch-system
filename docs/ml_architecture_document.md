# 8. ML Architecture Document

## Purpose
The ML subsystem supports:
1. ETA prediction
2. Emergency demand forecasting
3. Ambulance positioning recommendations
4. Optional anomaly detection

ML is advisory and must not replace deterministic safety constraints or authorized dispatchers.

## Architecture

```mermaid
flowchart LR
    APP[React Clients] --> API[Spring Boot API]
    API --> DB[(PostgreSQL + PostGIS)]
    API --> REDIS[(Redis)]
    DB --> DATA[Data Pipeline]
    DATA --> TRAIN[Training]
    TRAIN --> MODEL[Model Registry]
    MODEL --> ML[FastAPI ML Service]
    API --> ML
    ML --> ETA[ETA Prediction]
    ML --> DEMAND[Demand Forecast]
    ML --> POS[Position Recommendation]
    ETA --> DISPATCH[Dispatch Engine]
    DEMAND --> DISPATCH
    POS --> DISPATCH
```

## Stack
- Python
- FastAPI
- pandas
- NumPy
- scikit-learn
- joblib
- MLflow later
- Docker

## ML APIs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/predict/eta` | ETA prediction |
| POST | `/predict/demand` | Demand forecast |
| POST | `/recommend/position` | Position recommendation |
| GET | `/health` | Health |

## ETA Model

Features:
- origin/destination
- route distance
- current speed
- time of day
- day of week
- traffic
- road type
- historical travel time
- weather if available
- ambulance type

Target:
`actual_arrival_duration_seconds`

## Training Data

```text
trip_id
ambulance_id
origin_lat
origin_lon
destination_lat
destination_lon
distance_km
time_of_day
day_of_week
traffic_level
weather
ambulance_type
actual_duration_seconds
```

Avoid personally identifying information in ML features.

## Training Pipeline

```mermaid
flowchart TD
    A[Completed Trips] --> B[Validate]
    B --> C[Clean]
    C --> D[Feature Engineering]
    D --> E[Train/Validation Split]
    E --> F[Train]
    F --> G[Evaluate]
    G --> H{Good Enough?}
    H -- No --> I[Improve]
    I --> F
    H -- Yes --> J[Version Model]
    J --> K[Deploy]
```

## Metrics
- MAE
- RMSE
- Median Absolute Error
- P90 absolute error

Operational thresholds should be determined from real validation data.

## Demand Forecasting
Forecast demand by zone and time window using historical emergency records.

Possible progression:
- moving average baseline
- Random Forest / Gradient Boosting
- advanced time-series models later

## Positioning
Inputs:
- predicted demand
- current fleet positions
- hospital locations
- historical response times
- zone coverage

Output:
```json
{
  "zone": "ZONE_12",
  "priority": 0.87,
  "recommendedAmbulances": 2
}
```

## MLOps

```text
Data → Validation → Features → Training → Evaluation
     → Model Registry → Deployment → Monitoring → Retraining
```

Monitor prediction error, drift, latency, data freshness and fallback rate.

## Fallback

```text
ML unavailable
   ↓
Use routing-provider ETA
   ↓
Continue dispatch
```

The system must work without ML.

## Safety
ML must not make clinical decisions, determine treatment, override capabilities, bypass dispatcher authorization, or guarantee response times.
