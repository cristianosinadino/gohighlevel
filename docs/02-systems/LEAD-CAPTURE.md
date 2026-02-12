# Lead Capture Standards

## Purpose

Lead capture is the entry point. Every lead must be captured consistently, attributed correctly, and routed appropriately. Poor capture = garbage downstream.

---

## Capture Sources (Native GHL)

| Source | Use Case | Tracking |
|--------|----------|----------|
| **Forms** | Website, landing pages | UTM params, hidden fields |
| **Funnels** | Multi-step flows, paid ads | Funnel step, conversion goal |
| **Chat** | Live chat, chatbot | Chat widget ID, transcript |
| **Calendar** | Booking page | Calendar type, booking source |
| **Manual** | Rep-created contacts | Source: Manual |
| **API** | Integrations, imports | Source: API |

---

## Required Data at Capture

**Minimum viable capture:**
- First name
- Last name
- Email OR phone (at least one)
- Source (form/funnel/chat/calendar)
- UTM source (if web traffic)

**Recommended:**
- UTM source, medium, campaign
- Landing page URL
- Conversion goal (for funnels)

---

## Tagging at Capture

Every lead receives at minimum:
- `lead__source__[source]` — e.g., `lead__source__webform`, `lead__source__funnel`
- `lead__status__new` — Indicates uncontacted

**Optional (based on source):**
- `lead__source__utm_[value]` — For UTM-based attribution
- `lead__funnel__[funnel_name]` — If from funnel
- `lead__capture__[date_schema]` — For cohort analysis

---

## Immediate Post-Capture Actions

Within seconds of capture:
1. **Add tags** — Per schema above
2. **Assign/route** — Round-robin or criteria-based
3. **Trigger nurture** — If not going to sales immediately
4. **Log internal note** — "Lead captured via [source] at [time]"
5. **Update opportunity status** — If using pipeline, create or update

**Never:** Leave a lead untagged and unassigned.

---

## Form/Funnel Best Practices

- **Double opt-in** — Where legally required (GDPR, etc.)
- **Hidden fields** — UTM params, page URL, campaign ID
- **Thank-you page** — Confirmation; optional redirect to calendar
- **Failure handling** — Form errors → log; API failures → retry or alert

---

## Attribution Capture

Store in custom fields:
- `cv__utm_source` or contact field `utm_source`
- `cv__utm_medium`
- `cv__utm_campaign`
- `cv__landing_page`
- `cv__capture_date`

**First-touch attribution:** Capture at first touch; do not overwrite.

---

## Anti-Patterns

- Forms without UTM capture
- No tagging on submit
- No assignment logic
- Duplicate submissions (same email, no dedupe)
- Leads sitting in "Unknown" source
