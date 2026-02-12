# System Spec: Call Tracking Architecture

**Workflow naming:** `VOICE__CALL__LOG__V1`, `VOICE__CALL__ATTRIBUTE__V1`

---

## Feature Purpose

Track all inbound and outbound calls: log in CRM, attribute to lead source (number, UTM, campaign), create/update contacts, and trigger appropriate workflows. Call tracking is the foundation for Missed Call Text Back, AI Voice, and attribution.

---

## Business Outcome

- **Attribution** — Know which ads/campaigns drive calls
- **Lead capture** — Caller ID → contact creation
- **Response Time** — Fast routing after call
- **Reporting** — Calls by source; call volume

---

## KPI Impact

| KPI | Contribution |
|-----|--------------|
| Revenue by Source | Call attribution |
| Response Time | Call → immediate follow-up |
| Lead capture | Missed call → contact |

**Reference:** KPI-MAPPING.md

---

## Required GHL Components

- LC Phone / Call tracking — GHL native or integration (CallRail, etc.)
- Workflows — Trigger on call completed, missed call
- Custom fields — `cv__call_source`, `cv__tracking_number`, `cv__call_duration`
- Tags — `voice__call__inbound`, `voice__call__outbound`, `voice__call__missed`
- Internal notes — Call summary, recording link

---

## Automation Flow Breakdown

```
[TRIGGER: Call completed / Missed call (webhook, GHL native event)]
    ↓
[CREATE OR FIND: Contact from caller ID / callee]
    ↓
[READ: Tracking number, duration, direction, recording URL]
    ↓
[SET: cv__last_call_date, cv__call_duration, cv__tracking_number]
[ADD: voice__call__inbound or voice__call__outbound]
    ↓
[ATTRIBUTE: Map tracking number → source (e.g., number A = Google Ads)]
    → Add lead__source__call; lead__source__utm_[source] if known
    → Set cv__call_source
    ↓
[LOG: Internal note "Call [direction] [duration] from [number]. Recording: [URL]"]
    ↓
[CONDITION: Call outcome]
    ├→ Answered → Add voice__call__completed; trigger AI Voice post-call if applicable
    └→ Missed → Add voice__call__missed; trigger Missed Call Text Back
    ↓
[END]
```

---

## State Transitions

| From | To | Trigger |
|------|-----|---------|
| — | `voice__call__inbound` | Inbound call |
| — | `voice__call__outbound` | Outbound call |
| — | `voice__call__missed` | Missed call |
| — | `voice__call__completed` | Call answered |
| — | `lead__source__call` | Call attributed |

**Reference:** STATE-MODEL.md — Lead (source)

---

## Tagging Model

| Tag | When | Example |
|-----|------|---------|
| `voice__call__inbound` | Inbound | |
| `voice__call__outbound` | Outbound | |
| `voice__call__missed` | Missed | |
| `voice__call__completed` | Answered | |
| `lead__source__call` | From call | |

---

## Failure Handling

- **No caller ID** — Create contact "Unknown"; log; cannot attribute
- **Webhook fails** — Retry; ensure idempotency (call ID)
- **Tracking number not mapped** — Default to lead__source__call; log "Unknown tracking number"
- **Duplicate call log** — Guard: same call ID; skip if already processed

---

## Loop Risk Analysis

- **Low** — Call events are one-time
- **Multiple calls same contact** — Each call is new event; no loop
- **Missed call + Text back** — Text back doesn't trigger call tracking again

---

## Snapshot Packaging Notes

- Tracking number → source mapping table
- Workflow(s)
- **Customization layer:** Number mapping, attribution logic
- **Starter plan:** LC Phone available; verify webhook/API access
- **Integration:** Document how call events are received (GHL native vs third-party)

---

## Dependencies

- **None** (foundational for voice systems)
- **Feeds:** Missed Call Text Back; AI Voice Receptionist; Smart Tagging (attribution)
