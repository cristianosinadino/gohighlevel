# Naming Conventions

## The Golden Rule

**No vague naming.** Every object must be identifiable, searchable, and traceable.

---

## Standard Format

```
SYSTEM__FUNCTION__VERSION
```

- **SYSTEM** — The domain (e.g., LEAD, APPT, NURTURE, CLOSE, VOICE)
- **FUNCTION** — What it does (e.g., CAPTURE, REMIND, FOLLOWUP, QUALIFY)
- **VERSION** — Optional suffix for iterations (e.g., V1, V2, 2024)

---

## Examples

### Workflows
| Name | Purpose |
|------|---------|
| `LEAD__WEBFORM__CAPTURE__V1` | Captures leads from web forms |
| `APPT__REMIND__24H__V1` | Sends 24-hour appointment reminders |
| `NURTURE__Drip__5Touch__V1` | 5-touch nurture sequence |
| `CLOSE__Won__Celebration__V1` | Post-sale celebration workflow |

### Tags
| Tag | Purpose |
|-----|---------|
| `lead__source__webform` | Lead came from web form |
| `appt__status__booked` | Appointment is booked |
| `nurture__stage__touch3` | In nurture touch 3 |
| `close__outcome__won` | Deal closed won |

### Custom Fields
| Field | Format |
|-------|--------|
| `cv__last_appt_date` | Custom value: last appointment date |
| `cv__touch_count` | Custom value: number of touches |
| `cv__source_utm` | Custom value: UTM source |

### Pipelines
| Name | Purpose |
|------|---------|
| `PIPELINE__Sales__Primary` | Main sales pipeline |
| `PIPELINE__Appointments__Booking` | Appointment-focused pipeline |

---

## Prefix Conventions

| Prefix | Use Case |
|--------|----------|
| `lead__` | Lead capture, source, status |
| `appt__` | Appointment-related state |
| `nurture__` | Nurture sequence progress |
| `close__` | Deal outcome, stage |
| `voice__` | AI voice / call related |
| `cv__` | Custom value (internal) |

---

## Forbidden Patterns

- Single words: `Reminder`, `Follow-up`, `Nurture`
- Dates in names: `Workflow Jan 2024` (use version instead)
- Client names in shared templates: `Acme Workflow`
- Spaces in workflow/automation names when possible—use underscores

---

## Searchability

All names must be:
1. **Unique** — No duplicate names across workflows in same sub-account
2. **Searchable** — Typing the system name finds all related objects
3. **Self-documenting** — A new team member understands the purpose
