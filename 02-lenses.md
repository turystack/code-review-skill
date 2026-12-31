# Lenses — what to look for

**Concept.** Reading file by file finds typos. A lens asks one question of the
whole feature and follows it across files, because the defects that survive a
green gate are the ones where each file is right and the path is wrong.

**Rules defined here:** `REV-6` — the law is the *Invariants* table below. The
laws a lens cites belong to the skill named beside them; open that law before
citing it in a finding.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| REV-6 | Every lens is run over the whole target, or named in the report as not applicable or not reviewed. A finding cites the docs id or the law it breaks by the owner's id, after opening it; a defect with a reproducible wrong result and no id is still a finding, and a broken law with no wrong result is not. | constitutional | `manual` |

## How to use a lens

To open a law, search its id in the installed skills
(`.claude/skills/turystack-*/`) and read its row, and its section only when the
row leaves a doubt. Do it for the findings you will report, not for every
candidate.

**Follow** says what to trace. **Goes wrong when** lists the forms the defect
usually takes; it is a start, not the whole list. Write each suspicion as a
candidate with its line and move on: judging belongs to `03-verification.md`.

## 1 · The rule

**Follow** each line of the expectation to the line of code that decides it, and
each branch of the code back to a line of the docs.

**Goes wrong when**

- the comparison is off by its edge: `<` for `≤`, days rounded the other way, a
  range that forgets its first or last value, the order in which bands are read;
- the value comes from the wrong place: today's price, policy or name where the
  docs say the one frozen at purchase, or the reverse;
- the time is the wrong one: UTC where the docs mean the place's day, the
  creation instant where they mean the start;
- a state the diagram does not allow is reachable, or one it allows is refused;
- the rule sits in one entrance and another one — a consumer, a schedule, a
  second audience — writes the same thing without it;
- the code decides something the docs never say: that is a question.

**Law** the docs id first (`turystack-blueprint` › `DOC-5`,
`turystack-blueprint` › `DOC-6`); `turystack-backend-pattern` › `UC-4`,
`turystack-backend-pattern` › `ENT-3`, `ARC-LAY-10`, `ARC-DEL-2`.

## 2 · Access

**Follow** every route, handler and schedule: who gets in, with which
permission, and which line keeps out a row of another organization, another
workspace or another person. Write the three for each entrance. An empty one is
a candidate.

**Goes wrong when**

- the scope comes from the body, the path or the event instead of the session;
- one read of the path carries the scope and a later read or write by id does
  not;
- the scope is right for a list and too narrow for a rule: a plan limit, a
  uniqueness or a "last one" that holds for the whole organization is counted
  with the session's reader, which may stop at its workspace;
- the action borrows another action's permission, or its impact read does;
- a check of "is it yours" was meant for a person and lets the team through, or
  the reverse;
- a refusal tells the caller that the other organization's row exists;
- a response carries a field this audience should not see: a phone, a cost, an
  internal id, a private file's address.

**Law** `ARC-SEC-1`, `ARC-SEC-2`, `ARC-SEC-3`;
`turystack-backend-pattern` › `CTL-4`, `turystack-backend-pattern` › `CTL-14`,
`turystack-backend-pattern` › `REP-13`; `turystack-modeling-pattern` › `SCP-6`,
`turystack-modeling-pattern` › `SCP-7`; `ARC-CTR-10`.

## 3 · Money

**Follow** one amount from where it is read to where it is charged, stored,
shown and given back, with a real number in hand. Then do it again for a
discount, a zero and a refund.

**Goes wrong when**

- cents and units meet, or a percentage is applied to the wrong base;
- rounding happens twice, or per line in one place and on the total in another;
- the amount is computed again from the live catalogue instead of read from
  what was sold;
- a refund can exceed what was paid, counting the ones already given;
- the provider is called before our row exists, or inside the transaction, or
  with a key that changes at each retry;
- the provider's failure leaves our state saying it worked.

