# Ambulance Dispatch & Emergency Response System — Database Design

## Version
1.0

## Purpose
This document defines the PostgreSQL/PostGIS database design for the Ambulance Dispatch & Emergency Response System. PostgreSQL is the persistent source of truth; Redis will later handle fast-changing real-time state.

## Core Entities
- users
- drivers
- ambulances
- hospitals
- emergency_requests
- emergency_assignments
- trips
- ambulance_locations
- capabilities
- ambulance_capabilities
- hospital_capabilities
- notifications
- audit_logs

## High-Level ER Diagram
```text
USERS
  |
  +---- DRIVERS
  |
  +---- EMERGENCY_REQUESTS
  |
  +---- NOTIFICATIONS
  |
  +---- AUDIT_LOGS

EMERGENCY_REQUESTS
  |
  +---- EMERGENCY_ASSIGNMENTS ---- AMBULANCES ---- DRIVERS
  |
  +---- TRIPS
  |
  +---- HOSPITALS

AMBULANCES
  +---- AMBULANCE_LOCATIONS
  +---- AMBULANCE_CAPABILITIES ---- CAPABILITIES

HOSPITALS
  +---- HOSPITAL_CAPABILITIES ------ CAPABILITIES
```

## 1. users
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(255) | UNIQUE, NOT NULL |
| phone | VARCHAR(20) | UNIQUE, NOT NULL |
| password_hash | VARCHAR(255) | NOT NULL |
| role | VARCHAR(30) | NOT NULL |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

Roles: `PATIENT`, `DRIVER`, `HOSPITAL`, `DISPATCHER`, `ADMIN`.

## 2. drivers
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| user_id | UUID | FK, UNIQUE |
| license_number | VARCHAR(100) | UNIQUE |
| availability_status | VARCHAR(30) | NOT NULL |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

Availability: `AVAILABLE`, `BUSY`, `OFFLINE`.

## 3. ambulances
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| registration_number | VARCHAR(50) | UNIQUE, NOT NULL |
| ambulance_type | VARCHAR(50) | NOT NULL |
| status | VARCHAR(30) | NOT NULL |
| driver_id | UUID | FK, NULLABLE |
| current_location | GEOGRAPHY(POINT, 4326) | NULLABLE |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

Status: `AVAILABLE`, `BUSY`, `OFFLINE`, `MAINTENANCE`.

## 4. hospitals
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| name | VARCHAR(200) | NOT NULL |
| phone | VARCHAR(20) | NULLABLE |
| address | TEXT | NOT NULL |
| location | GEOGRAPHY(POINT, 4326) | NOT NULL |
| status | VARCHAR(30) | NOT NULL |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

Status: `AVAILABLE`, `BUSY`, `UNAVAILABLE`, `OFFLINE`.

## 5. emergency_requests
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| requester_id | UUID | FK, NOT NULL |
| patient_name | VARCHAR(150) | NOT NULL |
| patient_age | INTEGER | NULLABLE |
| patient_gender | VARCHAR(30) | NULLABLE |
| emergency_type | VARCHAR(50) | NOT NULL |
| priority | VARCHAR(30) | NOT NULL |
| pickup_location | GEOGRAPHY(POINT, 4326) | NOT NULL |
| pickup_address | TEXT | NULLABLE |
| status | VARCHAR(50) | NOT NULL |
| hospital_id | UUID | FK, NULLABLE |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

Emergency types: `ACCIDENT`, `CARDIAC`, `BREATHING`, `TRAUMA`, `UNCONSCIOUS`, `OTHER`.

Priority: `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`.

## 6. emergency_assignments
Preserves every ambulance assignment attempt so rejected/reassigned ambulances are not lost from history.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| emergency_id | UUID | FK, NOT NULL |
| ambulance_id | UUID | FK, NOT NULL |
| driver_id | UUID | FK, NOT NULL |
| status | VARCHAR(30) | NOT NULL |
| assigned_at | TIMESTAMP | NOT NULL |
| accepted_at | TIMESTAMP | NULLABLE |
| rejected_at | TIMESTAMP | NULLABLE |
| rejection_reason | TEXT | NULLABLE |

Status: `PENDING`, `ACCEPTED`, `REJECTED`, `EXPIRED`, `CANCELLED`.

## 7. trips
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| emergency_id | UUID | FK, UNIQUE |
| ambulance_id | UUID | FK, NOT NULL |
| driver_id | UUID | FK, NOT NULL |
| started_at | TIMESTAMP | NULLABLE |
| patient_pickup_at | TIMESTAMP | NULLABLE |
| hospital_arrival_at | TIMESTAMP | NULLABLE |
| completed_at | TIMESTAMP | NULLABLE |

## 8. ambulance_locations
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| ambulance_id | UUID | FK, NOT NULL |
| location | GEOGRAPHY(POINT, 4326) | NOT NULL |
| recorded_at | TIMESTAMP | NOT NULL |

Used for route analysis, response-time analysis, ETA prediction, and future ML datasets.

