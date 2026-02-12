# System Spec: Smart Tagging by Lead Source

**Workflow naming:** `LEAD__SMART_TAG__SOURCE__V1` (and variants)

---

## Feature Purpose

Automatically apply tags based on lead source (UTM, form, funnel, calendar, call, chat) so every contact is attributable and routable. Tags are the source of truth for reporting and automation.

---

## Business Outcome

- **Attribution** — Know where every lead came from
- **Routing** — Route by source (e.g., paid vs organic)
- **Reporting** — Revenue by source; conversion by source
- **Nurture targeting** — Different sequences by source

---

## KPI Impact

| KPI | Contribution |
|-----|--------------|
| Revenue by Source | Enables attribution; last-touch/first-touch |
| Conversion KPI | Segment funnels by source |
| Response Time | Route hot sources faster |

**Reference:** KPI-MAPPING.md

---

## Required GHL Components

- Forms / Funnels — Hidden fields for UTM
- Workflows — Trigger on form submit, funnel step, tag add
- Custom fields — `cv__utm_source`, `cv__utm_medium`, `cv__utm_campaign`, `cv__landing_page`
- Contact fields — Source dropdown or custom
- Trigger: Form submit, funnel step complete, contact created (API), calendar booked, call completed

---

## Automation Flow Breakdown

```
[TRIGGER: Form submit / Funnel step / Contact created / Calendar booked / Call tag]
    ↓
[READ: UTM params, form ID, funnel name, calendar type, call source]
    ↓
[CONDITION: Source type]
    ├→ UTM present → Add lead__source__utm_[value]; cv__utm_source, medium, campaign
    ├→ Form → Add lead__source__form; lead__form__[form_name]
    ├→ Funnel → Add lead__source__funnel; lead__funnel__[funnel_name]
    ├→ Calendar → Add lead__source__calendar; lead__calendar__[calendar_type]
    └→ Call → Add lead__source__call; voice__call__inbound
    ↓
[ADD: lead__status__new if new]
[LOG: Internal note "Lead captured via [source] at [time]"]
    ↓
[END]
```

---

## State Transitions

| From | To | Trigger |
|------|-----|---------|
| — | `lead__status__new` | New contact |
| — | `lead__source__[source]` | Capture event |
| — | `lead__source__utm_[value]` | UTM present |

**Reference:** STATE-MODEL.md — Lead State

---

## Tagging Model

| Tag | When | Example |
|-----|------|---------|
| `lead__source__[source]` | Always | `lead__source__webform`, `lead__source__funnel` |
| `lead__source__utm_[value]` | UTM present | `lead__source__utm_google` |
| `lead__form__[name]` | Form submit | `lead__form__service_inquiry` |
| `lead__funnel__[name]` | Funnel step | `lead__funnel__medspa_consult` |
| `lead__status__new` | New lead | Always for uncontacted |

---

## Failure Handling

- **No UTM / source data** — Default to `lead__source__unknown`; log note
- **Form submit fails** — Retry; if persistent, tag `lead__capture__failed`; alert
- **Duplicate trigger** — Guard: if `lead__source__*` already exists, skip or update per attribution rule (first-touch = don't overwrite)

---

## Loop Risk Analysis

- **Low** — Tagging does not trigger itself; no workflow triggers on tag add for this system
- **Guard** — Optional: "If contact has no lead__source__* tag" to avoid re-processing imports

---

## Snapshot Packaging Notes

- Custom field definitions (UTM fields) must be in snapshot
- Workflow(s) with trigger conditions
- Form/funnel hidden field schema documented
- **Customization layer:** Map `[form_name]`, `[funnel_name]` to client values

---

## Dependencies

- **None** (System 1 — foundation for all others)
- **Consumed by:** Funnel, Instant SMS, Calendar Routing, Pre-Qualification, Pipeline Stage, Call Tracking
