# SMS & Email Standards

## Purpose

SMS and email are primary communication channels. They must be compliant, consistent, and traceable. Poor standards = deliverability issues, legal risk, and fragmented data.

---

## Compliance

### SMS
- **Consent** — Only send to opted-in contacts
- **Opt-out** — Every message must allow STOP/unsubscribe
- **TCPA** — US: prior express written consent for marketing
- **Carrier rules** — No prohibited content; respect opt-out immediately

### Email
- **CAN-SPAM** — Physical address, unsubscribe, no deceptive subject
- **GDPR** — Consent, right to erasure, data processing
- **Deliverability** — Authenticate (SPF, DKIM, DMARC); avoid spam triggers

---

## Tagging for Communications

Every sent message should:
- Add tag indicating channel and type: e.g., `sms__sent__reminder_24h`, `email__sent__nurture_touch1`
- Log internal note: "SMS/Email sent: [template name] at [time]"
- Update custom value if tracking: e.g., `cv__last_sms_date`, `cv__email_touch_count`

---

## Template Standards

### Naming
- `SMS__[Purpose]__[Version]` — e.g., `SMS__ApptReminder_24h__V1`
- `EMAIL__[Purpose]__[Version]` — e.g., `EMAIL__Nurture_Touch1__V1`

### Structure
- **SMS** — Clear, concise; CTA; opt-out where required
- **Email** — Subject line; preview text; single primary CTA; unsubscribe link

### Variables
- Use merge fields: `{{first_name}}`, `{{appointment_date}}`, etc.
- No hardcoded client data in shared templates
- Test with missing data (e.g., no first name → fallback)

---

## Sequences vs. One-Offs

| Use Case | Channel | Type |
|----------|---------|------|
| Appointment reminder | SMS | One-off (triggered) |
| Nurture drip | Email | Sequence |
| Lead response | SMS + Email | Triggered (immediate) |
| Re-engagement | Email | Sequence |
| Post-call confirmation | SMS | One-off |

**Rule:** Triggered = workflow-driven. Sequence = time-based or step-based. Don't mix logic.

---

## Failure Handling

- **SMS bounce** — Tag `sms__delivery__failed`; remove from SMS sequences
- **Email bounce** — Tag `email__delivery__failed`; suppress future sends
- **Opt-out** — Remove tag; add `unsubscribed__sms` or `unsubscribed__email`; stop all sequences
- **Send failure** — Log note; retry only if idempotent and appropriate

---

## Rate Limits & Budgets

- **SMS** — Per plan (see memory/pricing-model.md); monitor usage
- **Email** — Warm up new domains; respect ISP limits
- **Cost visibility** — Track SMS spend; alert at thresholds

---

## Tracking

- **Opens** — Email only; use for engagement scoring, not primary KPI
- **Clicks** — UTM params on links for attribution
- **Replies** — Monitor for conversations; trigger workflows if needed
- **Opt-out** — Track rate; high rate = problem

---

## Anti-Patterns

- Sending without consent
- No unsubscribe/opt-out
- Generic templates with no personalization
- No delivery failure handling
- Mixing marketing and transactional in same flow without clarity
