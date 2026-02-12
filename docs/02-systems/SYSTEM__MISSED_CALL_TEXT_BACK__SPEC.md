# System Spec: Missed Call Text Back

**Workflow naming:** `VOICE__MISSED_CALL__TEXTBACK__V1`

---

## Feature Purpose

When a call is missed (no answer, voicemail), automatically send an SMS within minutes to capture the lead, offer callback, and reduce lost opportunities. Critical for high-intent inbound callers.

---

## Business Outcome

- **Response Time** — Sub-5-minute touch after missed call
- **Lead capture** — Convert missed call into contact/opportunity
- **Conversion** — Many callers will reply or re-engage
- **Client experience** — "We tried to reach you — how can we help?"

---

## KPI Impact

| KPI | Contribution |
|-----|--------------|
| Response Time | Primary — fast text-back |
| Appointments Booked | Re-engagement → booking |
| Lead capture | Missed call → contact created |

**Reference:** KPI-MAPPING.md

---

## Required GHL Components

- Phone system / Call tracking — Missed call event or webhook
- Workflows — Trigger on missed call (webhook, tag, or integration)
- SMS — Outbound
- Contact creation — If caller not in CRM, create from caller ID
- Tags — `voice__call__missed`, `voice__textback__sent`

---

## Automation Flow Breakdown

```
[TRIGGER: Missed call event (webhook / tag from phone system)]
    ↓
[CREATE OR FIND: Contact from caller ID]
    ↓
[GUARD: Phone present; not opted out; no voice__textback__sent in last 24h]
    ↓
[SEND SMS: "Hi, we missed your call. How can we help? Reply here or call us back."]
    ↓
[ADD: voice__call__missed; voice__textback__sent; lead__status__new or lead__status__contacted]
[LOG: Internal note "Missed call; text back sent"]
    ↓
[OPTIONAL: Create opportunity; assign to rep]
    ↓
[END]
```

---

## State Transitions

| From | To | Trigger |
|------|-----|---------|
| — | `voice__call__missed` | Missed call |
| — | `voice__textback__sent` | SMS sent |
| — | `lead__status__new` | New contact |
| — | `lead__status__contacted` | First touch (text) |

**Reference:** STATE-MODEL.md — Lead State

---

## Tagging Model

| Tag | When | Example |
|-----|------|---------|
| `voice__call__missed` | Missed call | |
| `voice__textback__sent` | Text-back sent | |
| `lead__source__call` | Captured via call | |
| `lead__status__new` | New contact | |

---

## Failure Handling

- **Caller not in CRM** — Create contact from caller ID; name = "Unknown" or lookup if possible
- **No caller ID** — Log; cannot text back; create contact with note "Unknown caller"
- **SMS fails** — Add `sms__delivery__failed`; log; optional retry
- **Opt-out** — GHL blocks; workflow won't send
- **Duplicate missed calls** — Guard: `voice__textback__sent` in last 24h prevents spam

---

## Loop Risk Analysis

- **Low** — One text per missed call (guarded)
- **Multiple misses** — Same caller, multiple calls: guard limits to 1 text per 24h
- **Reply handling** — Separate workflow; doesn't re-trigger missed call

---

## Snapshot Packaging Notes

- Workflow with trigger from phone/call integration
- SMS template
- **Customization layer:** Message copy; 24h guard window
- **Starter plan:** Depends on call integration; LC Phone supports webhooks
- **Integration:** Document how missed call event is received (webhook, Zapier, etc.)

---

## Dependencies

- **Requires:** Call Tracking Architecture (missed call event); Smart Tagging (lead source)
- **Feeds:** AI Voice (caller may call back); Pipeline Stage (if opportunity created)
