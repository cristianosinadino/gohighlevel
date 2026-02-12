# System Spec: No-Show Recovery Automation

**Workflow naming:** `APPT__NOSHOW__RECOVERY__V1`

---

## Feature Purpose

When a contact misses an appointment, automatically trigger a recovery sequence: outreach (SMS/email), offer to reschedule, and re-engage. Prevents lost revenue and reactivates the lead.

---

## Business Outcome

- **No-Show Rate** — Recover a portion of no-shows as future appointments
- **Appointments Booked** — Reschedule = new booking
- **Revenue** — Recovered appointments = recovered revenue
- **Client experience** — "We noticed you missed — here's how to rebook"

---

## KPI Impact

| KPI | Contribution |
|-----|--------------|
| No-Show Rate | Mitigates impact; recovery % tracked |
| Appointments Booked | Reschedule conversions |
| Touch Count | Adds touches for no-show segment |

**Reference:** KPI-MAPPING.md

---

## Required GHL Components

- Workflows — Trigger on no-show detection (manual tag, calendar integration, or time-based)
- SMS / Email — Recovery outreach
- Calendar — Reschedule link
- Tags — `appt__status__noshow`, `appt__recovery__sent`, `appt__status__rescheduled`
- Custom fields — `cv__noshow_date`, `cv__recovery_touch_count`

---

## Automation Flow Breakdown

```
[TRIGGER: Tag "appt__status__noshow" added / OR: X hours after missed appt time]
    ↓
[GUARD: Not already in recovery; not already rescheduled]
    ↓
[ADD: appt__recovery__active]
[SET: cv__noshow_date = today (if not set)]
    ↓
[DAY 0: Send SMS "We missed you today. Ready to reschedule? [LINK]"]
[ADD: appt__recovery__touch1]
[LOG: Internal note]
    ↓
[DAY 2: If no appt__status__rescheduled]
    → Send SMS/email "Still interested? Here's a quick link: [LINK]"
    → Add appt__recovery__touch2
    ↓
[DAY 5: If no reschedule]
    → Add nurture__active OR lead__status__cold (per strategy)
    → Remove appt__recovery__active
    → Log "No-show recovery ended; moved to nurture/cold"
    ↓
[SUCCESS: Calendar booked]
    → Add appt__status__rescheduled; remove appt__recovery__*
    → Log "No-show recovered; rescheduled"
    ↓
[END]
```

---

## State Transitions

| From | To | Trigger |
|------|-----|---------|
| `appt__status__noshow` | `appt__recovery__active` | Recovery triggered |
| `appt__recovery__active` | `appt__status__rescheduled` | Rescheduled |
| `appt__recovery__active` | `nurture__active` or `lead__status__cold` | No response |

**Reference:** STATE-MODEL.md — Appointment State

---

## Tagging Model

| Tag | When | Example |
|-----|------|---------|
| `appt__status__noshow` | No-show detected | Trigger |
| `appt__recovery__active` | In recovery sequence | |
| `appt__recovery__touch1`, touch2 | Per touch | |
| `appt__status__rescheduled` | Rescheduled | Success |

---

## Failure Handling

- **No-show detection** — Manual: rep adds tag; Automated: calendar/webhook if available
- **SMS fails** — Add `sms__delivery__failed`; log; continue sequence
- **No phone** — Use email if available; else log "Recovery skipped: no contact method"
- **Already rescheduled** — Guard: if `appt__status__rescheduled`, skip/exit

---

## Loop Risk Analysis

- **Low** — No-show is terminal event; recovery is time-bounded
- **Guard** — `appt__recovery__active` prevents duplicate recovery triggers
- **Reschedule creates new appointment** — New appt gets its own reminder flow; no loop with this workflow

---

## Snapshot Packaging Notes

- Workflow with delay steps (Day 0, 2, 5)
- SMS/email templates
- **Customization layer:** Message copy, delay days, calendar link, cold vs nurture path
- **Starter plan:** Supported

---

## Dependencies

- **Requires:** Calendar (reschedule link); SMS Reminder (no-show detection may tie to reminder logic)
- **Feeds:** Calendar (reschedule); Pipeline (if reschedule = opportunity update)
