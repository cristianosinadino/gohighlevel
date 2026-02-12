# System Spec: Pipeline Stage Automation

**Workflow naming:** `CLOSE__STAGE__[STAGE_NAME]__V1`

---

## Feature Purpose

Trigger automations when opportunities move between pipeline stages. Enables stage-specific actions: outreach on New Lead, proposal on Qualified, celebration on Won, etc. Keeps pipeline moving and ensures no stage is a black hole.

---

## Business Outcome

- **Close Rate** — Right action at right stage
- **Pipeline velocity** — Automated nudges; no stuck deals
- **Forecasting** — Accurate stage data from automation
- **Consistency** — Every stage transition has defined behavior

---

## KPI Impact

| KPI | Contribution |
|-----|--------------|
| Close Rate | Stage-appropriate follow-up |
| Pipeline Value | Accurate stage/status |
| Touch Count | Automated touches per stage |

**Reference:** KPI-MAPPING.md

---

## Required GHL Components

- Pipeline — Stages per PIPELINE-MODEL.md
- Workflows — Trigger on opportunity stage change
- Tags — `close__stage__[stage]`, `close__outcome__won`, `close__outcome__lost`
- Custom fields — Deal value, source, close date
- Internal notes — Log stage transitions

---

## Automation Flow Breakdown

```
[TRIGGER: Opportunity stage changed to X]
    ↓
[READ: Previous stage, new stage, contact, opportunity]
    ↓
[ADD TAG: close__stage__[new_stage] (e.g., close__stage__qualified)]
[REMOVE: close__stage__[old_stage]] (optional; or rely on "current" = latest)
    ↓
[CONDITION: New stage]
    ├→ New Lead → Assign to rep; trigger first outreach
    ├→ Contacted → Start follow-up sequence
    ├→ Qualified → Trigger proposal/demo workflow
    ├→ Proposal → Send proposal; set follow-up
    ├→ Won → Add close__outcome__won; trigger onboarding
    └→ Lost → Add close__outcome__lost; trigger survey/re-engage
    ↓
[LOG: Internal note "Stage: [old] → [new]"]
[UPDATE: Opportunity custom fields if needed]
    ↓
[END]
```

---

## State Transitions

| From | To | Trigger |
|------|-----|---------|
| Any | `close__stage__new` | New opportunity |
| Any | `close__stage__contacted` | First outreach |
| Any | `close__stage__qualified` | Qualified |
| Any | `close__stage__proposal` | Proposal sent |
| Any | `close__outcome__won` | Won |
| Any | `close__outcome__lost` | Lost |

**Reference:** STATE-MODEL.md — Opportunity State; PIPELINE-MODEL.md

---

## Tagging Model

| Tag | When | Example |
|-----|------|---------|
| `close__stage__[stage]` | Stage change | `close__stage__qualified` |
| `close__outcome__won` | Won | |
| `close__outcome__lost` | Lost | |

---

## Failure Handling

- **Stage change from external** — Ensure trigger fires (API, manual, workflow)
- **Cascading stage changes** — Avoid A→B→C→A; document trigger map
- **No opportunity** — Some leads have no opportunity yet; stage automation applies only when opp exists

---

## Loop Risk Analysis

- **Medium** — Stage automation can trigger other workflows that move stage
- **Rule:** No workflow may move opportunity to a stage that retriggers itself
- **Document:** Stage → Workflow → Stage map; avoid cycles
- **Example risk:** Stage "Proposal" triggers "Send proposal" → proposal link clicked → stage "Won" → triggers "Onboarding" → OK (no cycle)

---

## Snapshot Packaging Notes

- Workflow per stage (or one workflow with branching)
- Stage list from PIPELINE-MODEL
- **Customization layer:** Stage names, actions per stage
- **Starter plan:** Pipelines supported

---

## Dependencies

- **Requires:** Smart Tagging; Pipeline configured
- **Feeds:** Quote Follow-up (Proposal stage); Estimate Booking (Qualified); Review Request (Won)
