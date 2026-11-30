---
name: map-people
description: For the top-priority companies, find the 3-5 people behind each ICP's account map (e.g. finance, the hands-on team, IT) and write them and their companies into the CRM. Nothing personal is stored locally.
argument-hint: "[how many companies]"
---

# /gtm-skills:map-people

One contact per company is not enough. Basen maps about five people per hospital across management,
the hands-on team, IT and innovation, and gives each role its own angle. This skill does that for the
top companies and writes everyone straight into the CRM.

Read first: `config/gtm.yaml` (CRM kind and IDs, senders), `${CLAUDE_PLUGIN_ROOT}/reference/crm-schema.md`,
the ICP cards (their **Account map** tables), and the newest prospects CSV. If no company has a
`priority`, suggest `/gtm-skills:ideate-targeting` first, or ask whether to go by list order.

## 1. Ask

- How many companies (default: top 30 by priority, skipping rows with `in_crm` set).
- How to split them between senders (default: balance by count, keep a cluster with one sender,
  and give a company to whoever is already connected there).

## 2. Companies into the CRM

Load the CRM tools with ToolSearch ("notion query create update page" or "attio record").
For each chosen company, find it in the CRM Companies table first (by website or name); create it only
if missing. Fill Name, Website, ICP card, Priority, Why (`why` + `priority_reason` + source link),
Location. Then set `in_crm` to `yes` in the CSV for those rows.

## 3. Find the people (subagents in parallel)

Split companies into batches of 5 and launch up to 4 subagents at a time (Agent tool, general-purpose).
Brief:

> For each company below, find the people who hold these roles: <account map roles from its ICP card,
> with what each cares about>. Use, in this order: Apollo (if available; load with ToolSearch), the
> company's website (team, leadership, press pages), web search, and LinkedIn **read-only** through
> Claude in Chrome if available (search people at the company; never click Connect, Follow or Message,
> never type into LinkedIn, stop if a sign-in page appears). For each person return: name, job title,
> which account-map role they fill, LinkedIn URL, work email only if Apollo or a public page gives it
> (never guess an email pattern), and one line on the angle to take with them given their role and
> anything they've said publicly (with link). Aim for 3-5 people per company; say which roles you
> couldn't fill. Professional public information only.
>
> Companies: <name, website, ICP card, why>

## 4. People into the CRM

For each person: check the CRM for an existing record (LinkedIn URL, email, or name + company); skip
duplicates. Create People rows with: Name, Company (relation), Role, Account role, Angle, ICP card,
Priority (High if the company is in the top 10 or a warm contact, else Medium), Owner (from the split),
Channel (LinkedIn if they have a LinkedIn URL, else Email), Email, LinkedIn URL, Stage `To contact`.
Never write people to local files.

## 5. Report

Companies done, people added per role, roles that were hard to fill (a sign the account map may be
wrong), and people per sender.

## Next

If `docs/scheduled/` already has a daily outreach prompt, outreach is already set up: tell the user the
next daily run will draft messages for these people, and stop.

Otherwise ask the user one question (with the AskUserQuestion tool if available): "Next is
`/gtm-skills:setup-outreach`, which sets how often you send, learns how you write, and schedules the daily
loop that drafts messages for these people. Run it now?" with the options **Run it now** and **Later**.
If they pick Run it now, start it straight away with the Skill tool (skill `gtm-skills:setup-outreach`).
If Later, remind them of the command and stop.
