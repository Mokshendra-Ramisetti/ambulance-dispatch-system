# Software Requirements Specification (SRS)
## Ambulance Dispatch & Emergency Response System

**Version:** 1.0  
**Status:** Development Baseline  
**Project Type:** Full-Stack Real-Time Emergency Dispatch Platform  
**Primary Technologies:** React, TypeScript, Java, Spring Boot, PostgreSQL, Redis, WebSocket, Maps API

---

## 1. Introduction

### 1.1 Purpose

The Ambulance Dispatch & Emergency Response System is a real-time software platform designed to coordinate emergency ambulance requests between patients/requesters, ambulance drivers, hospitals, dispatchers, and system administrators.

The system is inspired by the real-time experience of ride-hailing and delivery platforms. A requester can create an emergency request, provide or share a pickup location, receive information about the assigned ambulance and driver, monitor the ambulance's location in real time, and receive information about the destination hospital.

The system is intended as a software engineering/academic project and should not be represented as a replacement for officially authorized emergency-response services or as an autonomous clinical decision-making system.

### 1.2 Scope

The system will provide:

- User registration and authentication
- Emergency request creation
- GPS/location acquisition
- Ambulance availability management
- Ambulance capability matching
- Automated ambulance dispatch
- Driver acceptance/rejection
- Real-time ambulance tracking
- Estimated arrival time
- Hospital discovery and matching
- Hospital incoming-case notification
- Hospital acceptance/rejection workflow
- Emergency status management
- Dispatcher monitoring
- Administrative management
- Notifications
- Emergency history
- Operational analytics
- Future ML-based ETA prediction and demand forecasting

---

## 2. Problem Statement

Traditional ambulance-request workflows may provide limited visibility regarding:

- Which ambulance is responding
- Where the ambulance currently is
- Who the driver is
- How long the ambulance may take to arrive
- Which hospital is being considered
- Whether the destination hospital has the required operational capability
- The current status of the emergency

The proposed system addresses these software and coordination challenges through a centralized, real-time platform.

---

## 3. Objectives

### 3.1 Primary Objectives

The system shall:

1. Allow an authorized requester to create an emergency request.
2. Capture the emergency pickup location.
3. Identify available ambulances.
4. Match ambulances according to operational requirements.
5. Assign an appropriate ambulance.
6. Notify the driver.
7. Provide ambulance and driver information to the requester.
8. Track the ambulance in real time.
9. Provide estimated arrival information.
10. Coordinate hospital selection/assignment.
11. Notify the receiving hospital.
12. Track the emergency through completion.
13. Maintain historical records.
14. Provide operational dashboards.

### 3.2 Advanced Objectives

The system should eventually support:

- Geospatial ambulance search
- Route-aware dispatch
- Intelligent ambulance ranking
- Real-time fleet visualization
- ETA prediction
- Emergency-demand forecasting
- Ambulance positioning recommendations
- Operational analytics

---

## 4. Stakeholders

| Stakeholder | Responsibility |
|---|---|
| Patient / Requester | Requests and tracks ambulance |
| Driver | Operates assigned ambulance |
| Hospital | Coordinates incoming patient |
| Dispatcher | Monitors and coordinates emergencies |
| Administrator | Manages the platform |
| Ambulance Operator | Manages ambulance fleet |
| Development Team | Develops and maintains software |

---

## 5. User Roles

### 5.1 Patient / Requester

Can:

- Register and login
- Create emergency requests
- Share location
- Enter emergency information
- View request status
- View assigned ambulance
- View driver information
- Track ambulance
- View ETA
- View hospital information
- Receive notifications
- View request history
- Cancel a request where permitted

### 5.2 Driver

Can:

- Login
- Manage availability
- Receive emergency requests
- Accept/reject requests
- View pickup location
- Navigate to the requester
- Mark arrival
- Confirm patient pickup
- View hospital destination
- Navigate to hospital
- Share GPS location
- Update emergency status
- Complete the trip

### 5.3 Hospital

Can:

