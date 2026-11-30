# FigJam board (snapshot 30 Nov 2026)

- Board: https://www.figma.com/board/556FoUSVDIGlFZOUUGJwsp/Untitled
- Image: [figjam-board-2026-11-30.png](figjam-board-2026-11-30.png)
- This is a text copy of the board as it stood on 30 Nov. The board is the live version; re-snapshot when it changes.

The board has three columns: **what the user runs** (left), **the subagent that does it** (middle), and
**what gets written to the venture's repo** (right). A separate "Primitives" panel lists tool choices.

## Primitives panel

| Group | Options on the board |
|---|---|
| CRMs | Attio, Notion |
| Data sources | Apollo, Clay, Exa, Claude web search, Brave, LinkedIn |
| Sending | Email, Claude in Chrome (LinkedIn) |
| Output | Slack, Notion, Email |

## Flow

1. **Install.** `claude plugin install ff-gtm-skills` or `git clone foundersfactory/gtm-skills`.
2. **`/gtm-skills:init`**
   - Set up connectors: Notion, email, any data sources, which CRM, where to output.
   - Read the venture's Notion page, launch an ICP ideation agent, suggest ICP types. ICP types should
     include account mapping (which roles to reach inside each company).
     - ICP ideation subagent -> `docs/targeting/icp-definition-{0-n}.md`
3. **`/gtm-skills:company-prospecting`** (follows from the ICP step)
   - Company prospecting subagent (web search) -> `data/public/prospects/[date]-company-prospects.csv`
4. **`/gtm-skills:ideate-targeting`**
   - Note: there are a lot of leads; Bruno filtered them using audit statistics. Partly luck and timing
     (direct pressure on German hospitals at the time), partly research. Try it with two subagents:
     (1) public data, (2) coming pressure points / industry news scraper.
   - Ask user: are there trigger events or outside catalysts for your buyers that can filter the
     prospects? (e.g. coming regulation, recent financial or competitive events)
     - Public data research subagent -> [optional] data downloaded to `data/public/misc/`
     - Filtering strategy subagent -> [optional] write-up in `docs/targeting/initial-ranking.md`
   - Geographic filtering: where is the user, where are their prospects, where's the best place to drive
     to meet the most of them?
     - Location subagent -> adds to `data/public/prospects/[date]-company-prospects.csv`
   - [optional] Ask user: here's the filtering strategy, do you like it?
     - Yes: filtering implementation subagent -> `scripts/first_filter.py`, which adds priorities to
       the prospects CSV.
     - No: ask user whether to retry or skip.
5. **`/gtm-skills:signals-and-events`**
   - Brainstorm signals that give us reasons to write, and events worth going to.
     - Signals and events subagents -> written to `skills/monitor-signals-and-events`
     - An arrow runs from that output back to `/gtm-skills:signals-and-events`. (Unclear if this is a
       deliberate loop, i.e. the command generates a monitoring skill that then runs, or a reversed arrow.)

## What the board doesn't cover yet, compared with the sources

These are gaps to discuss, not decisions. Source details are in [../sources/INDEX.md](../sources/INDEX.md).

- **No arrow from company prospecting into `ideate-targeting`.** It may follow on, or the two may be
  separate commands.
- **People, not just companies.** The ICP step mentions account mapping, but no step finds the actual
  people at each company (Basen maps ~5 per hospital; Asteroid finds "every person in their company").
  Output so far is a company CSV only.
- **Everything after targeting:** drafting messages, the human approve/send step, reply detection
  ("never send if they replied"), follow-ups, pipeline stages. That's the whole Basen tooling lever and
  most of Noo's earlier build.
- **Where prospects end up.** The CSV lives in the repo; the CRM chosen at `init` isn't written to yet.
- **Running on a schedule.** Signals need something to run them regularly (Asteroid: cron jobs on a
  Mac mini; Noo's build: Claude scheduled tasks; Basen: twice a week in Chrome).
- **Learning loop.** Asteroid's ICP cards are trialled and killed on reply data, and their drafting rules
  came from mining which messages got replies. Nothing on the board feeds results back yet.
- **Other ways in** (Basen lever 4): partners, investors who own several targets, paid interviews,
  events. Events appear in `signals-and-events`; the rest don't.
