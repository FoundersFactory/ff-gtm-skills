# Basen outreach playbook (deck)

- Source: https://claude.ai/artifact/FRjRGzSPhab47XSC1f8pm8 (Claude Slides artifact, shared inside Founders Factory)
- Title in the deck: "Basen outreach playbook". Cover: "Venture builder deep dive · Basen Health — How we got German hospitals talking to us"
- Presenter: Bruno (Basen Health). Deck data dated 10–23 Nov 2026.
- Pulled 30 Nov 2026. Speaker notes are in the "Notes" lines. Screenshots: [screenshots/](screenshots/)

Slide order: cover, results, team, targeting, clusters, stakeholders, angles, message, machine, attio, summary.
Sections: (1) what we achieved, (2) the levers behind it, (3) what other ventures can copy.

---

## 1. Cover
"How we got German hospitals talking to us." Internal deep dive for the venture builder team.

## 2. Where we stand — "First pilot about to be signed: six clinics of the Diakonissenhaus"
| Number | What |
|---|---|
| 6 | clinics going into a pilot |
| 5 | hospitals at demo or workshop |
| 5 | more qualified |
| 4 | service providers in partner talks |
| 20+ | medical controlling interviews |
| 970 | stakeholders mapped, 300 connected |

- Pilot (contract in signing): Ev. Diakonissenhaus Berlin Teltow Lehnin, six clinics.
- Demo / workshop: Robert Bosch Krankenhaus, Charité, Vivantes, Krankenhaus Havelhöhe, SRH Klinikum Sigmaringen.
- Qualified: Ilm-Kreis-Kliniken (new), UKE, ATOS Klinik Fleetinsel, Klinikgruppe Christophsbad, Vinzenzkrankenhaus Hannover.
- Partners: Medcontroller, PKM, Bartels Consulting, Return.
- Source: Attio Sales and Partner Pipeline 17.11.2026; LinkedIn funnel from the outreach sheet 05.11.2026.
- Notes: the pilot came out of one conversation (Ludwigsfelde-Teltow). Ilm-Kreis: the managing director forwarded them to the right person after LinkedIn outreach. Helios and radprax dropped out (group decides centrally; timing).

## 3. Lever 1 (the biggest one) — "Team: being part of a working machine"
- Claudia: sources key industry figures (board members, consultants, sparring partners). Their networks open doors cold outreach can't.
- Seb, Claudia, Bruno: outreach and handshakes every day — a fixed part of each day for LinkedIn, calls, conferences, visits.
- Riz: product and demos for converted leads, so warm leads never wait.
- Flow: Network -> Conversation -> Demo -> Free pilot. "Not all network conversations are in Attio yet."
- Notes: the biggest lever is not a tool, it's that everyone owns a part of the funnel.

## 4. Lever 2, Targeting — "How public audit data picked our 30 targets"
Funnel: 1,642 hospitals in GKV data -> 1,244 likely in the 40% audit class from 2027 -> 345 qualified -> Top 30.
- Knock-outs: large groups (320), public owners (297), size outside 4,000–30,000 GKV cases a year (282).
- Score 0–100: burden per case, size of the audit-rate jump, distance to the 65% threshold, warmth in Attio, new leadership; plus research points (job ads, deficits).
- Next: account-based marketing on all 30 — every stakeholder mapped, personal multi-touch outreach, visits on road trips.
- Source: GKV-Spitzenverband statistics (§ 275c SGB V), Basen Klinik-Check V4.

## 5. Lever 2, Targeting — "The map tells us where to drive"
- 15 clusters, each within 30 km of a hub (35–45 min by car); 26 of the Top 30 sit inside them.
- Red dots = Top 30 hospitals already warm in Attio.
- Road trip: Rhein-Ruhr, Aachen, Sauerland, Niederrhein hold 13 of the Top 30, all within an hour of Düsseldorf.
- Used to plan three-day in-person trips. Screenshot: [screenshots/cluster-map.webp](screenshots/cluster-map.webp)

