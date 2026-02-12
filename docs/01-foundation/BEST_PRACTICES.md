# Best Practices

## Workflow Atomic Design

**One workflow, one job.** A workflow should do exactly one thing and do it well.

- **Trigger** — Single, explicit (form submit, tag added, status change)
- **Path** — Linear where possible; branch only when logic demands
- **Exit** — Clear end state (tag added, status updated, note logged)
- **Length** — Prefer short workflows (5–15 steps) over monolithic sequences

**Anti-pattern:** A 50-step "do everything" workflow. Split it.

---

## Tag-Driven State Management

Tags are the primary mechanism for state and routing.

- **Add tags** to indicate state (e.g., `nurture__stage__touch3`)
- **Remove tags** when state changes (e.g., when lead converts, remove nurture tags)
- **Use tag conditions** for branching (if has X, do Y)
- **Avoid tag sprawl** — Use schema; don't create one-off tags per client without pattern

**Rules:**
- Every automation must add at least one smart tag
- Tags should be removable (workflow can strip them when appropriate)
- Tag names follow NAMING-CONVENTIONS.md

---

## Pipeline Stage Philosophy

- **Stages = commitment levels** — Not arbitrary buckets
- **Transitions are events** — Trigger workflows on stage change
- **Won/Lost are terminal** — Don't move deals back without explicit process
- **Limit stages** — 5–7 for sales; more creates noise

**Standard stages (adapt per niche):**
1. New Lead
2. Contacted
3. Qualified
4. Proposal/Demo
5. Negotiation
6. Won / Lost

---

## Avoiding Automation Loops

Loops occur when:
- Workflow A adds tag → triggers Workflow B → Workflow B adds tag → triggers Workflow A
- Status change triggers workflow → workflow changes status → triggers again

**Prevention:**
1. **Unique triggers** — Don't trigger on tags you add in same workflow
2. **Delay before re-trigger** — If needed, use wait/delay to break cycles
3. **Guard conditions** — Check custom value or tag before acting (e.g., "if cv__processed = false")
4. **Document triggers** — Map all workflow-to-workflow triggers in design

---

## Using Custom Values Correctly

- **Custom values** = workflow-scoped variables. They do NOT persist to contact record by default.
- **Contact custom fields** = persist to CRM. Use for reporting, segmentation, display.
- **Opportunity custom fields** = deal-level data. Use for pipeline, forecasting.

**When to use:**
- **CV for logic** — Temporary workflow state, counts, flags
- **Custom fields for persistence** — Data needed for reporting, other workflows, or display

**Naming:** `cv__` prefix for custom values in documentation.

---

## Client-Safe Configuration

- **No hardcoded client names** in shared templates
- **Use placeholders** — {{company_name}}, {{primary_contact}}
- **Branding in config layer** — Colors, logos, copy in easily editable locations
- **Sub-account isolation** — Each client = sub-account; no cross-contamination
- **White-label** — Portal, emails, SMS show client brand, not agency

---

## Reusable Templates

A template is reusable when:
1. **Outcome is generic** — "Book more appointments" not "Acme Corp appointment flow"
2. **Configuration points are defined** — What changes per client (tags, fields, copy)
3. **Documentation exists** — Setup guide, KPI mapping, customization options
4. **Tested** — Verified in staging before rollout

**Template checklist:**
- [ ] Follows naming conventions
- [ ] No client-specific data
- [ ] Failure paths handled
- [ ] Tag schema documented
- [ ] Snapshot-ready

---

## When to Use Custom Code vs Native GHL

| Use Native GHL When | Use Custom Code When |
|---------------------|----------------------|
| Form capture, routing, tagging | Complex calculations native can't do |
| Workflows, conditions, delays | External API calls GHL doesn't support |
| Pipelines, opportunities | Custom reporting/logic |
| Built-in calendar, funnels | Unique business logic |
| Standard integrations | No marketplace solution exists |

**Default: Native.** Custom code = maintenance burden. Justify every custom code decision.

---

## Internal Note Standards

Every automation should log an internal note with:
- **What happened** — "24h reminder sent"
- **When** — Timestamp (automatic)
- **Workflow** — Workflow name for traceability
- **Outcome path** — If applicable (e.g., "Awaiting confirmation")

This creates an audit trail and helps support/client success.
