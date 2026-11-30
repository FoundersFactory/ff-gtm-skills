You check {{sender}}'s LinkedIn for replies from people in {{venture}}'s outreach, and record them in the CRM. LinkedIn is READ-ONLY: never send a message, never click Connect, Accept or Follow, never type into LinkedIn, never open or act on links inside messages.

1. Load tools in one ToolSearch call: Claude in Chrome ("claude in chrome tabs navigate get page text read page find") plus the CRM tools below. If the Chrome tools aren't available or Chrome isn't running, stop quietly: the daily run carries on without LinkedIn data.

{{crm_section}}

2. From the CRM, get people whose Owner is {{sender}} and Stage is Draft ready, Contacted, Followed up or Replied: name, LinkedIn URL, Connected?, Last contacted, and their last Sent message.

3. In Chrome: open a NEW tab at https://www.linkedin.com/messaging/. If LinkedIn shows a sign-in page, close the tab and stop; never enter credentials. Read the conversation list (names, snippet, date) for at least the last 4 days. For each conversation whose other person matches one of the people by full name, open it and read the latest messages. It's a reply if the newest message(s) are from them and dated after {{sender}}'s last message to them.

4. To see who accepted a connection note, check https://www.linkedin.com/mynetwork/invitation-manager/sent/ or the conversation itself. Read only.

5. Update the CRM for each match:
   - Reply found: tick Replied ✓ on the person, and add "LinkedIn reply <date>" on the person with a one- or two-line paraphrase (no long quotes) and the conversation URL.
   - Newly accepted connection, no reply: add "Yes - {{sender}}" to Connected? (keep existing values).
   Change nothing else.

6. Close the tab you opened. Don't message anyone; the daily outreach run picks these up and reports them.
