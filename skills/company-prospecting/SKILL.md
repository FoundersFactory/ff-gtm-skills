---
name: company-prospecting
description: Find target companies for each ICP card using web search (and Apollo or Exa if connected) and write them to a public prospects CSV. Company level only, no people.
argument-hint: "[icp card number] [how many companies]"
---

# /gtm-skills:company-prospecting

Find companies that match the venture's ICP cards. Read first:
- `docs/venture.md` and every `docs/targeting/icp-definition-*.md` whose Status is not `killed`
- `${CLAUDE_PLUGIN_ROOT}/reference/workspace-layout.md` (CSV columns)

If there are no ICP cards, tell the user to run `/gtm-skills:init` first and stop.

## 1. Ask

- Which ICP cards to prospect (default: all live and trial cards).
- How many companies per card (default 50).
- Which countries or regions.

## 2. Search

Launch one subagent per ICP card, in parallel (Agent tool, general-purpose). Brief for each:

> Find up to <n> real companies matching this ICP: <paste the card>. Region: <regions>.
> Use web search (and the Apollo or Exa tools if available; load them with ToolSearch). Good sources:
> industry lists and associations, public registers and regulator data, conference exhibitor lists,
> "top X" lists, competitors' customer pages, job ads that reveal the problem. Respect the card's
> knock-outs. For each company return: company, website, country, city, size_hint (headcount, beds,
> revenue, whatever the card uses), why (one line on why it fits), source_url, signals (anything
> recent that gives a reason to write, with link, else empty). Company-level public information only:
> no names of people. Don't invent companies; every row needs a working source_url.

## 3. Write

Merge the results, remove duplicates (same website or same name and city), set `icp_card` to the card's
file name, leave `priority`, `priority_reason` and `in_crm` empty. Write
`data/public/prospects/<YYYY-MM-DD>-company-prospects.csv` with the columns in workspace-layout.md.
If a file for today exists, add new rows to it instead of replacing it.

Report: rows per card, a sample of 10, and any card that found fewer than 10 companies (the card may be
too narrow or the wrong shape). Commit if git (ask first).

## Next

Ask the user one question (with the AskUserQuestion tool if available): "Next is
`/gtm-skills:ideate-targeting`, which ranks these companies so you focus on the top 30. Run it now?" with
the options **Run it now** and **Later**. If they pick Run it now, start it straight away with the Skill
tool (skill `gtm-skills:ideate-targeting`). If Later, remind them of the command and stop.
