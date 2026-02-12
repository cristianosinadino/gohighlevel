# Pipeline Model Standards

## Purpose

Pipelines represent deal flow. They drive visibility, forecasting, and automation triggers. A well-designed pipeline is the backbone of revenue operations.

---

## Pipeline Design Principles

1. **Stages = commitment, not activity** — "Proposal Sent" is activity; "Proposal Reviewed" is commitment
2. **Linear flow** — Deals move forward; exceptions (backward moves) are rare and documented
3. **Won/Lost are terminal** — Once closed, stay closed (unless explicit process for reopen)
4. **Stage count** — 5–7 stages for sales; more creates noise and indecision

---

## Standard Sales Pipeline Stages

| Stage | Purpose | Trigger |
|-------|---------|---------|
| **New Lead** | Just captured; not yet contacted | Lead capture |
| **Contacted** | First touch attempted | Outreach workflow |
| **Qualified** | Meets criteria; moving forward | Qualification workflow |
| **Proposal/Demo** | Proposal sent or demo scheduled | Manual or automation |
| **Negotiation** | In discussion; terms being worked | Manual |
| **Won** | Closed successfully | Manual or automation |
| **Lost** | Closed; did not convert | Manual |

---

## Opportunity Custom Fields

**Required for revenue visibility:**
- **Value** — Deal amount (native)
- **Source** — Lead source (or link to contact)
- **Close date** — Expected or actual (native)

**Recommended:**
- `cv__utm_source` — Attribution
- `cv__product_type` — For multi-product
- `cv__lost_reason` — For lost deals (reporting)

---

## Stage Change Triggers

Every stage transition can trigger workflows:
- **New Lead → Contacted** — Kick off outreach sequence
- **Contacted → Qualified** — Start nurture or sales sequence
- **Qualified → Proposal** — Send proposal, schedule demo
- **Proposal → Won** — Celebration, onboarding trigger
- **Any → Lost** — Re-engagement or survey

**Rule:** Document which transitions trigger which workflows. Avoid cascading triggers (A→B→C→A).

---

## Pipeline vs. Funnel

- **Pipeline** — CRM opportunity stages; deal-centric
- **Funnel** — Marketing/sales funnel; step-centric (e.g., form → thank you → calendar)

Do not conflate. A funnel can feed a pipeline; they are different objects.

---

## Multi-Pipeline Strategy

Use multiple pipelines when:
- Different products with different stages
- Different sales motions (inbound vs. outbound)
- Different business units

**Otherwise:** One primary pipeline. Complexity costs.

---

## Forecasting

- **Weighted by stage** — Define % probability per stage
- **Close date** — Required for forecasting accuracy
- **Source reporting** — Pipeline value by lead source for attribution

---

## Anti-Patterns

- 15+ stages
- No Won/Lost (everything "in progress")
- Stage changes without workflow triggers
- No value on opportunities
- Moving deals backward without process
