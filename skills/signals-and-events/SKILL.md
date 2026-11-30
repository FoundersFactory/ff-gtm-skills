---
name: signals-and-events
description: Brainstorm the signals that give a reason to write to a prospect (news, tenders, funding, hiring, regulation, competitor posts) and events worth attending, then set up a scheduled monitor that alerts Slack or email when one fires.
---

# /gtm-skills:signals-and-events

A good message needs a reason to write today. This skill decides what to watch for and sets up a
monitor that alerts the team. The monitor **only alerts**: a human decides whether to reach out.
Read `docs/venture.md`, the ICP cards and `config/gtm.yaml` first.

## 1. Brainstorm (two subagents in parallel)

**Signals subagent** brief:
> For <venture> selling to <ICPs>, list signals that mean a company on our list may need us now, and
> give us a specific, non-generic reason to write. Think: regulation and deadlines, tenders and public
> procurement, funding or financial trouble (insolvency, losses), leadership changes, hiring for the
> problem we solve, expansion, product launches, incidents, competitor customers posting complaints,
> people engaging with competitors' LinkedIn posts. For each signal: where to watch it (exact sites,
> feeds, search queries), how often it changes, how to match it to a company on our list, and an
> example message hook it would give. Rank by likely value. Only sources reachable by web search,
> a connector, or a public page.

**Events subagent** brief:
> Find conferences, trade fairs, meetups and dinners in the next 3 months where <ICP roles> will be,
> near <senders' base> or in the top clusters from `data/public/prospects` (column `cluster`). For each:
> name, date, city, link, who attends, cost, and whether we could host something small around it.

Show both lists. Ask the user to pick the signals worth watching (suggest 3-6) and events worth going to.

## 2. Write it down

- `docs/signals/signals.md`: chosen signals (source, query, how to match, example hook) and events
  (with dates and links).
- `.claude/skills/monitor-signals-and-events/SKILL.md`: a project skill that runs the monitor by hand
  from this folder. Same steps as the scheduled prompt below.

## 3. Schedule the monitor

Fill in `${CLAUDE_PLUGIN_ROOT}/reference/scheduled/signal-monitor.md`: `venture`, `venture_summary`,
`signals` (the chosen ones, as written in signals.md), `companies_to_watch` (top-priority companies from
the newest prospects CSV, name + website; or "all companies in the CRM Companies table"), `lookback`,
`digest_target` (outputs in `config/gtm.yaml`), and `crm_section` (the matching block from
`${CLAUDE_PLUGIN_ROOT}/reference/scheduled/crm-sections.md`, IDs from `config/gtm.yaml`).
The prompt must be fully self-contained: a scheduled run has no memory and cannot read this folder.

Save the filled prompt to `docs/scheduled/signal-monitor.md`, show it to the user, and ask how often
(default: weekdays at 07:30). Then create it with the `create_scheduled_task` tool (load with ToolSearch
"scheduled task create"); taskId `<venture>-signal-monitor`. If that tool isn't available, tell the user
to open the Claude desktop app → Scheduled → New task and paste the prompt.

Tell the user: desktop scheduled tasks run while the Claude app is open; if it was closed, the run
happens on next launch.

## Next

Ask the user one question (with the AskUserQuestion tool if available): "Next is
`/gtm-skills:map-people`, which finds 3-5 people at each top company and adds them to your CRM. Run it
now?" with the options **Run it now** and **Later**. If they pick Run it now, start it straight away with
the Skill tool (skill `gtm-skills:map-people`). If Later, remind them of the command and stop.