**Law** `turystack-modeling-pattern` › `TAB-6`,
`turystack-modeling-pattern` › `BIL-6`, `turystack-modeling-pattern` › `BIL-8`,
`turystack-modeling-pattern` › `BIL-12`; `turystack-backend-pattern` › `UC-12`;
`ARC-CON-3`, `ARC-IDM-6`, `ARC-IDM-7`.

## 4 · Two at once, and the second time

**Follow** each write twice: two people at the same instant, then the same
request or message again. For each check that reads and then writes, ask what
holds the row in between.

**Goes wrong when**

- a limit — seats, stock, balance, "the last owner" — is counted outside the
  lock, or the lock is on a row the other caller does not touch;
- the lock is taken after the read that decides;
- uniqueness is only a query, with no constraint behind it;
- a redelivery repeats an effect: a second e-mail, refund, row, decrement;
- a repeated request or message is stopped by a key in the table instead of the
  library, and the caller gets an error where the first answer was due;
- the deduplication key comes from the clock or a random id;
- an old message arriving late overwrites a newer state.

**Law** `ARC-CON-4`, `ARC-CON-8`, `ARC-IDM-1`, `ARC-IDM-2`, `ARC-IDM-3`,
`ARC-IDM-6`;
`turystack-backend-pattern` › `REP-11`, `turystack-backend-pattern` › `REP-12`,
`turystack-backend-pattern` › `EVT-7`; `turystack-modeling-pattern` › `SCP-5`.

## 5 · Events and consumers

**Follow** every state change to its event, every event to each consumer, and
every effect the docs promise under *Efeitos* back to the line that causes it.

**Goes wrong when**

- the change is saved and nothing is published, or it is published when nothing
  changed;
- the payload lacks what a consumer reads, or carries the value after the change
  where the consumer needs the one before;
- a consumer swallows its error, so the message is gone;
- one bad item stops the rest of a batch, or a schedule skips the rows it was
  late for;
- the consumer ignores a kind of event that now exists;
- a parent is removed and something of its children stays active.

**Law** `ARC-CON-5`, `ARC-DEL-3`, `ARC-DEL-4`, `ARC-DEL-5`;
`turystack-backend-pattern` › `EVT-3`, `turystack-backend-pattern` › `EVT-9`,
`turystack-backend-pattern` › `EVT-13`, `turystack-backend-pattern` › `EVT-15`,
`turystack-backend-pattern` › `EVT-17`; `turystack-blueprint` › `DOC-15`.

## 6 · Migration and stored data

**Follow** the migration as if the table had a million rows and the previous
version of the app were still running for ten minutes.

**Goes wrong when**

- a column becomes required, or a constraint or unique index is added, over rows
  that do not satisfy it;
- the backfill gives old rows a value that means something else;
- a rename or a drop breaks the version still running;
- the SQL and the schema in code disagree on type, null, default or cascade;
- a closed set gains a value a constraint or an old reader refuses;
- a new filter or foreign key has no index and the table grows.

**Law** `turystack-modeling-pattern` › `EVO-1`,
`turystack-modeling-pattern` › `EVO-2`, `turystack-modeling-pattern` › `EVO-4`,
`turystack-modeling-pattern` › `TAB-7`; `turystack-backend-pattern` › `REP-8`,
`turystack-backend-pattern` › `REP-9`; `ARC-CTR-6`.

## 7 · Contract and screen

**Follow** each field and each error code from the route's schema to the
component that shows it, and each value the person types back to the route.

**Goes wrong when**

- the screen reads a field as something else: cents as units, a UTC date as
  local, a null as zero, a count of the page as the total;
- a value of the closed set, or an error code the route answers, has no branch
  in the screen, and falls into the wrong one;
- the button decides by its own copy of the rule instead of `can`, and disagrees
  with the server;
- the list and the detail answer the same record differently;
- what the confirmation promises — amount, who is told, whether it can be
  undone — is not what the action does;
- a form sends a field the person did not touch, and overwrites it.

