# CRM sections for scheduled prompts

`setup-outreach` and `signals-and-events` paste ONE of these into `{{crm_section}}`, with real IDs from
`config/gtm.yaml`.

---

## Notion version

```
CRM: Notion. Load the Notion tools first with ToolSearch, query "notion fetch query data sources update page create pages" (load fetch, query-data-sources, update-page, create-pages in one call). If Notion can't be reached, retry once; if it still fails, send the failure note described under DIGEST and stop.
Fetch each data source's schema first and use the exact column names it returns.
- COMPANIES: {{companies_id}}
- PEOPLE: {{people_id}}. Columns: Name, Company, Role, Account role, Angle, ICP card, Priority, Owner, Channel, Email, LinkedIn URL, Connected?, Stage, Last contacted, Call date, Skip, Sent ✓, Replied ✓, Next message (relation to the ONE message due now), Messages, Message to send (rollup, read-only, can't be filtered).
- MESSAGES: {{messages_id}}. Columns: Message (title "<Step> – <Name>"), Person, Step, Status, Owner, Channel, Due, Sent on, Draft, Hook, ICP card, Features, Replied.
- Sender user IDs for people fields: {{crm_users}}
- Reply gists, call prep and call notes live in the PEOPLE page body under dated headings.
- Per-sender views: {{views}}
```

---

## Attio version

```
CRM: Attio. Load the Attio tools first with ToolSearch, query "attio records list search create update note task" (load list-records, search-records, create-record, update-record, create-note, and if messages are tasks: list-tasks, create-task, update-task). If Attio can't be reached, retry once; if it still fails, send the failure note described under DIGEST and stop.
Check the object and attribute definitions first (list-attribute-definitions) and use the exact attribute slugs they return.
- COMPANIES: Attio Companies object. Custom attributes: ICP card, Priority, Why.
- PEOPLE: Attio People object. Custom attributes: Account role, Angle, ICP card, Priority, Owner, Channel, Connected?, Stage, Last contacted, Call date, Skip, Sent ✓, Replied ✓.
- MESSAGES: {{messages_id}}
  If this is the custom object "Outreach messages": attributes Person (record reference), Step, Status, Owner, Channel, Due, Sent on, Draft, Hook, ICP card, Features, Replied. A person's "Next message" is their one message with Status To send.
  If this is "attio-tasks": one task per message, linked to the person, deadline = Due, assignee = Owner, content laid out as
    <Step> · <Channel> – <Person> (<Company>, <Role>)
    Status: <Status> · ICP: <card> · Hook: <one line + link>
    ---
    <draft>
    ---
  A completed task = Sent ✓. A task containing "skip" = Skip. Change Status by editing the Status line.
- Workspace member IDs for owners: {{crm_users}}
- Reply gists, call prep and call notes are Attio notes on the person, titled with the date.
- Per-sender views: {{views}}
```
