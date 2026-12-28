# Verification — trying to be wrong

**Concept.** A candidate is a pattern someone recognised, and patterns are
often right for a reason that is two files away. Before anyone reads a finding,
someone tries honestly to knock it down. What is left is worth stopping for.

**Rules defined here:** `REV-7` … `REV-9` — the law is the *Invariants* table
below.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| REV-7 | A finding holds five facts: the `file:line` that causes it, the input, the state it needs, the wrong result, and the result that was expected with its source. A candidate missing any of them is an observation or is dropped. | constitutional | `manual` |
| REV-8 | No finding is reported before an attempt to refute it that opens the code again. Knocked down, it is gone; undecided, it is an observation that says what would settle it — never a finding, whatever the severity it would have. | constitutional | `manual` |
| REV-9 | A review with no finding is a complete and valid answer. Praise, style, taste and invented remarks never fill the space. | constitutional | `manual` |

## The attempt to refute

Finish the lenses first; refute after, so the search is not cut short by the
first interesting thing. For each candidate, open the files again — not the
memory of them — and look for what makes it false:

1. **Is it stopped earlier?** The route's schema, the guard, the session's
   scope, the caller.
2. **Is it stopped later?** A constraint, the transaction, the consumer's
   deduplication, the library.
3. **Can it be reached?** Name a caller that passes that input and a way the row
   gets into that state. A state the table and the contract allow counts as
   reachable until something you can point at forbids it; when what would forbid
   it is outside the target, keep the finding and say so in one line.
4. **Is it on purpose?** The docs, a decision (`D-n`), a law, a comment that
   says why. A comment explains; it does not prove.
5. **Is the expectation right?** Read the sentence of the docs again. Many
   false alarms are the reviewer's reading of the rule. When two sentences
   disagree, or another part of the product already gives the person the same
   result, it is an observation: a person says which one is right.

Decide **whether it is wrong** before thinking how to fix it. A fix drafted
early makes the defect look certain.

| The attempt ends in | The candidate |
|---|---|
| a line that stops it | is dropped |
| all five facts, and nothing stops it | is a finding |
| a fact nobody here can check — a provider's behaviour, live data, a setting | is an observation that names the check |
| "it could", "it might", "consider" | is dropped |

**Who refutes.** On a small target, the reviewer, going back to the code. On a
large one, a fresh agent per critical or high finding, given the finding and the
target and nothing of the reasoning, and told to prove it false. When the two
disagree, the line of code decides, not the more confident of them.

**A cheap proof beats an argument.** When one existing test, one small
calculation or one `grep` settles it, do it, outside the working tree. Do not
build an environment for it.

**One defect may hide another.** When a wrong button cannot be reached only
because another defect hides it, both are findings, and the hidden one says so:
fixing the first brings it out. A file that looks cut short — an empty route, a
stub — is an observation when the target is an extract, and a finding when it is
the real branch.

**What a library does is read, not remembered.** A finding that depends on what
a library or a provider does opens its source or its documentation. If neither
can be opened, it is an observation.

## Looks wrong, is the law

These shapes are asked for by a law of the project. They are findings only when
the wrong result can be shown:

| Looks like | Is |
|---|---|
| `publish` or `send` with no `await`, inside the transaction | recorded with the write and delivered after the commit (`turystack-backend-pattern` › `EVT-3`, `ARC-CON-5`) |
| no `try`/`catch`, no log in the operation | logged once at the boundary (`ARC-OBS-4`); infrastructure failures are not handled (`ARC-RES-9`) |
| input not checked in the use-case | checked at the route (`turystack-backend-pattern` › `UC-2`) |
| a read by id with no organization in the `where` | the table's `reader` carries it (`turystack-backend-pattern` › `REP-13`), or the entity's guard refuses it (`turystack-modeling-pattern` › `SCP-7`) — confirm which, on this table, and whether the reader also stops at the session's workspace |
| a controller that only passes on, with no unit test | the thin boundary (`ARC-DEL-1`), proved by its E2E (`turystack-backend-pattern` › `TST-9`) |
| an E2E that covers no refusal by a rule, no validation, no filter | proved below, once (`ARC-TST-9`, `turystack-backend-pattern` › `TST-24`) — a finding only when no lower test asserts it |
| two audiences repeating one contract | each audience declares its own (`turystack-backend-pattern` › `CTL-16`) |
| rows removed with their parent and no event for each | the cascade of a deletion (`turystack-backend-pattern` › `EVT-9`) |
| a button shown and inert, or gone from the row | by the cause of the block (`ARC-ERR-9`) |
| a price, name or rule copied into a row | the moment frozen on purpose (`turystack-modeling-pattern` › `BIL-8`) |
| a screen that does not refresh by itself | reads are asked again only by a person or an invalidation (`turystack-frontend-pattern` › `PRF-5`) |

And these are never findings, in any project: "add error handling" with no error
named, "possible null" past a check, "magic number" for a known constant, a
function "too long", a missing comment, a test "that could also cover", a
slowness with no size, a risk with no path to it.

## Never do

- A finding with no input, or one whose result is "may cause problems"
  (`REV-7`).
- Refuting from memory, or asking the refuter whether it agrees (`REV-8`).
- Keeping a doubtful one as a finding because money is involved: say the doubt
  (`REV-8`).
- Lowering the bar because the list came out empty (`REV-9`).
