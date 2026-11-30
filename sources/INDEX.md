# Source index

Four sources, gathered 30 Nov 2026. Each has its own folder. This page says what each one is, what is
in it, and how they compare. Raw files (video, audio, frame grabs) live in the git-ignored `media/` folder.

| # | Source | What it is | Files |
|---|---|---|---|
| 1 | Bruno deep dive (Zoom) | Bruno (Basen Health) presenting the Basen outreach playbook to the FF operations team, 23 Nov 2026. 9 min. **The recording starts partway through**: the team lever and intro are missing; it opens on the targeting slide. Includes a live demo of an Attio task being ticked and Claude in Chrome sending it on LinkedIn. | [bruno-deep-dive/transcript.txt](bruno-deep-dive/transcript.txt), [timestamped](bruno-deep-dive/transcript-timestamped.srt) |
| 2 | Basen outreach playbook (deck) | The 11 slides Bruno presented, with speaker notes and the Attio task screenshot. | [deck/basen-outreach-playbook.md](deck/basen-outreach-playbook.md), [deck/screenshots/](deck/screenshots/) |
| 3 | Asteroid YC talk | "How Asteroid Books 50 Demos a Month With Claude Code on a Mac Mini", YC Root Access, 24 Nov 2026, 7 min. Joe Hewett, CTO of Asteroid (W25). https://www.youtube.com/watch?v=w-6C-Hilg4g | [asteroid-yc-talk/transcript.txt](asteroid-yc-talk/transcript.txt), [slides/](asteroid-yc-talk/slides/) |
| 4 | Earlier handoff (Noo) | Noo and Jack's Notion-based research-outreach loop, built 20 Nov 2026, adapted from the Basen playbook. Noo's note: don't lean on it too heavily. | [earlier-handoff/compute-outreach-handoff.md](earlier-handoff/compute-outreach-handoff.md) |

Transcripts are made by Whisper (`turbo` model) and are machine-made. Known mishearings: "etio" = Attio,
"claw code" / "code code" = Claude Code, "ekv law" = the GKV audit law, "dr schlieb" = Dr Schliep,
"Monaco" is probably a GTM tool name, "20" in "20 is also another YC company" is probably "Twenty" (a CRM).

---

## 1 + 2. Basen (Bruno's talk and deck)

A venture selling to German hospitals. Six "levers":

1. **Team.** Everyone owns a part of the funnel. One person brings in senior industry figures; three do
   outreach and in-person visits daily; the CTO keeps demos ready so warm leads never wait.
2. **Targeting from public data.** 1,642 hospitals ranked down to a Top 30 using public audit statistics
   (a new 2027 law hits them), then grouped into 15 regional clusters for in-person road trips. Bruno:
   being there in person converts far better than screens.
3. **Account mapping.** About five people per hospital (CEO/finance, medical controlling, IT, innovation,
   coding team). IT is the bottleneck. Each role gets its own angle.
4. **Many ways in.** Service providers, private-equity owners, paid interviews (EUR 100 voucher), big-name
   partners for credibility, **signal and tender radars**, events.
5. **The message.** Each message quotes that hospital's own public numbers. Free pilot in every follow-up.
   No generic "just following up". Strip anything that reads AI-written.
