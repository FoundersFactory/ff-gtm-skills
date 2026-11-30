# ff-gtm-skills

A Claude Code plugin that gives a Founders Factory venture a working outreach system. Claude finds and
ranks target companies, maps the people inside them, and drafts personal messages and follow-ups into your
CRM (Notion or Attio). Each weekday it checks for replies and cancels follow-ups to anyone who has answered.
**Claude drafts; a human sends.** Your daily job is: copy the message, send it from your own account,
tick Sent ✓.

Status: MVP (v0.1). Built from Basen Health's outreach playbook, Asteroid's "Claude Code as the backend"
talk, and an earlier Notion-based research outreach loop. See [sources/INDEX.md](sources/INDEX.md).

## Install

In Claude Code (desktop app recommended, so the scheduled tasks can be created for you):

```
/plugin install gtm-skills --marketplace FoundersFactory/ff-gtm-skills
```

or in two steps:

```
/plugin marketplace add FoundersFactory/ff-gtm-skills
/plugin install gtm-skills@ff-gtm-skills
```

Connect what you'll use at claude.ai → Settings → Connectors: **Notion or Attio** (required), Gmail,
Google Calendar, Slack, and Claude in Chrome (for reading LinkedIn). Apollo or Exa help if you have them.

## Use

Open Claude Code in an empty folder for your venture (ideally its own git repo) and run, in order:

| Command | What it does | Writes |
|---|---|---|
| `/gtm-skills:init` | Reads your venture page, connects tools, builds the CRM, drafts ICP cards with account maps | `config/gtm.yaml`, `docs/venture.md`, `docs/targeting/icp-definition-*.md`, CRM tables |
| `/gtm-skills:company-prospecting` | Finds companies for each ICP card | `data/public/prospects/<date>-company-prospects.csv` |
| `/gtm-skills:ideate-targeting` | Finds public data and pressure points, ranks companies, groups them for in-person visits | `docs/targeting/initial-ranking.md`, `scripts/first_filter.py`, priorities in the CSV |
| `/gtm-skills:signals-and-events` | Picks signals that give a reason to write, sets up an alert-only monitor | `docs/signals/signals.md`, a scheduled task |
| `/gtm-skills:map-people` | Finds 3-5 people per top company and writes them to the CRM | CRM only |
| `/gtm-skills:setup-outreach` | Sets caps and follow-up gaps, learns each sender's voice, creates the scheduled tasks | `config/outreach.yaml`, `docs/outreach/`, `docs/scheduled/`, scheduled tasks |

Then it runs by itself:

| Scheduled task | When | Does |
|---|---|---|
| Daily outreach loop | weekdays 08:30 | spots replies (and cancels queued messages to people who answered), processes Sent ✓ ticks, refreshes due follow-ups, drafts new 3-message sequences, preps calls, sends a digest |
| LinkedIn reply check | weekdays 08:00, on the sender's computer | reads LinkedIn (read-only) in Chrome, ticks Replied ✓ |
| Weekly review | Fridays 15:30 | reply rates by ICP card, step and message feature; proposes which cards to kill and which rules to change |
| Signal monitor | weekdays 07:30 | alerts Slack / email when a watched signal fires; never contacts anyone |

Scheduled tasks run while the Claude desktop app is open; a missed run happens on next launch.

## How it's built

- **The CRM is the record.** People, messages, replies and call notes live in Notion or Attio. Only public
  company research, scripts and rules live in the venture's folder. Data model: [reference/crm-schema.md](reference/crm-schema.md).
- **One row per message**, tagged with its ICP card, step, hook and features, so the weekly review can see
  what gets replies.
- **Scheduled prompts are self-contained**: `setup-outreach` fills the templates in
  [reference/scheduled/](reference/scheduled/) with the venture's rules, voice and CRM IDs, and saves a
  copy in the venture's `docs/scheduled/` for review.
- **Safety:** Claude never sends outreach, never types into LinkedIn, never sends email except the digest
  and alerts, never deletes CRM records, never overwrites a human-edited draft or call notes.

## Repo layout

```
.claude-plugin/       plugin + marketplace manifests
skills/<name>/        one folder per command
reference/            shared CRM model, message rules, layout, scheduled prompt templates
sources/              research behind the design (transcripts, decks)
design/               design notes; the live design is the FigJam board
```
