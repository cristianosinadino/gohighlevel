# System Spec: Follow-Up Until Quote Accepted

**Workflow naming:** `QUOTE__FOLLOWUP__SEQUENCE__V1`

---

## Feature Purpose

After a quote/estimate is sent, run a structured follow-up sequence (SMS/email) until the contact accepts, declines, or goes cold. Prevents quotes from dying in the inbox.

---

## Business Outcome

- **Close Rate** — Follow-up recovers a portion of "ghosted" quotes
- **Pipeline accuracy** — Move to Won/Lost instead of stuck
- **Touch Count** — Systematic touches on quote stage

---

## KPI Impact

| KPI | Contribution |
|-----|--------------|
| Close Rate | Primary — follow-up converts |
| Pipeline Value | Accurate stage (accepted/declined) |

**Reference:** KPI-MAPPING.md

---

## Required GHL Components

- Workflows — Trigger on `quote__status__sent`
- SMS / Email — Follow-up messages
- Tags — `quote__followup__active`, `quote__status__accepted`, `quote__status__declined`
- Custom fields — `cv__quote_sent_date`, `cv__followup_touch_count`
- Pipeline — Stage updates on accept/decline

---

## Automation Flow Breakdown

```
[TRIGGER: quote__status__sent added]
    ↓
[GUARD: Not quote__status__accepted; not quote__status__declined]
    ↓
[ADD: quote__followup__active]
    ↓
[DAY 1: "Did you have a chance to review the estimate? Questions?"]
    → Add quote__followup__touch1
    ↓
[DAY 3: "Hi {{first_name}}, just following up. Ready to move forward?"]
    → Add quote__followup__touch2
    ↓
[DAY 7: "Last check-in — can we help with any questions?"]
    → Add quote__followup__touch3
    ↓
[DAY 14: Move to nurture or cold]
    → Remove quote__followup__active
    → Add lead__status__cold OR nurture__active
    → Update opportunity to Lost (or "Quote Expired")
    → Log "Quote follow-up ended"
    ↓
[SUCCESS PATH: quote__status__accepted added]
    → Remove quote__followup__active
    → Update opportunity to Won
    → Trigger onboarding / next step
    ↓
[DECLINE PATH: quote__status__declined added]
    → Remove quote__followup__active
    → Update opportunity to Lost
    → Optional: trigger lost reason survey
    ↓
[END]
```

---

## State Transitions

| From | To | Trigger |
|------|-----|---------|
| `quote__status__sent` | `quote__followup__active` | Follow-up start |
| `quote__followup__active` | `quote__status__accepted` | Accepted |
| `quote__followup__active` | `quote__status__declined` | Declined |
| `quote__followup__active` | `lead__status__cold` | No response |

**Reference:** STATE-MODEL.md — Quote State

---

## Tagging Model

| Tag | When | Example |
|-----|------|---------|
| `quote__followup__active` | In follow-up | |
| `quote__followup__touch1`, 2, 3 | Per touch | |
| `quote__status__accepted` | Accepted | |
| `quote__status__declined` | Declined | |

---

## Failure Handling

- **Already accepted** — Guard exits
- **SMS/email fails** — Log; continue sequence
- **Contact replies "not interested"** — Manual: add quote__status__declined; automation exits
- **Reply handling** — Keyword or manual tag for accept/decline

---

## Loop Risk Analysis

- **Low** — Time-bounded; success/decline paths exit
- **Re-send quote** — If rep sends new quote, remove quote__followup__active; new quote__status__sent restarts (acceptable)

---

## Snapshot Packaging Notes

- Workflow with delay steps
- SMS/email templates
- **Customization layer:** Message copy, delay days, cold vs nurture path
- **Starter plan:** Supported

---

## Dependencies

- **Requires:** Estimate Booking (quote__status__sent); Pipeline Stage
- **Feeds:** Pipeline (Won/Lost); Review Request (post-Won)
