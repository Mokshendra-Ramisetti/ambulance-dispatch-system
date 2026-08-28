# System Architecture Document
## Ambulance Dispatch & Emergency Response System

**Version:** 1.0  
**Status:** Development Baseline

---

## 1. Overview

The Ambulance Dispatch & Emergency Response System is a real-time platform connecting patients/requesters, ambulance drivers, hospitals, dispatchers, and administrators.

The system combines REST APIs, WebSocket communication, GPS tracking, geospatial search, ambulance dispatch, hospital coordination, notifications, analytics, and future AI/ML capabilities.

The initial architecture uses a **modular monolith** for the Spring Boot backend. This keeps development manageable while allowing future evolution into distributed services.

---

## 2. Architectural Goals

The architecture is designed to provide:

1. Real-time ambulance tracking.
2. Fast ambulance discovery and dispatch.
3. Clear separation of user roles.
4. Secure authentication and authorization.
5. Geospatial ambulance and hospital search.
6. Reliable emergency state management.
7. Scalable data storage.
8. Maintainable backend modules.
9. Future AI/ML integration.
10. Cloud-ready deployment.

---

## 3. High-Level Architecture

```text
                         USERS
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
   Patient App       Driver App       Web Dashboard
                                          |
                                  +-------+-------+
                                  |               |
                                  v               v
                              Hospital       Dispatcher/
                              Dashboard        Admin
                                  |               |
                                  +-------+-------+
                                          |
                                          | HTTPS / REST
                                          v
                    +---------------------------------------+
                    |             SPRING BOOT               |
                    |              BACKEND                  |
                    |                                       |
                    | Auth | Users | Emergency | Dispatch  |
                    | Driver | Ambulance | Hospital       |
                    | Tracking | Notification | Admin      |
                    +------------------+--------------------+
                                       |
                    +------------------+------------------+
                    |                  |                  |
                    v                  v                  v
               PostgreSQL           Redis            WebSocket
                    |
                    v
                  PostGIS
                    |
                    v
             Maps / Routing APIs

                    |
                    v
             Notification Service
                    |
                    v
             Firebase Cloud Messaging
```

---

## 4. Client Applications

### 4.1 Patient Application

Provides:

- Registration/login
- Emergency request
- Location sharing
- Emergency information
- Ambulance information
- Driver information
- Live tracking
- ETA
- Hospital information
- Notifications
- Emergency history

Communication:

```text
Patient App
    |
    +---- REST API ----> Spring Boot
    |
    +---- WebSocket ---> Spring Boot
```

### 4.2 Driver Application

Provides:

- Driver login
- Availability management
- Emergency request notifications
- Accept/reject request
- Pickup navigation
- Patient pickup confirmation
- Hospital navigation
- Emergency status updates
- GPS location transmission

```text
Driver Device
     |
     | GPS
     v
Spring Boot
     |
     v
WebSocket
     |
     +----> Patient
     +----> Dispatcher
     +----> Hospital
```

### 4.3 Hospital Dashboard

Provides:

- Login
- Hospital profile management
- Operational capabilities
- Availability
- Incoming emergency notifications
- Ambulance ETA
- Incoming-case response
- Patient arrival confirmation

### 4.4 Dispatcher Dashboard

Provides:

- Active emergency monitoring
- Available ambulance monitoring
- Live ambulance locations
- Emergency-state monitoring
- Manual dispatch
- Hospital coordination
- Exception handling

### 4.5 Admin Dashboard

Provides:

- User management
- Driver management
- Ambulance management
- Hospital management
- Capability configuration
- Analytics
- Audit logs
- System settings

---

## 5. Backend Architecture

The backend will initially be a **modular monolith**.

```text
backend/
└── src/main/java/com/ambulance/
    |
    +── auth/
    +── user/
    +── driver/
    +── ambulance/
    +── hospital/
    +── emergency/
    +── dispatch/
    +── tracking/
    +── notification/
    +── admin/
    +── common/
    +── security/
    +── exception/
    └── config/
```

Each module has a clear responsibility.

---

## 6. Backend Layer Architecture

Major modules follow:

