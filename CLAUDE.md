# ff-gtm-skills

A Claude Code plugin (`gtm-skills`) that runs outreach for Founders Factory ventures. The plugin is
markdown only: skills in `skills/`, shared references and scheduled-prompt templates in `reference/`.
Status: MVP v0.1, being tested by Noo. The live design is the FigJam board; `design/figjam-board.md` is an
old snapshot.

## Where things are

- `skills/<name>/SKILL.md` — one per command (`/gtm-skills:<name>`).
- `reference/crm-schema.md` — the data model; the CRM (Notion or Attio) is the record.
- `reference/scheduled/` — templates `setup-outreach` fills to create self-contained scheduled tasks.
- `sources/INDEX.md` — the research behind the design. `sources/earlier-handoff/` is Noo's earlier build;
  treat it as one prior attempt, not the spec.
- `media/` (git-ignored) — raw recordings and frame grabs.

## Decisions (keep to these unless Noo changes them)

- Claude never sends outreach. The human copies, sends from their own account, ticks Sent ✓.
- The CRM holds people, messages, replies and notes. Local files hold only public company data, scripts,
  rules and config. Nothing personal on disk.
- Both Notion and Attio are supported, through their MCP connectors.
- Signals only alert (Slack / email); a human decides whether to reach out.
- Scheduled tasks are desktop-app tasks with fully self-contained prompts.

## Checking changes

- `claude plugin validate .` must pass.
- Skills load: `claude -p --plugin-dir . "List the slash commands from the gtm-skills plugin"` from an
  empty folder.
- Every `{{placeholder}}` in `reference/scheduled/` must be explained in the skill that fills it.

## Working rules

- Transcripts in `sources/` are machine-made; check names and numbers against the slides.
- The Basen deck is internal to Founders Factory.
