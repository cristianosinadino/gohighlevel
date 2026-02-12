# Core Features

---

## Phase 1 Core Systems

These 14 systems are the current feature scope. All implementations must align with STATE-MODEL.md and PIPELINE-MODEL.md.

| # | System | Purpose |
|---|--------|---------|
| 1 | Smart Tagging by Lead Source | Attribute and route by UTM/source |
| 2 | Funnel for Specific Service | Service-specific lead capture and routing |
| 3 | Instant SMS Confirmation | Immediate confirmation on capture/booking |
| 4 | Calendar with Conditional Routing | Route bookings by service, source, or criteria |
| 5 | SMS Reminder Automation | Pre-appointment reminder sequence |
| 6 | No-Show Recovery Automation | Re-engage no-shows; reschedule path |
| 7 | Missed Call Text Back | Auto-reply to missed calls |
| 8 | AI Voice Receptionist | Inbound call capture and routing |
| 9 | Pipeline Stage Automation | Stage-based workflows and triggers |
| 10 | Estimate Booking Automation | Quote/estimate creation and booking flow |
| 11 | Follow-up Until Quote Accepted | Quote follow-up sequence |
| 12 | Pre-Qualification SMS Sequence | Qualify leads before sales handoff |
| 13 | Review Request Workflow | Post-service review requests |
| 14 | Call Tracking Architecture | Track and attribute calls to source |

**Spec location:** `/docs/02-systems/SYSTEM__[FEATURE_NAME]__SPEC.md`  
**Execution order:** Build in the sequence above. Dependencies are documented in each spec.

---

## 1. Outcome Mapping System

Every implementation must define:

- **Target revenue KPI** — What dollar outcome we're moving
- **Conversion KPI** — Lead → appointment → close
- **Operational KPI** — Response time, touch count, no-show rate
- **Attribution logic** — First-touch, last-touch, or multi-touch

---

## 2. Workflow Atomic Design

Every workflow must define:

- **Trigger** — What starts it (explicit)
- **Core action** — What it does (one job)
- **Tag logic** — At least one smart tag; state tracking
- **Failure handling** — What happens when it fails
- **Escalation** — Human intervention path if needed
- **Reporting output** — Internal note; opportunity update

---

## 3. Tag-Driven State Management

Tags define:

- Lead state (e.g., `lead__status__new`, `lead__qualified`)
- Nurture state (e.g., `nurture__stage__touch3`)
- Sales readiness (e.g., `close__outcome__won`)
- Automation ownership (e.g., which workflow "owns" the contact)

**Tags are the source of truth for routing and state.**

---

## 4. Snapshot Packaging Strategy

Each vertical must produce:

- Lead capture system
- Appointment booking system
- Reminder system
- No-show recovery system
- Review generation system

Packaged into **reusable snapshots** — documented, versioned, customization-layer defined.

---

## 5. AI Voice Integration Standards

Voice agents must:

- Map captured data to CRM fields
- Trigger post-call workflow
- Log structured call summary
- Apply smart tags

---

## 6. Starter Plan Compatibility Layer

System must work in:

- Free trial
- Starter plan
- No SaaS mode dependency at MVP stage

**Design for Starter; scale to Unlimited/SaaS when needed.**

---

## 7. Documentation-Driven Architecture

Every system built must:

- Be documented (setup guide, KPI mapping)
- Be versioned (SYSTEM__FUNCTION__VERSION)
- Be snapshot-ready (no client-specific data in templates)
