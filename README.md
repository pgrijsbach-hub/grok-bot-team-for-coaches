# A team of Grok Bots for a solo coach

An open template for running a one-person coaching or teaching practice with a small team of [Grok Bot](https://grok.com) assistants, with **you approving everything that leaves the building**.

I'm Paul Bach, a meditation teacher and spiritual life coach in Amsterdam ([paul-bach.com](https://paul-bach.com)). I am not a software developer and I haven't written the code behind this. I describe what I need, and the bots write their own skills and notes with me. This repo is what I've learned so far, cleaned up so someone else can start from it.

> I teach stillness for a living. This setup is how I run a business without losing it: the bots prepare, I decide, and nothing leaves without me.

> **Status:** a working setup, shared honestly. Parts of it are paused to save usage, and some of it hasn't worked (see [What didn't work](#what-didnt-work)). It is a starting point, not a finished product.

## What this is

- A way to split a practice into **roles**, each handled by one bot, with **one coordinator** (a "Chief of Staff") that is the only bot talking to the owner.
- Four plain-text habits that keep the team predictable:
  1. **One source of truth** (`shared.md`) that every bot reads first: prices, dates, offer, tone, rules.
  2. **A decision log** (`decisions.md`), so the owner never has to make the same decision twice.
  3. **Approval first**: bots draft, the owner decides. Nothing is sent, posted, scheduled or paid without an explicit yes.
  4. **A usage governor**: a rule for which work still runs when the weekly limit is getting close.
- Three reusable skill templates, written in English and stripped of anything personal: [`templates/skills/`](templates/skills).

## Why it might be useful

Most Grok Bot examples show one bot doing one job. A solo practice has many small jobs (inbox, content, newsletter, follow-ups, planning) that depend on each other and on the owner's tone and ethics. The hard part isn't getting a bot to do a task. It is keeping several of them consistent, honest and cheap to run. The files here are my answer to that.

## Repository map

| Path | What's in it |
| --- | --- |
| [`docs/architecture.md`](docs/architecture.md) | The roles, how they hand work to each other (with a diagram), the usage governor and the rules that keep it safe |
| [`templates/context/shared.md`](templates/context/shared.md) | Template for the single source of truth |
| [`templates/context/decisions.md`](templates/context/decisions.md) | Template for the decision log |
| [`templates/skills/approval-first-drafts/`](templates/skills/approval-first-drafts/SKILL.md) | Put owner-approved posts in a scheduler as **drafts**, never publish |
| [`templates/skills/inbox-archive-safely/`](templates/skills/inbox-archive-safely/SKILL.md) | Clean a full inbox by labelling and archiving, never deleting |
| [`templates/skills/weekly-pipeline-check/`](templates/skills/weekly-pipeline-check/SKILL.md) | A weekly count of conversations, calls and revenue, ending in at most 3 actions |

## How to use it

1. Create a Chief of Staff bot. Paste in `templates/context/shared.md` (filled in with your own facts) and the coordination rules from `docs/architecture.md`.
2. Add the roles you actually need, one at a time. Start with two or three. I did not start with a full team and you shouldn't either.
3. Copy the skills you want into the relevant bot, then change the names, labels and tools to your own.
4. Keep the approval rule from day one, even when it feels slow.

Everything is plain Markdown. Nothing here connects to your accounts.

## What's deliberately not here

No client information, no real prices, no account identifiers and no private notes. Anything that concerns clients or the owner's personal life stays out of the shared files and out of this repo. If you adapt this, decide early what is allowed in `shared.md` and treat the rest as off limits for the other bots.

## What didn't work

Honest notes, because they're the useful part:

- **Too many routines.** I started with many scheduled routines. Most added noise and used up the weekly limit. I now run a handful and add one only when an old one is removed.
- **Too many notifications.** Bots that report every step get ignored. The owner now hears only the morning briefing, decisions that need a yes, and truly urgent items.
- **Duplicate work.** Two bots doing the same task wasted usage and produced conflicting versions. Every task now has exactly one owner bot.
- **Reading everything.** Early on bots loaded whole inboxes and whole spreadsheets. Now large inputs are filtered with small scripts first and bots load only what they need.
- **Hitting the weekly limit.** This is why the usage governor exists. It is still the main constraint.

## Limits and licence

This describes one person's setup for one kind of practice. It is not advice for regulated work. If you coach or teach, keep your own professional and privacy rules above any template.

Released under the [MIT licence](LICENSE). If you use it, a note on what you changed helps me improve it.
