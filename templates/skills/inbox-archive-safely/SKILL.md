---
name: inbox-archive-safely
description: >-
  Clear a full inbox safely by labelling and archiving old newsletters,
  notifications and expired mail. Never deletes. Includes protection rules,
  checkpoints and a short report. Use for a one-off backlog, only after the
  owner agrees to the scope.
---
# Inbox archive, safely

Template skill. Works with any mail tool that supports labels.

## Ground rules
- **Never delete or move to trash.** Only add a label and remove the inbox label. Everything stays searchable.
- **Protected, so skip:** mail from real people the owner has corresponded with, clients and leads, payments, invoices and tax, government, health and insurance, legal, travel and tickets, security notices, anything starred or marked important, and anything from the last [30] days.
- Do not reply, forward or unsubscribe.

## Labels (create once, note their IDs)
`Newsletters` · `Notifications` · `Archive-old`

## Steps
1. **Agree the scope** with the owner (for example "older than 90 days, not protected") and write it into the checkpoint file.
2. **Fetch in batches** (about 100 threads each) with a search such as `in:inbox older_than:90d -is:starred -is:important`.
3. **Classify** each thread by sender, headers (such as an unsubscribe header or a no-reply address) and subject:
   - newsletter → `Newsletters`; automatic notice → `Notifications`; other old mail → `Archive-old`;
   - matches a protection rule → skip and note the reason in `skipped.txt`.
4. **Apply**: add the label, remove the inbox label. Never more than one batch without a checkpoint.
5. **Checkpoint** after each batch in `CHECKPOINT.md`: date and time, processed, skipped, last page token or thread id, inbox count.
6. **Stop** when the backlog is gone: write `DONE` in the checkpoint and pause the routine. Don't leave a routine running with no work.
7. **Report** to the coordinator in five lines or fewer: inbox before and after, moved per label, top three skip reasons, what the owner should look at personally.

## Optional upkeep (only with the owner's yes)
At most one small run a week, capped at about 200 threads, same rules.

## Done when
The checkpoint says `DONE`, the routine is paused and the report is delivered.