- Login
- Manage hospital profile
- Manage operational capabilities
- Manage availability information
- Receive incoming emergency notifications
- View relevant incoming-case information
- Accept/reject incoming cases according to configured workflow
- View ambulance ETA
- Confirm patient arrival

### 5.4 Dispatcher

Can:

- View active emergencies
- View available ambulances
- View ambulance locations
- Monitor emergency states
- Assign ambulances manually when authorized
- Override automated assignment when required
- Monitor hospital coordination
- Handle exceptions

### 5.5 Administrator

Can:

- Manage users
- Manage drivers
- Manage ambulances
- Manage hospitals
- Manage system configurations
- Manage roles
- View audit logs
- View analytics
- Manage operational data

---

## 6. System Overview

High-level architecture:

```text
                    +-------------------+
                    |   Patient App     |
                    +---------+---------+
                              |
                       REST / WebSocket
                              |
                              v
                    +-------------------+
                    |   Spring Boot     |
                    |    Backend API    |
                    +---------+---------+
                              |
             +----------------+----------------+
             |                |                |
             v                v                v
       PostgreSQL           Redis          WebSocket
             |
             v
          PostGIS
             |
             v
       Maps / Directions
```

The initial implementation will use a modular monolithic backend architecture.

---

## 7. Major System Components

### 7.1 Patient Application

Responsible for:

- Authentication
- Emergency requests
- Location
- Ambulance tracking
- Driver information
- Hospital information
- Notifications
- History

### 7.2 Driver Application

Responsible for:

- Driver authentication
- Availability
- Emergency requests
- Navigation
- Emergency status updates
- GPS tracking

### 7.3 Hospital Dashboard

Responsible for:

- Incoming emergency monitoring
- Hospital availability
- Capability management
- Ambulance ETA
- Patient arrival confirmation

### 7.4 Dispatcher Dashboard

Responsible for:

- Fleet monitoring
- Emergency monitoring
- Manual dispatch
- Real-time map
- Exception handling

### 7.5 Administration Module

Responsible for:

- User management
- Driver management
- Ambulance management
- Hospital management
- System configuration
- Analytics
- Audit logs

---

## 8. Functional Requirements

### FR-01 — User Registration

The system shall allow users to create accounts.

Required information may include:

- Name
- Phone number
- Email
- Password

The system shall validate submitted information.

### FR-02 — Authentication

The system shall authenticate registered users using secure authentication mechanisms.

Recommended implementation:

- Spring Security
- JWT
- Password hashing
- Role-based authorization

### FR-03 — Role-Based Access Control

The system shall restrict functionality according to user roles.

Supported roles:

```text
PATIENT
DRIVER
HOSPITAL
DISPATCHER
ADMIN
```

### FR-04 — Emergency Request Creation

The requester shall be able to create an emergency request containing:

- Requester
- Patient information
- Pickup coordinates
- Pickup address
- Emergency category
- Required capabilities
- Priority
- Creation timestamp

### FR-05 — Location Detection

The application shall support GPS-based location acquisition.

Location shall contain:

```text
Latitude
Longitude
```

The system may use a mapping/geocoding service to obtain an address.

### FR-06 — Emergency Priority

The system shall support configurable emergency priority levels:

```text
CRITICAL
HIGH
MEDIUM
LOW
```

Priority shall be treated as an operational parameter and not as autonomous medical diagnosis.

### FR-07 — Ambulance Registration

Authorized administrators shall be able to register ambulances.

Information may include:

- Ambulance ID
- Registration number
- Ambulance type
- Operator
- Capabilities
- Current status
- Current location

### FR-08 — Driver Registration

Authorized administrators shall be able to register drivers.

Information may include:

- Driver ID
- Name
- Contact information
- License/authorization information where applicable
- Assigned ambulance
- Availability status

### FR-09 — Ambulance Availability

An ambulance shall have an operational status:

```text
AVAILABLE
BUSY
OFFLINE
MAINTENANCE
```

### FR-10 — Ambulance Capability Matching

The system shall support ambulance capabilities such as:

```text
OXYGEN
VENTILATOR
DEFIBRILLATOR
CARDIAC_MONITOR
BASIC_LIFE_SUPPORT
ADVANCED_LIFE_SUPPORT
```

