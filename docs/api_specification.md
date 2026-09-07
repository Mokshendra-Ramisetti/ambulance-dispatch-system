# 5. API Specification

## Standards
- Base path: `/api/v1`
- JSON
- HTTPS in production
- JWT Bearer authentication
- UUID identifiers
- UTC ISO-8601 timestamps

## Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Register |
| POST | `/auth/login` | Login |
| POST | `/auth/refresh` | Refresh token |
| POST | `/auth/logout` | Logout |
| GET | `/auth/me` | Current user |

## Emergency

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/emergencies` | Create emergency |
| GET | `/emergencies/{id}` | Get emergency |
| PATCH | `/emergencies/{id}/cancel` | Cancel |
| GET | `/emergencies/{id}/timeline` | Timeline |
| GET | `/emergencies/my` | User history |

### Create Emergency

```json
{
  "latitude": 16.7107,
  "longitude": 81.0952,
  "severity": "HIGH",
  "patientCount": 1,
  "requiredCapabilities": ["BLS"],
  "notes": "Accident case"
}
```

## Ambulance

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/ambulances` | List |
| GET | `/ambulances/{id}` | Details |
| GET | `/ambulances/available` | Available fleet |
| PATCH | `/ambulances/{id}/status` | Update status |
| GET | `/ambulances/{id}/location` | Latest location |

## Driver

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/driver/profile` | Profile |
| PATCH | `/driver/availability` | Availability |
| GET | `/driver/assignments` | Assignments |
| POST | `/driver/assignments/{id}/accept` | Accept |
| POST | `/driver/assignments/{id}/reject` | Reject |
| POST | `/driver/location` | Location |
| POST | `/driver/trips/{id}/arrive-patient` | Arrive |
| POST | `/driver/trips/{id}/pickup` | Pickup |
| POST | `/driver/trips/{id}/arrive-hospital` | Hospital arrival |
| POST | `/driver/trips/{id}/complete` | Complete |

## Hospital

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/hospitals` | Search |
| GET | `/hospitals/{id}` | Details |
| PATCH | `/hospitals/{id}/availability` | Capacity |
| PATCH | `/hospitals/{id}/capabilities` | Capabilities |
| GET | `/hospitals/incoming` | Incoming cases |
| POST | `/hospitals/incoming/{id}/accept` | Accept |
| POST | `/hospitals/incoming/{id}/reject` | Reject |

## Dispatch

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/dispatch/{emergencyId}/run` | Run dispatch |
| GET | `/dispatch/{emergencyId}/candidates` | Candidates |
| POST | `/dispatch/{emergencyId}/assign` | Manual assignment |
| POST | `/dispatch/{emergencyId}/reassign` | Reassignment |

## Tracking

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/tracking/emergencies/{id}` | Current tracking |
| GET | `/tracking/emergencies/{id}/history` | Location history |
| POST | `/tracking/location` | Location update |

### WebSocket

```text
/ws
/topic/emergencies/{emergencyId}
/topic/ambulances/{ambulanceId}
/topic/dispatch
/topic/notifications/{userId}
```

## Notifications

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/notifications` | List |
| PATCH | `/notifications/{id}/read` | Mark read |

## Admin

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/admin/users` | Users |
| GET | `/admin/drivers` | Drivers |
| GET | `/admin/ambulances` | Ambulances |
| GET | `/admin/hospitals` | Hospitals |
| GET | `/admin/audit-logs` | Audit |
| GET | `/admin/analytics` | Analytics |

## Error Format

```json
{
  "timestamp": "2026-09-07T10:35:00Z",
  "status": 400,
  "code": "INVALID_REQUEST",
  "message": "Latitude is required",
  "path": "/api/v1/emergencies"
}
```

## Common Status Codes
`200`, `201`, `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`, `503`.
