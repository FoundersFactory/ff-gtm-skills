<!--
Saved 30 Nov 2026 from a paste by Noo. This is an EARLIER system (Noo + Jack's compute-markets
customer-discovery outreach, built 20 Nov 2026 on Notion + Gmail + Calendar + Claude in Chrome).
Noo's guidance: "don't index too heavily on this". Treat it as one prior attempt, not the spec.
-->

# Outreach automation: handoff for turning it into a reusable repo

This documents a working system built on 20 Nov 2026 for Noo and Jack's customer-discovery outreach (mom-test interviews about compute markets). It runs entirely on **Claude scheduled tasks + Notion + Gmail + Google Calendar + Claude in Chrome**. There is no code: the "program" is a Notion schema plus three scheduled-task prompts. The goal of the repo is to make this reproducible for any outreach campaign.

---

## 1. What it does, in one paragraph

Claude researches a specific reason to contact each person, drafts the first message **and both follow-ups** up front, and puts the one message due today in front of whoever sends it. The human copies it, sends it from their own LinkedIn or email, and ticks **Sent ✓**. Every weekday morning Claude checks for replies (Gmail, LinkedIn via the user's Chrome, Calendar), cancels any pending follow-ups for people who replied, drafts a suggested response, switches people to email when a thread moves there, preps upcoming calls, and emails both senders a digest. Once a week it reviews the funnel and finds gaps. **Claude never sends outreach itself.**

## 2. Origin and design principles

Adapted from a sales outreach playbook (Basen Health, "Claude drafts, a human approves, the loop does the rest"), which used Attio tasks and auto-sent LinkedIn messages. What we kept and what we changed:

| Playbook idea | What we did |
|---|---|
| One task per message, linked to the person, due on the day it may go out | `Outreach messages` table, one row per message, relation to contact |
| Context on top: last message, priority, why this hook | `Hook` column with source link; contact page holds reply/prep history |
| Tick = approval, then the loop sends it | **Changed:** human sends it themselves, then ticks `Sent ✓`. No auto-send (LinkedIn ToS / account risk, and a tick isn't real approval) |
| "Skip" kills a message | `Skip` checkbox on the contact cancels the whole sequence |
| Safety first: never send if they replied meanwhile | Reply detection cancels all Queued/To send messages for that person |
| Every follow-up brings something new, never "just following up" | Follow-ups each have a distinct angle; refreshed with a web search on the day they become due |
| Cap per day, from own account | Max 5 messages due per sender per day |
| Multi-thread accounts (several stakeholders per org) | Max 2 people per organisation in flight at once |
| Free pilot offer in every message | Replaced with: "not selling anything" + offer to share a summary of what we learn |
| Twice-weekly LinkedIn inbox sync | Daily read-only LinkedIn check in the user's own Chrome |

Other principles the user asked for:
- The message text should **show in the main contacts table** (via rollup), not just live in a separate table.
- Follow-ups must be **drafted in advance**, so the humans' only job is: copy, send, tick.
- Uses **Notion**, not Attio.

## 3. Data model (Notion)

Two databases on one page ("User Interviews").

### 3a. Contacts — `Meeting log` (existing table, extended)

One row per person. Pre-existing columns kept: `Name` (title), `Why` (text), `Status` (legacy free text), `Connected?` (multi-select: `Yes - Noo`, `Yes - Jack`, `No`), `Number of contacts` (number), `Date` (call datetime), `Stakeholder` (select), `Summary` (call notes, never overwritten by Claude).

Added:

| Column | Type | Purpose |
|---|---|---|
| Stage | select | To contact → Draft ready → Contacted → Followed up → Replied → Booked call → Interviewed; or Not now / Dead |
| Owner | select (Noo, Jack) | Who sends |
| Organisation | text | |
| Persona | select | Compute trading / exchange, Lab compute buyer, Datacentre / neocloud seller, Trading firm / hedge fund, Academic / writer, VC, Consultant / architect |
| Priority | select | High / Medium / Low |
| Channel | select | LinkedIn, Email, Warm intro, X |
| Email | email | Filled when a conversation moves to email |
| LinkedIn URL | url | |
| Last contacted | date | |
| Skip | checkbox | Human ticks to drop someone |
| **Sent ✓** | checkbox | **Human ticks after sending the Next message** |
| **Replied ✓** | checkbox | Human (or the LinkedIn task) ticks when they replied somewhere Gmail can't see |
| **Next message** | relation → Outreach messages | The ONE message due now (empty otherwise) |
| Messages | relation (dual, synced from Outreach messages.Contact) | All messages for this person |
| **Message to send** | rollup: Next message → Draft (show original) | The text to copy, visible in the main table |
| Step | rollup: Next message → Step | |
| Due | rollup: Next message → Due | |
| Send via | rollup: Next message → Channel | |

Removed after the redesign: an earlier single `Draft message` / `Approved` / `Hook` / `Next action` set of columns on the contact (replaced by the messages table).

### 3b. Messages — `Outreach messages` (new)

One row per message, past and future.

| Column | Type | Notes |
|---|---|---|
| Message | title | `"<Step> – <Name>"` |
| Contact | relation → Meeting log (dual, synced name `Messages`) | |
| Step | select | Connection note, First message, Follow-up 1, Follow-up 2, Email follow-up, Reply |
| Status | select | Queued (drafted for later), To send (due now), Sent, Cancelled (they replied first), Skipped |
| Owner | select | Noo / Jack |
| Assignee | people | So Notion notifies the sender |
| Channel | select | LinkedIn / Email |
| Due | date | Earliest day it may go out |
| Sent on | date | |
| Draft | text | The message; humans may edit it |
| Hook | text | One line on why this message, with source link |
| Gmail draft | url | Link to a Gmail draft, for email messages |
| Msg ID | unique ID, prefix `CMKT-MSG` | |

**Key invariant:** a contact's `Next message` is set only when exactly one message is due (`To send`, Due ≤ today). That's what makes the per-person views a clean to-do list.

### 3c. Views on the contacts table

- **Noo — to send** and **Jack — to send**: filter `Owner = X`, `Next message is not empty`, `Sent ✓ is unchecked`; sort by Priority; show Name, Organisation, Step, Send via, Due, Message to send (wide column), Sent ✓, Replied ✓, LinkedIn URL, Email.

## 4. Lifecycle of one contact

1. Contact is `To contact`. Daily run picks them (priority order, cap 5/owner/day).
2. Claude web-searches a fresh hook and creates three message rows:
   - Message 1 (`To send`, due today): **Connection note** (≤280 chars) if the owner isn't connected, **First message** DM (≤600 chars) if connected, or an email (≤120 words, `Subject:` first line) if Channel is Email.
   - **Follow-up 1** (`Queued`, today + 5 working days): a genuinely new angle, ≤400 chars.
   - **Follow-up 2** (`Queued`, + 7 more working days): one learning from interviews so far (anonymised) + an easy out ("who would you point me to?"), ≤300 chars.
   - Contact → `Draft ready`, Next message = Message 1.
3. Human sends it and ticks `Sent ✓`. Next run marks it Sent, sets Last contacted, increments the count, moves Stage to Contacted/Followed up, clears Next message, unticks, and **re-dates the queued follow-ups from the real send date**.
4. On a follow-up's due date: if a connection note hasn't been accepted, push back once, then give up (or switch to email if we have the address). Otherwise do one web search for anything newer, refresh the draft if better, set it `To send` and make it the Next message.
5. **Reply detected** (Gmail, LinkedIn check, Replied ✓, or calendar event): Stage → Replied (or Booked call, setting `Date`); every Queued/To send message → Cancelled; reply gist written into the contact page; a suggested `Reply` message drafted (proposing free calendar slots if they agreed to talk) and made the Next message.
6. **Moves to email**: contact's Email + Channel set; remaining queued drafts rewritten as emails; when due, a Gmail draft is created for Noo's contacts (never sent). Jack's email drafts stay in Notion with a "CC Noo" reminder so replies land in a Gmail Claude can read.
7. **Call**: prep brief (who they are, what they've said publicly, mom-test questions) written into the contact page the working day before. After the call, Stage → Interviewed; nags in the digest if `Summary` is empty.
8. No reply after the last follow-up + 7 working days → `Not now`.

## 5. Scheduled tasks (the actual automation)

All are Claude scheduled tasks; each run starts a fresh session with no memory, so prompts are fully self-contained. Times are Europe/London.

| Task | Schedule | Runs where | Does |
|---|---|---|---|
| LinkedIn reply check (Noo) | Weekdays 08:07 | **User's computer** (needs Claude in Chrome; "Require this computer" must be switched on in the desktop app) | Read-only scan of LinkedIn messages + accepted connections → ticks `Replied ✓`, writes reply gist, updates `Connected?` |
| Compute outreach daily | Weekdays 08:37 | Cloud | Everything in section 4 + digest email to both senders |
| Compute outreach weekly review | Fridays 15:42 | Cloud | Metrics, coverage gaps by persona, adds up to 8 new researched contacts, learnings from call notes, "side doors", writes a section on the Notion page, emails a summary |

Connectors used: Notion, Gmail (read, create drafts, send the digest only), Google Calendar (read), Claude in Chrome (read-only LinkedIn), web search.

The full prompts are in the appendix. They contain hard-coded IDs and names that should become config in the repo (see section 7).

## 6. Decisions, constraints and lessons

- **No auto-sending.** Deliberate. Humans send from their own accounts; Claude only drafts (Notion text, Gmail drafts).
- **The only outbound email Claude sends** is the digest to the two senders. Every prompt has hard rules: never send/reply/forward/label/archive/delete other emails, never message anyone on LinkedIn, never delete Notion rows, never overwrite `Summary`, `Why`, or a human-edited draft.
- **LinkedIn visibility is the weak spot.** Cloud runs can't see LinkedIn. Solved for Noo with a separate task running in his Chrome. Jack uses his own Claude in Chrome setup and ticks `Replied ✓` himself. Jack CCs Noo on outreach emails so replies are visible in Noo's Gmail.
- **Connection notes ≠ messages.** If the owner isn't connected, message 1 must fit LinkedIn's connection-note limit, and follow-ups can't be delivered until they accept.
- **Re-date from the real send date**, not from the draft date, or follow-ups bunch up when people send late.
- **Refresh follow-ups on the day**, so the hook is current and never a "bump".
- **Notion quirks hit while building:** rollup columns can't be queried in Notion SQL (query the relation and messages table instead); the Notion connection occasionally returned 404 on a page it could read seconds later, so prompts say "retry once"; dual relation must be created from the new table so the synced column appears on the contacts table.
- **Message style that the user liked:** short, specific hook with a real fact and link; plainly say what we're researching; "not selling anything"; ask for 15 minutes; offer a summary of findings back; signed by the sender, mentioning the other ("Noo and I"). No flattery, no invented numbers, quotes under 15 words.
- **Initial migration:** 10 first messages drafted under the old single-column design were moved into the messages table, and a one-off run drafted their missing follow-ups.

## 7. Suggestions for the repo

Make these configurable (they're hard-coded in the prompts today):

- Campaign: research topic one-liner, what you're offering back, call length, personas list, priority rules, target profiles.
- Senders: names, emails, Notion user IDs, LinkedIn connection labels, who has Chrome-based LinkedIn checking.
- Cadence: follow-up gaps (5 and 7 working days), number of follow-ups, daily cap per sender, max people per org.
- Character limits per step/channel.
- Notion: parent page, data source IDs (or have a setup script/prompt create both databases and the views from a schema file).
- Schedules and timezone.
- Digest recipients.

Possible structure:

```
README.md                  # what it is, the human workflow (copy, send, tick)
schema/contacts.sql        # Notion DDL for the contacts table additions
schema/messages.sql        # Notion DDL for the messages table
schema/views.md            # the per-sender "to send" views
config.example.yaml        # all the parameters above
prompts/setup.md           # one-time: create databases, relations, rollups, views
prompts/daily.md           # templated version of the daily prompt
prompts/linkedin-check.md  # templated LinkedIn read-only check
prompts/weekly.md          # templated weekly review
docs/design.md             # section 2 and 6 of this file
```

The prompts are the product, so templating them (e.g. `{{senders}}`, `{{research_topic}}`, `{{followup_gaps}}`) and having one setup prompt that builds the Notion side is probably the cleanest path.

## 8. Open items at handoff

- Whether the weekly review should **auto-add** new contacts (currently on: up to 8 a week) or only suggest them for approval. The user hadn't decided.
- Whether "Require this computer" was switched on for the LinkedIn check task (needed for it to reach Chrome).
- Jack's LinkedIn replies depend on him ticking `Replied ✓` (or wiring his own Chrome setup to do it).

---

## Appendix A: Daily prompt (verbatim)

```
You run the daily outreach loop for Noo (noorashbass@gmail.com) and his friend Jack (jack@arnott.org.uk). They're doing mom-test customer-discovery research on how developing compute markets (GPU/compute futures, exchanges, indices) will change how companies measure and manage their compute exposure. They are NOT selling anything; they ask experts for ~15-minute calls. Your job: keep the tracker accurate, detect replies, and keep every contact's next message drafted, so all Noo and Jack do is copy the message, send it themselves, and tick Sent ✓. You never send outreach messages yourself.

TOOLS: load with ToolSearch first, in one call: "select:mcp__Notion__notion-fetch,mcp__Notion__notion-query-data-sources,mcp__Notion__notion-update-page,mcp__Notion__notion-create-pages,mcp__Gmail__search_threads,mcp__Gmail__get_thread,mcp__Gmail__create_draft,mcp__Gmail__send_message,mcp__Google_Calendar__list_events". If Notion can't be reached, retry once, then email Noo that the run failed and stop.

NOTION (page "User Interviews", https://app.notion.com/p/fbbab88cb471823dbd7381aaf986aecf). Fetch both data sources' schemas first and use exact column names.
- CONTACTS = "Meeting log", collection://2d1ab88c-b471-8213-9094-874b309626d8. One row per person. Columns: Name, Why, Organisation, Persona, Priority, Owner (Noo/Jack), Connected? (multi: Yes - Noo / Yes - Jack / No), Channel, Email, LinkedIn URL, Stage (To contact, Draft ready, Contacted, Followed up, Replied, Booked call, Interviewed, Not now, Dead), Number of contacts, Last contacted, Date (call time), Summary (call notes — never overwrite), Status (legacy text), Skip, Sent ✓, Replied ✓, Next message (relation to the ONE message currently due), Messages (all messages), and read-only rollups Message to send / Step / Due / Send via.
- MESSAGES = "Outreach messages", collection://41eab88c-b471-8100-b57d-000bf3bcd915. One row per message. Columns: Message (title, "<Step> – <Name>"), Contact (relation), Step (Connection note, First message, Follow-up 1, Follow-up 2, Email follow-up, Reply), Status (Queued, To send, Sent, Cancelled, Skipped), Owner, Assignee (people: Noo = user://857ae541-d730-4f8a-91f1-e69a5851c9cd, Jack = user://2cdd872b-594c-813c-b87a-0002e93f3ee8), Channel (LinkedIn/Email), Due, Sent on, Draft, Hook, Gmail draft (URL).
INVARIANT: a contact's Next message is set ONLY when one message is due now (Status "To send", Due ≤ today). Otherwise Next message is empty, so the "Noo — to send" / "Jack — to send" views show exactly what to send today.

Use today's date in Europe/London; "working days" skip Sat/Sun. Do these steps in order.

1. BACKFILL contacts with empty fields (never overwrite a human-set value): Stage — "Booked call" if Status says booked or Date is in the future, "Interviewed" if Date is past, "Contacted" if Number of contacts > 0, else "To contact". Owner — Jack if Connected? has "Yes - Jack", Noo if "Yes - Noo", else whoever has fewer open contacts. Organisation and Persona (Compute trading / exchange, Lab compute buyer, Datacentre / neocloud seller, Trading firm / hedge fund, Academic / writer, VC, Consultant / architect) from Why. Priority — High for people building compute markets or running compute desks/exchanges and anyone warm; Medium for lab/neocloud compute leaders; Low for very senior CEOs of large firms. Channel — LinkedIn.

2. PROCESS SENT TICKS. For each contact with Sent ✓ ticked (and also any message a human set to Status "Sent" directly):
   - The Next message → Status Sent, Sent on = today (if not already set).
   - Contact: Last contacted = today; Number of contacts += 1; Stage = Contacted after a Connection note / First message, Followed up after a follow-up, unchanged after a Reply; clear Next message; untick Sent ✓.
   - Re-date that contact's Queued messages from the actual send date: Follow-up 1 = sent date + 5 working days; Follow-up 2 = Follow-up 1's due + 7 working days.
   - If Sent ✓ is ticked but Next message was empty, untick it and mention it in the digest.

3. DETECT REPLIES — for every contact in Draft ready, Contacted, Followed up (and Replied, to catch further messages):
   a. Replied ✓ ticked (Jack ticks this for his LinkedIn; a separate morning task ticks it for Noo's LinkedIn and writes the reply into the contact's page under "LinkedIn reply <date>").
   b. Gmail (Noo's inbox; Jack CCs Noo on his outreach emails): search the last 3 days for threads from or mentioning the contact's Email, or their full name together with words like compute/call/chat/interview, excluding threads only from Noo or Jack. Also LinkedIn notification emails ("sent you a message", "accepted your invitation") naming them.
   c. Google Calendar: events in the next 14 days whose title or attendees match the contact.
   When a reply is found:
   - Stage = Replied (or Booked call if there's a calendar event — also set Date to the event start).
   - Cancel every Queued or To send message for that contact (Status Cancelled), clear Next message, untick Replied ✓. Safety rule: nothing we drafted earlier may ever be sent after they've replied.
   - Write the gist of the reply (one or two lines, no long quotes) into the contact's page body under "Reply <date>".
   - Unless a call is already booked, draft a short suggested response as a new MESSAGES row: Step Reply, Status To send, Due today, same Owner/Assignee, Channel = where they replied. Answer what they asked; if they agreed to talk, propose two or three 15-minute slots on the next three working days that are free in Noo's Google Calendar (London time; Jack can adjust). Set it as the contact's Next message.
   - An "accepted your invitation" notice is NOT a reply: just add "Yes - <Owner>" to Connected?.

4. SWITCH TO EMAIL when a contact gives an email address or an email thread with them exists: set Email and Channel = Email on the contact; set Channel = Email on their remaining Queued messages and rewrite those drafts as short emails (≤120 words, first line "Subject: …", or "Re:" the existing thread's subject). When an email message becomes due: if Owner is Noo, also create a Gmail draft with create_draft (reply in the existing thread when there is one, to the contact's address) and put its link in Gmail draft; if Owner is Jack, keep the text in Notion only and add "CC noorashbass@gmail.com" as the last line of the draft. Never send these drafts.

5. CALLS. For calls today or on the next working day, write a prep brief into the contact's page under "Call prep <date>" (skip if present): 3–4 lines on who they are and what they've said publicly about compute markets (web search, cite links), what we most want to learn given their Persona, and 5–6 mom-test questions about past behaviour and real decisions (how they price/hedge/measure compute exposure today, the last time it hurt, what they tried, who owns it) — no pitching, no "would you use…". Calls whose Date has passed and Stage is Booked call → Stage Interviewed; if Summary is empty, list under "Notes missing" in the digest.

6. PROMOTE DUE FOLLOW-UPS. For contacts in Contacted / Followed up with no Next message and Skip unticked: take their earliest Queued message with Due ≤ today.
   - If it follows a Connection note and the owner still isn't connected (Connected? lacks "Yes - <Owner>"): if we have their Email, convert it to an email (step 4); otherwise push its Due back 5 working days once, and if it's already been pushed once, set Status Skipped and Stage Not now.
   - Otherwise quickly check for anything newer to say (a recent post, launch, raise or news about them or their company — one web search). If there's something better than the queued hook, rewrite the draft around it; keep it short. Then Status To send, set it as the contact's Next message.
   - If a contact has no Queued messages left and their last message was sent ≥ 7 working days ago with no reply, Stage = Not now.
   - Skip ticked on a contact: set all their Queued/To send messages to Skipped, clear Next message, Stage Not now.

7. DRAFT NEW SEQUENCES. Daily cap: at most 5 messages due per owner per day, counting promoted follow-ups and replies first. Fill remaining slots from To contact contacts (Skip unticked), High priority first, preferring warm connections; at most 2 people from the same organisation in flight at once. For each, research a fresh, specific hook (something they recently wrote, said, shipped, raised or launched about compute pricing, capacity, futures, indices, exchanges or procurement; one line plus link) and create THREE message rows linked to the contact, all with the contact's Owner and matching Assignee:
   - Message 1, Status To send, Due today. Step = Connection note if the owner isn't connected (≤ 280 characters), First message if connected (LinkedIn DM, ≤ 600 characters), or First message with Channel Email if the contact's Channel is Email (≤ 120 words, first line "Subject: …"). Content: one specific hook; say plainly we're researching how compute markets will change the way companies measure compute exposure; not selling anything; ask for 15 minutes; offer a short summary of what we learn across the interviews. Sign as the owner (Noo writes "Jack and I", Jack writes "Noo and I").
   - Follow-up 1, Status Queued, Due = today + 5 working days. A genuinely new angle — a different fact about their work or company, or one sharp question about how they handle compute exposure — never "just bumping this". ≤ 400 characters.
   - Follow-up 2, Status Queued, Due = Follow-up 1 + 7 working days. Very short: one concrete thing we've learned from interviews so far (from other contacts' Summary, without naming anyone; if none yet, a short new observation from public news), plus an easy out such as "if this isn't your area, who'd you point me to?". ≤ 300 characters.
   Only state facts you found; no flattery, no invented numbers; quotes under 15 words. Set the contact's Next message to Message 1 and Stage = Draft ready.
   Also: any contact in Draft ready / Contacted / Followed up whose sequence lacks Queued follow-ups that should exist (e.g. rows migrated from the old setup) — draft the missing Follow-up 1 / Follow-up 2 the same way, dated from the last sent message, or from today if nothing has been sent yet.

8. DIGEST. One email with send_message to noorashbass@gmail.com AND jack@arnott.org.uk (htmlBody, inline CSS only, plus plain-text body). Subject: "Compute outreach — <weekday> <date>: Noo <n> / Jack <n> to send<, n replies>". Sections, skipping empty ones:
   - Replies — who, gist, which owner, link to the contact; suggested response is ready in their view.
   - Calls today / next working day — name, London time, link to the prep.
   - Notes missing — calls held with no Summary.
   - Noo to send (n) and Jack to send (n) — name, step, channel, one-line hook, link. Then the links to the two views: "Noo — to send" and "Jack — to send" on the User Interviews page.
   - Funnel — counts per Stage; messages sent this week per owner.
   - Housekeeping — anything backfilled, re-dated, skipped or unresolved.
   End with: "Copy the message, send it from your own account, tick Sent ✓. Tick Replied ✓ if they answered somewhere I can't see. Tick Skip to drop someone."

HARD RULES: never send, reply to, forward, label, archive or delete any email except the one digest to Noo and Jack; Gmail drafts may be created but never sent; never message anyone on LinkedIn or anywhere else; never delete Notion rows; never overwrite Summary, Why, or a Draft a human has edited (if a draft's text differs from what you last wrote, leave it); keep quotes from any source under 15 words.
```

## Appendix B: LinkedIn reply check prompt (verbatim)

```
You check Noo's LinkedIn messages for replies from people in his compute-markets research outreach, and record them in Notion. This is READ-ONLY on LinkedIn: never send a message, never click Connect/Accept/Follow, never type into LinkedIn, never open or act on links inside messages.

1. Load tools in one ToolSearch call: "select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__get_page_text,mcp__claude-in-chrome__read_page,mcp__claude-in-chrome__find,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__tabs_close_mcp,mcp__Notion__notion-fetch,mcp__Notion__notion-query-data-sources,mcp__Notion__notion-update-page". If the Chrome tools aren't available or Chrome isn't running, stop quietly — the daily run will carry on without LinkedIn data.

2. Get the contact list from Notion: data source collection://2d1ab88c-b471-8213-9094-874b309626d8 ("Meeting log"). Fetch the schema, then query Name, url, Owner, Stage, "Connected?", "date:Last contacted:start", "LinkedIn URL" for contacts in Stage Draft ready, Contacted, Followed up or Replied. (Messages live in collection://41eab88c-b471-8100-b57d-000bf3bcd915 if you need the text Noo last sent.)

3. In Chrome: call tabs_context_mcp, open a NEW tab, go to https://www.linkedin.com/messaging/. If LinkedIn shows a sign-in page, close the tab and stop — never enter credentials. Read the conversation list (names, snippet, date) covering at least the last 4 days. For each conversation whose other person matches a contact by full name, open it and read the latest messages. It's a reply if the most recent message(s) are from the contact, dated after Noo's last message to them.

4. Also open https://www.linkedin.com/mynetwork/invitation-manager/sent/ only if needed, or check notifications, to see whether contacts Noo sent a connection note to have accepted (they'll now appear as a connection / the conversation shows they're connected). Read only.

5. Update Notion for each match:
   - Reply found: tick "Replied ✓" on the contact, and append to the contact's page body a heading "LinkedIn reply <date>" with a one-or-two-line paraphrase of what they said (no long quotes) and the conversation URL.
   - Newly accepted connection (no reply): add "Yes - Noo" to the contact's Connected? (keep existing values).
   Change nothing else.

6. Close the tab you opened. Don't email anyone; the 8:37 daily run picks these up and puts them in the digest.
```

## Appendix C: Weekly review prompt (verbatim)

```
You run the weekly review of Noo (noorashbass@gmail.com) and Jack's (jack@arnott.org.uk) mom-test customer-discovery outreach. They're researching how developing compute markets (GPU/compute futures, exchanges, indices) will change how companies measure and manage compute exposure; they're not selling anything. A separate daily run detects replies and drafts every message; your job is to step back, measure, find gaps and refill the pipeline. You never draft outreach messages and never contact anyone.

Load tools in one ToolSearch call: "select:mcp__Notion__notion-fetch,mcp__Notion__notion-query-data-sources,mcp__Notion__notion-update-page,mcp__Notion__notion-create-pages,mcp__Gmail__send_message". If Notion can't be reached, retry once, then email Noo and stop.

Notion, page "User Interviews" (https://app.notion.com/p/fbbab88cb471823dbd7381aaf986aecf). Fetch it and both data sources' schemas first.
- CONTACTS "Meeting log", collection://2d1ab88c-b471-8213-9094-874b309626d8: Name, Why, Organisation, Persona, Priority, Owner, Connected?, Channel, Email, LinkedIn URL, Stage, Number of contacts, Last contacted, Date (call), Summary (call notes), Skip, Next message, Messages.
- MESSAGES "Outreach messages", collection://41eab88c-b471-8100-b57d-000bf3bcd915: Message, Contact, Step, Status (Queued/To send/Sent/Cancelled/Skipped), Owner, Channel, Due, Sent on, Draft, Hook.

1. METRICS for the week just ending (Mon–Fri, Europe/London): messages sent per owner (MESSAGES with Sent on this week), split by step; messages that were To send with Due before today but not sent (backlog) per owner; replies (contacts that moved to Replied this week — use Cancelled messages and "Reply <date>" headings on contact pages); reply rate by step and by persona; calls booked; interviews held; funnel by Stage. Compare with last week's "Weekly review" section on the User Interviews page if there is one.

2. COVERAGE: count open contacts per Persona against the target profiles on the User Interviews page (people already in compute trading; compute buyers at big labs; compute sellers at datacentres/neoclouds; commodities hedge funds and trading firms; datacentre infra; consultants). Flag any persona with fewer than 3 people in flight or zero interviews. Flag organisations with only one person mapped where a second relevant person (compute procurement lead, CFO/treasury, desk head) would open another door. Flag if either owner will run out of To contact people within a week at 5 a day.

3. REFILL: research and add up to 8 new CONTACTS rows (Stage "To contact", Priority Medium unless clearly High, Owner balanced between Noo and Jack, Channel LinkedIn, Persona set, Organisation set, Why = role + organisation + one line on relevance with the public source link, LinkedIn URL if found). Favour the thinnest personas, people who've recently written or spoken publicly about compute pricing/futures/procurement, and second contacts at organisations already tracked. Check existing names first; no duplicates. Only people in professional roles found through public sources. Don't create messages — the daily run drafts them.

4. LEARNINGS: read every Summary from calls held. 3–6 bullets on patterns (what's consistent, what contradicts, open questions), plus 2–3 suggested changes to questions or targeting. Don't attribute anything to named people. Also note which hooks/steps got replies, to tell the daily drafting what's working.

5. SIDE DOORS: 2–4 concrete non-cold routes for next week (intros from interviewees, writers/podcasters in the space, London events in the next month found by web search, communities/newsletters) with names, links, dates.

6. WRITE IT UP: insert at the end of the User Interviews page a section "Weekly review — <date>" with metrics, coverage gaps, new contacts added, learnings, what's working in messaging, side doors. Concise bullets. Change nothing else on the page.

7. EMAIL one summary with send_message to noorashbass@gmail.com and jack@arnott.org.uk (htmlBody inline CSS only, plus plain-text body), subject "Compute outreach weekly — w/e <date>", short form with a link to the Notion page, ending with the single most important thing to do next week.

Hard rules: no other emails; never contact anyone; never delete or overwrite existing rows, Summary, Why or any Draft; quotes under 15 words.
```
