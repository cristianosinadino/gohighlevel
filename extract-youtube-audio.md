# YouTube Tutorial → GHL Implementation Guide

**Usage:** Provide one or more YouTube URLs. The agent extracts transcripts, merges them (accounting for overlap), converts to a structured implementation guide, saves to `04-how-to/<feature>/`, and updates the index.

**Standard output:** Every learning lesson (YouTube or GHL help) produces a file in `04-how-to` — the canonical place for implementation guides.

---

## How to Run

### Single video
```
Convert this GHL tutorial into an implementation guide: https://www.youtube.com/watch?v=VIDEO_ID
```

### Multiple videos (playlist — same feature, in sequence)
```
Convert these GHL tutorials into an implementation guide: https://youtube.com/watch?v=abc, https://youtube.com/watch?v=def, https://youtube.com/watch?v=ghi
```

Use comma-separated URLs when videos teach the same feature in sequence. Overlap between videos is merged and deduplicated.

---

## Agent Instructions

When the user provides YouTube URL(s) for a GHL tutorial:

### 0. Parse Input
- **One URL:** Process as single video
- **Multiple URLs (comma-separated):** Process as ordered playlist; merge transcripts before converting

---

### 1. Extract Transcript(s)

**Single URL:**
- Run: `yt-dlp --write-auto-sub --skip-download -o "/tmp/ghl_tutorial" "<VIDEO_URL>"`
- Read the `.en.vtt` file and extract plain text (strip timestamps, deduplicate lines)

**Multiple URLs:**
- For each URL, run: `yt-dlp --write-auto-sub --skip-download -o "/tmp/ghl_tutorial_N" "<VIDEO_URL>"` (N = 1, 2, 3...)
- Extract plain text from each `.en.vtt`

**Fallback (captions unavailable):** Download audio with `yt-dlp -x --audio-format mp3`, transcribe with Whisper. If transcription fails (music-heavy, unclear), note the limitation and proceed with best-effort from title + web search.

---

### 2. Merge (Multiple URLs Only)

- Concatenate transcripts in video order
- **Deduplicate overlap:** When the same step or explanation appears across videos, keep the most complete version. Look for recap phrases ("as I showed in the last video", "we covered this earlier", "let's do that again") and remove redundant content
- If near-identical text blocks appear (same UI path, same step), keep one; prefer the later video's version (usually more refined)
- Output: one consolidated transcript for conversion

---

### 3. Convert to Implementation Guide

- Role: GoHighLevel implementation expert in an outcome-driven framework
- Parse the (single or merged) transcript and produce a structured guide

---

### 4. Output Format

**Header (required)**
- Source: video title(s), URL(s) — list all if multiple
- Feature name: e.g., `phone-system`, `calendars`, `lead-capture`
- Related 02-systems doc: e.g., `SMS-EMAIL-STANDARDS`

**Sections (all 6 required)**

1. **Step-by-step implementation instructions**
   - Numbered phases with sub-steps
   - **UI navigation is critical:** Use explicit paths (e.g., Agency View → Settings → Phone Integration, Sub-account → Settings → Phone Numbers → Add Number). Include menu names, section names, and button labels. Format as `Location > Section > Action`
   - Example: `Settings > Phone Numbers > Add Number > Add phone number used for SMS and calls`

2. **Feature list used** — Table: Feature | Location (GHL path) | Purpose

3. **Workflow logic** — Table: Workflow | Trigger | Action(s)

4. **Tags, custom values, pipelines** — List what's mentioned; if none, state "None mentioned"

5. **Business outcomes promised** — Table: Outcome | Description

6. **Reusable snapshot opportunity** — Table: Snapshot | Contents | Use case

**Format rules**
- Remove filler, hype, repeated CTAs
- Use tables for structured data
- Follow framework naming (SYSTEM__FUNCTION__VERSION) when examples given
- Map to framework outcomes (appointments, no-shows, follow-up, close rate, revenue visibility)

---

### 5. Save and Index

- Save to `/docs/04-how-to/<feature>/IMPLEMENTATION.md`
- Infer feature folder from content (e.g., phone-system, calendars, pipelines, automations)
- Create or update `/docs/04-how-to/INDEX.md` with the new guide row

---

### 6. If Transcription Fails

- Note the limitation in the doc
- Infer from title + web search
- Mark inferred content with "(inferred)" where applicable

---

## Reference: yt-dlp Commands

```bash
# Single video
VIDEO_URL="https://www.youtube.com/watch?v=YOUR_VIDEO_ID"
yt-dlp --write-auto-sub --skip-download -o "/tmp/ghl_tutorial" "$VIDEO_URL"

# Multiple videos (loop)
for i in 1 2 3; do
  VIDEO_URL="https://www.youtube.com/watch?v=VIDEO_${i}_ID"
  yt-dlp --write-auto-sub --skip-download -o "/tmp/ghl_tutorial_$i" "$VIDEO_URL"
done

# Fallback: download audio for Whisper
yt-dlp -x --audio-format mp3 -o "~/Downloads/%(title)s.%(ext)s" "$VIDEO_URL"
```