```text
Controller
     |
     v
Service
     |
     v
Repository
     |
     v
PostgreSQL
```

Supporting components:

```text
Controller
    |
    +---- DTO
    |
    v
Service
    |
    +---- Business Rules
    +---- Dispatch Logic
    |
    v
Repository
    |
    v
Database
```

Controllers should not contain complex business logic.

---

## 7. Authentication Architecture

Authentication will use:

- Spring Security
- JWT
- Secure password hashing
- Role-based authorization

Flow:

```text
User
 |
 | Login
 v
Auth Controller
 |
 v
Authentication Service
 |
 v
Spring Security
 |
 v
JWT
 |
 v
Client
```

For protected requests:

```text
Client
 |
 | Authorization: Bearer <JWT>
 v
Spring Security
 |
 +---- Validate token
 +---- Check role
 |
 v
Controller
```

---

## 8. Role-Based Access Control

Roles:

```text
PATIENT
DRIVER
HOSPITAL
DISPATCHER
ADMIN
```

Examples:

```text
PATIENT
  +-- Create emergency
  +-- View own emergency
  +-- Track assigned ambulance

DRIVER
  +-- View assigned emergencies
  +-- Update trip status
  +-- Send location

HOSPITAL
  +-- View incoming cases
  +-- Manage hospital status
  +-- Confirm arrival

DISPATCHER
  +-- Monitor emergencies
  +-- Monitor fleet
  +-- Manual dispatch

ADMIN
  +-- System management
```

---

## 9. Emergency Management Architecture

The emergency module is the central business module.

```text
Patient
   |
   v
Emergency Request
   |
   v
Emergency Service
   |
   v
Dispatch Service
   |
   v
Ambulance Assignment
   |
   v
Driver
   |
   v
Hospital Assignment
   |
   v
Trip Completion
```

---

## 10. Emergency State Machine

```text
REQUESTED
    |
    v
SEARCHING_AMBULANCE
    |
    v
AMBULANCE_ASSIGNED
    |
    v
DRIVER_ACCEPTED
    |
    v
EN_ROUTE_TO_PATIENT
    |
    v
ARRIVED_AT_PATIENT
    |
    v
PATIENT_PICKED_UP
    |
    v
HOSPITAL_ASSIGNED
    |
    v
EN_ROUTE_TO_HOSPITAL
    |
    v
ARRIVED_AT_HOSPITAL
    |
    v
COMPLETED
```

Exceptional states:

```text
DRIVER_REJECTED
NO_AMBULANCE_AVAILABLE
HOSPITAL_REJECTED
CANCELLED
```

The service layer shall enforce valid transitions.

---

## 11. Dispatch Architecture

```text
Emergency
    |
    v
Dispatch Service
    |
    +---- Find nearby ambulances
    +---- Filter availability
    +---- Filter capabilities
    +---- Calculate distance
    +---- Calculate ETA
    +---- Consider traffic
    +---- Rank candidates
    |
    v
Best Eligible Ambulance
```

The system first eliminates ineligible ambulances and then ranks the remaining candidates.

### Initial scoring concept

```text
Dispatch Score =
    ETA Weight
  + Distance Weight
  + Traffic Weight
  + Capability Weight
  + Operational Weight
```

The exact weights will be configurable and tested using simulated data.

---

## 12. Geospatial Architecture

PostgreSQL may use **PostGIS** for geographic operations.

Required operations:

```text
Emergency Location
       |
       v
Nearby Ambulance Search
       |
       v
Distance Calculation
       |
       v
Candidate Ranking
```

The same architecture can support nearby hospital search.

---

## 13. Real-Time Tracking Architecture

Real-time tracking will use:

- WebSocket
- STOMP
- Redis for frequently changing operational state

```text
             DRIVER DEVICE
                   |
                   | GPS
                   v
             Tracking Service
                   |
            +------+------+
            |             |
            v             v
         Redis        PostgreSQL
        (latest)      (history)
            |
            v
        WebSocket
            |
     +------+-------+---------+
     |              |         |
     v              v         v
 Patient       Dispatcher   Hospital
```

Redis stores the latest location for fast access. PostgreSQL stores historical location data where required.

