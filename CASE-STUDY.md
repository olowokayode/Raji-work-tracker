# Case study: replacing Jira with 10,000 lines of PHP

A six-person marketing team was about to pay for Jira. Three weeks later they
were running their daily standup off a tracker built into a site they already
owned. This is what that took, what broke, and what the breakages taught.

Written honestly. The failures are the useful part, so they are here in as much
detail as the successes.

---

## 1. The decision

The team kept losing work. Not dramatically: things were said in the 9:30
standup, agreed, and then quietly did not happen. Jira was the obvious answer
and a line item was ready.

The argument against it was not cost. It was that Jira's configurability is a
tax you pay forever, and that velocity-as-a-management-number actively damages a
team of six who cover for each other. What they needed was narrower than Jira
and sharper for it.

The brief was one sentence: **nothing slips through the cracks.**

That sentence is useless until it is decomposed. It became five structural gaps:
capture, ownership, aging, handoff, closure. Every feature after that had to
name which gap it closed, which killed a surprising number of good-sounding
ideas that closed none of them.

**Aging turned out to be the one that mattered most**, because it is the only
gap that is completely silent. A task with no owner is visibly missing an owner.
A task whose date passed three weeks ago looks exactly like a task whose date
passed yesterday.

---

## 2. The first plan was wrong

The original plan recommended a new subdomain with its own accounts, its own
access gate and fresh tables. It was a reasonable plan. It was written without
reading the server.

Reading the server showed that the internal site already had a capability gate
that returned 404 rather than 403, noindex headers on every gated response,
cache exclusion already configured, sitemap exclusion, a design system, a
notifications store, a working transactional mail layer and a leave system.

Every single item on the new plan's security list already existed. Building
separately would have cost about a week rebuilding things that worked.

It also would have lost something: because the tracker lives inside that site,
it can read the leave system. The handover dropdown says "(Off from the 24th)"
next to a name **before** you pick them. That was on the earlier plan's list of
features to build someday. Inside the existing site it is a lookup.

> **Lesson.** Read the system before designing for it. An hour of reading
> deleted a week of building, and produced a feature the clean-slate design
> could not have had.

---

## 3. Decisions worth keeping

**Custom tables, not a custom post type.** A WordPress post type inherits REST
endpoints, author archives, feeds, search and sitemaps. Every one of those is a
leak to close on a private tool. Custom tables have no WordPress surface to leak
through.

**The event log shipped in version one.** Every flow metric is computed from it
and none of it can be reconstructed later. A log is the one thing you cannot add
retroactively, so it is the one thing that cannot be deferred.

**Waiting is a separate state from in-progress.** Collapsing them is the single
most common way a board lies to you. A task sitting with somebody else is not
being worked on, and counting them together hides exactly the thing worth
seeing.

**Lateness is derived, never stored.** The prototype stored a "late" group, and
it drifted out of agreement with the dates on the tasks within days. Deriving it
on render also immediately surfaced a late item the prototype was not counting.

**The date-move counter never resets.** A task whose date has moved four times
is a different object from one that has moved none, and that difference is
invisible unless you keep the count. It is the most quietly useful column in the
schema.

**Anyone can act on anything.** The close endpoint has no owner check, so hiding
the control on other people's rows was friction with no safety behind it. Six
people who cover for each other should not need permission to help. The log
records who did it, which answers the only question that matters.

**Round the room covers the whole roster.** The first render showed five people
and left one out entirely, because he owned no items that week. He was also the
only reason a launch was blocked. Everyone appears now, owning nothing or not,
and anyone holding somebody up sees it on their own screen.

**Blockers come before the round robin.** They get raised while people are still
listening rather than in the last ninety seconds.

**Gamify hygiene, never output.** Sizes are locked at creation and map to points
for team-level forecasting only. No per-person velocity. No leaderboard.

---

## 4. What broke

### A write path nobody could read

Notifications were written correctly for three weeks. Handovers, chases,
mentions, all stored, all correct. There was no screen on which to read them.

The complaint, when it came, was "there is no notification bell, and no emails
were sent". Both halves were true and neither was the bug. The data had been
accumulating the whole time: 25 notices for one person, 18 for another.

> **Lesson.** A write path that is never read looks exactly like a feature that
> works. Every write needs a reader shipped alongside it, or it is not done.

### A scheduled job that did everything except the thing