## 6. Lever 3, Account mapping — "One hospital, five doors at once"
- Never rely on one contact. Map each target across: CEO and finance, medical controlling, IT (KIS and SAP), innovation, coding team.
- Each role gets its own angle: revenue and cash for management, workload for medical controlling, "on-premise, no IT project" for IT.
- Crisis hospitals get everyone at once (example: insolvency as the hook; the P.S. asked for an intro to the board).
- Coding teams were where interviews started; they became internal champions.

## 7. Lever 4, Many ways in — "We play multiple angles, not just cold outreach"
- External service providers: coding and audit firms already inside target hospitals.
- PE funds: one fund conversation reaches a whole portfolio.
- Paid partnerships: a EUR 100 voucher per interview works well.
- Bosch and RBK: credibility in the first line of every 1:1 message.
- Signals and tenders: tender radar, insolvencies and news give a reason to write.
- Events in person: their own dinner at a symposium turned contacts into conversations.
- Example: tender radar found a university hospital tender for coding audits; they didn't bid, they pitched a free pilot instead.

## 8. Lever 5, The message — "Every follow-up brings something new about their hospital"
- Before (generic): "Just following up on my message ... Do you have 15 minutes?"
- Now (specific): quotes the hospital's own public audit numbers and what changes for them in 2027, admits "you know your numbers better than we do", offers a free pilot.
- Rules: one hook per hospital (audit data, a tender, or the thread itself); humble numbers (public values only, no own projections); free pilot in every follow-up.
- Notes: messages are in German. They strip anything that reads AI-written (e.g. em dashes) and keep the greeting style of the existing thread.

## 9. Lever 6, The tooling — "Claude drafts, a human approves, the loop does the rest"
1. Sync: twice a week Claude reads the LinkedIn inbox and network.
2. Draft: personal drafts land as tasks in Attio, with a reason for each hook.
3. Approve: edit if needed and tick the task. The tick is the approval.
4. Send: every 2 hours on weekdays, max 25 a day, from the person's own account.
5. Track: pipeline stages move forward in Attio automatically.
- Safety first: a draft never goes out if the person replied in the meantime.
- Radars on top: tender and competitor radars feed Attio and Slack.
- Result: outreach takes minutes a day, not hours.
- Notes: everything runs in their own logged-in Chrome via Claude in Chrome, because LinkedIn has no API for this. Attio is the single source of truth for tasks, stages and tenders.

## 10. Under the hood — "Every message waits as a task in Attio"
- One task per contact, linked to the person, due on the day it may go out.
- Context on top: last message, priority, why this hook.
- The draft sits between two `---` lines and can be edited in place.
- Tick it and the next run sends it from their own LinkedIn.
- Write "skip" in the comment line and it never goes out.
- The sync re-checks the thread before sending.

Screenshot: [screenshots/attio-task.png](screenshots/attio-task.png). What the task looks like (German, paraphrased):
- Title: "Tick = send now · LinkedIn first message – <name> (<hospital>, <role>)"
- Warning line: ticking sends the text between the `---` lines from Bruno's LinkedIn; to stop it, delete the task or write "skip" in the comment line.
- Context line: priority, which road trip, when the invite was accepted, why (the hospital's audit numbers), and the suggested meeting dates.
- `Kommentar:` (comment) line.
- The draft between `---` lines.
- Footer metadata: `Thread: – · Profil: <LinkedIn URL> · seit:<date> · ref:–`
- Attio sidebar lists: User Research Connections, Sales Pipeline, Partner Pipeline, Expert warming funnel, Lead Gen Pipeline; a custom "Tenders" object.

## 11. Summary — "What we did, step by step"
1. Turned the whole team into one outreach machine
2. Used public audit data to rank 1,642 hospitals down to a Top 30
3. Grouped targets into 15 clusters for in-person road trips
4. Mapped up to five stakeholders per hospital
5. Opened side doors: service providers, PE funds, paid interviews, events, tenders
6. Benchmarked 13 competitors to find whitespace
7. Wrote hospital-specific messages with a free pilot offer
8. Automated drafting, sending and tracking with Claude and Attio, with a human approving every message

Notes: offered to share the sheet structure, the Klinik-Check data, the Attio setup and the LinkedIn sync with any venture that wants to copy it.
