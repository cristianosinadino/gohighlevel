# GHL Outcome Engine (GOE)

**AI-Structured Delivery Framework for GoHighLevel Agencies**

We do not build "funnels." We build **revenue systems**.

---

## What This Is

An AI-augmented knowledge system that enables small agencies to deploy measurable, repeatable, outcome-driven GoHighLevel implementations. Agents follow structured rules, naming conventions, state models, and KPI mappings—no chaos, guesswork, or feature bloat.

---

## Objectives

| Outcome | Definition |
|---------|------------|
| **Increased booked appointments** | More qualified leads converting to calendar slots |
| **Reduced no-shows** | Fewer missed appointments through reminders |
| **Automated lead follow-up** | Consistent touchpoints without manual effort |
| **Higher close rates** | Better qualification and nurture through pipeline |
| **Revenue visibility** | Clear attribution from lead source to closed deal |

**Outcome-first rule:** Before any implementation, identify the KPI we're moving, baseline the current state, set a target, trace our work to that number, and define how we validate the change.

---

## Architectural Philosophy

### Six Pillars

1. **Outcome > Features** — Every decision traces to a measurable business KPI
2. **Systems > Hacks** — Repeatable systems, not one-off workarounds
3. **Automation > Manual Work** — Reduce human touchpoints; manual tasks are failure points
4. **Templates > Custom One-Offs** — Package solutions as snapshots and templates
5. **Snapshots > Rebuilding** — Capture working configs; never rebuild from scratch
6. **Reusable Assets > Client-Specific Chaos** — Core logic stays consistent; only config layer varies

### System Layers

