# process-meeting

A Claude Code / Claude Cowork skill that turns a meeting transcript or notes into:

- A structured meeting-notes Markdown file
- A list of follow-up to-dos (with optional Asana task creation)
- Updates to a contacts file (if you maintain one)
- A draft follow-up email (if the Gmail MCP is connected)

Originally built for the GiveWell research workflow; generalized for sharing.

## Install (Claude Code)

User-level (available in every project):

```bash
mkdir -p ~/.claude/skills/process-meeting
cp SKILL.md ~/.claude/skills/process-meeting/
```

Project-level (only available in this repo):

```bash
mkdir -p .claude/skills/process-meeting
cp SKILL.md .claude/skills/process-meeting/
```

Restart Claude Code and the skill becomes available.

## Install (Claude Cowork)

Once Cowork supports custom skills (enabled by your admin), drop `SKILL.md` into your Cowork skills folder.

## Usage

In a Claude Code or Cowork session in the project folder where you keep meeting notes:

```
/process-meeting transcripts/2026-05-21-jasmine-daly.txt
```

Or just describe the file in plain language:

```
process the transcript I dropped in the root
```

## What it does

1. Reads the transcript and extracts date, participants, format, source
2. Reads relevant project context (CLAUDE.md, contacts file, preferences)
3. Writes structured meeting notes to your meetings folder
4. Updates your contacts file if one exists
5. Surfaces follow-up to-dos (creates Asana tasks if the MCP is connected)
6. Drafts a follow-up email (if Gmail MCP is connected — shows you the draft before saving)
7. Archives the original transcript

## Configuration

The skill uses sensible defaults but adapts to your project:

| Setting | Default | How to override |
|---------|---------|-----------------|
| Meeting notes folder | `meetings/` (with subfolders if present) | Mention preferred path in your `CLAUDE.md` |
| Contacts file | Auto-detects `people.md`, `contacts.md`, or `network.md` | Point to a different filename in `CLAUDE.md` |
| Asana integration | On if Asana MCP connected | Disconnect MCP to disable |
| Gmail integration | On if Gmail MCP connected | Disconnect MCP to disable |

For more involved customization, edit `SKILL.md` directly — it's a single Markdown file.

## Optional integrations

- **Asana MCP**: lets the skill create follow-up tasks automatically. Without it, to-dos are listed in the final summary for you to act on.
- **Gmail MCP**: lets the skill draft a follow-up email. Without it, the draft text is printed for you to copy.

Both are optional — the skill works without either.

## Customizing the note format

The default template captures:
- Context for the call
- Key topics with substantive summaries
- Shared interests / collaboration areas
- Resources to share (with direction + status)
- To-dos
- Relationship notes

Edit `SKILL.md` to match your team's conventions — voice, section names, level of detail.

## Credits

Built by Brendan Phillips, AI Integration Lead at GiveWell.