6. **Tooling.** Claude reads Bruno's LinkedIn twice a week, drafts messages as **tasks in Attio**, Bruno
   edits and ticks, Claude (in Bruno's Chrome) sends every 2 hours, max 25/day, and moves the pipeline
   stage. Never sends if the person replied meanwhile.

Details only in the talk (not on the slides):
- The radars post to Slack with a ready instruction, e.g. "this clinic chain is insolvent, reach out to
  these three stakeholders, offer a free pilot, use this hook", with the three LinkedIn profiles attached.
- Tenders: public hospitals must buy through tenders and see a small startup as too small, so Basen uses
  tenders only to spot a need, then reaches out directly.
- Messages also estimate cost and workload (e.g. "you'd need four or five new hires").
- First touch after a connection is accepted is a two-liner; the data-led message comes if they don't reply.
- In the live demo Bruno softened a draft he found "pushy" before ticking it. The edit step is real.
- The Attio task shows the structure: title "Tick = send now · <channel> <step> – <name> (<org>, <role>)",
  a context line (priority, trip, why), a comment line where "skip" stops it, the draft between `---`
  lines, and a footer with thread / profile / since / ref.

## 3. Asteroid (Joe Hewett, YC)

A health-data company with no sales experience that "reverse-engineered GTM from first principles".
20 demos a month done painfully became 50–60 a month, running unattended, for about $200 a month.

Principles:
- **Pluggable.** See a new tactic on Twitter, have it running in 10 minutes. Next experiments listed:
  fresh funding, gifting, "cold caking", handwritten letters, builders on GitHub, Google Maps, podcast
  research, weekly re-engagement. A locked-in sales tool would block this.
- **Claude Code is the backend.** No infrastructure code. Every operation is a skill
  (`/deep-prospect <icp>`, `/post-leads <linkedin post>`, `/<company>-demo-call-prep`, `/icp-review`,
  `/deal-review`, `/reengage-leads`).
- **Buy the primitives, ship the glue.** Attio (CRM), Apollo (people and emails), Crustdata (headcount,
  funding, hiring), Exa (web search for agents), LinkedIn, Instantly (email sending), Snitcher (site
  visitors), Cal.com (booking), Slack (where humans see it), OpenFunnel, Letter.
- **Markdown ICP cards, versioned in git.** First set made by pointing Claude Code at their analytics and
  database ("who are our customers and why"). Each card is trialled and killed on data: 21 cards, 9 killed.
  Example: one card had 22 of 28 replies "not interested", so it was killed.
- **Continuous improvement.** Exported all LinkedIn messages, asked Claude which features got replies.
  Reply rate went from 3% to 24–34%. Under 30 words: 61%; warm opener: 44%; peer or mutual tie: 40%;
  one researched fact: 30%; 30–60 words: 16%; a "still manual?" template: 11%. The drafting skill now
  bakes these in.

Architecture: one Mac mini in the office, one small web server, headless `claude -p`, up to 6 at once.
- **Webhooks** (sign-up, booking, site visit, reply) each trigger a skill: enrich, find everyone at the
  company, write to Attio, draft messages, enrol in sequences, connect on LinkedIn.
- **Cron jobs**, e.g. every 4 hours find everyone who liked a competitor's LinkedIn post, filter against
  ICP cards, enrich, enrol.
- **Tools** called inside a job (Apollo, LinkedIn, Exa, Crustdata, email verification).
- **Write store**: everything goes to Attio; anything needing a human goes to Slack; LinkedIn and email
  go out directly.
- Same system runs customer success (a daily Slack digest of overdue onboarding and at-risk accounts for
  ~100 customers) and, as a side project, mapping film funders.
- Joe says they open-sourced a stripped-down repo. **Link not found yet** (not in the video description;
  shown on screen too small to read; one web search found nothing).

## 4. Earlier handoff (Noo)

Customer-discovery interviews, not sales. Notion instead of Attio. Main differences from Basen:
humans send (no auto-send, for LinkedIn account safety), all follow-ups drafted up front and refreshed
on the day, one row per message, reply detection cancels pending messages, a daily digest email and a
weekly review. LinkedIn visibility was the weak spot because cloud runs can't see it.

---

## How the three systems compare

| Design question | Basen | Asteroid | Noo's earlier build |
|---|---|---|---|
| Goal | Sell pilots to ~30 named accounts | Book demos at volume | Research interviews |
| Who is targeted | Ranked list from public data, ~5 people per account | ICP cards, whoever matches a signal | Hand-picked list by persona |
| Where leads come from | Ranking + radars (insolvency, tenders, news) + network | Webhooks + crons on signals (likes on competitor posts, site visits) | Manual list + weekly refill |
| Source of truth | Attio | Attio | Notion |
| Where the human acts | Attio task: edit, tick | Slack, for things needing a human | Notion view: copy, send, tick |
| Who sends | Claude in Bruno's Chrome, after a tick | Automated (Instantly, LinkedIn) | The human |
| Run where | Claude in Chrome on a laptop | Headless Claude Code on an office Mac mini | Claude scheduled tasks (cloud) + Chrome |
| Message rules | Their own public numbers, free pilot, no AI tells | Under 30 words, warm opener, mutual tie, one fact | Specific hook, "not selling", 15 min ask |
| Learning loop | Not described | ICP cards killed on data; reply features mined | Weekly review |
| Packaging | Prompts and Attio setup | Skills + markdown ICP cards in git | Notion schema + 3 prompts |

## Open questions these sources raise (for the FigJam)

- Who sends: tick-to-send like Basen, or human sends like Noo's build? (LinkedIn account risk vs time.)
- Attio or Notion as the source of truth for FF ventures?
- Where it runs: a laptop's Chrome, a shared Mac mini, or cloud scheduled tasks?
- Is the reusable unit a set of skills (Asteroid) or a schema plus prompts (Noo's build)?
- How a venture's own data (Basen's audit statistics, Asteroid's ICP cards) plugs in.
- What the learning loop is: who decides an ICP or message style is dead, and on what numbers?

## Rebuilding `media/`

```bash
ln -s "/Users/noo.rashbass/Documents/Zoom/Bruno Deep Dive Recording/2026-11-23 12.16.42 Founders Factory Operations Team Meeting" media/bruno-deep-dive-zoom
yt-dlp -f "bv*[height<=720]+ba/b[height<=720]" --merge-output-format mp4 -o "media/youtube-asteroid/%(id)s.%(ext)s" "https://www.youtube.com/watch?v=w-6C-Hilg4g"
whisper <audio-file> --model turbo --language en --output_format all
```
