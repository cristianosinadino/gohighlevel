# System Spec: Funnel for Specific Service

**Workflow naming:** `LEAD__FUNNEL__[SERVICE_NAME]__V1`

---

## Feature Purpose

Capture leads from a service-specific funnel (e.g., Med Spa consultation, contractor estimate). Funnel collects qualification data and routes to the right next step (calendar, sales, nurture).

---

## Business Outcome

- **Higher conversion** — Qualified leads; fewer tire-kickers
- **Better routing** — Service-specific → right calendar/rep
- **Attribution** — Know which funnel/service drove the lead
- **Pre-qualification** — Data for personalization and prioritization

---

## KPI Impact

| KPI | Contribution |
|-----|--------------|
| Appointments Booked | Qualified funnel → calendar |
| Conversion KPI | Funnel step completion rate |
| Response Time | Route to immediate follow-up |
| Close Rate | Pre-qualified leads convert higher |

**Reference:** KPI-MAPPING.md

---

## Required GHL Components

- Funnel builder — Multi-step funnel
- Forms — Per step; hidden UTM fields
- Workflows — Trigger on funnel step complete
- Custom fields — Service type, qualification answers
- Calendar — Linked from thank-you / CTA
- Tags — `lead__funnel__[name]`, `lead__service__[service]`

---

## Automation Flow Breakdown

```
[TRIGGER: Funnel step completed (e.g., step 2 or final)]
    ↓
[READ: Funnel name, step, form fields, UTM]
    ↓
[ADD: lead__source__funnel; lead__funnel__[funnel_name]; lead__service__[service]]
[ADD: lead__status__new]
[SET: cv__service_type, cv__qualification_* from form]
    ↓
[CONDITION: Qualification / service]
    ├→ Ready for appointment → Add lead__qualified; route to calendar workflow
    ├→ Needs nurture → Add nurture__active; trigger pre-qual sequence
    └→ Manual → Assign; log note
    ↓
[LOG: Internal note "Funnel [name] step [N] completed"]
[CREATE/UPDATE: Opportunity if qualified]
    ↓
[END]
```

---

## State Transitions

| From | To | Trigger |
|------|-----|---------|
| — | `lead__status__new` | Funnel submit |
| — | `lead__source__funnel` | Funnel submit |
| — | `lead__qualified` | Qualification pass |
| — | `nurture__active` | Needs nurture |

**Reference:** STATE-MODEL.md — Lead State

---

## Tagging Model

| Tag | When | Example |
|-----|------|---------|
| `lead__source__funnel` | Funnel submit | Always |
| `lead__funnel__[name]` | Funnel submit | `lead__funnel__medspa_consult` |
| `lead__service__[service]` | Form data | `lead__service__botox` |
| `lead__status__new` | New | Uncontacted |
| `lead__qualified` | Qual pass | Ready for calendar/sales |
| `nurture__active` | Needs nurture | Not ready |

---

## Failure Handling

- **Funnel step not completed** — No trigger; rely on step completion
- **Form validation fail** — GHL native; no automation trigger
- **Routing condition no match** — Default path: assign to rep; log "Unrouted funnel lead"
- **Calendar link broken** — 04-how-to covers setup; automation assumes calendar exists

---

## Loop Risk Analysis

- **Low** — Funnel submit is one-time per contact per completion
- **Guard** — Funnel workflows typically trigger on step complete (idempotent per step)
- **Duplicate submissions** — Same contact, same funnel: consider dedupe (e.g., cv__funnel_completed_date)

---

## Snapshot Packaging Notes

- Funnel template (steps, fields)
- Workflow(s) with service-specific branching
- Custom field definitions
- **Customization layer:** Funnel name, service options, routing rules per client

---

## Dependencies

- **Requires:** Smart Tagging (lead source tags)
- **Feeds:** Instant SMS Confirmation, Calendar Routing, Pre-Qualification SMS, Pipeline Stage
