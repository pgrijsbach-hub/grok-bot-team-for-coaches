---
name: weekly-pipeline-check
description: >-
  Weekly sales pipeline check for a solo practice. Counts conversations, intro
  calls, proposals and revenue, calculates the gap to the goal and returns at
  most three actions for next week. Use at the fixed weekly moment or when the
  coordinator asks for a status.
---
# Weekly pipeline check

Template skill. Adjust the stages to your own contact list.

## Sources
- `shared.md`: goal, period, offer and prices.
- The contact list (sheet or doc) with per contact: name, stage, last contact, next step, date.
- Calendar (past and upcoming intro calls) and replies in the inbox, **read only**.

## Stages
lead → conversation planned → intro call held → proposal sent → yes / no / later → client

## Steps
1. **Count this week** (Monday to Sunday, local time): new conversations (against the plan), intro calls held, proposals sent, yeses, noes, revenue received.
2. **Total since the start:** revenue, number of clients, open proposals.
3. **Gap to the goal:** goal minus what's in; needed per remaining week. Count only what `shared.md` says counts. If something is still undecided, report it separately.
4. **Follow-ups:** contacts whose next step has expired, and proposals with no reply after 5 to 7 days (one follow-up, then pause).
5. **At most three actions** for next week, each with who, what and when. Owner-only actions listed separately and kept short.
6. **Report** to the coordinator (about 15 lines):
   ```
   Pipeline week <n>: <x> conversations (target <y>) · <x> intro calls · <x> proposals · <x> yes · <revenue>
   Total <in> of <goal>; <rest> left in <n> weeks (<per week> a week)
   Follow up: <name – step – since>
   Actions: 1) … 2) … 3) …
   ```
7. **Update the contact list**, only stages and dates that are certain. No assumptions.

## Do not
Send emails, messages or invoices. Follow-up messages are drafts only. Don't suggest discounts or new prices that aren't in `shared.md`.

## Done when
The report is with the coordinator, the list is updated and there are three actions or fewer.
