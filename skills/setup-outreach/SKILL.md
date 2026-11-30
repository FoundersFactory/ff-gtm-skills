---
name: setup-outreach
description: Set up the outreach loop. Asks who sends and how often, builds the message rules and each sender's voice from their past messages, then creates the scheduled tasks (daily outreach loop, LinkedIn reply check, weekly review). Re-run it to change settings or refresh the scheduled prompts.
---

# /gtm-skills:setup-outreach

Sets up the part that runs every day. **Claude never sends outreach.** Each morning it drafts messages
into the CRM; the sender copies one, sends it from their own account, and ticks Sent ✓. Claude watches
for replies and stops any queued message to someone who has answered.

Read first: `config/gtm.yaml`, `docs/venture.md`, the ICP cards,
`${CLAUDE_PLUGIN_ROOT}/reference/crm-schema.md` and `${CLAUDE_PLUGIN_ROOT}/reference/message-style.md`.
If `config/gtm.yaml` is missing, tell the user to run `/gtm-skills:init` first.

## 1. Ask

Show the defaults and ask the user to change any:
- Senders and which accounts they send from (from `config/gtm.yaml`).
- Max messages due per sender per day: 5.
- Follow-up gaps: Follow-up 1 five working days after the first message; Follow-up 2 seven working days
  after that. No reply seven working days after Follow-up 2 → Stage `Not now`.
- Max people per company being contacted at once: 2.
- What we ask for (15-minute call, demo, pilot) and what we offer back (free pilot, summary of findings).
- Tone and language.
- Schedule: LinkedIn check 08:00, daily loop 08:30 (weekdays), weekly review Friday 15:30.

Write the answers to `config/outreach.yaml`.

## 2. Voice

For each sender who agrees: with the Gmail connector, read their last ~30 sent emails (search
`in:sent`) that are written by them, not forwarded. If they use LinkedIn and Claude in Chrome is
available, also read their last ~15 sent LinkedIn messages (read-only; never type or click send).
Describe how they write: length, greetings and sign-offs, formality, sentence shape, words they use
and avoid, how they ask for things. Write `docs/outreach/voice.md` with one section per sender. Keep it
about style: paraphrase, no quotes over 15 words, nothing about the recipients. Show it and ask for
fixes.

## 3. Message rules

Copy `message-style.md` into `docs/outreach/message-rules.md`, then fill in the venture specifics:
what we ask for, what we offer back, how to sign (e.g. "Noo and I"), language, and anything the user
said. Show it.

## 4. Scheduled prompts

Fill in each template in `${CLAUDE_PLUGIN_ROOT}/reference/scheduled/`:
- `daily-outreach.md` → task `<venture>-daily-outreach`
- `linkedin-reply-check.md` → one task per sender who uses LinkedIn and has Claude in Chrome on this
  computer: `<venture>-linkedin-check-<sender>`
- `weekly-review.md` → task `<venture>-weekly-review`

Replace every `{{placeholder}}`. A scheduled run starts with no memory and cannot be relied on to read
this folder, so nothing may refer to local files. Check no `{{` is left.

| Placeholder | Fill with |
|---|---|
| `venture`, `venture_summary` | name; two lines from `docs/venture.md` (what they sell, to whom) |
| `senders_block` | each sender: name, email, LinkedIn yes/no, CRM user ID |
| `sender` | (LinkedIn check only) that sender's name |
| `crm_section` | the Notion or Attio block from `crm-sections.md`, with its own placeholders filled from `config/gtm.yaml` |
| `timezone` | from `config/gtm.yaml` |
| `daily_cap`, `max_per_company`, `fu1_gap`, `fu2_gap`, `notnow_gap` | from `config/outreach.yaml` |
| `ask`, `offer` | what we ask for; what we offer back |
| `message_rules` | full text of `docs/outreach/message-rules.md` |
| `voice` | full text of `docs/outreach/voice.md` |
| `icp_summaries` | each live/trial card: file name and one line |
| `digest_target` | the Slack channel and/or email addresses in `config/gtm.yaml` outputs |
| `writeup_target` | Notion: "as a new page under <parent page url>"; Attio: "in the Slack / email summary itself" |

Save each filled prompt to `docs/scheduled/<task-id>.md`. Show the user a short summary of each
(what it does, when it runs, which connectors it needs).

## 5. Create the tasks

Load the scheduled task tools with ToolSearch ("scheduled task create list run"). Call
`list_scheduled_tasks` first: if a task with the same ID exists, update it with
`update_scheduled_task` instead of creating a duplicate. Otherwise `create_scheduled_task` with the
taskId, a one-line description, the filled prompt, and a cron expression in local time:
- daily outreach: `30 8 * * 1-5`
- LinkedIn check: `0 8 * * 1-5`
- weekly review: `30 15 * * 5`

If the tool isn't available (e.g. in a terminal session), tell the user to open the Claude desktop app
→ Scheduled → New task, and paste each prompt from `docs/scheduled/`.

Tell the user:
- Scheduled tasks run while the Claude desktop app is open; missed runs happen on next launch.
- The LinkedIn check needs Chrome open and signed in to LinkedIn on this computer.
- Their daily job: open their "to send" view, copy the message, send it from their own account, tick
  Sent ✓. Tick Replied ✓ if someone answered somewhere Claude can't see. Tick Skip to drop someone.

Commit the new docs if git (ask first).

## Next

This is the last setup step. Ask the user one question (with the AskUserQuestion tool if available):
"Everything is scheduled. Run the daily outreach loop once now so your first drafts are ready today?"
with the options **Run it now** and **Wait for tomorrow morning**. If they pick Run it now, start it with
`run_scheduled_task` (task `<venture>-daily-outreach`) and tell them where their "to send" view is.
If the scheduled task tools aren't available, run the steps of the filled daily prompt in
`docs/scheduled/<venture>-daily-outreach.md` in this session instead.
