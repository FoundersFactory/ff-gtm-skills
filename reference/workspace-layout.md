# The venture's workspace

Run the skills from the venture's own folder (ideally its own git repo). They create this layout:

```
config/
  gtm.yaml                         venture, CRM choice and IDs, connectors, outputs   (init)
  outreach.yaml                    senders, caps, follow-up gaps, schedules           (setup-outreach)
docs/
  venture.md                       what the venture sells and to whom                 (init)
  targeting/
    icp-definition-<n>.md          one ICP card each, incl. account map               (init)
    initial-ranking.md             filtering strategy write-up                        (ideate-targeting)
  signals/
    signals.md                     signals and events to watch                        (signals-and-events)
  outreach/
    message-rules.md               house rules for drafts                             (setup-outreach)
    voice.md                       how each sender writes                             (setup-outreach)
  scheduled/
    <task-id>.md                   exact prompt of each scheduled task, for review     (setup-outreach, signals-and-events)
  learnings/
    <date>-weekly.md               optional local copy of a weekly review, saved by hand (the scheduled
                                   review writes to Notion / Slack / email, since a scheduled run can't
                                   rely on reaching this folder)
data/
  public/
    prospects/<date>-company-prospects.csv                                            (company-prospecting, ideate-targeting)
    misc/                          downloaded public datasets                         (ideate-targeting)
scripts/
  first_filter.py                  ranks prospects, adds a priority column            (ideate-targeting)
```

Rules:
- **Only public data on disk.** Names, emails and messages of people go to the CRM, never into files.
- **Never overwrite** a file the user has edited without asking. If a file exists, show the change and ask.
- Commit after each skill run if the folder is a git repo (ask first if the user hasn't said).

## Prospects CSV columns

`company, website, country, city, icp_card, size_hint, why, source_url, signals, cluster, priority, priority_reason, in_crm`

`company-prospecting` fills the first nine. `ideate-targeting` adds `cluster` (a group of companies a
short drive apart) and the script fills `priority` and `priority_reason`. `map-people` sets `in_crm` once the company is pushed to the CRM.
