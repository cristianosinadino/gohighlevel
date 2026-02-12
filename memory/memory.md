# GHL Implementation Framework — Memory

> **Purpose:** Persistent context for all AI agents working in this project. Update when facts change.

---

## Plan Comparison Summary

### Starter Plan — $97/mo
- **Sub-accounts:** Up to 3
- **API:** Basic API access (per official GHL 2025)
- **White-label:** Limited; requires DNS setup
- **Includes:** Workflow, Campaign, SMS, Email, Pipelines, Funnels, Calendars, Forms, Surveys, Call Tracking, Reputation, CRM, Integrations
- **Rebilling:** No — agency absorbs all usage costs

### Unlimited Plan — $297/mo
- **Sub-accounts:** Unlimited
- **API:** Basic API access (integrate with anything)
- **White-label:** Branded desktop app; custom domains; full branding control
- **Everything in Starter +** Memberships, unlimited sub-accounts
- **Rebilling:** Yes — pass usage costs to clients with markup (on Agency Pro / SaaS Pro)

### SaaS Pro — $497/mo
- **Everything in Unlimited +**
- **SaaS Mode** — Auto sub-account creation
- **Rebilling** — Set your own markup; rebilling on Conversation AI
- **API:** Full API access

---

## Usage-Based Costs (Apply to All Plans)

| Resource | Approx. Cost |
|----------|--------------|
| **SMS** | ~$0.0079/segment |
| **MMS** | ~$0.02/message |
| **Outbound calls** | ~$0.018/min |
| **Inbound calls** | ~$0.0085/min |
| **LC Email** | ~$0.675/1,000 emails |
| **Conversation AI** | Usage-based |
| **Voice** | Usage-based |
| **Phone numbers** | Monthly + usage |
| **Dedicated IP** | Extra |
| **A2P 10DLC** | Brand + campaign registration (required for US business texting) |

---

## SaaS Mode Implications

- **Only on SaaS Pro**
- Enables automatic sub-account creation (e.g., on signup)
- Recurring revenue model — charge clients; GHL charges you
- Rebilling with markup on usage (SMS, Voice, etc.)
- Full API for programmatic control

---

## Sub-Account Structure Rules

- **Sub-account** = Client account = Location
- Each sub-account: isolated contacts, funnels, calendars, pipelines
- Agency account = parent; manages all sub-accounts
- **Starter:** Max 3 sub-accounts
- **Unlimited:** No limit
- **SaaS Pro:** Auto-create via API/SaaS mode

---

## Portal Limitations

- **Starter:** Limited white-label; clients may see GHL branding
- **Unlimited:** Full white-label; custom domain; branded desktop app
- **SaaS Pro:** White-label mobile app; full control
- Portal = client-facing access; configurable per sub-account

---

## API Limitations

| Plan | API Access |
|------|------------|
| **Starter** | Basic API (per 2025 GHL — verify current) |
| **Unlimited** | Basic API — sub-account creation, snapshots, users, custom integrations |
| **SaaS Pro** | Full API — advanced automation, SaaS workflows |

**Note:** API capabilities evolve. Check [GHL Developers](https://developers.gohighlevel.com/) for current limits.

---

## Trial & Billing

- **Standard trial:** 14 days
- **Extended trial:** 30 days (via some partner/affiliate links)
- **Annual:** ~17–20% savings
- **Upgrade/downgrade:** Seamless; data migrates; proportional billing on upgrade

---

## Key Constraints for Implementation

1. **Starter clients** — Limit 3 sub-accounts; no rebilling; limited white-label
2. **Usage costs** — Always budget SMS, voice, email; pass-through on SaaS Pro
3. **A2P 10DLC** — Required for US business SMS; budget registration + campaign fees
4. **API-dependent builds** — Require Unlimited minimum; full automation needs SaaS Pro for advanced use cases
