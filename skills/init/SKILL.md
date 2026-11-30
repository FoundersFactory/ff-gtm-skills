---
name: init
description: Set up a venture for outreach. Connects tools, builds the CRM (Notion or Attio), reads what the venture does and drafts its first ICP cards with account maps. Run this first, from the venture's own folder.
argument-hint: "[venture notion page or doc url]"
---

# /gtm-skills:init

You are setting up the Founders Factory outreach system for one venture. Work in the current folder:
it becomes the venture's GTM workspace. Read these before starting:
- `${CLAUDE_PLUGIN_ROOT}/reference/workspace-layout.md` (what goes where)
- `${CLAUDE_PLUGIN_ROOT}/reference/crm-schema.md` (what to build in the CRM)

Talk to the user in plain words. Ask one group of questions at a time. If `config/gtm.yaml` already
exists, say so, show what's there, and ask whether to change it or stop.

## 1. The venture

Ask for: venture name, one or two lines on what it sells, and a link to the venture's Notion page or doc
(the argument, if given). Read that page with the Notion connector (or WebFetch if it's public).
Write `docs/venture.md`: what they sell, to whom, the problem it solves, proof so far, what they can
offer a prospect (free pilot, demo, a summary of research), and open questions. Show it; ask for fixes.

## 2. Connectors

Find out which tools this session has. Use ToolSearch with keywords, one call per group:
- CRM: "notion fetch query create page", "attio record list"
- Email and calendar: "gmail search thread draft", "calendar list events"
- Output: "slack send message"
- Browser: "claude in chrome tabs navigate"
- Data (optional): "apollo", "exa search", "clay"

Report a short table: tool, connected yes/no, what it's used for. For anything missing that they want,
tell them to add it at claude.ai → Settings → Connectors (or `claude mcp add` for local servers), then
re-run init. Claude in Chrome is only needed for reading LinkedIn.

Then ask:
- **CRM:** Notion or Attio? (Both work. Recommend the one the team already lives in.)
- **Senders:** name and email of each person who will send messages, and whether they are on LinkedIn.
- **Alerts and digest go to:** a Slack channel, email, or both.
- **Timezone** (default Europe/London).

## 3. Build the CRM

Follow `crm-schema.md` for the chosen CRM exactly. Before creating anything, list what you will create
and where, and wait for a yes. Fetch the schema back after creating it and check every field exists.
If something can't be created through the connector (e.g. Notion views, Attio custom objects), say so
and give the user the exact manual steps; use the documented fallback.

Write `config/gtm.yaml`:

```yaml
venture: <name>
timezone: Europe/London
senders:
  - name: <name>
    email: <email>
    linkedin: true
    crm_user: <notion user id / attio member id>
crm:
  kind: notion | attio
  # ids and urls of everything created, per crm-schema.md
outputs:
  slack_channel: <#channel or null>
  email_to: [<emails>]
connectors: [notion, gmail, calendar, slack, chrome]   # what was found
```

## 4. ICP cards

Launch one subagent (Agent tool, general-purpose) with this brief, filled in:

> Read `docs/venture.md` and the venture page <url>. Propose 2 to 4 ideal customer profiles (ICPs) for
> <venture>. For each, use web search to check it's real: name 5 example companies with links. For each
> ICP, map the people inside a target company we'd need to reach: 3 to 5 roles, what each cares about,
> and the angle to take with each (e.g. money and risk for finance, workload for the hands-on team,
> "no IT project" for IT). Note who is likely the champion and who the blocker. Also list: why now
> (pressures, deadlines, regulation), knock-outs (who to exclude), and how we'd know this ICP is wrong
> (e.g. most replies say "not interested"). Return each ICP in the card format below. Don't invent
> facts; mark guesses as guesses.

Card format, one file each, `docs/targeting/icp-definition-<n>.md`:

```markdown
# ICP <n>: <short name>
Status: trial            # trial | live | killed
## Who
## Why now
## Size and geography
## Knock-outs
## Account map
| Role | What they care about | Our angle | Champion / blocker |
## Example companies
## Signals that give us a reason to write
## Kill criteria
## Results
(filled by the weekly review)
```

Show the cards. Ask the user to cut, merge or edit. They are meant to be killed or changed on data later.

## 5. Finish

Commit the new files if this is a git repo (ask first).

## Next

Ask the user one question (with the AskUserQuestion tool if available): "Next is
`/gtm-skills:company-prospecting`, which finds companies for each ICP card. Run it now?" with the options
**Run it now** and **Later**. If they pick Run it now, start it straight away with the Skill tool
(skill `gtm-skills:company-prospecting`). If Later, remind them of the command and stop.
