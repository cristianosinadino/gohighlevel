# System Spec: Instant SMS Confirmation

**Workflow naming:** `LEAD__SMS__INSTANT_CONFIRM__V1`, `APPT__SMS__INSTANT_CONFIRM__V1`

---

## Feature Purpose

Send an SMS within seconds of lead capture or appointment booking to confirm receipt, set expectations, and reduce no-shows. Instant confirmation increases perceived responsiveness and builds trust.

---

## Business Outcome

- **Response Time** — Sub-minute first touch
- **No-Show Rate** — Confirmation reduces no-shows
- **Trust** — "We got your request" reduces anxiety and repeat submissions
- **Compliance** — Clear opt-in confirmation trail

---

## KPI Impact

| KPI | Contribution |
|-----|--------------|
| Response Time | Primary driver — target < 2 min |
| No-Show Rate | Sets expectation; confirmation culture |
| Appointments Booked | Reduces abandonment (they know it worked) |

**Reference:** KPI-MAPPING.md

---

## Required GHL Components

- Workflows — Trigger on form submit, funnel step, calendar booking
- SMS — Outbound SMS action
- Custom values — For merge fields (name, appointment time, etc.)
- Trigger: Form submit, funnel step, calendar booked, opportunity created

---

## Automation Flow Breakdown

### Lead capture confirmation

```
[TRIGGER: Form submit / Funnel step complete]
    ↓
[GUARD: Phone present; opt-in valid]
    ↓
[SEND SMS: "Hi {{first_name}}, we got your request. We'll be in touch within [X]."]
    ↓
[ADD TAG: lead__confirm__sent]
[LOG: Internal note "Instant confirmation sent"]
    ↓
[END]
```

### Appointment booking confirmation

```
[TRIGGER: Calendar booked / Appointment created]
    ↓
[GUARD: Phone present; appt time in future]
    ↓
[SEND SMS: "Hi {{first_name}}, you're booked for {{appt_date}} at {{appt_time}}. Reply CONFIRM to confirm."]
    ↓
[ADD TAG: appt__confirm__sent]
[LOG: Internal note "Booking confirmation sent"]
    ↓
[END]
```

---

## State Transitions

| From | To | Trigger |
|------|-----|---------|
| — | `lead__confirm__sent` | Lead capture SMS sent |
| — | `appt__confirm__sent` | Booking confirmation sent |

**Reference:** STATE-MODEL.md — Lead, Appointment

---

## Tagging Model

| Tag | When | Example |
|-----|------|---------|
| `lead__confirm__sent` | Lead capture SMS sent | Lead flow |
| `appt__confirm__sent` | Booking SMS sent | Appointment flow |

---

## Failure Handling

- **No phone number** — Skip SMS; log "SMS skipped: no phone"; add tag `sms__skipped__nophone`
- **SMS send fails** — Add tag `sms__delivery__failed`; log note; optional retry (1x)
- **Opt-out** — GHL handles; workflow will not send to opted-out
- **Duplicate trigger** — Guard: if `lead__confirm__sent` or `appt__confirm__sent` exists, skip (optional)

---

## Loop Risk Analysis

- **None** — Sends once per trigger; tags prevent re-send if guard used
- **Multiple triggers** — Form + funnel both fire? Design: one confirmation per "event" (e.g., only funnel final step)

---

## Snapshot Packaging Notes

- Workflow(s) — Lead confirmation, Appointment confirmation
- SMS templates (customizable merge fields)
- **Customization layer:** Message copy, timing, [X] hours for response
- **Starter plan:** SMS works on Starter; verify usage limits

---

## Dependencies

- **Requires:** Smart Tagging (for routing); Funnel or Form or Calendar (trigger source)
- **Feeds:** SMS Reminder (confirmation is first touch in sequence)
