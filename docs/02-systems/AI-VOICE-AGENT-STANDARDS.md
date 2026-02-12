# AI Voice Agent Standards

## Purpose

AI voice agents handle inbound/outbound calls. They must capture data consistently, map to CRM, and trigger appropriate post-call workflows. Poor voice setup = lost leads and bad data.

---

## Non-Negotiable Requirements

Every AI voice agent MUST have:

1. **Data capture mapping** — What is collected during the call
2. **CRM field mapping** — Where that data goes in GHL
3. **Post-call workflow trigger** — What runs after the call

---

## Data Capture Mapping

Define before build:

| Call Data Point | Source (AI prompt/variable) | Required? |
|-----------------|----------------------------|-----------|
| Name | Caller says / transcription | Yes |
| Phone | Caller ID / says | Yes |
| Email | Caller says | If available |
| Reason for call | Caller says / script | Yes |
| Appointment request | Caller says | If applicable |
| Best callback time | Caller says | If no immediate resolution |
| Qualification answers | Script questions | Per use case |

**Document:** Create a mapping table for each agent. No "we'll figure it out later."

---

## CRM Field Mapping

| Captured Data | GHL Contact Field | GHL Opportunity Field |
|---------------|-------------------|------------------------|
| Name | First/Last name | — |
| Phone | Phone | — |
| Email | Email | — |
| Call reason | Custom field `cv__call_reason` | — |
| Appointment requested | Tag `appt__requested` | — |
| Qualified | Tag `lead__qualified` | — |
| Call outcome | Custom field `cv__call_outcome` | — |
| Call recording URL | Internal note / custom field | — |

**Rule:** Every captured datum has a destination. No orphan data.

---

## Post-Call Workflow Triggers

**Immediate (within minutes):**
- Add tags based on call outcome
- Create/update opportunity if qualified
- Assign to rep if hot lead
- Send confirmation SMS/email if requested
- Log internal note with summary

**Delayed (if needed):**
- Follow-up if callback requested
- Nurture if not ready
- Re-engagement if no answer on callback

**Trigger options:**
- Tag added (e.g., `voice__call__completed`)
- Custom field updated
- Webhook from voice provider (if integrated)

---

## Call Outcome Taxonomy

Standard outcomes (adapt per use case):
- `qualified__hot` — Ready to buy; immediate action
- `qualified__warm` — Interested; follow-up scheduled
- `qualified__nurture` — Not ready; add to nurture
- `not_qualified` — Wrong fit; tag and optionally remove from sequence
- `callback_requested` — Call back at specified time
- `voicemail` — Left message; retry logic
- `no_answer` — No contact; retry logic

---

## Script Alignment

- **Greeting** — Brand-appropriate
- **Data collection** — Align with capture mapping
- **Qualification questions** — Align with CRM/opportunity logic
- **Handoff** — What happens when human needed
- **Closing** — Confirmation, next steps

---

## Integration Points

- **GHL Conversations** — If using native
- **Third-party (Conversational AI, etc.)** — Webhook to GHL; map fields
- **Call tracking** — LC Phone or integration; log in CRM

---

## Anti-Patterns

- Building voice agent without field mapping doc
- No post-call workflow
- Capturing data with no CRM destination
- No call outcome tags
- Generic scripts without qualification logic
