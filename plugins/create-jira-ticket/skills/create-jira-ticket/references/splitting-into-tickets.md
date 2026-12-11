# Splitting a brief into several tickets

Some briefs describe more than one ticket's worth of work. Squeezing them into one ticket produces a
title that needs "and", a list of fifteen criteria nobody can sign off in one go, and a ticket that
sits blocked for weeks because one part of it waits on another team. This reference covers when to
propose a split, how to cut it, and how the plan, preview and creation work for several tickets.

## When to propose a split

Propose a split when **any** of these is true:

* The brief describes **more than one independent outcome** — each could be delivered, demoed or
  released without the others.
* The title can't be written without "and" joining two outcomes (see `ticket-title-rules.md`).
* The criteria list grows past **about eight** while drafting. Don't merge criteria to get under the
  number — that breaks the "Don't force a count" rule; split the ticket instead.
* **Part of the work is blocked** by an Action Point while the rest could start now. Keeping them
  together blocks everything; splitting lets the unblocked part move.
* The work spans **different users or product areas** (a customer screen and an admin tool, an
  endpoint and a scheduled job) that would be reviewed or tested by different people.

Do **not** propose a split when the brief is one outcome with a handful of criteria, or just to make
tickets smaller. Five criteria about one behaviour are one ticket. A Bug is one ticket unless the brief
actually describes several distinct bugs; then each bug is its own Bug ticket.

A split is always a proposal. If the user wants one ticket, create one ticket and move on.

## How to cut

**Cut by outcome, not by layer.** Each ticket delivers something that can be verified on its own and
passes the sanity check from `ticket-title-rules.md`: *"When this ticket is done, \_\_\_ is true"* —
without waiting for a sibling ticket. Typical cuts:

* one user-visible capability per ticket (download invoices as CSV; filter the export by date range);
* a business rule with its own criteria (exclude test accounts from exported totals);
* the part blocked by an open question, on its own, carrying that question's Action Points;
* the unhappy paths of a large capability, when they are substantial enough to be reviewed separately.

A layer-only ticket (an endpoint with no screen yet, a job nobody triggers yet) is acceptable when
another team consumes it or it can ship independently. Apply the observable-user-outcome test from
SKILL.md: such a ticket is a **Task**, and its title must not promise the user-facing outcome.

**Every criterion lives in exactly one ticket.** No criterion is copied into two tickets, and together
the tickets cover the whole brief — nothing from the brief is lost in the split. If a behaviour needs
something from a sibling, say so in Context ("Depends on …") instead of repeating its criteria.

**Action Points go to the ticket they block.** Don't repeat an open question in every ticket; put it
in the one that can't be built until it's answered.

**Order by dependency, then by value.** A ticket that others depend on comes first. Among independent
tickets, put first the one that removes the most uncertainty or delivers the most value.

## The plan

Before drafting any ticket body, show the user the plan and wait for approval:

```
Split into 4 tickets under a new Epic "Invoice export":

1. Story — Invoice export: accountant downloads invoices as CSV
   An accountant downloads every invoice in the list as one CSV file. 4 criteria.
2. Story — Invoice export: accountant filters the export by date range
   Depends on 1. 5 criteria.
3. Task — Invoice export: exclude test accounts from exported totals
   Independent. 3 criteria.
4. Story — Invoice export: accountant schedules a weekly export by email
   Depends on 1. Blocked by 1 Action Point (which addresses may receive the export).

Or keep it as one ticket.
```

Each line: issue type, title, one sentence of scope, dependencies, and the criteria count or blocking
Action Points. The user may approve, merge or drop tickets, move a behaviour between them, or keep a
single ticket. Revise and re-show until they approve.

## Parent Epic

Tickets from one split belong together, so resolve a parent before drafting:

1. Offer the project's open epics (the JQL from SKILL.md step 4) and let the user pick one.
2. If none fits, offer to **create a new Epic**. Its summary is the feature name (the same text as the
   title prefix below); its description has only `# Context` and `# Expected Result`, written for the
   whole feature. Criteria live in the child tickets, not in the Epic.
3. The user may also choose no parent.

## Titles: the shared feature prefix

Tickets created from one split share a short feature prefix, so they read as a set on the board:

```
Invoice export: accountant downloads invoices as CSV
Invoice export: exclude test accounts from exported totals
```

* The prefix is the feature name — the Epic's summary when there is one — and is identical across the
  whole split.
* The part after the colon follows the usual pattern for its issue type from `ticket-title-rules.md`
  and starts in lower case.
* Keep the prefix to a few words; the whole title still aims for about 80 characters.
* This is the only exception to the "no Epic prefixes" rule. A single ticket that isn't part of a
  split gets no prefix.

## Preview and creation

After the plan is approved, draft every ticket with the normal template and checks (step 3 and the
"Quality checklist for every criterion"), then show **one preview for the whole set**: the Epic (if a
new one will be created), then each ticket in order with its full description. One approval covers the
set; if the user changes one ticket, re-show only that ticket.

Create in this order:

1. The new Epic, if any.
2. The tickets in plan order, each with `parent` set to the Epic.
3. A ticket that depends on an earlier one names it by key in Context, now that the key exists:
   "Depends on `ABC-124` (accountant downloads invoices as CSV): …". Don't create issue links — that stays outside
   this skill (see Notes in SKILL.md).

If a create fails midway, stop, report which tickets were created (with links) and which weren't, and
ask before retrying — never create a duplicate of a ticket that already exists.

Finish with the list of every created ticket — Epic first — each as a clickable
`https://<jira-site>/browse/<KEY>` link with its title.
