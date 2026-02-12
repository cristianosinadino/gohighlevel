# State Model

## Purpose

Every automation touches state. Without explicit state definitions, complexity creeps in — duplicate triggers, conflicting tags, unclear routing. This document defines all states across the customer lifecycle so every system can align.

**Reference:** All Phase 1 systems must align with this model. See PIPELINE-MODEL.md for opportunity stages.

---

## 1. Lead State

| State | Tag Format | Meaning | Next States |
|-------|------------|---------|-------------|
| **New** | `lead__status__new` | Just captured; not yet contacted | Contacted, Unqualified |
| **Contacted** | `lead__status__contacted` | First touch attempted | Qualified, Nurture, Unqualified |
| **Qualified** | `lead__qualified` | Meets criteria; moving forward | Proposal, Nurture, Lost |
| **Unqualified** | `lead__status__unqualified` | Does not meet criteria | Nurture, Lost, Archive |
| **In Nurture** | `nurture__active` | In drip/nurture sequence | Qualified, Contacted, Cold |
| **Cold** | `lead__status__cold` | No response; dormant | Re-engagement, Lost |
| **Re-engaged** | `lead__status__reengaged` | Came back from cold | Qualified, Contacted |

**Source Attribution (parallel to status):**
- `lead__source__[source]` — e.g., `lead__source__webform`, `lead__source__call`, `lead__source__funnel`
- `lead__source__utm_[value]` — UTM-based (optional)

---

## 2. Appointment State

| State | Tag Format | Meaning | Next States |
|-------|------------|---------|-------------|
| **Requested** | `appt__status__requested` | Wants to book; not yet scheduled | Booked, Abandoned |
| **Booked** | `appt__status__booked` | Confirmed; on calendar | Confirmed, No-Show, Cancelled, Attended |
| **Confirmed** | `appt__status__confirmed` | Reply received; showing | Attended, No-Show, Cancelled |
| **Reminded** | `appt__reminder__sent` | Reminder sequence sent | Confirmed, No-Show, Attended |
| **Attended** | `appt__status__attended` | Showed up | Post-appt workflows |
| **No-Show** | `appt__status__noshow` | Did not attend | Recovery, Rescheduled, Lost |
| **Cancelled** | `appt__status__cancelled` | Cancelled before appointment | Rescheduled, Lost |
| **Rescheduled** | `appt__status__rescheduled` | Moved to new time | Booked |

---

## 3. Opportunity State

Aligned with PIPELINE-MODEL.md. Stages map to tags for automation:

| Stage | Tag Format | Meaning |
|-------|------------|---------|
| **New Lead** | `close__stage__new` | Just created |
| **Contacted** | `close__stage__contacted` | First outreach done |
| **Qualified** | `close__stage__qualified` | Qualified lead |
| **Proposal/Demo** | `close__stage__proposal` | Proposal sent / demo done |
| **Negotiation** | `close__stage__negotiation` | In discussion |
| **Won** | `close__outcome__won` | Closed successfully |
| **Lost** | `close__outcome__lost` | Did not convert |

---

## 4. Quote State

| State | Tag Format | Meaning | Next States |
|-------|------------|---------|-------------|
| **Requested** | `quote__status__requested` | Estimate requested | Sent, Abandoned |
| **Sent** | `quote__status__sent` | Quote/estimate sent | Viewed, Accepted, Declined, Followup |
| **Viewed** | `quote__status__viewed` | Client opened (if trackable) | Accepted, Declined, Followup |
| **Accepted** | `quote__status__accepted` | Quote accepted | Won (opportunity) |
| **Declined** | `quote__status__declined` | Quote declined | Lost, Nurture |
| **In Follow-up** | `quote__followup__active` | Follow-up sequence running | Accepted, Declined, Cold |

---

## 5. Customer State

| State | Tag Format | Meaning |
|-------|------------|---------|
| **New Customer** | `customer__status__new` | Just closed; onboarding |
| **Active** | `customer__status__active` | In normal service |
| **Post-Service** | `customer__status__postservice` | Service completed; eligible for review |
| **At Risk** | `customer__status__atrisk` | Churn risk |
| **Churned** | `customer__status__churned` | No longer active |

---

## 6. Review State

| State | Tag Format | Meaning | Next States |
|-------|------------|---------|-------------|
| **Eligible** | `review__eligible` | Can request review (post-service) | Requested, Skipped |
| **Requested** | `review__status__requested` | Review request sent | Submitted, Ignored |
| **Submitted** | `review__status__submitted` | Review left | Done |
| **Ignored** | `review__status__ignored` | No response to request | Re-request (optional) |

---

## State Transition Rules

1. **One primary state per domain** — A contact has one lead status, one appointment status per appointment, etc.
2. **Tags are additive** — Historical tags remain; current state = most recent relevant tag.
3. **Transitions trigger workflows** — Document which tag additions trigger which automations.
4. **No implicit assumptions** — Every automation that branches on state must reference an explicit tag or field.
5. **Conflict resolution** — If two workflows could add conflicting tags, define precedence (e.g., manual override wins).

---

## Cross-System Alignment

| System | Primary States Used |
|--------|---------------------|
| Smart Tagging | Lead (source) |
| Funnel | Lead (new), Appointment (requested) |
| Instant SMS | Lead (new), Appointment (booked) |
| Calendar Routing | Lead, Appointment (booked) |
| SMS Reminder | Appointment (booked → confirmed) |
| No-Show Recovery | Appointment (noshow) |
| Missed Call Text Back | Lead (new, contacted) |
| AI Voice | Lead (new, qualified), Appointment (requested) |
| Pipeline Stage | Opportunity (all) |
| Estimate Booking | Quote (all), Opportunity |
| Quote Follow-up | Quote (sent, followup) |
| Pre-Qualification SMS | Lead (new → qualified) |
| Review Request | Customer (postservice), Review (eligible) |
| Call Tracking | Lead (source), voice__* tags |
