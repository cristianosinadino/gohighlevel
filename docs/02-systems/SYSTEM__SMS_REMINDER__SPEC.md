# System Spec: SMS Reminder Automation

**Workflow naming:** `APPT__REMIND__24H__V1`, `APPT__REMIND__2H__V1`, `APPT__REMIND__SAMEDAY__V1`

---

## Feature Purpose

Send pre-appointment SMS reminders (e.g., 24h, 2h, same-day) to reduce no-shows. Optionally require reply to confirm. Escalate or flag if no confirmation.

---

## Business Outcome

- **No-Show Rate** — Primary driver; reminders reduce no-shows 20–40%
- **Reschedule path** — "Reply R to reschedule" captures intent
- **Confirmation culture** — Reply = higher show rate

---

## KPI Impact

| KPI | Contribution |
|-----|--------------|
| No-Show Rate | Primary — target reduction |
| Appointments Booked | Reschedule path preserves future bookings |

**Reference:** KPI-MAPPING.md

---

## Required GHL Components

- Workflows — Date-based trigger (X hours before appointment)
- Appointment/Calendar — Source of appointment date/time
- SMS — Outbound
- Custom fields — `cv__last_appt_date` or use calendar sync
- Tags — `appt__reminder__24h`, `appt__reminder__2h`, `appt__reminder__sent`, `appt__status__confirmed`

---

## Automation Flow Breakdown

```
[TRIGGER: X hours before appointment (scheduled workflow / calendar sync)]
    ↓
[GUARD: Appointment exists; in future; not cancelled; no appt__reminder__[interval] yet]
    ↓
[SEND SMS: "Reminder: You have an appointment {{appt_time}}. Reply CONFIRM to confirm or R to reschedule."]
    ↓
[ADD TAG: appt__reminder__24h (or 2h, sameday)]
[LOG: Internal note "Reminder sent"]
    ↓
[OPTIONAL: Wait for reply]
    ├→ CONFIRM → Add appt__status__confirmed
    └→ R / RESCHEDULE → Add appt__reschedule__requested; trigger reschedule workflow
    ↓
[END]
```

---

## State Transitions

| From | To | Trigger |
|------|-----|---------|
| `appt__status__booked` | `appt__reminder__sent` | Reminder sent |
| `appt__status__booked` | `appt__status__confirmed` | Reply CONFIRM |
| `appt__status__booked` | `appt__reschedule__requested` | Reply R |
| — | `appt__status__noshow` | No show (separate workflow) |

**Reference:** STATE-MODEL.md — Appointment State

---

## Tagging Model

| Tag | When | Example |
|-----|------|---------|
| `appt__reminder__24h` | 24h reminder sent | |
| `appt__reminder__2h` | 2h reminder sent | |
| `appt__reminder__sameday` | Same-day reminder | |
| `appt__status__confirmed` | Reply confirmed | |
| `appt__reschedule__requested` | Reply R | |

---

## Failure Handling

- **No appointment date** — Guard fails; no trigger
- **Appointment cancelled** — Guard: exclude cancelled
- **SMS fails** — Add `sms__delivery__failed`; log; optional retry
- **No phone** — Skip; log; tag `sms__skipped__nophone`
- **Duplicate reminder** — Guard: if `appt__reminder__24h` exists, skip

---

## Loop Risk Analysis

- **Low** — Date-based; one reminder per interval per appointment
- **Guard** — Tag per interval prevents re-send
- **Reschedule loop** — Reschedule workflow should remove reminder tags for old appt; new appt gets new reminders

---

## Snapshot Packaging Notes

- Workflow(s) per interval (24h, 2h, same-day)
- SMS templates
- **Customization layer:** Message copy, intervals, keyword (CONFIRM, R)
- **Starter plan:** Date-based workflows supported; verify appointment sync

---

## Dependencies

- **Requires:** Calendar (appointment source); Instant SMS Confirmation (optional; first touch)
- **Feeds:** No-Show Recovery (if no confirm → no-show path)
