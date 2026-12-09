# Structure

How the tracker is put together, for whoever maintains it next.

---

## 1. Where it lives

The tracker is a **section of an existing gated internal site**, not a new site
and not a plugin. That was a correction to the original plan, which proposed a
separate subdomain with its own accounts, its own gate and fresh tables. Reading
the server first showed that every item on that plan's security list already
existed. Building separately would have cost a week rebuilding working things.

It inherits, for free:

- A capability gate (`view_internal` in this write-up) with a `404` rather than
  a `403` for anyone without it, so the section's existence is not confirmed
- `X-Robots-Tag: noindex, nofollow, noarchive` on every gated response
- Cache exclusion, which mattered: a stale board was the single biggest
  technical risk and it was already solved
- Sitemap exclusion
- An existing palette, chart helpers and page shell
- An existing notifications store and transactional mail layer
- A leave system, which is why handover can say "(Off from the 24th)" in the
  dropdown *before* you pick somebody rather than after

Everything is **added** files. Deleting a file removes every route, screen and
behaviour it registers. Tables are deliberately left in place on rollback, so a
mistaken removal does not take the data with it.

---

## 2. Routing

One `template_redirect` hook at priority **-3**, claiming slugs under
`/internal/`. Screens register themselves through filters rather than being
listed in a central file, so a screen can be added or taken offline without
touching the router:

| Filter / action | Purpose |
|---|---|
| `trk_ui_claimed` | Slugs this screen answers for |
| `trk_ui_nav` | Sidebar entries |
| `trk_ui_badge` | Unread or overdue counts on a nav entry |
| `trk_ui_rail_after_nav` | Extra rail content |
| `trk_ui_foot` | Per-screen footer output |
| `trk_detail_extra` | The one seam into the task detail panel |

New behaviour belongs in the UI layer files, not the core file. The detail-panel
filter is the single deliberate exception.

---

## 3. File map

Seventeen files, about 433 KB, roughly 10,100 lines, 255 functions.

| File | KB | Lines | Holds |
|---|---|---|---|
| `tracker.php` | 131 | 3,481 | Core: schema, states, queries, the write endpoint and its router, cron jobs, the digest, the event log, standup data |
| `ui.php` | 63 | 1,136 | Shell, nav rail, shared row renderer, CSS, the standup screen, boot |
| `ui-task.php` | 40 | 806 | The full task page and the detail panel |
| `ui-board.php` | 25 | 470 | Board columns and view filters |
| `ui-board-dnd.php` | 23 | 584 | Drag and drop |
| `ui-areas.php` | 20 | 479 | The declared ownership map |
| `ui-extras.php` | 18 | 353 | Scratchpad, hints |
| `ui-decisions.php` | 18 | 483 | The decisions record |
| `ui-notes.php` | 18 | 426 | The notifications screen |
| `ui-repeat-edit.php` | 17 | 426 | Editing a recurring cycle |
| `ui-mail.php` | 13 | 351 | Notification email and the digest sign-off |
| `ui-more.php` | 11 | 224 | Needs an owner, Repeating work |
| `ui-edit.php` | 11 | 256 | Inline field editing |
| `ui-waiting.php` | 9 | 206 | Waiting-on handling |
| `ui-acts.php` | 7 | 177 | Shared action helpers |
| `ui-done.php` | 6 | 149 | The Done screen |
| `ui-onit.php` | 4 | 110 | The "being worked on" tag |

Files are loaded alphabetically by a small bootstrap. A fatal in any one of them
puts the loader into a safe mode that skips all of them, so a bad file degrades
the section rather than the site.

---

## 4. Data model

Custom tables. Counts are live production figures.

### `tasks` (132 rows)

```
id  title  detail  steps  links
owner_id  owner_label  state  priority
urgency  urgency_why  urgency_until
campaign  workstream  size  points
due_on  due_moves  waiting_on  blocked_by
pending_to  pending_why  pending_at
source  source_ref
created_by  created_at  updated_at  closed_at
```

Indexed on `owner_id`, `state`, `due_on`, `campaign`, `source_ref`.

Three columns worth explaining:

- **`owner_label`** is used only when `owner_id` is 0. Somebody who owns real
  work but has no account yet is still a first-class owner, and resolves to a
  real user ID the day the account exists. This was added during the build, not
  planned.
- **`due_moves`** counts how many times a date has moved and **never resets**.
  It is the honest measure of a task nobody wants to do. A date that has moved
  four times is a different object from one that has moved none.
- **`source_ref`** carries the originating meeting ID or the repeat ID plus run
  date, which is what makes recurring generation idempotent.

**Lateness is not stored.** It is derived from `due_on` on every render. An
earlier prototype stored a "late" group and it immediately drifted out of
agreement with the dates on the tasks.

### `task_events` (575 rows)

```
id  task_id  occurred_at  actor_id  event  from_val  to_val  note
```

Append-only. Event kinds in use: `created`, `state`, `owner`, `owner_ok`,
`due_moved`, `renamed`, `described`, `campaign`, `waiting`, `repeats`, `aged`,
`comment`, `progress`, `note`.

This table ships in version one or never. Every flow metric is computed from it
and none of it can be reconstructed afterwards.

