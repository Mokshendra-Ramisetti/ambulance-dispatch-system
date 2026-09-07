# 4. User Flow Diagram

## End-to-End Emergency Flow

```mermaid
flowchart TD
    A[Emergency Occurs] --> B{Logged In?}
    B -- No --> C[Login/Register]
    B -- Yes --> D[Capture GPS]
    C --> D
    D --> E[Enter Emergency Details]
    E --> F[Submit Request]
    F --> G[Validate Request]
    G --> H[Search Eligible Ambulances]
    H --> I{Available?}
    I -- No --> J[Expand Search / Alert Dispatcher]
    J --> H
    I -- Yes --> K[Calculate Dispatch Score]
    K --> L[Create Assignment]
    L --> M[Notify Driver]
    M --> N{Driver Accepts?}
    N -- No --> O[Record Rejection]
    O --> H
    N -- Yes --> P[En Route to Patient]
    P --> Q[Arrived at Patient]
    Q --> R[Patient Picked Up]
    R --> S[Select Hospital]
    S --> T{Hospital Accepts?}
    T -- No --> U[Select Another Hospital]
    U --> S
    T -- Yes --> V[En Route to Hospital]
    V --> W[Arrived at Hospital]
    W --> X[Complete Trip]
    X --> Y[Save History]
```

## Patient Flow

```text
Home
  ↓
Emergency Button
  ↓
Location Permission
  ↓
Emergency Details
  ↓
Request Ambulance
  ↓
Searching
  ↓
Ambulance Assigned
  ↓
Live Tracking
  ↓
Patient Pickup
  ↓
Hospital Assigned
  ↓
Hospital Arrival
  ↓
Completed
```

## Driver Flow

```text
Login → Available → Dispatch Request
                 ↓
          Accept / Reject
                 ↓
       Navigate to Patient
                 ↓
              Arrived
                 ↓
          Patient Pickup
                 ↓
        Navigate to Hospital
                 ↓
          Hospital Arrival
                 ↓
          Complete Trip
```

## State Machine

```mermaid
stateDiagram-v2
    [*] --> REQUESTED
    REQUESTED --> SEARCHING_AMBULANCE
    SEARCHING_AMBULANCE --> AMBULANCE_ASSIGNED
    SEARCHING_AMBULANCE --> NO_AMBULANCE_AVAILABLE
    AMBULANCE_ASSIGNED --> DRIVER_ACCEPTED
    AMBULANCE_ASSIGNED --> DRIVER_REJECTED
    DRIVER_REJECTED --> SEARCHING_AMBULANCE
    DRIVER_ACCEPTED --> EN_ROUTE_TO_PATIENT
    EN_ROUTE_TO_PATIENT --> ARRIVED_AT_PATIENT
    ARRIVED_AT_PATIENT --> PATIENT_PICKED_UP
    PATIENT_PICKED_UP --> HOSPITAL_ASSIGNED
    HOSPITAL_ASSIGNED --> EN_ROUTE_TO_HOSPITAL
    HOSPITAL_ASSIGNED --> HOSPITAL_REJECTED
    HOSPITAL_REJECTED --> HOSPITAL_ASSIGNED
    EN_ROUTE_TO_HOSPITAL --> ARRIVED_AT_HOSPITAL
    ARRIVED_AT_HOSPITAL --> COMPLETED
```