The dispatch engine shall filter ambulances according to configured emergency requirements.

---

## 9. Dispatch Engine Requirements

### FR-11 — Nearby Ambulance Search

The system shall identify candidate ambulances near the pickup location using a configurable geographic radius.

### FR-12 — Dispatch Filtering

Candidates shall be filtered according to:

- Availability
- Geographic eligibility
- Required capabilities
- Current assignment
- Operational restrictions

### FR-13 — Ambulance Ranking

Eligible ambulances shall be ranked using configurable factors such as:

- Estimated travel time
- Distance
- Traffic conditions
- Capability match
- Emergency priority
- Operational status

### FR-14 — Automated Assignment

The system shall assign the highest-ranked eligible ambulance according to configured dispatch rules.

### FR-15 — Driver Acceptance

The assigned driver shall receive the emergency request and may accept or reject it according to configured rules.

### FR-16 — No Ambulance Available

If no eligible ambulance is available, the system shall show:

```text
NO_AMBULANCE_AVAILABLE
```

and may notify a dispatcher for manual intervention.

---

## 10. Emergency State Management

The emergency shall follow a controlled state machine:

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

The backend shall validate all state transitions.

---

## 11. Driver Requirements

### FR-17 — Driver Availability

Drivers shall be able to indicate whether they are operationally available.

### FR-18 — Emergency Acceptance

Drivers shall receive relevant emergency requests containing:

- Emergency ID
- Pickup location
- Emergency category
- Distance
- Estimated travel time

### FR-19 — Navigation

The driver application shall provide a route to the pickup location.

After patient pickup, the application shall provide a route to the assigned hospital.

### FR-20 — Driver Status Updates

The driver shall be able to update appropriate states:

```text
ACCEPTED
ARRIVED
PATIENT_PICKED_UP
ARRIVING_HOSPITAL
ARRIVED_HOSPITAL
COMPLETED
```

---

## 12. Real-Time Tracking Requirements

### FR-21 — GPS Tracking

The driver application shall periodically transmit the ambulance's current location.

Example:

```json
{
  "latitude": 16.5062,
  "longitude": 80.6480
}
```

### FR-22 — Real-Time Location Distribution

The backend shall distribute relevant location updates to authorized clients.

Recommended technology:

- Spring WebSocket
- STOMP

### FR-23 — Live Map

The patient shall see an ambulance marker on a map, updated as new GPS information arrives.

### FR-24 — Location Failure

If GPS updates stop, the system shall indicate that the displayed location may be outdated rather than presenting it as real-time.

---

## 13. ETA Requirements

### FR-25 — ETA Calculation

The system shall calculate estimated arrival time using mapping/routing services or internal logic.

### FR-26 — ETA Updates

ETA should be refreshed when significant route or location changes occur.

---

## 14. Hospital Requirements

### FR-27 — Hospital Registration

Authorized administrators shall be able to register hospitals.

Information may include:

- Name
- Location
- Contact information
- Emergency capability
- Operational availability

### FR-28 — Hospital Capabilities

Hospitals may declare operational capabilities such as:

```text
EMERGENCY
TRAUMA
ICU
CARDIAC
PEDIATRIC
SURGERY
```

### FR-29 — Hospital Matching

The system shall identify potentially suitable hospitals using configured operational factors such as:

- Distance
- ETA
- Emergency capability
- Availability
- Required facility capability

The software shall not represent itself as making independent clinical decisions.

### FR-30 — Incoming Emergency

The hospital shall receive notification when an ambulance is approaching with an emergency case.

### FR-31 — Hospital Acceptance

Authorized hospital personnel shall be able to respond to an incoming case according to configured workflow.

### FR-32 — Patient Arrival

Hospital personnel shall be able to confirm patient arrival.

---

## 15. Notification Requirements

The system shall support notifications for important events:

```text
Ambulance assigned
Driver accepted
Driver approaching
Driver arrived
Patient picked up
Hospital assigned
Hospital accepted
Ambulance approaching hospital
Patient arrived
Emergency completed
```

