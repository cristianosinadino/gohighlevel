# User Experience Philosophy

---

## 1. Logic First, UI Second

All systems must work before designing pages. Build the automation, then the funnel. Never the reverse.

---

## 2. Simplicity Over Feature Density

If it cannot be explained in one paragraph, simplify it. Avoid complexity that doesn't move a KPI.

---

## 3. Automation Clarity

No workflow should require reading 10 branches to understand. Prefer linear flows; branch only when logic demands it.

---

## 4. Naming Discipline

**Format:** `SYSTEM__FUNCTION__VERSION`

**Examples:**
- `APPT__REMINDER__V1`
- `LEAD__WEBFORM__CAPTURE__V1`
- `NURTURE__5TOUCH__V1`

See `/docs/01-foundation/NAMING-CONVENTIONS.md` for full schema.

---

## 5. Agent Decision Framework

Before building anything, agents must ask:

1. **What KPI are we moving?** — If none, don't build.
2. **Is this reusable?** — If yes, design as template.
3. **Can this be snapshot-packaged?** — If yes, document customization points.
4. **Does Starter plan support it?** — If no, flag for Unlimited/SaaS.

---

## 6. Client Experience

- **Clear next steps** — Every automation should have an obvious "what happens next"
- **No silent failures** — Log, tag, or notify
- **Brand-safe** — Client sees their brand; no agency artifacts in client-facing UI
