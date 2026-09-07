# 9. Deployment Architecture

## Target Architecture

```mermaid
flowchart TB
    USERS[Patients / Drivers / Hospitals / Dispatchers / Admins]
    WEB[React Web App]
    LB[Load Balancer / Reverse Proxy]
    API[Spring Boot API]
    WS[WebSocket/STOMP]
    PG[(PostgreSQL + PostGIS)]
    REDIS[(Redis)]
    ML[FastAPI ML Service]
    MAP[Map/Routing Provider]
    FCM[Push Notification Provider]
    MON[Monitoring/Logging]

    USERS --> WEB
    WEB --> LB
    LB --> API
    LB --> WS
    API --> PG
    API --> REDIS
    API --> ML
    API --> MAP
    API --> FCM
    WS --> REDIS
    API --> MON
    ML --> MON
```

## Environments

### Development
React + Spring Boot + PostgreSQL/PostGIS + Redis + ML service on local machine/Docker.

### Staging
Cloud frontend, backend, PostgreSQL, Redis, ML service and monitoring.

### Production
Use HTTPS, managed database/Redis where possible, containers, health checks, backups and secrets management.

## Docker Compose Services

```yaml
services:
  postgres:
    image: postgis/postgis
    ports:
      - "5432:5432"

  redis:
    image: redis

  backend:
    build: ./backend/ambulance-api
    ports:
      - "8080:8080"
    depends_on:
      - postgres
      - redis

  ml:
    build: ./ml/prediction-service
    ports:
      - "8000:8000"

  frontend:
    build: ./frontend/web-app
    ports:
      - "5173:5173"
```

Use explicit pinned image versions in the real deployment.

## Backend
```text
Internet
  ↓
Reverse Proxy / Load Balancer
  ↓
Spring Boot instances
  ↓
PostgreSQL + Redis
```

Keep the backend stateless where practical.

## Database
PostgreSQL stores persistent users, drivers, ambulances, hospitals, emergencies, assignments, trips, location history, notifications and audit logs.

PostGIS supports nearest-ambulance and hospital proximity queries.

## Redis
Use for:
- latest ambulance location
- short-lived dispatch locks
- caching
- rate limiting
- fast real-time state

PostgreSQL remains the source of truth.

## Real-Time Tracking

```text
Driver Device
  ↓
Location Update
  ↓
Spring Boot
  ↓
Redis Latest Location
  ↓
WebSocket/STOMP
  ↓
Patient / Dispatcher
```

Persist history in controlled batches/asynchronously to reduce database load.

## Security
- HTTPS
- JWT
- role-based authorization
- password hashing
- input validation
- rate limiting
- secure CORS
- secrets outside source code
- audit logs
- least-privilege database accounts

Never commit database passwords, JWT secrets or API keys.

## CI/CD

```mermaid
flowchart LR
    DEV[Developer] --> GIT[GitHub]
    GIT --> CI[CI]
    CI --> TEST[Tests]
    TEST --> BUILD[Build]
    BUILD --> IMAGE[Docker Image]
    IMAGE --> SCAN[Security Scan]
    SCAN --> STAGE[Staging]
    STAGE --> APPROVE[Approval]
    APPROVE --> PROD[Production]
```

## Observability
Monitor:
- API latency
- error rate
- active emergencies
- dispatch success
- no-ambulance events
- driver rejection rate
- WebSocket connections
- location freshness
- DB/Redis health
- ML latency/error

## Reliability
Implement backups, retries, idempotent APIs, transaction boundaries, health checks, graceful shutdown, timeouts, circuit breakers where appropriate and audit trails.

## Scaling

### MVP
```text
1 Spring Boot
1 PostgreSQL
1 Redis
1 ML service
1 React deployment
```

### Production-like
```text
Load Balancer
├── Backend 1
├── Backend 2
└── Backend N
Managed PostgreSQL
Managed Redis
ML replicas
```

Start with a modular monolith. Extract microservices only when scale or ownership requires it.

## Recommended Repository

```text
ambulance-dispatch-system/
├── backend/ambulance-api/
├── frontend/web-app/
├── ml/prediction-service/
├── docs/
│   ├── SRS.md
│   ├── architecture.md
│   ├── database.md
│   ├── 03_use_case_diagram.md
│   ├── 04_user_flow_diagram.md
│   ├── 05_api_specification.md
│   ├── 06_ui_ux_screen_specification.md
│   ├── 07_dispatch_algorithm_specification.md
│   ├── 08_ml_architecture_document.md
│   └── 09_deployment_architecture.md
├── docker/
├── .github/workflows/
├── .gitignore
└── README.md
```

## Recommended Build Order
1. Local Docker Compose
2. Spring Boot + PostgreSQL/PostGIS
3. Redis
4. React
5. WebSocket tracking
6. ML service
7. CI/CD
8. Cloud deployment
9. Monitoring
