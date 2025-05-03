# KwestKarz Alert System Specification

This spec defines the polling-based alert system that powers the KwestKarz mobile app and dashboard. Alerts notify users of time-sensitive events such as upcoming tasks, shift reminders, vehicle status changes, or overdue actions.

---

## 🎯 Goals
- Eliminate need for SMS by using app-based polling
- Deliver actionable alerts to helpers, managers, inspectors
- Support smart client-side notifications and filtering
- Enable real-time awareness without external dependencies

---

## 🔁 Polling Endpoint: `GET /api/alerts`

### Request
- Authenticated with JWT
- Poll every 2–5 minutes

### Response Format
```json
[
  {
    "id": "guid",
    "timestamp": "2025-05-02T10:30:00Z",
    "type": "TaskDueSoon",
    "message": "Oil change for Tesla Model 3 is due in 30 minutes",
    "severity": "warning",
    "relatedId": "vehicle-task-guid",
    "category": "Task"
  },
  {
    "id": "guid",
    "timestamp": "2025-05-02T10:15:00Z",
    "type": "BreakTooLong",
    "message": "Helper 'Tom' has been on break for 90 minutes",
    "severity": "info",
    "relatedId": "user-id",
    "category": "Time"
  }
]
```

---

## 🧠 Alert Types (Examples)

| Type             | Description                                      | Severity |
|------------------|--------------------------------------------------|----------|
| `TaskDueSoon`    | A task is due within the next hour               | warning  |
| `TaskOverdue`    | Task is past its due time                        | danger   |
| `ShiftStartSoon` | User's scheduled shift begins soon               | info     |
| `CheckinMissing` | No check-in from user today                      | danger   |
| `BreakTooLong`   | User has been on break longer than allowed       | info     |
| `VehicleStale`   | Vehicle status hasn't changed in X days          | warning  |
| `InspectionDue`  | A vehicle is due for inspection soon             | info     |

---

## 📱 Mobile App Behavior
- Poll `/api/alerts` in the background
- Display active alerts
- Deduplicate based on `id`
- Use local notifications if:
  - App is backgrounded
  - Alert is high severity (e.g., danger)

---

## 🔐 Access Control
- Users only receive alerts for vehicles or tasks they are assigned to or responsible for
- Admins/managers may receive fleet-wide alerts

---

## 🔧 Backend Implementation Notes
- Alerts can be:
  - Precomputed and cached for polling (e.g., stored in DB)
  - Generated dynamically per request (less storage, more CPU)
- Severity determines client-side visibility and notification style
- Optional alert expiration (e.g., dismiss after 1 hour)