Push notifications may use Firebase Cloud Messaging.

---

## 16. Dispatcher Requirements

### FR-33 — Active Emergency Dashboard

The dispatcher shall see:

- Emergency ID
- Current state
- Pickup location
- Assigned ambulance
- Driver
- Hospital
- ETA

### FR-34 — Fleet Map

The dispatcher shall be able to see eligible ambulance locations on a map.

### FR-35 — Manual Dispatch

An authorized dispatcher shall be able to manually assign an ambulance when automated dispatch cannot appropriately complete the assignment.

### FR-36 — Emergency Monitoring

The dispatcher shall be able to monitor the lifecycle of active emergencies.

---

## 17. Administrator Requirements

Administrators shall be able to manage:

- Users
- Drivers
- Ambulances
- Hospitals
- Roles
- Capabilities
- System configuration
- Audit records

---

## 18. History and Analytics

### FR-37 — Emergency History

The system shall store completed emergency records.

### FR-38 — Operational Analytics

The system should provide:

- Total emergencies
- Completed emergencies
- Cancelled emergencies
- Average response time
- Average trip duration
- Ambulance utilization
- Hospital arrival counts
- Demand by location
- Demand by time period

---

## 19. Non-Functional Requirements

### NFR-01 — Performance

The system should provide responsive API interactions under expected project load.

### NFR-02 — Scalability

The architecture should allow scaling as the number of users, ambulances, hospitals, and location updates increases.

### NFR-03 — Availability

The system should be designed to minimize downtime.

### NFR-04 — Security

The system shall protect sensitive information using:

- HTTPS
- Secure authentication
- Password hashing
- JWT/session security
- Role-based authorization
- Input validation
- Rate limiting
- Audit logging

### NFR-05 — Privacy

Personal and emergency information shall be exposed only to authorized users who require it for the workflow.

### NFR-06 — Reliability

The system shall handle:

- Network failures
- Driver disconnections
- GPS failures
- WebSocket disconnections
- Mapping API failures
- No-ambulance scenarios
- Hospital unavailability

### NFR-07 — Maintainability

The backend shall use modular architecture with clear separation of:

```text
Controller
Service
Repository
Entity
DTO
Security
Exception Handling
```

### NFR-08 — Auditability

Important operations should be recorded, including:

```text
Emergency created
Ambulance assigned
Driver accepted
Hospital accepted
Emergency cancelled
Emergency completed
```

---

## 20. Database Requirements

The initial relational database shall use PostgreSQL.

Potential entities:

```text
User
Driver
Ambulance
Hospital
EmergencyRequest
Trip
AmbulanceLocation
AmbulanceCapability
HospitalCapability
Notification
AuditLog
```

Geospatial functionality may use PostGIS.

---

## 21. High-Level Data Relationships

```text
USER
 |
 +--------------------+
                      |
                      v
             EMERGENCY_REQUEST
                      |
            +---------+---------+
            |                   |
            v                   v
       AMBULANCE             HOSPITAL
            |
            v
         DRIVER
```

Supporting data:

```text
AMBULANCE
   |
   +-- CAPABILITIES
   +-- LOCATIONS

HOSPITAL
   |
   +-- CAPABILITIES

EMERGENCY
   |
   +-- TRIP
   +-- NOTIFICATIONS
```

A detailed ER diagram will be created during the database-design phase.

---

## 22. External Services

### Mapping Service

Used for:

- Maps
- Geocoding
- Directions
- Distance
- ETA

Potential providers:

- Google Maps Platform
- Mapbox
- OpenStreetMap-based services

The exact provider will be selected during implementation based on cost, availability, API limits, and project requirements.

### Notification Service

Firebase Cloud Messaging may be used for push notifications.

---

## 23. API Requirements

The backend shall expose REST APIs.

Example API groups:

```text
/api/auth
/api/users
/api/drivers
/api/ambulances
/api/hospitals
/api/emergencies
/api/dispatch
/api/tracking
/api/notifications
/api/admin
```

Example endpoints:

