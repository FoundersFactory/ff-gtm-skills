# CRM data model

The CRM is the record. People, messages, replies and call notes live there, not in local files. The
venture's repo holds only public company research, scripts, rules and weekly write-ups.

Two CRMs are supported, both through their MCP connector: **Notion** and **Attio**. The model below is
written once; the sections after it say how each CRM holds it. `config/gtm.yaml` records which CRM a
venture uses and the IDs of everything created.

## The model

### Companies
One row per target company.

| Field | Type | Notes |
|---|---|---|
| Name | title | |
| Website | url | |
| ICP card | select | file name of the ICP card it matched, e.g. `icp-definition-1` |
| Priority | number | 0-100 from the filter script |
| Why | text | one line on why this company, with source link |
| Location | text | city / region, for road trips |
| People | relation -> People | |

### People
One row per person.

| Field | Type | Notes |
|---|---|---|
| Name | title | |
| Company | relation -> Companies | |
| Role | text | job title |
| Account role | select | which role in the ICP account map (e.g. Finance, Operations, IT, Innovation, Hands-on team) |
| Angle | text | what this role cares about; the pitch for them |
| ICP card | select | copied from the company |
| Priority | select | High / Medium / Low |
| Owner | select | the sender's name |
| Channel | select | LinkedIn / Email |
| Email | email | |
| LinkedIn URL | url | |
| Connected? | multi-select | `Yes - <Owner>` per sender who is connected |
| Stage | select | To contact, Draft ready, Contacted, Followed up, Replied, Booked call, Talked, Not now, Dead |
| Last contacted | date | |
| Call date | date | |
| Skip | checkbox | human ticks to drop someone |
| Sent ✓ | checkbox | human ticks after sending the Next message |
| Replied ✓ | checkbox | human ticks if they replied somewhere Claude can't see |
| Next message | relation -> Messages | the ONE message due now, else empty |
| Messages | relation -> Messages | all messages for this person |
| Message to send | rollup (Notion only) | Next message -> Draft, so the text shows in the People table |

Page body (Notion) or notes (Attio) hold: reply gists ("Reply <date>"), call prep ("Call prep <date>"),
and the human's call notes ("Call notes <date>"). Claude never overwrites call notes.

### Messages
One row per message, past and future. This is what the weekly review learns from.

| Field | Type | Notes |
|---|---|---|
| Message | title | `<Step> – <Person name>` |
| Person | relation -> People | |
| Step | select | Connection note, First message, Follow-up 1, Follow-up 2, Reply |
| Status | select | Queued (drafted for later), To send (due now), Sent, Cancelled (they replied first), Skipped |
| Owner | select | sender |
| Channel | select | LinkedIn / Email |
| Due | date | earliest day it may go out |
| Sent on | date | |
| Draft | text | the message; humans may edit it |
| Hook | text | one line on why this message, with source link |
| ICP card | select | copied from the person |
| Features | multi-select | filled when drafted: `under-30-words`, `30-60-words`, `60+-words`, `warm-opener`, `mutual-tie`, `researched-fact`, `question-ask`, `offer` |
| Replied | checkbox | set when a reply arrives after this message was sent |

**Key rule:** a person's Next message is set only when exactly one message is due (`To send`, Due <=
today). That keeps each sender's "to send" view a clean to-do list.

## Notion

`init` creates, under a parent page the user picks (default: a new page "GTM"):
- three databases: **Companies**, **People**, **Messages**, with the fields above;
- relations created from the child side so the paired column appears on both tables (create
  Messages.Person first, then it shows up as People.Messages; same for People.Company);
- the rollup `Message to send` on People (Next message -> Draft, show original);
- one view per sender on People: filter `Owner = <name>`, `Next message is not empty`,
  `Sent ✓ is unchecked`; sort by Priority; show Name, Company, Role, Channel, Message to send (wide),
  Sent ✓, Replied ✓, LinkedIn URL, Email.

Known quirks: rollups can't be filtered in Notion queries (query Messages directly instead); the Notion
connector sometimes returns 404 on a page it could read seconds earlier, so retry once before failing.

## Attio

Attio already has **Companies** and **People** objects. `init`:
- adds the custom attributes above that don't exist yet (on People: Account role, Angle, ICP card,
  Priority, Owner, Channel, Connected?, Stage, Last contacted, Call date, Skip, Sent ✓, Replied ✓;
  on Companies: ICP card, Priority, Why);
- creates a custom object **Outreach messages** with the Messages fields and a record reference to
  People. If the connector can't create custom objects, fall back to **Attio tasks**: one task per
  message, linked to the person, deadline = Due, assignee = Owner, and the task content laid out as:

  ```
  <Step> · <Channel> – <Person> (<Company>, <Role>)
  Status: <Status> · ICP: <card> · Hook: <one line + link>
  ---
  <draft>
  ---
  ```
  Ticking the task = Sent ✓. Writing "skip" in the task = Skip.
- creates a saved view (or list) per sender equivalent to the Notion view.

Attio has no rollup, so the per-sender view lists Messages with Status `To send` instead of People.

## IDs in config

`init` writes what it created to `config/gtm.yaml` under `crm:`, e.g.

```yaml
crm:
  kind: notion            # or attio
  parent_page: <url>
  companies: <data source / object id>
  people: <id>
  messages: <id>          # or "attio-tasks"
  views:
    Noo: <url>
```

Scheduled prompts are generated from these IDs, so re-run `/gtm-skills:setup-outreach` after changing them.
