# Scope — what is reviewed, when and how big

**Concept.** A review with no edges ends in an opinion. Before reading, the
review fixes what it covers, at which commit, against which docs, and how many
passes it takes. What falls outside is said, never left to be assumed.

**Rules defined here:** `REV-1` … `REV-5` — the law is the *Invariants* table
below.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| REV-1 | A review starts by one of two doors: a person asks for it, or the harness calls it once after a delivery — never per task, per phase or per commit. | constitutional | `manual` |
| REV-2 | The target is pinned before the reading: the files, the commit or state read, the base compared against, and the docs pages it answers to. The result holds for that code only; a change after it is not covered. | constitutional | `manual` |
| REV-3 | The reviewer starts clean: it reads the docs, the approved cases, the contract and the code — never the conversation, the plan's reasoning or the run history of whoever wrote it, and never a review by the same context that wrote the code. | constitutional | `manual` |
| REV-4 | Gates are confirmed, not repeated: the review checks that they passed on the same code it reads, and never reports what a gate, the linter or the compiler already decides. | constitutional | `manual` |
| REV-5 | The expectation is written before the implementation is opened: every rule, criterion, transition, effect and approved case in scope, as input → expected result. Each line ends the review as matches, differs, no test, or not reviewed. | constitutional | `manual` |

## When the harness calls it

After every delivery, whatever it changed, once: the gates are green and the
whole delivery is there to be read (`turystack-harness` › `HRN-51`). How deep it
goes is decided here, by *Size*, never by skipping it. A later call reads only
what *A second review* in `04-report.md` says.

## Finding the target

| Asked | Review | Compared with |
|---|---|---|
| a pull request | its diff, and the code the diff touches | its base branch |
| a branch, "o que eu mudei" | commits ahead of the default branch, plus uncommitted and untracked files | the merge base |
| a stacked branch | only its own commits | its parent branch |
| a folder or files | the files as they are | nothing: there is no "before" |
| a feature by name | every file the feature runs through, from the docs page | nothing, or the branch when there is one |

- **A diff is where to start, not what to read.** Open the whole file of every
  hunk, its callers and what it calls. Most real defects sit between a changed
  line and one that did not change.
- **A feature by name is a path.** From its page in
  `blueprint/content/domains/<domain>/`, list route → operation → entity →
  table and migration → event → consumer → screen → tests, and read all of it.
  A link the docs promise and the code does not have is the first candidate.
- **An old defect stays out of the way.** With a diff, a defect in lines the
  change neither touches nor makes reachable is not a finding; when it is
  critical, it goes as one observation marked *já existia*.
- Generated files, lockfiles and snapshots are not read line by line. That they
  match their source is a gate's job.
- **A folder, or an extract, has no commit, base or gates.** Say so once, on the
  first line, and do not hunt for them. What the target imports and does not
  hold goes to *Não revisado*, not to the findings.

If the target resolves to nothing, or the name fits two features, ask one
question and stop.

## What is read, and what is not

| Input | Where | Gives |
|---|---|---|
| Docs | `blueprint/content/domains/<domain>/*.mdx` — *Regras*, *Critérios de aceite*, the state diagram, *Impacto*, *Quando é bloqueada*, *Efeitos*; the glossary and *Decisões* | what must happen |
| Cases | the task, `.board/tasks/T-<n>.json` | what a person approved as proof |
| Contract | the entity schemas, `*.controller.contract.ts`, `openapi/` | what crosses the wire |
| Code and tests | the target | what happens |

Not read: the author's conversation, `run.json`, a hand-off note, the marks of
the review bar, an earlier
review's reasoning (`REV-3`). A pull request's description says where to look;
it never proves anything.

**The docs may be under review too.** When the same change edits a rule and the
code that obeys it, compare with the rule of the base: a rule changed to fit
the code is shown to the person as a question (`turystack-harness` ›
`HRN-20`). When the docs say nothing, or two pages disagree, that is a question
too — never a finding against the code.

## The gates

Look for proof that they passed on this code: the CI checks of the head commit,
or a `gate-report.json` whose commit is the one under review.

| What you find | Asked by a person | Called by the harness |
|---|---|---|
| green on this code | go on; one line in the report | go on |
| red | go on; say which on the first line | stop: a red gate goes back before a review |
| unknown, or of another commit | go on; say it was not confirmed | stop until they run |
| green, and it does not merge cleanly with its base | go on; say it | stop: what gets merged is not what would be read |

Do not run the whole ladder to find out. A single cheap test that settles a
candidate is allowed; it belongs to `03-verification.md`.

## The expectation

Before any implementation file, write a working list — it is for the review,
not for the report (`REV-5`):

```text
SALES-7     cancelar até 24 h antes devolve 100 %; depois, 50 %
            24 h exatas → 100 %   ·   23 h 59 → 50 %   ·   base: valor pago
SALES-AC-3  pedido já enviado → recusa, nada muda, nenhum estorno
efeitos     evento order_canceled · e-mail ao comprador · auditoria
TC-4        reenvio da mesma chamada → um estorno só
```

Take each number to its edges: the exact limit, one below, zero, empty, the
second time. The edges are where the code and the sentence disagree.

## Size

Size is read from what can go wrong, then from the volume of hand-written
changed lines. The numbers are defaults, not a measurement of quality.

| Size | When | How |
|---|---|---|
| **Small** | up to about 400 lines and no money, access or migration | one pass by one reader, every lens |
| **Large** | above that, or any size with money, access or a migration | one pass per group of lenses (`02-lenses.md` › *Groups*), each over the whole target |
| **Huge** | above about 2,000 lines, or more than one feature | cut in slices first, each reviewed as small or large |

With subagents available, each group is a fresh agent that gets the target, the
expectation and its lenses, and returns candidates; the main reader joins them.
A reader alone makes the passes one after the other over the whole target, and
cuts in slices only when it no longer fits in one reading. A small target in
several agents costs more and finds the same.

**Cutting a huge one.** Cut by operation — "cancel", "pay", "invite" — with its
route, rule, table, event, screen and tests together. Never by layer: the
defects live between layers. Start with money, access and migrations, then what
writes, then what reads. Say in the report which slices were read and which
were not (`REV-12`), and that a pull request of that size should have been
several. Never thin the reading to fit everything in.

## Never do

- Reviewing a delivery in pieces, or twice when nothing changed (`REV-1`).
- Reviewing "the branch" with no base named, or reusing a result after the code
  changed (`REV-2`).
- Reading why the author did it before deciding whether it is right (`REV-3`).
- Reporting an import order, a name, a missing type or a folder (`REV-4`).
- Opening the use-case first and then looking for the rule that fits it
  (`REV-5`).
