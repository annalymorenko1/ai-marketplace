---
name: decision-record
description: Use when the user wants to write, draft, record or update a DACI decision record (DR) on Confluence — runs /problem-space:decision-record, or says things like "write a DR for this", "record this decision", "draft a decision record from this thread", "we decided X, put it in a DR", "update DR #12", "mark the DR as decided", "add an option to the record". Drafts the page from a short brief following the bundled DACI template, numbers it inside its product folder, previews it, and publishes only after approval. Do not use it for technical architecture decision records kept as ADRs (MADR-style, numbered like BE-0001 or ADR-0020), for meeting notes, or for design documents.
---

# Decision record

Write and maintain DACI decision records on Confluence. A user gives a few sentences, a ticket, a
thread or a meeting summary; you turn it into a record that follows
[references/template.md](references/template.md) exactly, put it in the right folder with the next
free number, show a preview, and publish only after the user approves it.

A record is read months later by someone who was not in the room. It must say why the decision was
needed, what was on the table, which way it went and why. It is not a design document: how the
chosen option is built belongs in tickets, specs and code.

## What belongs in a record

Every sentence answers one of: *why was this needed, what was considered, why was X chosen over Y,
what changes as a result?* A sentence that answers "how do we build X?" does not belong.

| Belongs | Does not belong (put it in a ticket, spec or design doc) |
|---|---|
| What triggered the decision, what stalls without it | Implementation steps, API schemas, field names |
| Constraints that are not negotiable (deadline, contract, regulation) | Code, sequence diagrams of the build |
| The options, described by what they do differently | Architecture pattern labels as option names |
| Facts and numbers that separate the options | Opinions presented as data |
| Which option won, the 1 or 2 reasons that decided it, what was ruled out | A recap of the whole discussion |

Name options by behaviour: "Generate the export in the background and email a link", not
"Async export service".

## Discussion is not decision

When the source is a thread, a transcript or meeting notes, the biggest risk is recording a
discussion point as a decision. Nothing is decided unless the source closes it explicitly ("OK,
we go with X", "X is decided", a named approver saying yes).

| Signal in the source | Goes into |
|---|---|
| "I think we should…", "what if we…", "one option is…" | Options considered, as an option; never Outcome |
| Someone proposes, someone objects, no resolution | Action items, as a question with an owner |
| An earlier decision everyone treats as given | Background, as one sentence with a link |
| An explicit decision with a decider | Outcome |

The user's own preference in the brief ("I think B is best") is a discussion point too. It does not
make the record decided and does not make you recommend B.

## Where records live

Records sit in one **Decision Records folder** in Confluence, split into one subfolder per product
or area. Each subfolder numbers its records on its own, with a title prefix its pages share, for
example `PAY DR #7: …` in one subfolder and `DR #3: …` in another.

1. **Find the folder.** Look in memory for the user's Decision Records folder link and Atlassian
   site. If there is none, ask the user for the folder link, then save the link and the site to
   memory so later runs skip the question. If the user names another folder this time, use it and
   save it as the new default.
2. **Pick the subfolder.** List the folder's child folders (`searchConfluence` with
   `parent = <folder id>`). Choose the one the brief clearly belongs to and say which; if two fit
   or none fits, ask, offering the candidates and "new subfolder". Create a new subfolder only when
   the user says so.
3. **Number it.** List every page in the subfolder (`ancestor = <subfolder id>`). Read the prefix
   and number from titles shaped like `<prefix> #<N>`. The new record gets the prefix most siblings
   use and the highest number plus one. Titles marked for deletion still hold their number: never
   reuse one. In an empty or new subfolder, ask the user for the prefix and start at `#1`.
4. **Title it** `<prefix> #<N>: <subject>`. While the decision is open, the subject is the question
   with its options when they fit ("Do we paginate the invoice export, or build it in the background?").
   Once decided, it may state the decision instead. No date in the title.

## Labels