**Law** `ARC-CTR-1`, `ARC-CTR-7`, `ARC-CTR-12`, `ARC-ERR-6`, `ARC-ERR-9`;
`turystack-backend-pattern` › `CTL-9`, `turystack-backend-pattern` › `ENT-9`;
`turystack-frontend-pattern` › `PRM-6`, `turystack-frontend-pattern` › `UST-11`.

## 8 · Reads

**Follow** one list from the screen to the database with 50 rows, counting the
queries and the requests.

**Goes wrong when**

- a query or a request runs inside a loop over the rows, however well hidden: a
  `Promise.all`, a getter, a component of the row;
- the page is cut before the filter, so pages come short or a record is missing;
- the total or the counts use another filter than the rows;
- a read has no limit and its table grows with the customer;
- rows are read whole and then paged, sorted, counted or summed in memory;
- the screen asks for page after page with nobody scrolling.

**Law** `turystack-backend-pattern` › `UC-9`,
`turystack-backend-pattern` › `REP-L1`, `turystack-backend-pattern` › `CTL-13`;
`turystack-frontend-pattern` › `API-12`, `turystack-frontend-pattern` › `API-13`,
`turystack-frontend-pattern` › `PRF-2`.

## 9 · A screen left stale

**Follow** each mutation: list every screen that shows what it changed — the
list, the detail, the counts, another page's card, the menu — and find what
refreshes each one.

**Goes wrong when**

- only the open screen is refreshed;
- the invalidated key is not the key the read uses;
- an effect done later by a consumer is read right away, and the old value stays;
- an optimistic change has no way back when the server refuses;
- the panel keeps the record it opened with after it changed or left.

**Law** `ARC-CON-9`, `ARC-CON-10`; `turystack-frontend-pattern` › `PRF-5`.

## 10 · Tests and cases

**Follow** each approved case and each criterion to the test that cites it, and
read three things in it, one test at a time:

1. **The setup** — does it build the situation the title names? A title about a
   rule that changed later needs a setup that changes the rule; one about two
   people needs two.
2. **The act** — is it the operation of the case, by the entrance of the case?
3. **The assertion** — **if I broke the line that implements this, would the test
   turn red?** Name the line and the break. If you cannot, the test proves
   nothing.

This lens is the first to be skimmed, because a long green file looks like
proof. Read every test of the target, title against body.

**Goes wrong when**

- the title cites the case and the body proves something else, or less: the
  condition that gives the case its meaning is missing from the setup;
- the assertion holds either way: a call was made, a value is defined, the error
  is of any kind, the mock answers what the test then expects;
- the failure the test prepares never happens;
- the refusal is tested and the state after it is not — the row may have changed;
- an approved case or a criterion has no test at all;
- access is tested with a user who would be refused for another reason.

A gate already ties a case to a title. What it cannot see is whether the body
keeps the title's promise. A test missing for behaviour no document asked for
is not a finding.

**Law** `turystack-proof-mode` › `DLV-10`, `turystack-proof-mode` › `DLV-17`;
`turystack-backend-pattern` › `TST-15`, `turystack-backend-pattern` › `TST-22`.

## Groups

For a large target (`01-scope.md` › *Size*), one pass per group. Each pass gets
the whole target, not a share of the files:

| Pass | Lenses | Reads with |
|---|---|---|
| **Product** | 1 The rule · 10 Tests and cases | the docs and the cases open |
| **Access and contract** | 2 Access · 7 Contract and screen | every entrance listed, then every field |
| **Writes** | 3 Money · 4 Two at once · 5 Events · 6 Migration | one real amount, one redelivery, one million rows |
| **Reads** | 8 Reads · 9 Stale screen | the list of screens |

A group with nothing in the target is *not applicable*, and is not run.

## Never do

- Reading only the hunks, or one file per lens (`REV-6`).
- Citing an id from memory (`REV-6`).
- Reporting a broken law nobody can be hurt by, or dropping a real defect
  because no law names it (`REV-6`).
- Turning a lens into a checklist answer — "access: ok" with no entrance named.
