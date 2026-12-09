# Work Tracker

A self-hosted work tracker for a six-person team. I built it as PHP files inside an existing private WordPress site, in place of a planned Jira subscription.

It does one job for one team. Everything is built around the 9:30 standup. The board is the agenda, and the team reads it live in the meeting.

**Status:** running in production. 132 tasks, 575 logged events, 24 decisions, 6 recurring cycles. Built in three weeks.

---

## Why I built it

The brief was one sentence: nothing slips through the cracks. I broke that into five gaps, and every feature had to close one.

| Gap | What happens | What closes it |
|---|---|---|
| **Capture** | Someone says it in a meeting. Nobody writes it down. | A triage inbox. New work lands there first. |
| **Ownership** | A task exists. Nobody owns it. | You can't leave triage without an owner. The tracker never guesses one. |
| **Aging** | A date passes. Nobody says anything. | A daily sweep flags it the day it's missed. |
| **Handoff** | Work changes hands. The reason gets lost. | A handover needs a reason. The tracker records it and sends it. |
| **Closure** | Finished work disappears. | Every change is logged. Done has its own screen. |

Aging matters most. It's the only gap that gives no sign. Nothing about a stalled task tells you it stalled.

---

## What it does

- **Eight screens**, plus a full task page and an ownership map: Notifications, Today, Board, Standup, Needs an owner, Repeating work, Decisions, Done.
- **Eight states:** Needs an owner, Next up, Being worked on, Waiting, In review, Done, Dropped, Later. Waiting is separate from Being worked on, so the age numbers stay honest. A task sitting with someone else isn't being worked on.
- **Drag-and-drop board.** Pointer events, not HTML5 drag and drop. It measures positions once when you pick a card up, then only transforms.
- **Standup mode.** Six sections in a fixed order. Blockers come before the round robin, so people raise them while everyone is still listening. Sections tick off as the team covers them.
- **Recurring work.** A repeat is a template plus a cadence. When one comes due, it creates a normal task with its checklist, so closing it needs no special case.
- **Decisions record.** A decision made in a meeting isn't a task, and it kept getting lost in the minutes. Four states, each needing a reason: Standing, On hold, Superseded, Reversed. Superseding writes a new decision that points back at the old one. The old text stays, struck through.
- **Notifications and a daily digest.** Five events notify someone straight away. Everything else waits for one email at 08:00, half an hour before standup.
- **Event log.** It records every state change, owner change, date move, rename and comment, with who and when. Every flow metric comes from it. It had to ship in version one, because you can't backfill a log.

---

## Design rules

- **Refuse configuration.** I took the triage inbox and minimal states from Linear, flow metrics from Kanban, and readability from Trello. I left out Jira's configurability and velocity as a management number. Six people don't need a workflow editor.
- **Reward good habits, never output.** Sizes are T-shirt sizes, locked when you create the task, and they map to points for team forecasting only. No per-person velocity. No leaderboard. If anything ever gets scored, it's triage streaks and unblock assists, never volume.
- **Name things the way people say them.** "Triage" became Needs an owner. "Park" became Later.
- **The interface states results, not reasons.** Active voice, verb first, one idea per line, no moralising. If a section needs a paragraph to explain itself, fix the UI.

---

## Stack

- PHP 8.3, WordPress 7.x
- Custom database tables, no custom post type
- No build step, no npm, no framework, no CDN
- Vanilla JavaScript, inline
- Hand-written inline SVG for every chart

Two choices need a reason.

No custom post type, because a post type brings REST endpoints, author archives, feeds, search and sitemaps. Each one is a leak to close on a private tool. Custom tables have no WordPress surface to leak through.

No build step, because whoever inherits this can read and edit it in place. There's no toolchain to install and nothing to go stale.

---

## In this repo

```
README.md         this file
STRUCTURE.md      architecture, data model, extension points
CASE-STUDY.md     how I built it, what broke, what it cost
```

The source isn't published. This is a cleaned-up write-up of an internal tool. I removed hostnames, people, account identifiers, capability names and all business content. The task titles used as examples are made up.
