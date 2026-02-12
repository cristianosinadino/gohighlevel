# KPI Mapping

## Purpose

Every implementation must map to at least one measurable business KPI. This document defines the standard KPI taxonomy and how technical implementations trace to outcomes.

---

## Primary KPIs (What We Move)

| KPI | Definition | Measurement | Typical Systems |
|-----|------------|-------------|-----------------|
| **Appointments Booked** | Qualified leads who scheduled | Count / period | Lead capture, calendar, reminders |
| **No-Show Rate** | Missed appointments / total booked | % | Reminder sequences, confirmation flows |
| **Response Time** | Time from lead to first contact | Minutes/hours | Inbound routing, instant response |
| **Touch Count** | Number of follow-up touches per lead | Average | Nurture sequences, drip campaigns |
| **Close Rate** | Won opportunities / total opportunities | % | Pipeline, qualification, nurture |
| **Pipeline Value** | Total value in pipeline by stage | $ | Pipeline model, forecasting |
| **Revenue by Source** | Closed revenue attributed to lead source | $ by source | UTM tracking, custom fields |

---

## KPI → System Mapping

### Appointments Booked
- **Lead capture** — Forms, funnels, chat
- **Calendar** — Booking pages, availability
- **Reminders** — Pre-appointment sequences
- **Follow-up** — Re-engagement of no-shows

### No-Show Rate
- **Reminder workflows** — 24h, 2h, same-day
- **Confirmation flows** — Reply required
- **Reschedule paths** — Easy reschedule, not cancel

### Response Time
- **Instant response** — SMS/email within minutes
- **Inbound routing** — Leads to right rep
- **AI voice** — After-hours capture

### Touch Count
- **Nurture workflows** — Drip sequences
- **Re-engagement** — Cold lead reactivation
- **Task assignment** — Manual touch tracking

### Close Rate
- **Qualification** — Lead scoring, BANT
- **Pipeline stages** — Clear progression
- **Nurture** — Stay-in-touch until ready
- **Follow-up** — Post-demo, post-quote

### Revenue by Source
- **UTM capture** — Source, medium, campaign
- **Custom fields** — cv__source_utm, cv__campaign
- **Pipeline reporting** — Won value by source

---

## Implementation Traceability

When building any workflow, document:

```
Workflow: [NAME]
Primary KPI: [Which KPI]
Contribution: [How it moves the number]
Measurement: [Where we see the result]
Baseline: [Current state]
Target: [Expected improvement]
```

---

## Vanity Metrics (Use with Caution)

These are not primary KPIs. They may be monitored but do not drive build decisions:

- Total contacts in CRM
- Workflow run count
- Email open rate (without conversion)
- Form submissions (without qualification)

---

## Attribution Rules

1. **First-touch** — Credit to first source (good for top-of-funnel)
2. **Last-touch** — Credit to conversion source (good for bottom)
3. **Multi-touch** — Document if using (complex; use sparingly)

**Standard:** Last-touch for revenue; first-touch for lead source reporting. Document in KPI-MAPPING for each client if different.
