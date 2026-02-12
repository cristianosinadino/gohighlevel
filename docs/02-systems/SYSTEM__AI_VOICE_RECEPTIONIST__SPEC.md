# System Spec: AI Voice Receptionist

**Workflow naming:** `VOICE__AI_RECEPTIONIST__POSTCALL__V1`

---

## Feature Purpose

AI voice agent handles inbound calls: greets, captures data, qualifies, schedules callbacks or appointments, and hands off when needed. Post-call workflow ensures data is mapped to CRM and appropriate follow-up is triggered.

---

## Business Outcome

- **24/7 capture** — Never miss an inbound call
- **Response Time** — Immediate engagement; data captured
- **Qualification** — Route hot/warm/nurture from call
- **Appointments** — Schedule or trigger booking flow from call

---

## KPI Impact

| KPI | Contribution |
|-----|--------------|
| Response Time | Immediate; call answered |
| Appointments Booked | Call → booking or callback |
| Close Rate | Qualified callers routed correctly |
| Lead capture | Data mapped to CRM |

**Reference:** KPI-MAPPING.md

---

## Required GHL Components

- AI Voice / Conversation AI — GHL or third-party
- Workflows — Trigger on post-call (tag, webhook, custom field)
- Custom fields — `cv__call_reason`, `cv__call_outcome`, `cv__callback_time`
- CRM fields — Name, phone, email
- Tags — `voice__call__completed`, `lead__qualified`, `appt__requested`
- Calendar — For booking

---

## Automation Flow Breakdown

**Voice agent (during call):**
- Greet; capture name, phone, reason
- Qualify (hot/warm/nurture)
- Offer appointment or callback
- Hand off to human if needed

**Post-call workflow:**
```
[TRIGGER: voice__call__completed added / webhook from AI provider]
    ↓
[READ: Call data (reason, outcome, callback time, appointment request)]
    ↓
[MAP: cv__call_reason, cv__call_outcome, cv__callback_time]
[ADD: lead__source__call; voice__call__inbound]
    ↓
[CONDITION: Call outcome]
    ├→ qualified__hot → Add lead__qualified; assign to rep; trigger Instant SMS
    ├→ qualified__warm → Add lead__qualified; create opportunity; trigger callback workflow
    ├→ appt__requested → Add appt__requested; trigger calendar/booking workflow
    └→ nurture → Add nurture__active; add to nurture sequence
    ↓
[LOG: Internal note with call summary]
[CREATE/UPDATE: Opportunity if qualified]
    ↓
[END]
```

---

## State Transitions

| From | To | Trigger |
|------|-----|---------|
| — | `voice__call__completed` | Call ended |
| — | `lead__source__call` | Inbound call |
| — | `lead__qualified` | Qualified on call |
| — | `appt__requested` | Wants appointment |
| — | `nurture__active` | Needs nurture |

**Reference:** STATE-MODEL.md — Lead, Appointment

---

## Tagging Model

| Tag | When | Example |
|-----|------|---------|
| `voice__call__completed` | Call ended | Trigger |
| `voice__call__inbound` | Inbound | |
| `lead__source__call` | From call | |
| `lead__qualified` | Qualified | |
| `appt__requested` | Wants appt | |

---

## Failure Handling

- **No call data** — Default to `lead__status__contacted`; assign; log "Call completed; no outcome data"
- **Webhook fails** — Retry; alert; ensure idempotency
- **Contact not found** — Create from caller ID + call data
- **Duplicate trigger** — Guard: same call ID; skip if already processed

---

## Loop Risk Analysis

- **Low** — Call end is one-time per call
- **Handoff to human** — Human actions don't re-trigger post-call
- **Callback workflow** — Separate; doesn't trigger voice again

---

## Snapshot Packaging Notes

- AI Voice script/prompt (in 04-how-to or separate doc)
- Data capture mapping table (AI-VOICE-AGENT-STANDARDS)
- Post-call workflow
- **Customization layer:** Script, qualification logic, outcome mapping
- **Starter plan:** Conversation AI may have usage limits; verify

---

## Dependencies

- **Requires:** Call Tracking (call logging); Smart Tagging
- **Feeds:** Instant SMS, Calendar, Pipeline Stage, Pre-Qualification (if call = pre-qual)
