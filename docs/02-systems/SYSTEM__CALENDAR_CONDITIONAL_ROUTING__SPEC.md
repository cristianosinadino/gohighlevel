# System Spec: Calendar with Conditional Routing

**Workflow naming:** `APPT__CALENDAR__ROUTE__V1`

---

## Feature Purpose

Route calendar bookings to different calendars or appointment types based on lead source, service, location, or other criteria. Ensures the right resource (calendar) handles the right booking.

---

## Business Outcome

- **Efficiency** — Right calendar for right service (e.g., consultation vs follow-up)
- **Capacity** — Distribute by location, provider
- **Attribution** — Calendar type tagged for reporting
- **Conversion** — Reduce booking friction with clear options

---

## KPI Impact

| KPI | Contribution |
|-----|--------------|
| Appointments Booked | Right calendar = higher completion |
| Response Time | Route to available slots |
| Revenue by Source | Calendar type by source for attribution |

**Reference:** KPI-MAPPING.md

---

## Required GHL Components

- Calendars — Multiple calendars (by service, location, provider)
- Funnel/Form — Calendar selection or routing logic
- Workflows — Trigger on calendar booked; apply routing tags
- Custom fields — `cv__calendar_type`, `cv__service_requested`
- Calendar links — Per service/funnel; or dynamic routing

---

## Automation Flow Breakdown

### Option A: Pre-routing (funnel selects calendar)

```
[USER: Selects service on funnel → lands on specific calendar link]
[TRIGGER: Calendar booked]
    ↓
[READ: Calendar ID/name from booking]
[ADD: appt__status__booked; appt__calendar__[calendar_name]; lead__source__calendar]
[SET: cv__calendar_type = calendar name]
[LOG: Internal note "Booked [calendar] at [time]"]
    ↓
[TRIGGER: Instant SMS Confirmation]
    ↓
[END]
```

### Option B: Post-routing (single calendar; route by tag)

```
[TRIGGER: Calendar booked]
    ↓
[READ: lead__service__*, lead__source__*, form data]
    ↓
[CONDITION: Service / source]
    ├→ Service A → Add appt__calendar__service_a; assign to Calendar A owner
    ├→ Service B → Add appt__calendar__service_b; assign to Calendar B owner
    └→ Default → Add appt__calendar__default
    ↓
[ADD: appt__status__booked]
[LOG: Internal note]
    ↓
[END]
```

---

## State Transitions

| From | To | Trigger |
|------|-----|---------|
| — | `appt__status__booked` | Calendar booked |
| — | `appt__calendar__[name]` | Routing applied |
| — | `lead__source__calendar` | Captured via calendar |

**Reference:** STATE-MODEL.md — Appointment State

---

## Tagging Model

| Tag | When | Example |
|-----|------|---------|
| `appt__status__booked` | Booking confirmed | Always |
| `appt__calendar__[name]` | Routing | `appt__calendar__consultation` |
| `lead__source__calendar` | Captured via calendar | Always for calendar leads |

---

## Failure Handling

- **Calendar not configured** — 04-how-to; automation assumes calendar exists
- **No routing match** — Default path; tag `appt__calendar__default`; assign to general queue
- **Booking cancelled before workflow** — Workflow may still run; add condition: appointment in future

---

## Loop Risk Analysis

- **Low** — Calendar booked is one-time per booking
- **Recurring appointments** — Each booking is separate trigger; no loop

---

## Snapshot Packaging Notes

- Calendar configuration (availability, buffer, etc.) — 04-how-to
- Workflow(s) for post-booking routing
- **Customization layer:** Calendar names, routing rules, service mapping
- **Starter plan:** Calendars available on Starter

---

## Dependencies

- **Requires:** Smart Tagging; Funnel or Form (if pre-routing)
- **Feeds:** Instant SMS Confirmation, SMS Reminder, No-Show Recovery, Pipeline Stage