```text
POST /api/emergencies
GET  /api/emergencies/{id}
POST /api/emergencies/{id}/cancel
GET  /api/emergencies/{id}/tracking
```

Detailed API specifications will be created after the database design.

---

## 24. Real-Time Architecture

Real-time location communication shall use WebSockets.

```text
Driver Application
       |
       | GPS
       v
Spring Boot
       |
       | WebSocket
       +---------------> Patient
       |
       +---------------> Dispatcher
       |
       +---------------> Hospital
```

Redis may be used to manage frequently changing operational data and support scaling.

---

## 25. Dispatch Algorithm

The initial dispatch algorithm shall use deterministic rules.

Conceptual scoring:

```text
Dispatch Score =
    ETA Weight
  + Distance Weight
  + Traffic Weight
  + Capability Weight
  + Operational Weight
```

The system shall first eliminate ineligible ambulances before ranking candidates.

---

## 26. Geospatial Requirements

The system should support:

- Nearby ambulance search
- Nearby hospital search
- Distance calculation
- Route calculation
- Geographic filtering

PostGIS may be used with PostgreSQL for efficient geographic queries.

---

## 27. AI/ML Extension

Machine learning shall be introduced only after the core platform is operational.

### 27.1 ETA Prediction

Potential inputs:

```text
Distance
Time
Day
Traffic
Weather
Road conditions
Historical travel time
```

Output:

```text
Predicted travel time
```

### 27.2 Demand Forecasting

Historical emergency data may be used to estimate demand across geographic/time regions.

### 27.3 Ambulance Positioning

An optimization system may recommend strategic ambulance locations based on predicted demand and response-time objectives.

---

## 28. Error Handling

The system shall provide meaningful HTTP error responses:

```text
401 Unauthorized
403 Forbidden
404 Resource Not Found
409 Conflict
422 Validation Error
429 Too Many Requests
500 Internal Server Error
```

Application-specific errors may include:

```text
NO_AMBULANCE_AVAILABLE
DRIVER_UNAVAILABLE
HOSPITAL_UNAVAILABLE
INVALID_STATE_TRANSITION
LOCATION_UNAVAILABLE
```

---

## 29. Logging and Monitoring

The backend should maintain structured logs for:

- API requests
- Authentication events
- Dispatch operations
- Emergency state transitions
- System errors
- External API failures

Monitoring can be added during deployment.

---

## 30. Deployment Requirements

The application should eventually be containerized using Docker.

Potential deployment:

```text
React
  |
  v
Vercel

Spring Boot
  |
  v
Cloud Server

PostgreSQL
  |
  v
Managed PostgreSQL

Redis
  |
  v
Managed Redis
```

For an advanced deployment, AWS can be used.

---

## 31. Development Architecture

Recommended repository structure:

```text
ambulance-dispatch-system/
|
+-- frontend/
|   +-- web-app/
|
+-- backend/
|   +-- ambulance-api/
|
+-- ml/
|   +-- prediction-service/
|
+-- docs/
|   +-- SRS.md
|   +-- architecture.md
|   +-- database.md
|   +-- API.md
|
+-- docker/
|
+-- README.md
```

---

## 32. Development Phases

### Phase 1 — Requirements and Architecture

- SRS
- Use cases
- Architecture
- Database design
- API design

### Phase 2 — Backend Foundation

- Spring Boot
- PostgreSQL
- JPA
- Project structure
- Exception handling

### Phase 3 — Authentication

- Registration
- Login
- JWT
- Roles
- Authorization

### Phase 4 — Core Entities

- Users
- Drivers
- Ambulances
- Hospitals

### Phase 5 — Emergency System

- Emergency creation
- State machine
- Dispatch
- Assignment

### Phase 6 — Maps

- Location
- Geocoding
- Directions
- Distance
- ETA

### Phase 7 — Real-Time Tracking

- GPS
- WebSocket
- Live map
- Location updates

### Phase 8 — Hospital Coordination

- Hospital matching
- Incoming cases
- Acceptance
- Arrival

### Phase 9 — Dashboards

- Patient
- Driver
- Hospital
- Dispatcher
- Admin

