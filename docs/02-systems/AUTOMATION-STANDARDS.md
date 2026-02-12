# Automation Standards

## Non-Negotiable Requirements

Every automation MUST:

1. **Define trigger** — What starts it (explicit)
2. **Define primary KPI** — What outcome it supports
3. **Define failure scenario** — What happens when it fails
4. **Define tagging logic** — At least one smart tag added
5. **Update opportunity status** — When applicable (pipeline)
6. **Log internal note** — For traceability

---

## Trigger Taxonomy

| Trigger Type | Example | Use When |
|--------------|---------|----------|
| **Form submit** | Form X submitted | Lead capture |
| **Tag added** | Tag `lead__status__new` added | State-based routing |
| **Status change** | Opportunity stage = Qualified | Pipeline-driven |
| **Date-based** | Contact created 2 days ago, no contact | Re-engagement |
| **Webhook** | External system event | Integrations |
| **Manual** | Button click, manual trigger | Exceptions |

**Rule:** One primary trigger per workflow. Secondary triggers = separate workflows.

---

## Workflow Structure

```
[TRIGGER]
    ↓
[GUARD] (optional — prevent duplicate runs)
    ↓
[ACTION 1]
    ↓
[CONDITION] (if needed)
    ├→ Path A
    └→ Path B
    ↓
[TAG + NOTE + STATUS]
    ↓
[END]
```

---

## Required Workflow Actions

| Action | Purpose |
|--------|---------|
| **Add tag** | State tracking; routing |
| **Internal note** | Audit trail |
| **Update opportunity** | Pipeline accuracy |
| **Send communication** | If applicable (SMS, email) |

---

## Failure Handling

Every workflow path that can fail must have:
- **Timeout** — Don't wait forever
- **Fallback** — What happens if action fails
- **Alert** — Notify if critical (optional)
- **Tag** — e.g., `workflow__failed__[workflow_name]` for debugging

**Examples:**
- SMS send fails → Add tag `sms__delivery__failed`; log note
- Webhook fails → Retry (if idempotent); else alert
- Condition branch with no match → Default path; log

---

## Loop Prevention

1. **Never** trigger Workflow B from Workflow A if B can trigger A
2. **Never** add a tag that triggers the same workflow
3. **Use guard conditions** — e.g., "If cv__processed ≠ true"
4. **Document trigger map** — Know what triggers what

---

## Naming

Follow `SYSTEM__FUNCTION__VERSION` (see NAMING-CONVENTIONS.md).

---

## Testing Checklist

Before going live:
- [ ] Success path tested
- [ ] Failure path tested (simulate)
- [ ] Tag applied correctly
- [ ] Note logged
- [ ] No unintended loops
- [ ] Trigger is correct and isolated
