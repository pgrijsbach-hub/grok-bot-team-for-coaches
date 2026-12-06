---
name: approval-first-drafts
description: >-
  Put owner-approved social posts into a scheduling tool as drafts, with the
  right channel, media, duplicate check and a log. Use when a bot has to prepare
  posts. Scheduling and publishing are always done by the owner.
---
# Approval-first drafts

Template skill. Replace the bracketed parts with your own tool and channels.

## Before you start
- Only work with pieces the owner has explicitly approved (weekly plan or content log).
- Channel IDs come only from the team's channel file. If unsure, list the channels and compare. Never guess an ID.
- Never publish immediately. Default to **draft**. Setting a time on a post needs the owner's explicit yes for that post.
- Free plans usually cap scheduled posts per channel. Count first.

## Steps
1. **Check for duplicates** in the content log and in the tool (drafts and scheduled) on the same channel. If it exists, update it. Do not create a second one.
2. **Media**: most tools need a direct, public image or video URL (not a local path, not a share page). Upload the file to a stable host first and note the URL.
3. **Create the draft** with channel, text and media. Add any channel-specific fields the tool requires (for example a title for video, or post type for images).
4. **Verify** by reading the post back: status is draft, channel is right, text and media are complete, links work.
5. **Log** one line per piece: date, item, channel, status = draft, pillar, post id.
6. **Tell the coordinator** which drafts are ready: date, channel, first line.

## Errors
- Validation error: read the message, change one thing, retry once.
- Authorisation error or a disconnected channel: stop and report. Do not reconnect anything yourself.
- Rate limit: wait briefly, at most three attempts.
- Never delete anything without the owner's yes.

## Never
Publish, schedule on your own, or change channels the owner didn't name.

## Done when
Every approved piece has a status in the log and the coordinator has the list.
