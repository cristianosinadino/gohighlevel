# System Spec: Estimate Booking Automation

**Workflow naming:** `QUOTE__ESTIMATE__BOOKING__V1`, `QUOTE__ESTIMATE__CREATE__V1`

---

## Feature Purpose

When a lead requests an estimate/quote, automate the flow: capture request, create quote/opportunity, send estimate, and connect to booking (appointment for quote delivery or service). Bridges quote request to calendar/pipeline.

---

## Business Outcome

- **Appointments Booked** — Quote meeting = appointment
- **Close Rate** — Structured quote flow increases conversion
- **Pipeline visibility** — Quote stage tracked
- **Efficiency** — Less manual quote handling

---

## KPI Impact

| KPI | Contribution |
|-----|--------------|
| Appointments Booked | Quote meeting booked |
| Close Rate | Quote → close path |
| Pipeline Value | Quote value in pipeline |

**Reference:** KPI-MAPPING.md

---

## Required GHL Components

- Forms / Funnels — Quote request form
- Workflows — Trigger on form submit, opportunity stage
- Pipeline — Quote stage(s)
- Calendar — Quote/estimate meeting
- Custom fields — `cv__quote_value`, `cv__quote_sent_date`
- Tags — `quote__status__requested`, `quote__status__sent`, `quote__status__accepted`

---

## Automation Flow Breakdown

```
[TRIGGER: Form "Quote request" / Funnel "Estimate" step]
    ↓
[ADD: quote__status__requested; lead__service__estimate]
[CREATE: Opportunity in "Quote Requested" or "Proposal" stage]
[SET: cv__quote_request_date = now]
    ↓
[ASSIGN: To rep for quote creation]
[LOG: Internal note "Quote requested"]
    ↓
--- Rep creates and sends quote ---
[TRIGGER: Tag quote__status__sent added / Manual / Stage change]
    ↓
[SEND: Quote email/SMS with booking link]
[ADD: quote__status__sent]
[SET: cv__quote_sent_date = now]
    ↓
[TRIGGER: Quote Follow-up workflow]
    ↓
[IF: Calendar booked for quote meeting]
    → Add quote__meeting__booked; appt__status__booked
    ↓
[END]
```

---

## State Transitions

| From | To | Trigger |
|------|-----|---------|
| — | `quote__status__requested` | Quote requested |
| `quote__status__requested` | `quote__status__sent` | Quote sent |
| `quote__status__sent` | `quote__status__accepted` | Accepted |
| — | `quote__meeting__booked` | Meeting booked |

**Reference:** STATE-MODEL.md — Quote State

---

## Tagging Model

| Tag | When | Example |
|-----|------|---------|
| `quote__status__requested` | Request received | |
| `quote__status__sent` | Quote sent | |
| `quote__status__accepted` | Accepted | |
| `quote__meeting__booked` | Meeting booked | |

---

## Failure Handling

- **Rep doesn't send quote** — Reminder workflow (see Quote Follow-up); or manual
- **Quote link fails** — 04-how-to; ensure link works
- **No calendar** — Automation can't book; assign to rep for manual schedule

---

## Loop Risk Analysis

- **Low** — Quote request is one-time; quote sent is one-time
- **Re-request** — New form submit = new quote request; no loop

---

## Snapshot Packaging Notes

- Form/funnel for quote request
- Workflow(s)
- **Customization layer:** Form fields, calendar link, quote template
- **Starter plan:** Supported

---

## Dependencies

- **Requires:** Smart Tagging; Funnel or Form; Pipeline; Calendar
- **Feeds:** Quote Follow-up; Pipeline Stage; Instant SMS (confirmation)
