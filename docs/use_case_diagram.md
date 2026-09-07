# 3. Use Case Diagram

## Actors
- Patient / Requester
- Driver
- Hospital
- Dispatcher
- Admin
- Notification Service
- Map / Routing Service
- ML Service

## Main Use Cases

### Patient
- Register/Login
- Create Emergency Request
- Share GPS Location
- Track Ambulance
- View Driver/Ambulance
- View ETA
- View Assigned Hospital
- Receive Notifications
- Cancel Request
- View History

### Driver
- Login
- Set Availability
- Receive Dispatch
- Accept/Reject Assignment
- Share Live Location
- Navigate to Patient
- Confirm Arrival
- Confirm Pickup
- Navigate to Hospital
- Complete Trip

### Hospital
- Login
- Manage Profile
- Manage Capabilities
- Update Capacity
- Receive Incoming Case
- Accept/Reject Case
- Confirm Patient Arrival

### Dispatcher
- View Active Emergencies
- View Live Map
- Run/Override Dispatch
- Assign/Reassign Ambulance
- Assign Hospital
- Handle Exceptions
- Monitor Cases

### Admin
- Manage Users, Drivers, Ambulances and Hospitals
- Manage Capabilities
- View Audit Logs
- View Analytics
- Configure System

## Mermaid Diagram

```mermaid
flowchart LR
    P[Patient] --> E1((Create Emergency))
    P --> E2((Track Ambulance))
    P --> E3((View ETA/Hospital))

    D[Driver] --> E4((Accept/Reject Dispatch))
    D --> E5((Share Location))
    D --> E6((Manage Trip))

    H[Hospital] --> E7((Manage Capacity))
    H --> E8((Accept/Reject Case))

    DS[Dispatcher] --> E9((Monitor Emergencies))
    DS --> E10((Manual Dispatch/Reassign))

    A[Admin] --> E11((Manage System))

    E1 --> SYS[Ambulance Dispatch System]
    E4 --> SYS
    E7 --> SYS
    E9 --> SYS
    E11 --> SYS

    SYS --> MAP[Map/Routing Service]
    SYS --> N[Notification Service]
    SYS --> ML[ML Service]
```