A record has 4 kinds of label: **Status**, **Impact**, **Needed** and **Estimated cost**. Each is
a Confluence status lozenge: a filled, coloured tag with capital letters. These are every allowed
value:

| Label | Where it goes | Value | Colour on Confluence | `data-color` |
|---|---|---|---|---|
| Status | Header table, Status row; 1 per record | `DRAFT` | Grey | `neutral` |
| | | `UNDECIDED` | Grey | `neutral` |
| | | `IN REVIEW` | Yellow | `yellow` |
| | | `DECIDED` | Green | `green` |
| | | `REJECTED` | Red | `red` |
| Impact | Header table, Impact row; 1 per record | `HIGH` | Red | `red` |
| | | `MEDIUM` | Yellow | `yellow` |
| | | `LOW` | Green | `green` |
| Needed | Required use cases, Needed column; 1 per use case | `NOW` | Green | `green` |
| | | `IN 6 MONTHS` | Yellow | `yellow` |
| | | `NEVER` | Red | `red` |
| Estimated cost | Options considered, Estimated cost row; 1 per option | `HIGH` | Red | `red` |
| | | `MEDIUM` | Yellow | `yellow` |
| | | `LOW` | Green | `green` |

What each status means: `DRAFT` is being written and not ready for review. `UNDECIDED` is ready,
but nobody has decided. `IN REVIEW` means the approvers are reviewing it. `DECIDED` means the
approvers confirmed the outcome. `REJECTED` means it was turned down or is no longer needed.

**On a Confluence page**, write every label as this exact HTML, changing only the colour and
the text:

```html
<span data-type="status" data-color="green" data-status-style="bold">NOW</span>
```

- The colour is the one in the table for that value. Never a different colour, and never a
  colour the table does not list (`blue`, `purple`).
- The style is always `bold`, which shows a filled tag.
- The text is the value exactly as in the table, in capitals. Nothing else goes inside the tag.
  Context goes after it as normal text: `MEDIUM` followed by "— invoice export for the largest
  customers".
- One label per cell. Never two values in one tag or one cell ("MEDIUM / HIGH"), and never a
  value missing from the table. If no value fits, ask the user.
- Never write a label as plain text, bold text or an emoji on the page.

**In markdown** (the chat preview, or any markdown the user asks for), Confluence colours cannot
show. Write each label as its value in square brackets, with no colour, emoji or bold: `[NOW]`,
`[IN 6 MONTHS]`, `[MEDIUM]`. Use the same values as on the page, so the preview reads exactly like
what will be published.

**On an existing record**, keep every label as it is unless the user asks to change it. A page
written before this skill may use a value or colour outside the table (for example
`NO DECISION NEEDED`). Leave it as it is, and mention it in the preview instead of fixing it
on your own.

Three other marks look like labels but are not lozenges:

| Mark | On a Confluence page | In markdown |
|---|---|---|
| Outcome item | Decision-list item, `data-state="DECIDED"` or `"UNDECIDED"` (Confluence shows its own icon) | `- [DECIDED] …` or `- [UNDECIDED] …` |
| Action item | Task-list item with a checkbox, ticked when done | `- [ ] …` or `- [x] …` |
| Pro or con | Emoji `:plus:` (green circle with a plus) or `:minus:` (red circle with a minus), HTML in [references/template.md](references/template.md) | ➕ or ➖ |

## Creating a record

### 1. Read the source

Read the brief and everything it links: tickets, threads, pages, earlier records. Check for
related records in the same subfolder; a record that this one depends on, replaces or contradicts
goes into Resources and Background. Verify a claim about current behaviour before stating it as
data; if you can't, leave it out or ask.

Decide which kind of record it is:

- **Open**: no decider has closed it. Status `DRAFT`, even if the discussion is far along: the
  driver moves it to `UNDECIDED` or `IN REVIEW` later. Options considered is filled; Outcome holds
  one `UNDECIDED` decision item.