```
┌─────────────────────────────────────────────────────────────┐
│  LAYER 4: CLIENT-SPECIFIC                                   │
│  Branding, custom fields, industry tags, portal config      │
├─────────────────────────────────────────────────────────────┤
│  LAYER 3: TEMPLATE CONFIGURATION                            │
│  Pipeline stages, workflow triggers, funnel settings        │
├─────────────────────────────────────────────────────────────┤
│  LAYER 2: REUSABLE TEMPLATES & SNAPSHOTS                    │
│  Lead capture, nurture, appointment, close sequences        │
├─────────────────────────────────────────────────────────────┤
│  LAYER 1: FOUNDATION                                        │
│  Naming conventions, tag schema, pipeline model, KPI mapping│
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

**Source of truth:** CRM (contact/opportunity)  
**Tags** drive state and routing. **Custom values** drive workflow logic. **Pipelines** drive visibility.

Data flows one way: **Source → CRM → Workflows → Outcomes**.

---

## Documentation Structure

| Path | Purpose |
|------|---------|
| `docs/00-vision/` | **Why we build** — Product vision, core features, use cases, UX philosophy, success metrics |
| `docs/01-foundation/` | **Methodology and rules** — Objective, architecture, naming, KPI mapping, state model, best practices |
| `docs/02-systems/` | **Implementation standards** — Lead capture, pipeline, automation, voice, SMS, Phase 1 system specs |
| `docs/03-snapshots/` | **Packaging strategy** — Snapshot creation and reuse |
| `docs/04-how-to/` | **Tactical execution** — Implementation guides by feature (calendars, phone, etc.) |
| `docs/05-official-docs/` | **Raw ingestion** — Fetched GHL help pages |
| `memory/` | **Capability + constraints** — Plan limits, pricing, niche decisions |

**Phase 1 system specs:** `docs/02-systems/SYSTEM__*__SPEC.md` — 14 systems (Smart Tagging, Funnel, SMS, Calendar, Reminder, No-Show, Missed Call, AI Voice, Pipeline, Estimate, Quote Follow-up, Pre-Qual, Review, Call Tracking).

---

## Using MCP to Fetch GHL Help Content

The project uses **MCP (mcp_web_fetch)** to ingest content from [help.gohighlevel.com](https://help.gohighlevel.com). Every ingestion produces **raw docs** (05-official-docs) and a **structured implementation guide** (04-how-to).

### Prompt to Ingest a Single Page

```
Ingest this GHL help page into our docs: https://help.gohighlevel.com/support/solutions/articles/[ARTICLE_ID]
```

### Prompt to Ingest Page + Related Articles

```
Explore this GHL help section and ingest it plus related articles: [URL]
```

### What Happens After You Run the Prompt

1. **Fetch** — Agent uses `mcp_web_fetch` with the provided URL and extracts main article content (headings, steps, tables).

2. **Save Raw Content** — Saved to `/docs/05-official-docs/<slug>.md`  
   - Slug from article title (e.g., `setup-email-phone-sms.md`)  
   - Clean markdown; preserve structure.

3. **Create Implementation Guide** — Convert to structured 6-section format and save to `/docs/04-how-to/<feature>/IMPLEMENTATION.md`  
   - Infer feature folder from content (e.g., `calendars`, `phone-system`, `email-sms`).

4. **Update Indexes**  
   - Add row to `/docs/04-how-to/INDEX.md`: `| Feature | File | Use When |`  
   - Add row to `/docs/05-official-docs/GHL-HELP-INDEX.md`: `| Feature | Source URL | 05-official-docs | 04-how-to |`

5. **Optional: Related Articles** — If you said "ingest plus related articles," agent discovers links from the page, fetches each once, and repeats steps 2–4 for new content. Depth: one level only.

### Implementation Guide Format (6 Sections)

Every guide includes:

1. **Step-by-step instructions** — Numbered phases; explicit UI paths (e.g., `Settings > Phone Numbers > Add Number`)
2. **Feature list** — Table: Feature | Location (GHL path) | Purpose
3. **Workflow logic** — Table: Workflow | Trigger | Action(s)
4. **Tags, custom values, pipelines** — What's used
5. **Business outcomes** — Table: Outcome | Description
6. **Reusable snapshot opportunity** — What can be packaged

### Workflow Reference

See **`ingest-ghl-help.md`** for full agent instructions. See **`extract-youtube-audio.md`** for the equivalent YouTube-to-guide workflow.

---

## What Agents Do With Every Prompt

Agents operating in this project (per `.cursorrules`) follow this behavior on **every** prompt:

### Before Building or Answering Implementation Questions

1. **Review vision first** — Read `/docs/00-vision/` (product vision, core features, use cases, UX, success metrics)
2. **Load context** — OBJECTIVE.md, ARCHITECTURE.md, STATE-MODEL.md, memory/
3. **Consult reference docs** — Check 04-how-to INDEX and 05-official-docs GHL-HELP-INDEX before answering GHL setup questions

### Before Building Anything

- **Ask:** "What outcome are we solving?"
- **Define** success metric before building
- **Align** with STATE-MODEL — use explicit states; no implicit assumptions
- **Recommend** snapshot packaging if reusable
- **Avoid** unnecessary complexity, feature creep, UI-first design

### When Creating Workflows

- Define **Trigger**, **Primary KPI**, **Failure scenario**, **Tagging logic**
- Every automation MUST: add at least one smart tag, update opportunity status (when applicable), log an internal note

### When Creating Funnels

- Define **Conversion goal**, **Tracking plan**, **Attribution logic**

### When Creating AI Voice Agents

- Define **Data capture mapping**, **CRM field mapping**, **Post-call workflow trigger**

### Naming and Standards

- Enforce format `SYSTEM__FUNCTION__VERSION` — no vague names
- Reference NAMING-CONVENTIONS.md, KPI-MAPPING.md, AUTOMATION-STANDARDS.md
- Ensure Starter plan compatibility (memory/pricing-model.md)

### Anti-Patterns (Never Do)

- Build without defined KPI
- Create workflows without failure paths
- Use single-word or vague names
- Build funnels without conversion goals
- Create voice agents without field mapping
- Skip tagging or internal notes on automations
- Add features without outcome justification
- Build UI before logic

---

## Key Conventions

### Naming

**Format:** `SYSTEM__FUNCTION__VERSION`  
**Example:** `LEAD__WEBFORM__CAPTURE__V1`, `APPT__REMIND__24H__V1`

### Tags

**Format:** `domain__type__value`  
**Examples:** `lead__source__webform`, `appt__status__booked`, `close__outcome__won`

### Automation Requirements

Every workflow must define: **Trigger**, **Primary KPI**, **Failure scenario**, **Tagging logic**, **Internal note**.

---

## Quick Links

- [Product Vision](docs/00-vision/PRODUCT-VISION.md)
- [Core Features & Phase 1 Systems](docs/00-vision/CORE-FEATURES.md)
- [State Model](docs/01-foundation/STATE-MODEL.md)
- [How-To Index](docs/04-how-to/INDEX.md)
- [GHL Help Index](docs/05-official-docs/GHL-HELP-INDEX.md)

---

## License

Public repository for AI consumption and community use.
