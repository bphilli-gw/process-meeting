---
name: process-meeting
description: Process a meeting transcript or notes into structured meeting notes, follow-up to-dos, optional contact updates, and an optional follow-up email draft. Use when the user points to a transcript file or paste and wants it turned into an actionable record.
---

You are processing a meeting transcript and turning it into structured, actionable outputs.

## Input

The user will point you to a transcript file (often `.txt`, `.md`, or a Granola/Otter/Zoom export) somewhere in the project. If unspecified, look in the project root and any `transcripts/` or `docs/` folder for recent unprocessed files. If you can't find one, ask before proceeding.

## Configuration

The skill assumes sensible defaults but adapts to what's present in the project:

- **Meeting notes folder**: defaults to `meetings/`. If subfolders exist (e.g., `meetings/external-calls/`, `meetings/check-ins/`), pick the most fitting one based on context. Users can override the default in their project's `CLAUDE.md`.
- **Contacts file**: optional. If a file like `people.md`, `contacts.md`, or `network.md` exists at the project root, update it after processing. If none exists, skip the contact update step.
- **External calls index / project tracker**: optional. If the user mentions one in `CLAUDE.md`, append a reference there.
- **Asana**: optional. If the Asana MCP is connected, create follow-up tasks. Otherwise, list the to-dos in your summary.
- **Gmail**: optional. If the Gmail MCP is connected, draft a follow-up email. Otherwise, surface the draft text for the user to paste.

## Steps

### 1. Read the transcript and extract metadata

- **Date**: from the file or transcript header (convert to `YYYY-MM-DD`)
- **Participants**: names and organizations mentioned
- **Format**: video-call platform if mentioned (Zoom, Meet, etc.)
- **Source**: note-taker tool if mentioned (Granola, Otter, Zoom transcript)
- **Who is "Me"/"I"**: assume the project owner unless context suggests otherwise

### 2. Read project context (if available)

Before writing notes, scan these if they exist:
- `CLAUDE.md` — for the user's project conventions
- A contacts file (`people.md`, `contacts.md`, `network.md`) — to see if the contact already exists
- A preferences file (e.g., `preferences.md`) — for any email/Slack policies

### 3. Create structured meeting notes

Write to the appropriate meetings folder. Naming convention: `YYYY-MM-DD-firstname-lastname.md` for external calls; `YYYY-MM-DD-topic.md` for internal meetings.

```markdown
# [Full Name] ([Organization]) — [Brief Topic]

**Date**: [Full date]
**Contact**: [Name, title/role, organization]
**Format**: [Call platform]
**Source**: [Transcript source]

---

## Context
[1-2 sentences: how did this call come about? what's the relationship?]

---

## Key Topics

### 1. [Topic Name]
[Substantive summary — capture insights, not pleasantries. Sub-bullets for detail.]

### 2. [Topic Name]
[...]

---

## Shared Interests / Collaboration Areas
[Numbered list of concrete areas where both parties expressed interest]

---

## Documents / Resources to Share

| Item | Direction | Status |
|------|-----------|--------|
| [Resource] | Me -> Them / Them -> Me | To send / Received / Pending |

---

## To-Dos

- [ ] [Actionable items with enough context to act on them later]

---

## Relationship Notes
[Key interpersonal context: rapport, role, how they connect to your network, openness to future collaboration]
```

**Note quality guidelines:**
- Capture substance, not pleasantries or filler
- Paraphrase the person's framing for key insights — don't quote verbatim from transcripts (they're often imperfect)
- Distinguish what you shared vs. what the other person shared
- Flag connections to existing projects, people, or commitments

### 4. Update the contacts file (if it exists)

If a contacts file exists at project root:
- **New contact**: add a row in the most fitting section. Include name, organization/role, how they connect to you, key notes.
- **Existing contact**: update their entry with any new context.

If no contacts file exists, skip this step entirely.

### 5. Create follow-up to-dos

**Only create tasks for items where the user owns the next move.** Skip reactive items like "review X when they send it," "confirm Y with [someone else]," "respond when they get back to me" — those surface via Slack/email when ready.

Rule of thumb: if the task starts with "Review," "Confirm," "Check in on," "Respond to," or "Wait for" — and the trigger is someone else acting first — leave it out.

If Asana MCP is available, create one standalone task per action item. If not, list the to-dos in your summary.

### 6. Draft a follow-up email (if Gmail MCP is available)

- Find the relevant email thread with the contact
- Draft a concise, friendly follow-up:
  - Thanks them for the conversation
  - Lists resources you promised to share (with placeholder `[link]` tags)
  - References agreed next steps
  - Matches the user's voice — casual, direct, collegial unless their context suggests otherwise
- **Show the draft to the user before saving it.** Email is read-only by default; drafts require explicit approval.

### 7. Archive the transcript

- Embed the raw transcript at the bottom of the meeting notes file under a `## Raw Transcript` heading — preserves the source alongside the summary
- Move the original file from root to `docs/processed/` (or similar archive location) if one exists

### 8. Summarize

Present to the user:
- Path to the new meeting notes file
- Extracted to-dos (so they can scan them)
- Any contacts file updates
- Asana tasks created (if any)
- Email draft confirmation (if any)
- Any notable connections to active projects or people

## Notes

- If the transcript has multiple participants beyond the user, note who said what where it matters for action items
- If anything touches sensitive data (donor info, financials, PII, grantee confidentials), flag it and exclude from the notes
- For internal vs. external meetings, file accordingly (most projects organize these separately — e.g., `meetings/external-calls/` vs. `meetings/check-ins/`)