### Phase 10 — Intelligence

- ETA prediction
- Demand prediction
- Dispatch optimization
- Ambulance positioning

### Phase 11 — Deployment

- Docker
- CI/CD
- Cloud
- HTTPS
- Monitoring

---

## 33. Future Enhancements

Possible future extensions:

- Multi-city support
- Multi-ambulance emergency coordination
- Emergency contact notification
- Voice-based emergency request
- SMS fallback
- Offline driver mode
- Advanced fleet analytics
- Predictive ambulance positioning
- Traffic-aware dispatch
- Hospital capacity integration
- Authorized emergency-service integration
- Advanced optimization algorithms
- Mobile applications
- Multilingual interface

---

## 34. Constraints

The system may depend on:

- GPS availability
- Internet connectivity
- Mapping APIs
- Notification services
- Accurate ambulance data
- Accurate hospital operational information

External API rate limits and costs may affect implementation.

---

## 35. Assumptions

The system assumes:

1. Drivers have GPS-enabled devices.
2. Drivers have internet connectivity during normal operation.
3. Ambulance information is maintained by authorized operators.
4. Hospital information is maintained by authorized personnel.
5. Mapping services provide route information.
6. Users provide reasonably accurate emergency information.
7. Operational and clinical decisions remain under appropriate human/organizational authority.

---

## 36. Acceptance Criteria

The MVP shall be considered functional when the following workflow succeeds:

```text
1. User logs in
       |
2. User creates emergency
       |
3. Location is captured
       |
4. System finds eligible ambulance
       |
5. Ambulance is assigned
       |
6. Driver accepts
       |
7. User sees ambulance information
       |
8. Driver location is transmitted
       |
9. User sees live ambulance movement
       |
10. Driver reaches patient
       |
11. Driver confirms pickup
       |
12. Hospital is assigned
       |
13. Hospital receives notification
       |
14. Driver travels to hospital
       |
15. Hospital confirms arrival
       |
16. Emergency becomes COMPLETED
```

---

## 37. Success Metrics

The project can measure:

- Ambulance assignment time
- Average response time
- Average travel time
- Emergency completion rate
- Driver acceptance rate
- Ambulance utilization
- Hospital acceptance rate
- GPS update reliability
- ETA prediction accuracy
- Dispatch algorithm performance

---

## 38. MVP vs Advanced Version

### MVP

```text
Authentication
      +
Users
      +
Drivers
      +
Ambulances
      +
Hospitals
      +
Emergency Requests
      +
Basic Dispatch
      +
Maps
      +
Live Tracking
      +
Hospital Coordination
```

### Advanced Version

```text
MVP
 +
Redis
 +
PostGIS
 +
Intelligent Dispatch
 +
ETA Prediction
 +
Demand Forecasting
 +
Ambulance Positioning
 +
Analytics
 +
Docker
 +
Cloud Deployment
```

---

## 39. Final System Vision

```text
                         +-----------+
                         |  PATIENT  |
                         +-----+-----+
                               |
                        Emergency Request
                               |
                               v
                    +--------------------+
                    |   DISPATCH ENGINE  |
                    +---------+----------+
                              |
                    Find + Filter + Rank
                              |
                              v
                        +-----------+
                        | AMBULANCE |
                        +-----+-----+
                              |
                           GPS / ETA
                              |
              +---------------+---------------+
              |               |               |
              v               v               v
           PATIENT       DISPATCHER       BACKEND
              |
              |
              v
           HOSPITAL
              |
              v
          COMPLETED
```

The completed platform will combine full-stack development, real-time systems, geospatial computing, optimization, and machine learning into one cohesive system.

---

## 40. Document Status

**Current Version:** 1.0  
**Status:** Development Baseline

### Next Documents

1. System Architecture Document
2. Complete ER Diagram / Database Design
3. Use Case Diagram
4. User Flow Diagram
5. API Specification
6. UI/UX Screen Specification
7. Dispatch Algorithm Specification
8. ML Architecture Document
9. Deployment Architecture

**Next Implementation Milestone:** Database and system architecture design.
