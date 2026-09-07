# 6. UI/UX Screen Specification

## Principles
- Emergency action is immediately visible.
- Minimum steps during an emergency.
- Map is the primary active-trip visualization.
- ETA and status are always visible.
- Driver UI minimizes interaction while driving.
- Dispatcher has clear override controls.
- Responsive and accessible.
- ML predictions are clearly marked as estimates.

## Patient Screens

### P01 Login
Phone/email, password, login, register, forgot password.

### P02 Home
Emergency button, current location, recent emergencies, profile.

### P03 Emergency Request
GPS location, map pin, severity, patient count, required capabilities, notes, confirm.

### P04 Searching
Request ID, current location, searching state, cancel.

### P05 Ambulance Assigned
Map, ambulance marker, driver, registration number, ambulance type, ETA, distance, hospital.

### P06 Live Tracking
Map, route, ambulance marker, ETA, current status, driver card, hospital card, timeline.

### P07 Completed
Trip summary, ambulance, driver, hospital, duration, history.

## Driver Screens

### D01 Dashboard
Availability toggle, current assignment, trip count, vehicle status, connection status.

### D02 Dispatch Request
Pickup location, distance, ETA, required capability, Accept/Reject.

### D03 Navigation
Route, patient location, ETA, status action.

### D04 Pickup
Confirm arrival, confirm pickup, navigate to hospital.

### D05 Hospital Navigation
Hospital route, ETA, arrival action.

### D06 Complete
Complete trip, summary, availability.

## Hospital Screens

### H01 Dashboard
Online status, emergency capacity, ICU/trauma readiness, incoming cases.

### H02 Incoming Case
Request ID, ETA, required capability, ambulance, accept/reject.

### H03 Capacity
Bed capacity, emergency department availability, ICU capacity, capabilities.

## Dispatcher Screens

### DS01 Command Dashboard

```text
+----------------------------------------------------------+
| Search | Alerts | Dispatcher | Settings                  |
+----------------------+-----------------------------------+
| Active Emergencies   |                                   |
| E-001 CRITICAL      |             LIVE MAP              |
| E-002 HIGH          |                                   |
| E-003 HIGH          |                                   |
+----------------------+-----------------------------------+
| Ambulances | Hospitals | Alerts                         |
+----------------------------------------------------------+
```

### DS02 Emergency Detail
Patient location, severity, ambulance, driver, candidates, hospital, timeline, dispatch score, manual override.

### DS03 Fleet
Live fleet map, status, trip, driver, last location, connection health.

## Admin
Dashboard, users, drivers, ambulances, hospitals, capabilities, audit logs, analytics, settings.

## Component Structure

```text
components/
├── common/
├── map/
├── emergency/
├── ambulance/
├── hospital/
├── dispatch/
├── tracking/
├── notifications/
└── dashboard/
```

## UX Safety
- Show ETA as an estimate, not a guarantee.
- Warn when location data is stale.
- Confirm manual reassignment.
- Preserve history after reassignment.
- Allow dispatcher override.