- **Already decided**: the source names the decision and who made it. Status `DECIDED`. Fill
  Outcome, **drop the Options considered section**, and mention the rejected alternatives and why
  in the Outcome text.

### 2. Resolve people

Every person in the header and in Action items is a real mention. Find each account ID
(`lookupJiraAccountId` through `executeRead`, or `atlassianUserInfo` for the user themselves). If a
name matches several people or none, keep it for the question in step 3. Never write a person as
plain text and never invent an account ID. A team or group with no account stays plain text.

### 3. Ask for what you cannot know

These come from the user or the source, never from you:

| Field | If missing |
|---|---|
| Driver | Ask |
| Approver | Ask. If it is the same person as the driver, say that this removes the second opinion and ask whether there is another approver; accept the answer |
| Impact | Ask, offering HIGH, MEDIUM, LOW with your reading of the brief |
| Due date | Ask. "Before Q1 planning" needs a real date; ask which |
| Resources | Ask for the ticket, thread or meeting where it came up. A record without a source can't be traced |
| Contributors, Informed | Ask once; "none" is a valid answer, and the row stays empty |
| Cost of an option | Ask, offering your estimate |
| Owner and date of an action item | Ask |
| A person whose name matched several accounts or none | Ask which one |

Ask for all of it in one message (one `AskUserQuestion` call when available), not one by
one. Never fill a field with a guess, a placeholder or "TBD" without the user choosing that.

### 4. Draft

Build the page body from [references/template.md](references/template.md):

- **Background**: 1 to 3 sentences on the trigger and what stalls without the decision, with links.
- **Required use cases**: concrete jobs taken from the source, numbered, each tagged `NOW`,
  `IN 6 MONTHS` or `NEVER`. The Notes cell of a `NEVER` row says why it is out of scope. When you
  had to infer a use case or a tag, say so in the preview so the user can correct it.
  To phrase them, run `/problem-space:user-story-writer` on the jobs you took from the source, and
  write each one as its story line: "As a <user>, I want <job>, so that <value>". Keep only that
  line in the Use case cell; the writer's acceptance criteria, definition of done and rationale stay
  out of the record. The writer only rewords and splits jobs: every story must trace back to the
  source, the `NOW`, `IN 6 MONTHS` or `NEVER` tag still comes from the source or the user, and the
  writer's priority order does not set it. A story the writer adds that the source does not
  mention is an inferred use case: flag it in the preview or leave it out.
- **Relevant data**: facts that separate the options — numbers, incidents, limits, deadlines —
  each with its source. If you have fewer than 2 facts, ask the user for more before writing options.
- **Options considered** (open records only): 2 to 4 options, one column each. Fewer than 2 makes
  the decision look made; merge anything past 4 into Background as discarded approaches. Keep the
  order the source gives the options in. Each option lists the numbers of the `NOW` use cases it
  covers (with a short limit when it covers one only in part, e.g. "1, up to 150k invoices"), has
  at least one pro and one con, and an estimated cost lozenge. Each pro and each con is its own
  line, starting with the template's `:plus:` or `:minus:` icon: pros first, then cons.
- **Neutrality**: an open record recommends nothing. No "Recommended", "Preferred" or "Selected"
  marker, no option ordered or worded to look like the winner, no verdict in Background or data.
- **Action items**: what must happen to reach or carry out the decision, each with an owner mention
  and a date. Open questions go here, phrased as actions ("Confirm the 50k limit with Support — @owner").
- **Outcome**: open record — one `UNDECIDED` item stating the question. Decided record — `DECIDED`
  items: the chosen option, the 1 or 2 reasons that decided it, what was ruled out and why, who
  decided and when.

No guidance text, comment or example from the template stays in the body. No emoji other than the
template's `:plus:` and `:minus:`.

### 5. Preview and approve

Show the user, in the chat:

- the title and the folder it will go into,
- the record as readable markdown: the title as a heading, each section under its own heading (not
  bold text), labels written as `[DECIDED]` (see Labels), mentions as `@Name`, and in the options table each
  pro and con on its own line (`<br>`) marked ➕ or ➖, which stand in for the page's icons,