## 9. capabilities
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| name | VARCHAR(100) | UNIQUE, NOT NULL |
| description | TEXT | NULLABLE |

Examples: `OXYGEN`, `VENTILATOR`, `DEFIBRILLATOR`, `CARDIAC_MONITOR`, `BASIC_LIFE_SUPPORT`, `ADVANCED_LIFE_SUPPORT`, `EMERGENCY`, `TRAUMA`, `ICU`, `CARDIAC`, `PEDIATRIC`, `SURGERY`.

## 10. ambulance_capabilities
| Column | Type | Constraints |
|---|---|---|
| ambulance_id | UUID | PK, FK |
| capability_id | UUID | PK, FK |

## 11. hospital_capabilities
| Column | Type | Constraints |
|---|---|---|
| hospital_id | UUID | PK, FK |
| capability_id | UUID | PK, FK |

## 12. notifications
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| user_id | UUID | FK, NOT NULL |
| type | VARCHAR(50) | NOT NULL |
| title | VARCHAR(200) | NOT NULL |
| message | TEXT | NOT NULL |
| is_read | BOOLEAN | NOT NULL |
| created_at | TIMESTAMP | NOT NULL |

## 13. audit_logs
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| user_id | UUID | FK, NULLABLE |
| action | VARCHAR(100) | NOT NULL |
| entity_type | VARCHAR(100) | NOT NULL |
| entity_id | UUID | NULLABLE |
| metadata | JSONB | NULLABLE |
| created_at | TIMESTAMP | NOT NULL |

## Key Relationships
- `drivers.user_id -> users.id`
- `ambulances.driver_id -> drivers.id`
- `emergency_requests.requester_id -> users.id`
- `emergency_requests.hospital_id -> hospitals.id`
- `emergency_assignments.emergency_id -> emergency_requests.id`
- `emergency_assignments.ambulance_id -> ambulances.id`
- `emergency_assignments.driver_id -> drivers.id`
- `trips.emergency_id -> emergency_requests.id`
- `trips.ambulance_id -> ambulances.id`
- `trips.driver_id -> drivers.id`
- `ambulance_locations.ambulance_id -> ambulances.id`
- `ambulance_capabilities.ambulance_id -> ambulances.id`
- `ambulance_capabilities.capability_id -> capabilities.id`
- `hospital_capabilities.hospital_id -> hospitals.id`
- `hospital_capabilities.capability_id -> capabilities.id`
- `notifications.user_id -> users.id`
- `audit_logs.user_id -> users.id`

## Geospatial Design
Use `GEOGRAPHY(POINT, 4326)` for ambulance and hospital coordinates. PostGIS spatial indexes should be added to frequently queried location columns.

Example:
```sql
CREATE INDEX idx_ambulances_location
ON ambulances
USING GIST (current_location);
```

Equivalent spatial indexes should be considered for hospital locations, emergency pickup locations, and ambulance location history.

## Recommended Indexes
- `users.email`
- `users.phone`
- `drivers.user_id`
- `drivers.license_number`
- `ambulances.registration_number`
- `emergency_requests.requester_id`
- `emergency_requests.status`
- `emergency_requests.created_at`
- `emergency_assignments.emergency_id`
- `emergency_assignments.ambulance_id`
- `ambulance_locations.ambulance_id`
- `ambulance_locations.recorded_at`
- `notifications.user_id`
- `notifications.is_read`
- `audit_logs.entity_id`

## Emergency State Model
```text
REQUESTED
  -> SEARCHING_AMBULANCE
  -> AMBULANCE_ASSIGNED
  -> DRIVER_ACCEPTED
  -> EN_ROUTE_TO_PATIENT
  -> ARRIVED_AT_PATIENT
  -> PATIENT_PICKED_UP
  -> HOSPITAL_ASSIGNED
  -> EN_ROUTE_TO_HOSPITAL
  -> ARRIVED_AT_HOSPITAL
  -> COMPLETED
```
Exceptional states include `DRIVER_REJECTED`, `NO_AMBULANCE_AVAILABLE`, `HOSPITAL_REJECTED`, and `CANCELLED`.

## Persistent vs Real-Time Data
**PostgreSQL:** users, drivers, ambulances, hospitals, emergencies, assignments, trips, location history, notifications, audit logs.

**Redis (later):** latest ambulance location, driver availability, active dispatch state, temporary locks, caching, and rate limiting.

## Concurrency
Dispatch must prevent the same ambulance from being simultaneously assigned to incompatible active emergencies. Use database transactions and appropriate locking; Redis locks may be added later if distributed coordination becomes necessary.

## Migration Strategy
Use a versioned migration tool such as Flyway.

Example:
```text
V1__create_users.sql
V2__create_drivers.sql
V3__create_ambulances.sql
V4__create_hospitals.sql
V5__create_emergency_requests.sql
```

## Next Step
After this design is approved, implement the Spring Boot backend foundation, PostgreSQL connection, migrations, and then JPA entities in dependency order.
