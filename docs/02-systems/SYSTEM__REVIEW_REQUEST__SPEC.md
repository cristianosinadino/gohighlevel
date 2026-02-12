# System Spec: Review Request Workflow

**Workflow naming:** `REVIEW__REQUEST__POSTSERVICE__V1`

---

## Feature Purpose

After a customer completes a service (appointment attended, deal won), automatically request a review (Google, Facebook, etc.) via SMS/email. Increases review volume and social proof.

---

## Business Outcome

- **Social proof** — More reviews = better conversion
- **Client retention** — Post-service touch reinforces relationship
- **SEO / visibility** — Reviews impact local search

---

## KPI Impact

| KPI | Contribution |
|-----|--------------|
| (Indirect) Close Rate | Reviews improve conversion for new leads |
| Client satisfaction | Review request = post-service engagement |

**Reference:** KPI-MAPPING.md — Review metrics may be custom

---

## Required GHL Components

- Workflows — Trigger on `appt__status__attended` or `close__outcome__won`
- SMS / Email — Review request with link
- Tags — `review__eligible`, `review__status__requested`, `review__status__submitted`
- Custom fields — `cv__last_service_date`, `cv__review_request_date`
- Calendar / Pipeline — Source of "service complete" event

---

## Automation Flow Breakdown

```
[TRIGGER: appt__status__attended added / close__outcome__won / X days after service]
    ↓
[GUARD: Not review__status__requested in last 90 days; not review__status__submitted]
    ↓
[ADD: review__eligible]
    ↓
[DELAY: 24–48h after service (optional)]
    ↓
[SEND SMS/EMAIL: "Hi {{first_name}}, hope you had a great experience! Would you share a quick review? [LINK]"]
    ↓
[ADD: review__status__requested]
[SET: cv__review_request_date = now]
[REMOVE: review__eligible]
[LOG: Internal note "Review request sent"]
    ↓
[SUCCESS: Manual tag review__status__submitted when review received]
    → Optional: Thank-you message
    ↓
[END]
```

---

## State Transitions

| From | To | Trigger |
|------|-----|---------|
| — | `review__eligible` | Service complete |
| `review__eligible` | `review__status__requested` | Request sent |
| `review__status__requested` | `review__status__submitted` | Review left (manual) |

**Reference:** STATE-MODEL.md — Customer, Review State

---

## Tagging Model

| Tag | When | Example |
|-----|------|---------|
| `review__eligible` | Service complete | |
| `review__status__requested` | Request sent | |
| `review__status__submitted` | Review left | |

---

## Failure Handling

- **No service completion tag** — Rely on manual tag or pipeline stage
- **SMS/email fails** — Log; optional retry
- **Already requested** — Guard: 90-day window prevents spam
- **Link broken** — 04-how-to; ensure review link is correct

---

## Loop Risk Analysis

- **Low** — One request per service/completion
- **Guard** — review__status__requested prevents duplicate
- **Multiple services** — Same customer, multiple services: 90-day guard limits frequency

---

## Snapshot Packaging Notes

- Workflow with delay
- SMS/email template with review link
- **Customization layer:** Message copy, delay, review link, 90-day window
- **Starter plan:** Supported

---

## Dependencies

- **Requires:** Appointment (attended) or Pipeline (Won) — source of "service complete"
- **Feeds:** None (terminal touch)