- anything you inferred and want checked (use-case tags, impact, cost estimates).

Then ask for approval. Publish nothing before the user says yes. If they ask for changes, apply
them and preview again.

### 6. Publish

Create the page with `createConfluenceContent`: `contentType: "page"`, parent the chosen subfolder,
body `format: "html"` built from the template. Before the first write in a session, read the format
guide (`getContentFormatGuide` with `toolName: "createConfluencePage"`) and follow the space's
instructions as that tool asks. Reply with the page link and one line on what was created.

## Updating a record

1. Read the page again right before editing (`getConfluenceContent`, `content_format: "html"`,
   `detail: "full"`). Never edit from an earlier copy: someone may have changed it since.
2. Change only what the user asked for. Keep every other section, lozenge, mention, table width and
   local ID exactly as fetched.
3. Change the status only when the user asks. Reporting that a decider made the call ("Julia
   approved option 2") is such a request: it moves the record to `DECIDED`. A plain content edit
   is not.
4. When a record moves to `DECIDED`:
   - Check the decider is one of the record's approvers. If not, ask whether to add them as
     approver or whether someone still has to sign off.
   - Fill Outcome with `DECIDED` items as in step 4 of creating: chosen option, the reasons, what
     was ruled out and why, who decided and when. Take the reasons from the user or the source;
     if the reason for ruling an option out is missing, ask instead of writing one.
   - Keep Options considered: on an existing record it is the history of what was weighed. Remove
     it only if the user asks. (A record created already decided has no options to keep.)
   - Leave the title and the action items as they are, unless the source says an item is done or
     the user asks. If the decision makes an open item pointless, ask whether to close it.
   - Add the source of the decision (meeting, thread) to Resources when there is a link.
5. Keep the same checks as for a new record: real mentions, no recommendation while open, no
   leftover guidance text.
6. Ask everything you need in one message first; then preview the change (what changes, before
   and after) and wait for approval.
7. Write it with `updateConfluenceContent`, after reading the format guide once per session
   (`getContentFormatGuide` with `toolName: "updateConfluencePage"`). If the write fails because
   the page changed, read it again, re-apply the change, and preview again if it no longer applies
   cleanly.

## Before the preview

- [ ] Title is `<prefix> #<N>: <subject>` with the next free number in the subfolder
- [ ] Status, impact, needed and cost are lozenges with the value and colour from the Labels table
- [ ] Open records are `DRAFT`, already-decided ones `DECIDED`
- [ ] Every person is a mention with a looked-up account ID
- [ ] Driver, approver, impact, due date and resources came from the user or the source
- [ ] Every use case is a one-line user story with a `NOW`, `IN 6 MONTHS` or `NEVER` lozenge
- [ ] Open: 2 to 4 options, each with covered `NOW` use cases, pros, cons and cost; nothing recommended
- [ ] Decided: Outcome filled, Options considered dropped
- [ ] No template guidance text, no implementation detail

## Common mistakes

| Mistake | Fix |
|---|---|
| Status or people written as plain text | Lozenge HTML and mention HTML from the template |
| Driver or due date made up from context | Ask |
| User's preference turned into a recommendation | Keep the record neutral; the approver decides |
| Discussion point recorded as a decision | Option or action item until someone closes it |
| Pros and cons run together on one line | One line per pro or con, each with its `:plus:` or `:minus:` icon |
| One option, or six | 2 to 4; merge or drop the weakest |
| Option named after a pattern | Name it by what the system does differently |
| Use case pasted as a full story with acceptance criteria | Keep only the "As a…, I want…, so that…" line |
| Numbering across all subfolders | Number within the chosen subfolder only |
| Published before the user saw it | Preview first, publish on approval |
| Edit from a stale copy overwrote someone's change | Read the page right before every update |

See [references/example.md](references/example.md) for a brief and the record drafted from it.
