# Architectural Philosophy

## The Six Pillars

### 1. Outcome > Features
Every technical decision must trace to a measurable business KPI. No feature is built "because it's cool" or "because GHL has it." If we cannot draw a line from implementation to a business number, we do not build.

### 2. Systems > Hacks
We build repeatable systems, not one-off workarounds. Hacks create technical debt and client dependency. Systems create leverage and scalability.

### 3. Automation > Manual Work
Automation is the product. Manual steps are failure points. Our goal: reduce human touchpoints while maintaining quality. Every manual task is a candidate for automation—unless it should not be automated (e.g., high-touch sales).

### 4. Templates > Custom One-Offs
We package solutions as templates and snapshots. Custom builds are the exception, not the rule. Templates reduce delivery time, improve consistency, and enable scaling.

### 5. Snapshots > Rebuilding
We capture working configurations as snapshots. Rebuilding from scratch is wasteful. Snapshot-based delivery is faster, more reliable, and easier to maintain.

### 6. Reusable Assets > Client-Specific Chaos
Client-specific customization happens at the configuration layer (tags, custom fields, branding). Core logic, workflow structure, and naming conventions remain consistent across clients.

---

## System Layers

```
┌─────────────────────────────────────────────────────────────┐
│  LAYER 4: CLIENT-SPECIFIC                                    │
│  Branding, custom fields, industry tags, portal config       │
├─────────────────────────────────────────────────────────────┤
│  LAYER 3: TEMPLATE CONFIGURATION                             │
│  Pipeline stages, workflow triggers, funnel settings         │
├─────────────────────────────────────────────────────────────┤
│  LAYER 2: REUSABLE TEMPLATES & SNAPSHOTS                     │
│  Lead capture, nurture, appointment, close sequences         │
├─────────────────────────────────────────────────────────────┤
│  LAYER 1: FOUNDATION                                         │
│  Naming conventions, tag schema, pipeline model, KPI mapping │
└─────────────────────────────────────────────────────────────┘
```

---

## Data Flow Principle

**Source of truth:** CRM (contact/opportunity)  
**Tags** drive state and routing.  
**Custom values** drive workflow logic.  
**Pipelines** drive visibility and forecasting.

Data flows one way: **Source → CRM → Workflows → Outcomes**. No circular dependencies. No workflow-to-workflow triggers without explicit design.

---

## Integration Hierarchy

1. **Native GHL** — Always prefer native. Calendars, forms, funnels, workflows, pipelines.
2. **GHL Marketplace** — Use when native is insufficient.
3. **Custom integrations** — Only when business outcome demands it and no marketplace solution exists.

---

## Failure Handling

Every automated path must have:
- **Success path** — What happens when it works
- **Failure path** — What happens when it doesn't (timeout, error, no response)
- **Escape hatch** — How humans can intervene

No "silent failures." All failures log, tag, or notify.