---

## 14. GPS Update Flow

```text
Driver GPS
    |
    | latitude/longitude
    v
Backend
    |
    +---- Validate driver
    +---- Validate active trip
    +---- Update latest location
    +---- Store history where required
    +---- Broadcast update
    |
    v
WebSocket
    |
    +---- Patient
    +---- Dispatcher
    +---- Hospital
```

The system must not display stale GPS information as current.

---

## 15. Map Architecture

A mapping provider will be used for:

- Map rendering
- Geocoding
- Reverse geocoding
- Route calculation
- Distance
- ETA

Potential providers:

- Google Maps Platform
- Mapbox
- OpenStreetMap-based services

A backend `MapService` abstraction should isolate provider-specific implementation.

```text
Application
     |
     v
Map Service
     |
     v
Mapping Provider
```

---

## 16. Hospital Matching Architecture

After patient pickup:

```text
Emergency
    |
    v
Hospital Matching Service
    |
    +---- Find nearby hospitals
    +---- Check operational status
    +---- Check capabilities
    +---- Calculate ETA
    |
    v
Candidate Hospitals
    |
    v
Authorized selection / configured workflow
```

The software supports operational coordination and does not make autonomous clinical decisions.

---

## 17. Notification Architecture

Notification events may include:

```text
AMBULANCE_ASSIGNED
DRIVER_ACCEPTED
DRIVER_APPROACHING
DRIVER_ARRIVED
PATIENT_PICKED_UP
HOSPITAL_ASSIGNED
HOSPITAL_ACCEPTED
APPROACHING_HOSPITAL
PATIENT_ARRIVED
EMERGENCY_COMPLETED
```

```text
Business Event
      |
      v
Notification Service
      |
      +---- In-App Notification
      +---- WebSocket
      +---- Push Notification
                 |
                 v
                FCM
```

---

## 18. Redis Architecture

Redis will initially be used for fast-changing data:

```text
Latest ambulance location
Driver availability
Active emergency state cache
Temporary dispatch data
Rate limiting
Caching
```

Example key:

```text
AMBULANCE:AMB001:LOCATION
    -> latitude
    -> longitude
    -> timestamp
```

Redis will not replace PostgreSQL as the primary persistent database.

---

## 19. PostgreSQL Architecture

PostgreSQL is the primary persistent data store.

It will store:

```text
Users
Drivers
Ambulances
Hospitals
Emergency Requests
Trips
Location History
Capabilities
Notifications
Audit Logs
```

PostGIS extends PostgreSQL for geographic operations.

---

## 20. Complete Emergency Data Flow

```text
                    USER
                     |
                     | Create request
                     v
              EMERGENCY API
                     |
                     v
             EMERGENCY SERVICE
                     |
                     v
              DISPATCH SERVICE
                     |
          +----------+----------+
          |                     |
          v                     v
       PostGIS                Redis
          |                     |
          +----------+----------+
                     |
                     v
              AMBULANCE FOUND
                     |
                     v
              DRIVER NOTIFIED
                     |
                     v
              DRIVER ACCEPTS
                     |
                     v
              GPS TRACKING
                     |
                     v
             PATIENT PICKUP
                     |
                     v
           HOSPITAL MATCHING
                     |
                     v
             HOSPITAL ACCEPTS
                     |
                     v
            HOSPITAL NAVIGATION
                     |
                     v
             HOSPITAL ARRIVAL
                     |
                     v
                 COMPLETED
```

---

## 21. Frontend Architecture

React will use a component-based architecture.

```text
frontend/
└── web-app/
    |
    +── src/
        |
        +── components/
        +── pages/
        +── layouts/
        +── hooks/
        +── services/
        +── api/
        +── types/
        +── store/
        +── utils/
        +── routes/
        └── assets/
```

---

## 22. Frontend State Management

### Local UI state

Examples:

- Modal state
- Form values
- Selected map marker

### Server state

Examples:

- Emergency details
- Ambulance details
- Hospital details

TanStack Query can manage server state.

### Real-time state

Examples:

- Current ambulance location
- Emergency status
- ETA updates

WebSocket events can update the relevant frontend state.

---