The daily digest ran every weekday for weeks. It queried the board, composed
each person's email, and wrote the result into an options row instead of
sending, because a safety flag was off and nobody had turned it on.

This one is interesting because it is half a mistake. Composing and recording
what *would* have been sent, while skipping only the send, is a genuinely good
pattern: the day the flag flipped, four real and correct emails were already
sitting there to release and could be read before anybody got them. The error
was leaving the flag off silently for weeks with nothing surfacing that fact.

### Three screens that rendered perfectly and did nothing

All the shared JavaScript begins with a guard on a global that a boot function
sets. Three screens never called it. They rendered correctly, looked finished,
and every event handler returned at its first line. No error. No console
warning. Nothing to notice.

> **Lesson.** The worst class of bug produces no signal at all. A render check
> for exactly one boot call per screen is now part of the verification pass,
> because "it looks right" is not evidence.

### A badge drawn at x=152 inside a 68px rail

The unread counter was a 20px pill positioned after the nav label. I run the sidebar collapsed, where the rail is 68px wide and clips its contents. The
badge was being drawn every time, correctly, at coordinates outside the visible
area, for its entire life.

Fixed by collapsing it to a 10px dot on the icon when the rail is collapsed, and
expanding to the full pill on hover.

> **Lesson.** Test in the configuration people actually use, not the default.

### Dead code that shipped

A feature that picked one of several lines based on the reader's situation
shipped with an entire category of its output unreachable. The condition for
"clean slate" sat above the condition for "closed one or two things", and the
second is a strict subset of the first, so those lines could never be selected.

Caught by enumerating every state and reading the output, not by testing the
happy path.

> **Lesson.** Order branches most specific first, and prove that every branch
> can actually return.

### A verification that passed on corrupted data

A script was fetched back off the server gzipped to save a round trip. It
decompressed to the right length and the syntax checker accepted it. The CRC
failed and the checksum did not match: the check had run on corrupted data and
proved nothing.

> **Lesson.** A check that reports OK on data you have not confirmed is worse
> than no check, because it stops you looking.

### 29 successful replacements, nothing written

A batch edit across many files shared a single failure flag. One missed match in
one file set the flag, which gated every write in the loop. The run reported 29
successful replacements and wrote zero bytes.

> **Lesson.** Guards are per file. A shared failure flag turns one small error
> into a silent total failure.

### A date bug exposed by making a field editable

Quarterly repeats had always worked, until the day-of-month became editable.
Asking "when is the next 5th after a run on 1 December" correctly answers 5
December, which would fire a quarterly sweep twice in four days. Monthly and
quarterly cycles have to stay a whole period apart, which is a different
question from "the next matching day".

A related bug in the same area had been caught earlier: the month loop stepped
before testing the current month, so a monthly repeat on the 28th skipped a
cycle whenever the sweep ran earlier in the same month.

> **Lesson.** Making a field editable is not a UI change. It is a new set of
> inputs for every calculation downstream of that field.

### A meeting summary that inverted the instruction

Standup minutes were being imported from an automated meeting-notes service. One
summary line read "product photos: label changes need review by [name] and
[name]". What was actually said in the room was to **pause** that task while two
people discussed something first.

Captured from the summary, the task was brought out of its paused state back
into active work. The instruction in the room was the opposite. Two errors in
one line: the action inverted, and one of the names wrong.

It emerged later that the transcript file for that meeting had truncated to its
first minute of a thirty-minute call, so the entire import had run off summary
glosses without that being loudly flagged.

> **Lesson, now the first rule of the import process.** A summary line supports
> a **flag**, never a state change. And before importing anything, compare the
> last timestamp in the transcript against the last timestamp in the summary.
>
> A missed task is the failure the tracker exists to prevent. A confidently
> wrong board is worse, because nobody goes looking for it.

### Capturing only the labelled items

The first minutes import took 7 of 7 items from the summary's "Action items"
section, and **0 of 6** pieces of unfinished work named anywhere else in the
same document.

The service only labels a line an action item when the transcript says "person
to do thing". Work described as "X is being rebuilt" or "Y is paused until"
never earns that label, and that is where roughly half the real work lives.

> **Lesson.** Harvesting the list labelled "action items" is not reading the
> minutes. The rule now is: read every section, and for each line ask one
> question, is there unfinished work in it.

### A decision filed as a task

