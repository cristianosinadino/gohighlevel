# Snapshot Strategy

## Purpose

Snapshots are packaged, reusable GHL configurations. They reduce delivery time, ensure consistency, and create leverage. A well-designed snapshot strategy is the difference between custom chaos and scalable delivery.

---

## What Gets Snapshotted

| Asset Type | Snapshot Contains | Use Case |
|------------|-------------------|----------|
| **Workflow** | Single workflow + dependencies | Lead capture, nurture, reminders |
| **Pipeline** | Stages, fields, automation triggers | Sales pipeline |
| **Funnel** | Pages, steps, form config | Lead gen, booking |
| **Template bundle** | Multiple workflows + pipeline + tags | Full system (e.g., appointment flow) |
| **Custom fields** | Field definitions, options | Tag schema, contact/opportunity fields |

---

## Snapshot Criteria

Before packaging as snapshot:

- [ ] **Outcome-defined** — Clear KPI it supports
- [ ] **Generic** — No client-specific data (names, custom one-offs)
- [ ] **Documented** — Setup guide, customization points
- [ ] **Tested** — Verified in staging
- [ ] **Versioned** — Name includes version (e.g., APPT__Reminder_Flow__V2)
- [ ] **Failure-handled** — All paths have failure logic
- [ ] **Naming compliant** — Follows NAMING-CONVENTIONS.md

---

## Snapshot Naming

```
[TYPE]__[PURPOSE]__[VERSION]
```

Examples:
- `WORKFLOW__Lead_Capture_Webform__V1`
- `PIPELINE__Sales_Standard__V1`
- `BUNDLE__Appointment_Booking_Flow__V2`

---

## Customization Layer

When applying a snapshot, document what must be customized per client:

| Customization | Where | Example |
|---------------|-------|---------|
| **Branding** | Funnel, email, SMS | Colors, logo, company name |
| **Copy** | All templates | Industry-specific messaging |
| **Tags** | If industry-specific | Add `niche__[industry]` |
| **Pipeline stages** | If different motion | Add/rename stages |
| **Assignments** | Round-robin, teams | Rep assignment rules |
| **Calendars** | Booking | Client calendar links |

**Rule:** Snapshot = structure. Customization = config layer. Keep them separate.

---

## Versioning

- **V1, V2, V3** — Increment when logic or structure changes
- **Don't overwrite** — New version = new snapshot; keep old for rollback
- **Changelog** — Document what changed between versions

---

## Application Process

1. **Pre-check** — Verify target sub-account is clean (no conflicts)
2. **Apply snapshot** — Import
3. **Customize** — Branding, copy, assignments
4. **Configure triggers** — Connect to forms, tags, pipelines
5. **Test** — Success and failure paths
6. **Go live** — With monitoring

---

## Library Structure

Maintain a snapshot library:

```
/snapshots
  /lead-capture
    WORKFLOW__Lead_Capture_Webform__V1.json
    WORKFLOW__Lead_Capture_Funnel__V1.json
  /appointments
    BUNDLE__Appointment_Reminder_Flow__V2.json
  /nurture
    WORKFLOW__Nurture_5Touch__V1.json
  /pipelines
    PIPELINE__Sales_Standard__V1.json
```

---

## When NOT to Snapshot

- **One-off client logic** — Too specific; not reusable
- **Unproven** — Not tested; might have bugs
- **Half-built** — Incomplete; will create support burden
- **Proprietary client IP** — Client-owned custom work

---

## Snapshot vs. Template

- **Snapshot** — Exported GHL config; import into sub-account
- **Template** — Conceptual design; may be implemented from scratch or via snapshot

We prefer snapshot when possible. Faster. Fewer errors.