## 23. API Communication

Normal operations:

```text
React
  |
  | HTTPS / REST
  v
Spring Boot
```

Examples:

```text
POST /api/auth/login
POST /api/emergencies
GET  /api/emergencies/{id}
GET  /api/ambulances/{id}
```

Real-time operations:

```text
React
  |
  | WebSocket
  v
Spring Boot
```

---

## 24. Security Architecture

```text
HTTPS
  |
  v
Authentication
  |
  v
JWT Validation
  |
  v
Role Authorization
  |
  v
Input Validation
  |
  v
Business Authorization
  |
  v
Database
```

Additional protections:

- Password hashing
- Rate limiting
- Secure headers
- CORS configuration
- Audit logging
- Access control
- Sensitive-data minimization

---

## 25. Error Handling Architecture

```text
Controller
    |
    v
Service
    |
    X
Exception
    |
    v
Global Exception Handler
    |
    v
Standard Error Response
```

Example:

```json
{
  "timestamp": "2026-08-27T14:30:00Z",
  "status": 409,
  "error": "INVALID_STATE_TRANSITION",
  "message": "Emergency cannot transition from COMPLETED to EN_ROUTE_TO_PATIENT"
}
```

---

## 26. Logging and Audit Architecture

Structured logging should cover:

- Authentication
- Emergency creation
- Dispatch
- Assignment
- Driver acceptance
- Hospital acceptance
- State transitions
- GPS failures
- External API failures
- System errors

Important administrative and operational actions should be recorded in an audit log.

---

## 27. External Service Abstraction

External integrations should be isolated behind services/interfaces.

```text
                  Application
                       |
          +------------+------------+
          |                         |
          v                         v
     MapService              NotificationService
          |                         |
          v                         v
    Maps Provider                 FCM
```

This prevents vendor-specific logic from spreading throughout the application.

---

## 28. Future ML Architecture

Machine learning will be introduced after sufficient historical data exists.

```text
                    PostgreSQL
                        |
                        | Historical trips
                        v
                  Data Processing
                        |
                        v
                    ML Model
                        |
             +----------+----------+
             |                     |
             v                     v
        ETA Prediction       Demand Forecast
             |                     |
             +----------+----------+
                        |
                        v
                Dispatch / Analytics
```

Potential ML capabilities:

- ETA prediction
- Emergency demand forecasting
- Ambulance positioning optimization

---

## 29. ML Service Architecture

Later:

```text
Spring Boot
     |
     | REST
     v
Python ML Service
     |
     +---- ETA Model
     +---- Demand Model
     └---- Optimization
```

The ML service should not directly access production database tables unless explicitly designed and secured to do so.

---

## 30. Deployment Architecture

Initial deployment:

```text
                  INTERNET
                     |
          +----------+----------+
          |                     |
          v                     v
       Frontend             Backend API
       Hosting              Cloud Server
                                |
                    +-----------+-----------+
                    |                       |
                    v                       v
               PostgreSQL                 Redis
```

Advanced deployment:

```text
                    Internet
                       |
                       v
                  Load Balancer
                       |
                       v
                Spring Boot API
                  /                           /                            v              v
          PostgreSQL          Redis
                |
              PostGIS

Frontend --> CDN / Web Hosting

ML Service --> Separate Python Service
```

---

## 31. Docker Architecture

Eventually:

```text
docker/
    |
    +── backend
    +── frontend
    +── postgres
    +── redis
    └── ml-service
```

Development can use Docker Compose for:

```text
Spring Boot
PostgreSQL
Redis
ML Service (later)
```

---

## 32. Scalability Strategy

The first implementation is a modular monolith.

If the system grows, modules can eventually become independent services:

```text
API Gateway
    |
    +---- Auth Service
    +---- Emergency Service
    +---- Dispatch Service
    +---- Tracking Service
    +---- Hospital Service
    +---- Notification Service
    └---- ML Service
```

Microservices should only be introduced when justified by actual scale or complexity.

---

## 33. Reliability Strategy

### Driver disconnect

```text
Driver disconnected
       |
       v
Mark location stale
       |
       v
Notify dispatch system
       |
       v
Handle reassignment if necessary
```

