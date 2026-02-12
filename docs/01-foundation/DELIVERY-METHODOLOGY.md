# Delivery Methodology

## Outcome-Driven Delivery

Delivery is not "done when built." Delivery is **done when the outcome is measured and validated**.

---

## Phase Model

### Phase 1: Define
- **KPI identification** — What number are we moving?
- **Baseline capture** — Current state (with evidence)
- **Target setting** — 30/60/90-day goals
- **Scope lock** — What we will and will not build

**Exit criteria:** Signed scope with defined success metric.

---

### Phase 2: Design
- **System mapping** — How does the outcome flow through the system?
- **Tag schema** — State management design
- **Pipeline model** — Stage definitions and transitions
- **Workflow specification** — Trigger, path, failure, tagging

**Exit criteria:** Design document approved; no implementation without it.

---

### Phase 3: Build
- **Foundation first** — Tags, custom fields, pipeline
- **Workflows atomic** — One workflow, one purpose
- **Test paths** — Success and failure for each automation
- **Snapshot capture** — Package as reusable asset when applicable

**Exit criteria:** All automations tested; failure paths verified.

---

### Phase 4: Deploy
- **Staged rollout** — Test sub-account → Production
- **Monitoring plan** — What we watch, how often
- **Handoff documentation** — Client-facing and internal

**Exit criteria:** Live in production; monitoring active.

---

### Phase 5: Validate
- **Measurement** — Compare to baseline
- **Attribution** — Prove our work caused the change
- **Iteration** — Document learnings; update templates

**Exit criteria:** Outcome validated or iteration planned.

---

## No-Build Checklist

Before building anything, confirm:

- [ ] Primary KPI is defined
- [ ] Baseline exists (or plan to capture)
- [ ] Trigger is explicit
- [ ] Failure scenario is handled
- [ ] Tagging logic is designed
- [ ] Scope is locked (no creep)

If any checkbox is unchecked, **pause and resolve**.

---

## Change Management

- **Config changes** — Document in internal notes or changelog
- **Workflow changes** — Version the workflow name; don't overwrite silently
- **Pipeline changes** — Consider impact on historical data and reporting
- **Snapshot updates** — When template improves, version and document

---

## Client Communication Cadence

| Stage | Communication |
|-------|----------------|
| Define | Scope doc, KPI definition |
| Design | System diagram, approval |
| Build | Milestone updates; no daily noise |
| Deploy | Go-live summary, training |
| Validate | Results report; next phase planning |