### `decisions` (24 rows)

```
id  text  state  why  replaces_id  decided_by  decided_at  updated_at
```

`replaces_id` is what makes supersession honest: the old decision keeps its text
and gains a strike-through and a reason, rather than quietly changing meaning.

### `repeats` (6 rows)

```
id  title  checklist  owner_id  workstream  campaign
cadence  on_day  active  last_run_on  next_run_on
```

### `task_comments`

```
id  task_id  parent_id  author_id  body  created_at  edited_at  source
```

One level of replies, enforced. `edited_at` drives an always-on edited marker.
`source` records whether a comment was typed on the page or captured live in
standup.

Campaigns and workstreams are **constants, not tables**. There are a handful of
each, they change about twice a year, and a table would add a join to every
query to store that.

---

## 5. Two row render paths

This is the most common thing to get wrong.

| | Card renderer | Standup round robin |
|---|---|---|
| Used by | Today, Board, Carryover, Blockers, Later | The round-robin section only |
| Shape | Chips in a meta row | Lowercase phrases hung off the title |
| Late | Right-aligned date plus `7 days late`, red | `7 days late`, red |
| Waiting | `Waiting on X` chip, amber | `waiting on X`, amber |
| In progress | `Being worked on, said 6 days ago`, grey | same wording, lowercase, grey |

The round robin **does not call the shared renderer**. It builds its own list
item, because that section is read aloud in a meeting and wants to scan as
sentences rather than chips.

Anything added to a row must be added in both places. Both call the same label
functions so the wording has one source and only casing and colour differ.

---

## 6. The JavaScript contract

No build step, no framework, no modules.

- Every screen **must** call the boot function. All shared JS begins with a
  guard on the global it sets. A screen that forgets renders perfectly and does
  nothing: no error, no console warning, every handler returning at its first
  line. Three screens shipped that way before a browser pass caught it. A render
  check for exactly one boot call per screen is now part of verification.
- One AJAX endpoint with a single router. No REST route, so there is no second
  surface to secure. Checks run in order: nonce, capability, task exists,
  action.
- The shared poster hardcodes that endpoint's action name, so a genuinely new
  endpoint needs its own poster.
- **Nothing reloads the page.** A list that reloads under your finger mid
  standup is its own kind of broken. Closed rows stay visible, greyed, with Undo
  in place, and counts recompute from the DOM.

---

## 7. Scheduled jobs

| Job | Time | Does |
|---|---|---|
| Daily sweep | 06:00 UTC | Mints due repeats, then flags aging |
| Digest | 08:00 UTC | One email each, 30 minutes before standup |

**No invented thresholds.** A task is flagged on the day it passes the date the
team themselves set, and never again for that same date. If the date moves and
is missed again, that is a new fact and it flags again. The second miss is more
interesting than the first, not less.

Whoever is sitting on a blocked task is notified as well as the owner.
Otherwise the owner is chasing somebody who does not know there is anything to
chase.

---

## 8. Notification routing

One funnel function takes a `kind` and fires an action. The mail layer listens
and sends only for five kinds: handover, assigned, waiting, chase, urgent.
Anything passed as a plain note is recorded in-app and sends no email.

That split is what lets a meeting-minutes import file fifteen tasks without
sending fifteen emails. Work agreed in a room that morning is expected and does
not need its own mail.

The digest skips weekends, skips anyone on leave, and does not send at all to
somebody with nothing to act on.

---

## 9. Security model

Inherited: capability gate, 404 rather than 403, noindex, cache exclusion,
sitemap exclusion, file editor disabled.

Added:

1. Every write checks capability **and** nonce
2. No REST routes for tracker data
3. Offboarding is one checkbox: remove the capability. History keeps the
   person's name on it, because that is the record

Known and deliberately unbuilt: **file attachments**. They need access-controlled storage before they can ship.

---

## 10. Verification discipline

In order, every time:

1. Write locally
2. `php -l`
3. Extract the inline JS, `node --check`
4. Server-side render with balanced-tag and element counts
5. **A real pass in a browser**

Step 5 is not optional. It is the only thing that caught an action-routing bug
where the client posted to a handler that did not know the action, which a
server-side harness passed because it called the function directly. It also
caught a clipped badge, a column-reflow bug, and the three screens missing their
boot call.

Three rules learned expensively:

- **Never share a failure flag across files in a batch edit.** One run reported
  29 successful replacements and wrote nothing, because a single missed match in
  one file gated every write in the loop. Guards are per file.
- **Verify in a fresh request.** The tooling used to deploy runs inside a
  request that has *already* loaded the previous version of the file. Writing a
  file and calling its function in the same breath runs the old code from memory
  and reports success.
- **Order branches most specific first, and prove every branch returns.** One
  feature shipped with a whole set of its output unreachable, because a broader
  condition sat above a narrower one that was a strict subset of it. A harness
  that exercises only the happy path will not find this.

---

## 11. On the source

The PHP is not in this repository. It is written against one site's existing
gate, palette, notification store, mail layer and leave system, so it is not
drop-in runnable anywhere else, and publishing it would describe the write
surface of a live internal tool in more detail than is wise.

The parts worth reusing are the decisions, not the code. They are in
`CASE-STUDY.md`.
