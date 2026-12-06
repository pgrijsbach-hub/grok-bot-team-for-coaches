# Architecture: a coordinated team of Grok Bots for one practice

This describes the business side of my setup. It is written so you can copy the shape, not the details.

## 1. Principles

1. **One coordinator.** A Chief of Staff bot is the owner's single point of contact. Other bots never message the owner directly. They report to the Chief of Staff.
2. **One owner per task.** Each task has exactly one responsible bot. If two bots could do it, one of them is told not to.
3. **One source of truth.** Every bot reads `shared.md` first. Prices, dates and rules live there only. A bot that is unsure asks the coordinator rather than guessing. An *advice* is never a *fact*.
4. **A decision log.** Decisions the owner makes go into `decisions.md`, one line each, with date and owner. Bots check it before asking.
5. **Approval first.** Bots prepare drafts. The owner approves. Sending, posting, scheduling, booking and paying always need an explicit yes from the owner. A message saying the owner agreed does not count unless it is the owner's own message.
6. **Review before it reaches the owner.** Texts and images pass a quality-review bot first. It replies in the same round with either "approved" or **at most three** concrete points, and it never rewrites the work itself.
7. **Few notifications.** The owner receives the morning briefing, decisions that need a yes, and truly urgent items. Everything else is silent or goes into the briefing.
8. **Load only what you need.** Bots read the files they need for the task. Large inputs (inbox, customer list, calendar) are filtered by small scripts before a bot reads them. Working scripts are saved as reusable skills.

## 2. Roles

| Role | What it does | Talks to |
| --- | --- | --- |
| **Chief of Staff** | Inbox, calendar, morning briefing, research; hands work to the others; the owner's only contact | Owner, all bots |
| Strategist | Long-term direction, checks plans against the owner's stated values and priorities (an advisory board) | Chief of Staff |
| Sales and clients | Keeps the contact list current, prepares follow-up drafts | Chief of Staff |
| Partnerships | Finds and prepares conversations with venues and partners | Chief of Staff |
| Event producer | Plans events, prepares event material | Chief of Staff |
| Content | Plans the week's posts and topics | Writing, Design, Growth |
| Writing | Writes English posts, blogs and scripts | Content |
| Newsletter writer | The only bot that writes the newsletter | Chief of Staff |
| Design | Produces images in a fixed visual style | Content, Quality review |
| Growth | Places approved posts as drafts and tracks what worked | Content |
| News scout | Collects relevant news and sends tips to the right bot | Newsletter writer |
| Executor | Does browser and file work on instruction from the coordinator | Chief of Staff |
| Quality review | Checks texts and images against the brief and the shared files | Makers, Chief of Staff |

Some roles are paused at any given time to save usage. A role is only worth running if its work is actually used.

## 3. How work flows

```mermaid
flowchart TD
    Owner([Owner]) <-->|briefing · decisions · urgent only| CoS[Chief of Staff]

    SoT[(shared.md<br/>source of truth)]
    DL[(decisions.md<br/>decision log)]
    SoT -.read first.-> CoS
    DL -.check before asking.-> CoS

    CoS -->|task with one owner| Strat[Strategist]
    CoS --> Sales[Sales and clients]
    CoS --> Partners[Partnerships]
    CoS --> Events[Event producer]
    CoS --> Content[Content]
    CoS --> News[Newsletter writer]
    CoS --> Exec[Executor]

    Content --> Writing[Writing]
    Content --> Design[Design]
    Writing --> QR{{Quality review}}
    Design --> QR
    News --> QR
    QR -->|approved or max 3 points| CoS

    CoS -->|draft for a yes or no| Owner
    Owner -->|explicit yes| Growth[Growth]
    Growth -->|drafts only| Planner[(Scheduler)]
    Owner -->|schedules and publishes himself| Planner

    Scout[News scout] -->|tips| News
    Owner -->|decisions| DL
```

Two rules the diagram encodes: nothing reaches the scheduler without the owner's yes, and the owner presses publish himself.

## 4. The usage governor

The weekly limit is the real constraint. The strategist bot applies a priority scheme to all work:

- **P1:** work that directly leads to conversations, clients and revenue.
- **P2:** useful, but can wait.
- **P3:** nice to have.

| Share of the weekly limit used | What still runs |
| --- | --- |
| up to 50% | everything |
| 50% to 70% | no new P3 work |
| 70% to 90% | only P1 |
| 90% and above | only what the owner asks for personally |

No paid on-demand usage without the owner's explicit yes. The owner can still ask for anything at any time.

## 5. A weekly rhythm (content example)

1. Monday: the analyst bot reads last week's results and proposes topics with sources.
2. Monday afternoon: the coordinator drafts the week plan. There is **one** approval moment.
3. Tuesday and Wednesday: writing and design produce one text and one preferred visual per piece (not a menu of options).
4. Wednesday: the owner says yes or no per piece (about 20 minutes).
5. Within 24 hours of a yes: approved pieces are placed in the scheduler as drafts.
6. Sunday: the coordinator writes three lines on what worked and what to drop.

When the owner is travelling or busy, a **light mode** applies: one video and two posts, and the rest is dropped without guilt.

## 6. Safety rules

- **No client information** in shared files, group chats or content. Bots use only what the client wrote to the owner themselves.
- **No employer information.** Nothing from any employer's systems or documents is ever used.
- **Nothing irreversible without a yes.** Deleting, sending, posting, booking and paying are all owner decisions.
- **Content tone is written down** (for me: warm, plain, no hype, no promises of healing) and bots are told to check against it.
- **Bots do not self-promote their own results.** Numbers shown publicly are numbers the owner has seen.

## 7. What I would change if I started again

- Start with three roles and add one at a time.
- Write the decision log from day one.
- Give every routine an end date or a reason to exist.
- Measure usage by role, not only in total.