A decision about who handles which content type was captured both into the
decisions record and as a task. The task had no owner, so it sat in the triage
inbox until it surfaced inside somebody's daily digest email rendered as a
sentence with "for Nobody yet" appended.

> **Lesson.** When a line is a decision, it goes in one place. Capturing to two
> stores is not redundancy, it is two records that will disagree.

---

## 5. Drafts I rejected, and why that was right

**A floating notification panel** was built and I rejected it on sight: "it opens
poorly". It was replaced with an ordinary page in the nav. The page is better:
it is linkable, it has a URL, it scrolls, and it does not fight the layout.

**Seven emoji, one per state**, in the first daily digest draft, with a careful justification about the emoji working as an index you could read before the
words. My response was "too many, not more than 1".

That was correct, and it invalidated the justification rather than contradicting
it. An index only works if people learn the mapping, and nobody asked to learn
it. One signature does the same job with none of the homework. It also forced a
better decision: the single emoji appears only on a good morning, and is absent
entirely from the two states that mean something is overdue, where a cheerful
mark reads as a shrug.

> **Lesson.** When a reviewer rejects something fast, the instinct is to defend
> the reasoning. Often the rejection is evidence the reasoning was built to
> justify a decision already made.

---

## 6. Tone as an engineering concern

A full set of copy rules exists because the first pass at the interface
explained itself constantly. "It is first on purpose: it is the item that gets
skipped" is a design note, not a label.

The rules: state the result, never the rationale. Active voice, verb first. No
moralising. Cut every word that carries no information. One idea per line. If a
section needs a paragraph to explain itself, the section is wrong and the fix is
the UI, not the sentence.

A sample of what that did:

| Before | After |
|---|---|
| This builds itself from what was still open last night. It is first on purpose: it is the item that gets skipped, and the one that lets things disappear. | Still open from last night. |
| Give each of these a name and a date, or bin it. Anything still here next week was never really a task. | Give each one an owner and a date, or drop it. |
| Say why it is urgent, or it is just loud. | Say why it is urgent. |
| Sixty notes is a to-do list. Put the real ones on the board. | Sixty notes is the limit. |

The same thinking governs the one piece of personality in the system, a single
line at the bottom of the daily digest. Four rules hold it: it goes **silent**
when somebody is underwater, it is about the work and never the person, it is
deadpan only, and there is one emoji in the whole system.

The silence rule is the important one. A joke aimed at somebody with five
overdue items is a dig, and one of those is enough to make them stop opening the
email, which costs you the entire channel.

---

## 7. Where it ended up

| | |
|---|---|
| Time | 3 weeks |
| Files | 17 |
| Lines | ~10,100 |
| Functions | 255 |
| Screens | 10 |
| Tasks tracked | 132 |
| Events logged | 575 |
| Decisions recorded | 24 |
| Recurring cycles | 6 |
| Build step | none |
| Dependencies added | none |
| Jira subscriptions bought | 0 |

The team runs standup off it daily. It sends one email a day at 08:00, half an
hour before the meeting.

---

## 8. Still open

Honest list, because a case study that ends at "and everything was finished" is
not a case study.

- **File attachments** are not built yet. They need access-controlled storage first.
- **Reports and a week view** have no page yet.
- **Nightly off-server backup and an export button.** Not buying Jira makes this the only copy. The export matters more than the backup: the team should never
  be trapped in it.
- **The minutes import is still manual** and, per the lesson above, should not
  change task state from summary text without a full transcript.
- **Priority tiers and age thresholds** are placeholders. Real numbers need the
  team, not the code.

---

## 9. What generalises

Four things worth taking to any similar build.

**Decompose the one-line brief into named gaps before building anything.** "Stop
losing work" is not actionable. Five named gaps are, and they let you reject
features that close none of them.

**Read the system you are extending before designing the extension.** It deleted
a week here and produced a feature the clean design could not have had.

**Ship the log first.** It is the only component that cannot be added
retroactively.

**Assume every write has a reader, every flag has a default that will be
forgotten, and every branch is unreachable until you have seen it return.** The
expensive bugs in this project were not wrong logic. Every one of them was
something that produced no signal: a notification nobody could read, an email
nobody sent, a screen that rendered and did nothing, a badge drawn off-canvas, a
line of code that could never run.

Loud failures get fixed on the day. Silent ones accumulate for three weeks.
