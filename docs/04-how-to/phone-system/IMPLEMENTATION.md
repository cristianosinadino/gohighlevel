# GoHighLevel Phone System — Implementation Guide

**Source:** GoHighLevel Phone System Setup Complete Calling, Texting & A2P Tutorial  
**Feature:** `phone-system`  
**Related:** `02-systems/SMS-EMAIL-STANDARDS.md`

---

## 1. Step-by-Step Implementation Instructions

### Phase 1: Enable LC Phone (Agency)

**UI Path:** Agency View > **Settings** > **Phone Integration**

1. Click **Move all sub accounts to LC phone**
2. Enable LC Phone for all sub-accounts
3. **Note:** Use LC Phone (not Twilio). LC Phone is native, cheaper, and simpler.

### Phase 2: Purchase Phone Number (Sub-Account)

**UI Path:** Sub-account > **Settings** > **Phone Numbers** > **Add Number** > **Add phone number used for SMS and calls**

1. Choose type:
   - **Toll-free** (800/888/877): Nationwide, faster A2P verification, less personal
   - **Local** (area code): Better for local businesses, higher trust, harder to verify
2. For local: Filter by area code, pick exact location (city), click **Proceed to buy** (~$1)
3. Set default number if multiple; configure via **Info**, **Edit**, or **Delete**

### Phase 3: A2P Verification (Required for SMS)

#### Toll-Free Verification
**UI Path:** Phone Numbers > [Number] > **Verification Required** (Messaging Tollfree Verifications)

1. **Step 1 — Business info:** Legal entity name, website URL, first/last name, email, country, phone number
2. **Step 2 — Business location:** Country, state, address, city, postal code
3. **Step 3 — Messaging use case:**
   - Estimated monthly volume (e.g., 1,000)
   - Opt-in type: **Web form**
   - Use case categories: **Events**, **Delivery notifications** (avoid Lead gen, Marketing)
   - Use case description: Calendar/appointment notifications template
   - Message content: Include unsubscribe language, company name, number
   - Opt-in form: Form URL or Loom video of calendar/opt-in flow
4. Accept terms → **Send information for verification**

#### Local Verification (Trust Center / A2P Messaging)
**UI Path:** Phone Numbers > **Trust Center** or **Start now** > A2P Messaging Verification

**Prerequisites:** Opt-in form, website with form, privacy policy, terms of service

1. **Forms** > Sites > Basic form with required fields + consent + privacy/terms links
2. **Sites** > Clone homepage > Edit > Add form in several places
3. Complete business entity, address, contact info, campaign use case
4. Sample messages: lead name, your name, business name, opt-out, correct number
5. Consent: Website URL with form
6. Submit; re-submit with corrections if rejected

### Phase 4: SMS Compliance

**UI Path:** Settings > Phone Numbers > **Advanced Settings** > **SMS Compliance** — Enable both opt-out options

### Phase 5: Snippets

**UI Path:** **Conversations** > **Snippets** > **Add Snippet** > **Add Text Snippet** — Name, body with merge fields

### Phase 6: Trigger Links

**UI Path:** Settings or Conversations > **Trigger Links** > **Add Link** — Create workflow: Trigger Link Clicked

### Phase 7: Number Pools

**UI Path:** Settings > Phone Numbers > **Number Pools** > Add Number Pool > Use for lead tracking

### Phase 8: Call Reporting & Messaging Analytics

**UI Path:** Dashboard > **Reporting** > **Call Report** | Settings > Phone Numbers > **Messaging Analytics**

---

## 2. Feature List Used

| Feature | Location (GHL Path) | Purpose |
|---------|---------------------|---------|
| LC Phone | Agency > Settings > Phone Integration | Native voice/SMS provider |
| Phone Numbers | Sub-account > Settings > Phone Numbers | Buy, manage, verify numbers |
| Snippets | Conversations > Snippets | Reusable SMS templates |
| Trigger Links | Settings / Automations | Link-click automation |
| Number Pools | Phone Numbers > Number Pools | Call source tracking |
| Call Report | Reporting > Call Report | Call analytics |
| Messaging Analytics | Phone Numbers | SMS delivery/opt-out |

---

## 3. Workflow Logic (Trigger → Action)

| Workflow | Trigger | Action(s) |
|----------|---------|-----------|
| Database Reactivation | Tag added / Contact added | Send SMS (snippet) |
| Abandoned Cart Recovery | Abandoned checkout | Send SMS reminder |
| Reputation / Review Request | Tag added (job done) | Send review request → Branch |
| Trigger Link Automation | Trigger link clicked | Send SMS, email, update contact |

---

## 4. Tags, Custom Values, and Pipelines

**Tags:** `job__complete`, `onboarded`, segment tags (implied)  
**Custom values:** `{{first_name}}`, `{{last_name}}` in snippets  
**Pipelines:** Not discussed

---

## 5. Business Outcomes Promised

Text deliverability, call tracking, database reactivation, abandoned cart recovery, reputation automation, call attribution, reduced manual work.

---

## 6. Reusable Snapshot Opportunity

A2P Opt-In Form, Reputation Management Workflow, Database Reactivation Workflow, Trigger Link + SMS, Abandoned Cart SMS, Number Pool Setup.