### GPS failure

```text
No GPS update
       |
       v
Mark location stale
       |
       v
Display appropriate status
```

### Mapping API failure

```text
Maps API unavailable
       |
       v
Use fallback operational behavior
       |
       v
Notify dispatcher if required
```

### WebSocket failure

```text
WebSocket disconnect
       |
       v
Client reconnect
       |
       v
Fetch latest emergency state
       |
       v
Resume real-time updates
```

---

## 34. Observability

Future production deployment should include:

- Application logs
- Error tracking
- Metrics
- Health checks
- Database monitoring
- Redis monitoring
- API latency monitoring

Useful metrics:

```text
Emergency creation rate
Dispatch time
Assignment time
Average response time
WebSocket connections
GPS update rate
API latency
Error rate
Database latency
```

---

## 35. Technology Stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- React Router
- Axios
- TanStack Query

### Backend

- Java
- Spring Boot
- Spring Web
- Spring Security
- Spring Data JPA
- Hibernate
- WebSocket
- STOMP
- Bean Validation

### Database

- PostgreSQL
- PostGIS

### Cache / Real-Time State

- Redis

### Maps

- Google Maps Platform, Mapbox, or suitable OpenStreetMap-based provider

### Notifications

- Firebase Cloud Messaging

### Machine Learning

- Python
- FastAPI
- Scikit-learn initially

### Deployment

- Docker
- Docker Compose
- Cloud hosting
- GitHub Actions for CI/CD

---

## 36. Recommended Repository Structure

```text
ambulance-dispatch-system/
|
+-- backend/
|   +-- ambulance-api/
|
+-- frontend/
|   +-- web-app/
|
+-- ml/
|   +-- prediction-service/
|
+-- docs/
|   +-- SRS.md
|   +-- architecture.md
|   +-- database.md
|   +-- API.md
|   +-- dispatch-algorithm.md
|   └── deployment.md
|
+-- docker/
|
+-- .gitignore
+-- README.md
└── LICENSE
```

---

## 37. Development Order

```text
1. SRS
       |
2. System Architecture
       |
3. Database / ER Design
       |
4. Spring Boot Foundation
       |
5. PostgreSQL Integration
       |
6. Authentication + JWT
       |
7. User / Driver / Ambulance / Hospital
       |
8. Emergency Management
       |
9. Dispatch Engine
       |
10. Maps + Geospatial Search
       |
11. WebSocket Tracking
       |
12. Hospital Coordination
       |
13. Notifications
       |
14. React Applications
       |
15. Redis
       |
16. Analytics
       |
17. ML
       |
18. Docker + Deployment
```

---

## 38. Architecture Principles

1. Keep business logic in services.
2. Keep controllers thin.
3. Use DTOs instead of exposing entities directly.
4. Validate all external input.
5. Use role-based authorization.
6. Treat PostgreSQL as the source of persistent truth.
7. Use Redis for fast-changing/cache data, not primary persistence.
8. Use WebSockets for real-time updates.
9. Abstract external APIs.
10. Keep the system modular.
11. Design for failure.
12. Add ML only after reliable data exists.
13. Keep clinical decisions under appropriate human/organizational authority.
14. Avoid premature microservices.

---

## 39. Architecture Acceptance Criteria

The architecture is ready for implementation when:

- Major user roles are defined.
- Application boundaries are defined.
- Backend modules are identified.
- Database responsibility is defined.
- REST communication is defined.
- WebSocket communication is defined.
- Dispatch flow is defined.
- Geospatial requirements are identified.
- External services are isolated conceptually.
- Security architecture is defined.
- Deployment approach is defined.
- Future ML integration point is defined.

---

## 40. Next Design Artifact

The next artifact is the **Database Design Document**.

It will define:

- Complete ER diagram
- Every table
- Every column
- Primary keys
- Foreign keys
- Relationships
- Enums
- Indexes
- Constraints
- PostGIS location columns
- Ambulance capability model
- Hospital capability model
- Emergency state storage
- Trip and location history
- Notification structure
- Audit log structure

After the database design is finalized, implementation can begin with the Spring Boot project.
