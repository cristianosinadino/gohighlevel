# GHL Help Docs — Ingest & Index

**Usage:** Provide a starting URL from help.gohighlevel.com. The agent fetches the page, saves content locally, creates an implementation guide in 04-how-to, and updates the index. Every learning lesson produces both raw docs (05-official-docs) and a structured guide (04-how-to).

---

## How to Run

### Ingest single page (always creates 04-how-to implementation guide)
```
Ingest this GHL help page into our docs: https://help.gohighlevel.com/support/solutions/articles/155000005058-getting-started-setup-email-phone-and-sms
```

### Ingest page + related articles
```
Explore this GHL help section and ingest it plus related articles: [URL]
```

---

## Agent Instructions

When the user provides a GHL help URL to ingest:

### 1. Fetch the Page
- Use `mcp_web_fetch` with the provided URL
- Extract the main article content (body text, headings, steps, tables)

### 2. Save Locally
- Save to `/docs/05-official-docs/<slug>.md`
- **Slug:** Derive from article title (e.g., "Getting Started - Setup Email, Phone, and SMS" → `setup-email-phone-sms.md`)
- **Format:** Clean markdown; preserve structure (headings, lists, steps, tables)

### 3. Discover Related Links
- Parse the fetched page for "Articles in this Folder" and "Related Articles"
- Extract URLs and titles from those sections

### 4. Create Implementation Guide (04-how-to) — Required
- Convert the content to the standard 6-section format (see `extract-youtube-audio.md` output format)
- Save to `/docs/04-how-to/<feature>/IMPLEMENTATION.md` (infer feature from content, e.g., `email-phone-sms`, `calendars`)
- Update `/docs/04-how-to/INDEX.md` with the new guide row
- **Every learning lesson produces a 04-how-to file** — agents consult both 05-official-docs (raw) and 04-how-to (structured guides)

### 5. Update GHL-HELP-INDEX.md
- Add a row: `| Feature | Source URL | 05-official-docs | 04-how-to |`
- Feature = article title or short descriptor
- Source URL = the URL you fetched
- 05-official-docs = relative path, e.g. `05-official-docs/setup-email-phone-sms.md`
- 04-how-to = relative path, e.g. `04-how-to/email-phone-sms/IMPLEMENTATION.md`

### 6. Optional: Ingest Related Articles
- If user said "ingest plus related articles": fetch each discovered URL, save locally, create 04-how-to if new feature, add to index
- **Depth:** One level only (don't recursively follow links from related articles) to avoid runaway crawl

---

## Local File Naming

- Use lowercase, hyphens, no special chars
- Examples: `setup-email-phone-sms.md`, `bulk-sms-contacts.md`, `calendar-booking.md`

---

## When Answering GHL Questions

- Consult `/docs/05-official-docs/GHL-HELP-INDEX.md` first
- Prefer `/docs/04-how-to/<feature>/IMPLEMENTATION.md` for structured "how to" steps (same format as YouTube-derived guides)
- Use `/docs/05-official-docs/` for raw source when detail is needed
- If not in index, fetch on demand with `mcp_web_fetch` (and consider ingesting for next time)
