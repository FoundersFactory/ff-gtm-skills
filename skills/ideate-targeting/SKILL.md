---
name: ideate-targeting
description: Rank the prospect list. Finds public data and coming pressure points that show which companies need the product most, groups them by location for in-person visits, and writes a filter script that adds a priority to every company.
---

# /gtm-skills:ideate-targeting

The prospect list is usually too long to work properly. The goal is a short, ranked list (around 30
companies) worth full account-based outreach. Read first:
- `docs/venture.md`, the ICP cards in `docs/targeting/`
- the newest `data/public/prospects/*-company-prospects.csv` (if none, tell the user to run
  `/gtm-skills:company-prospecting` and stop)

## Why this step matters (say this to the user in a sentence or two)

Basen Health ranked 1,642 German hospitals down to a Top 30 using public audit statistics: a new 2027
law would raise each hospital's audit rate, and the public data showed which ones would be hit hardest.
Part luck and timing, part research. Every market has some public number or coming deadline like this.

## 1. Ask

> Are there trigger events or outside pressures on your buyers that could separate the urgent ones from
> the rest? For example: a coming regulation, a funding round, a bad year, a merger, a tender,
> new leadership, a competitor shutting down.

Also ask where the senders are based and whether they can visit prospects in person.

## 2. Research (two subagents in parallel)

**Public data research subagent** brief:
> For <venture> selling to <ICP summary>, find public datasets that measure, per company, how much they
> need this: regulator statistics, audit or inspection results, public financial filings, registers,
> tender portals, job ads, ratings. The user mentioned: <their triggers>. For each dataset: what it
> measures, coverage, how to get it (download URL or API), licence, and which column joins it to our
> prospects (name, ID, website). Download the useful ones into `data/public/misc/` with a
> `README.md` noting source and date. Public data only.

**Filtering strategy subagent** brief:
> Using the ICP cards, the prospects CSV and the datasets found, propose a ranking. Give (1) knock-outs
> that remove companies outright, with how many each removes, and (2) a 0-100 score built from 4-7
> factors with weights, each tied to a column we have or can get (e.g. pressure from the dataset, size
> fit, warmth / existing relationship, new leadership, recent signal). Explain each weight in one line.
> Write it to `docs/targeting/initial-ranking.md` as a funnel: all -> after knock-outs -> top 30.

## 3. Location

**Location subagent** brief:
> Fill `city` and `country` for every prospect missing them (from the website or registers). Then group
> prospects into clusters: companies within about an hour's drive of a hub city. Name each cluster after
> its hub and write it in the `cluster` column. Report clusters ranked by how many high-scoring
> companies they hold, and the best 2-3 trips from where the senders are based (<base>).

## 4. Check with the user

Show the funnel, the scoring factors and weights, and the top clusters. Ask: "Here's the filtering
strategy. Do you like it?"
- **Yes:** go to step 5.
- **No:** ask what to change, then retry from step 2 with their notes, or skip ranking and keep the
  list as it is.

## 5. Implement

**Implementation subagent** brief:
> Write `scripts/first_filter.py` (Python 3, standard library only, so it runs with `python3` and no
> installs). It reads the newest prospects CSV and any datasets in `data/public/misc/`, applies the
> knock-outs and score in `docs/targeting/initial-ranking.md`, and writes `priority` (0-100, blank if
> knocked out) and `priority_reason` (the top factors in a few words) back into the same CSV. Print
> plain progress lines and the funnel counts. Keep the weights at the top of the file as named
> constants so the user can change them. Run it and report the top 30.

Show the top 30 with reasons. Commit if git (ask first).

## Next

Ask the user one question (with the AskUserQuestion tool if available): "Next is
`/gtm-skills:signals-and-events`, which picks the news and events that give you a reason to write and sets
up alerts. Run it now?" with the options **Run it now**, **Skip to finding people**
(`/gtm-skills:map-people`) and **Later**. Start whichever they pick straight away with the Skill tool
(skill `gtm-skills:signals-and-events` or `gtm-skills:map-people`). If Later, remind them of both
commands and stop.
