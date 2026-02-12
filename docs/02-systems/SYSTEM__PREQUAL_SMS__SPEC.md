# System Spec: Pre-Qualification SMS Sequence

**Workflow naming:** `LEAD__PREQUAL__SMS__V1`

---

## Feature Purpose

After lead capture, run a short SMS sequence to qualify the lead before sales handoff. Ask 1–3 questions (reply-based or link to form). Route qualified leads to sales; nurture or cold the rest.

---

## Business Outcome

- **Close Rate** — Sales receives pre-qualified leads
- **Efficiency** — Less time on unqualified leads
- **Touch Count** — Systematic early touches
- **Segmentation** — Hot/warm/nurture from day one

---

## KPI Impact

| KPI | Contribution |
|-----|--------------|
| Close Rate | Qualified leads convert higher |
| Response Time | Early engagement |
| Touch Count | Structured touches |

**Reference:** KPI-MAPPING.md

---

## Required GHL Components

- Workflows — Trigger on `lead__status__new`
- SMS — Outbound; keyword reply handling
- Forms — Optional: micro-form for qualification
- Tags — `lead__qualified`, `nurture__active`, `lead__prequal__*`
- Custom fields — `cv__prequal_answer`, `cv__qualification_score`

---

## Automation Flow Breakdown

```
[TRIGGER: lead__status__new added]
    ↓
[GUARD: Phone present; not already lead__qualified; not nurture__active]
    ↓
[DAY 0: Send "Hi {{first_name}}, quick question: Are you looking to [service] in the next 30 days? Reply Y or N"]
    → Add lead__prequal__sent
    ↓
[WAIT: Reply or 24h]
    ↓
[CONDITION: Reply]
    ├→ Y / YES → Add lead__qualified; assign to rep; trigger Instant SMS; remove lead__status__new
    ├→ N / NO → Add nurture__active; add to nurture sequence
    └→ No reply (24h) → Send follow-up "Still interested? Reply Y for a quick call."
    ↓
[DAY 2: No reply]
    → Add nurture__active (or lead__status__cold per strategy)
    → Remove lead__prequal__sent
    ↓
[END]
```

---

## State Transitions

| From | To | Trigger |
|------|-----|---------|
| `lead__status__new` | `lead__qualified` | Reply Y |
| `lead__status__new` | `nurture__active` | Reply N or no reply |
| — | `lead__prequal__sent` | Sequence started |

**Reference:** STATE-MODEL.md — Lead State

---

## Tagging Model

| Tag | When | Example |
|-----|------|---------|
| `lead__prequal__sent` | Pre-qual sequence started | |
| `lead__qualified` | Qualified | |
| `nurture__active` | Needs nurture | |

---

## Failure Handling

- **No phone** — Skip; assign to rep for manual outreach; log
- **Invalid reply** — Default to nurture; or send "Reply Y or N"
- **Already qualified** — Guard exits
- **SMS fails** — Log; continue or abort per design

---

## Loop Risk Analysis

- **Low** — One sequence per new lead
- **Guard** — lead__qualified or nurture__active prevents re-entry
- **Re-engagement** — Separate workflow; doesn't trigger pre-qual

---

## Snapshot Packaging Notes

- Workflow with reply logic
- SMS templates
- **Customization layer:** Questions, keywords, timing, nurture vs cold path
- **Starter plan:** Supported

---

## Dependencies

- **Requires:** Smart Tagging (lead__status__new); Funnel or Form (lead source)
- **Feeds:** Pipeline Stage; Instant SMS; Nurture workflows
