---
name: housekeep
description: Bring a project's records and code back into agreement. Two halves - `docs` audits written records (decisions, issues, plans, observations, diagrams) and never touches source; `code` audits structure, comments, guards and branches, and can move modules and edit comments. Invoke as `housekeep <target>`, or `housekeep docs` / `housekeep code` / `housekeep all`. Default mode reads the session or branch diff and asks what it invalidated; --full checks every assertion against current source. Always proposes before it writes. Load when asked to housekeep, tidy, audit or reconcile docs, a decision log, an ADR directory, an issues list, a TODO file, a plan, an observation log or a diagram; when a plan still lists finished work; when a PR description no longer fits its branch; when asked to update, refresh, rewrite or review an MR or PR description; when a package may need a subfolder or a rename needs reconciling; when comments drift; when asking whether tests really guard something; when a merged change is missing from the default branch; at the end of a session that changed behaviour.
---

# housekeep

A written record is a claim about the world at a moment. Every entry silently
asserts that its premises still hold. Code moves and the record does not, so the
two drift apart quietly — nothing fails, and the document keeps reading as
though it were true.

`housekeep` is the deliberate pass that closes that gap. It is not a gate and it
does not fire on its own. You run it, on a named target, and it hands you a
proposal.

## Two halves, split by what they can damage

| half | targets | touches | worst case |
| --- | --- | --- | --- |
| `docs` | `decisions` `issues` `plan` `observations` `diagrams` | records only | a wrong sentence |
| `code` | `structure` `comments` `guards` `branches` | source files and branches | a half-done rename |

That is the whole reason for the split, and it is worth knowing before you run
anything. A `docs` pass ends when the record agrees with the code. A `code` pass
ends when **the code still runs**, which is a different and stronger claim, and
which the test suite frequently cannot settle on its own.

One `docs` target reaches further than the rest. `plan` can propose a new title
and description for an MR, and an MR is outward-facing — an edit notifies every
reviewer. It proposes the text; you apply it, or tell it to.

## Usage

```
housekeep <target> [--full]
housekeep code structure <package>
housekeep code structure --since <ref>
```

| invocation | what runs |
| --- | --- |
| `housekeep decisions` | that one target |
| `housekeep code comments` | that one target, spelled out in full |
| `housekeep docs` | every `docs` target, reported separately |
| `housekeep code` | every `code` target, reported separately |
| `housekeep all` | both halves |

**The half is a selector, not a required namespace.** `housekeep decisions` and
`housekeep docs decisions` are the same thing; nobody should have to remember
which half a target lives in to run it. Require the two-word form only if a name
ever appears in both halves — and if that happens, say so rather than silently
picking one.

No target given: ask which one. Do not guess, and do not silently run `all` — a
full sweep is a long pass and the user may want one target.

## Two modes, and they find different things

**Default — from the diff.** Start from what changed in this session or on this
branch. For each change, ask which entries in the record asserted something the
change has now made false. Cheap enough to run at the end of any session that
changed behaviour.

**A revert commit is a strong trigger.** List each record that mentions the
reverted work: MR description sections, test lists, known gaps, memory or
decision notes. Offer the edits in the same turn as the revert. Reviewers read
the description before the diff, so a stale description after a revert
misleads more than stale code.

**`--full` — from the record.** Start from the record. Extract every checkable
assertion in it and verify each against current source. This is the only mode
that finds an entry made stale three weeks ago by work that never came near it.

Neither subsumes the other. The diff mode cannot see old rot; the full mode is
too expensive to run habitually. Say which mode produced each finding, because a
reader weighs them differently.

## The method

Six steps, in this order, for every target in either half.

### 1. Read the record's own stated convention first

Almost every record worth auditing documents how it wants to be maintained — a
"how to read an entry" section, a status vocabulary, a rule for closing an item,
a note on what the file deliberately omits. Find it and follow it.

This is the difference between housekeeping and rewriting. A proposal that
ignores the project's recorded reasoning is not a second opinion, it is a
regression. The convention also supplies the *units* — what counts as superseded
here, whether a closed issue is deleted or struck through, whether ids are
reused — and those are not guessable.

**This step earns its place most often on `code structure`.** In the run that
produced this skill, a pass proposed finishing a half-applied rename: the modules
had been renamed and the operator-facing command names had not. The decision log
had already ruled on exactly that, and the unchanged command names were the
decisive row of its cost table — the reason the move was judged cheap. The
proposal would have invalidated the decision's own justification. Nothing about
the code said so; only the record did.

If the record states no convention, say so as a finding. A record nobody has
told how to age is the one that ages worst.

### 2. Let the test suite do what it already does

Before checking anything by hand, run the suite and look for guards that already
cover the mechanical half: a test that resolves documented file paths, one that
imports documented dotted references, one that parses every diagram. Those catch
renames and broken citations better than reading does.

Two consequences:

* **Do not re-derive by hand what a passing test already proves.** Spend the
  pass on semantic staleness instead — the claims no test can express.
* **If no such guard exists, that is a finding in its own right.** Propose the
  guard. A record checked once by hand goes stale again the same week; a record
  checked by the suite cannot. This recurs often enough to have its own target —
  see `guards`.

### 3. Extract the checkable assertions before reading for narrative

Go through the record pulling out claims a machine or a grep can settle:

* file and module paths, and whether they resolve
* function, class and constant names, and whether they still exist
* constant *values* quoted in prose, and whether they still match
* verbatim lists — of columns, of statuses, of buckets — and whether they have
  grown or shrunk
* counts stated in prose that grow with the file: "seven entries carry one today"
* "not yet implemented", "there is no such function", "currently one request per
  row" — negative and exclusive claims, which rot fastest because the work that
  falsifies them never revisits the sentence
* executable examples — a snippet with the output it printed. These are settled
  by running them, not by reading them. An example is the claim a reader
  trusts most and copies, and in one audit it was the only claim of nine that
  was outright false. Where the format allows a runner, the follow-up finding
  is that nothing runs it

**A count that grows with normal work gets a date, not a new value.** A
refreshed number is right for a day and then wrong, with nothing to tell the
reader which. "A real run from <date>, kept for its shape" stays true. Where the
number must be current to be useful, the proposal is to generate it, not to
write it in prose.

Check these against the source **first**. Read the document for narrative
second. Reading end to end finds the contradictions the document already
contains; only the code finds the ones it is missing, and those are the larger
class.

**Verify against behaviour, never against a comment.** A code comment is a
record too, and it is the one you will mistake for evidence: it sits next to the
code, so a claim it confirms feels checked. It is not. A comment agreeing with a
document is not corroboration — it is the same claim written twice, by someone
who had the same picture. Read what the function *does*.

This is not hypothetical, and both halves of it show up together. A run that
found a diagram claiming "one request per row" also found the function's own
docstring opening with the same words, twenty-six lines above the code that
explains the batched call which replaced it. Either one alone reads as
confirmation of the other.

So when a comment turns out to be stale, **do not propose a more accurate
comment.** The document is the source of truth; the comment should cite it and
stop — `# null-only fill; see decision N`. See `code comments`.

### 4. Ask what the record does not cover

Every step so far checks whether what the record says is true. This one asks
whether it says enough, and there are three gaps worth checking by name.

**Write permission is the half that goes unwritten.** Mechanics get documented
because they are what you were thinking about while building them. The rules
governing what a path may overwrite, what it may only propose, and what it must
never be mistaken for are the expensive half, and they are the half that ends up
implicit. So walk the write paths and ask, for each: does the record say what
this may overwrite?

A stated rule is also what makes the next drift *findable*. In the run this step
came from, the record did state the rule — "only where null, and that is the one
write that reaches this column" — and a second write path appeared four days
later. The claim being written down is why it could be caught at all. Where no
such rule is recorded, nothing can contradict anything.

**The exit rule is the second.** A record says how to add an entry and how to
read one. It rarely says what happens when an entry is resolved: does it move,
get struck through, get deleted, get archived, and are ids reused afterwards?
The first entry to close then invents a convention, and the breach is silent
because no rule existed. Where no exit rule exists, the proposal is to write it
with the first entry that needs it.

**The third is a kind of artefact with no home.** List the kinds that the
project writes — a decision, a fault, a measurement, a plan, a runbook — and
check that each kind has exactly one stated home. Each record's scope can be
correct while the union leaves a plan with nowhere to go. Where a record is
marked for retirement, read what the retirement note objects to: it is often
one section, not the file.

### 5. Build the cross-reference map as its own step

Note which entry is cited by which later entry. An entry that later entries lean
on, but which points forward to none of them, is where staleness accumulates —
it is load-bearing and nothing has revisited it.

### 6. Separate the verdicts, and never conflate them

| verdict | what it means | what to do |
| --- | --- | --- |
| **superseded** | a later decision replaced this one | mark it, keep it, link forward |
| **stale** | the claim was true and the code moved | correct the claim, note when |
| **wrong** | the claim was never true | correct it and say it was an error |
| **orphaned** | the claim is true, and the thing it cites moved | one redirect at the head of the record, not an edit per citation |

An orphaned entry is not false: it records truthfully what a document said on
its date. Where the record forbids edits to landed entries, one sentence at its
head that says where the retired sections went makes every citation followable
again. Count the citations first. With one, an edit may still be right.

Superseded is the common one and the one most often mishandled. **Do not rewrite
a superseded entry to look as though it was always right.** The reason to keep
it is that it explains the shape of what replaced it. Mark the passage in place,
add the forward link, leave the reasoning standing.

---

# The `docs` half

## `docs decisions`

Find the record's status vocabulary and its supersession convention before
touching anything — how a superseded entry is marked, whether a forward link
lives on the old entry or the new one, whether the superseded passage is struck
out, quoted, annotated in place or left alone.

Then look for five things:

1. **Direct contradiction.** Two entries stating opposite things about the same
   module, column or rule. Reading finds these.
2. **Silent closure.** An entry that leaves a question open, where later work
   answered it and never amended the entry. Only the code finds these.
3. **Quoted specifics that moved.** A list of columns that has grown, a
   threshold that changed, a function that was renamed.
4. **A decision implemented differently from how it was written.** The entry
   describes the intent; the code took another route. Both may be fine — the fix
   is usually a note, not a reversal.
5. **An absolute that acquired an exception.** A title or a rule that says
   "there is no X", "nothing may Y" or "every Z". Search the code for the thing
   it denies, under each of its other names: one decision said "no trading
   calendar", and the code held a list of holidays and early closes under
   other names. Only a file listing found it. Where an entry holds a table of
   every instance of a kind (every write path, every caller of a guard), list
   the instances from the code, for example every `def save_`, and compare
   the two lists.

Where an entry is superseded, the new decision must exist. If the work happened
but no decision records it, the proposal is to *write* that decision, not just
to mark the old one dead.

## `docs issues`

For each open issue, establish what would have to be true for it to be closed,
then check whether it is. Three outcomes, and keep them apart:

* **closed** — the thing works now. Close it by the record's own convention
  (delete the entry, strike it, move it to a closed section) and migrate the
  reasoning wherever the convention says reasoning goes.
* **advanced** — part of it shipped. Rewrite the entry to state what is left,
  not what was originally wrong. An issue that still describes a problem half of
  which is fixed will be re-diagnosed from scratch by the next reader.
* **still open** — leave it, but check its evidence still resolves. An issue
  citing a file that moved is an issue nobody can act on.

Watch for issues **opened** by the session's work. A housekeep pass that only
closes things is measuring in one direction.

Watch also for an absolute that has quietly acquired an exception — "nothing is
scheduled", "no read path filters this". The issue's substance can be intact
while its opening sentence has become false, and the fix is to narrow the claim
rather than to close the issue.

If ids are stable and never reused, do not reuse them. A gap in the sequence is
information. Check that stable numbers are literal text, such as `**8.**` or a
heading per item, and not a Markdown ordered list: a preview renumbers the list
from its first number, so the source and the preview name different items. When
a user names an item by number in such a list, confirm which view they read.

**A citation by number is a claim about content, not about existence.** Where
an entry, here or in `docs decisions`, cites another record's item by number,
read the cited item now. Check that it still holds the thing the citation
names. A record that trims finished parts out of an item and keeps its number
leaves every citation into that item resolving, and some of them now point at
nothing.

**Check the issue's estimate of what an answer would cost.** "Finding them
would mean recomputing every date" kept one issue open for three sessions; the
answer then took one query. Test the estimate against the schema, the indexes
and the tools as they are now. An entry whose cost has collapsed is a task.

**When an entry names a fix, run the condition across its range** — the hours
of a day, the days of a week — before you re-check its trigger. Compare where
the problem fires with what the named fix removes. One deferred fix, a trading
calendar against fetches "on a closed day", removed the smaller share: the
check read as stale from midnight to the open on every trading day.

## `docs plan`

An implementation plan is a worklist, not a record. Its value is the part that
is not done yet. A completed step left on the list costs every later reader the
time to work out that it is finished, and it costs the next plan-driven session
the same time again.

So this target has one output: **the plan holds only the undone work.**

### Take the evidence from the branch, not from the session

| source | what it settles | how far to trust it |
| --- | --- | --- |
| the branch diff against the merge base | what the code does now | the fact |
| the commit messages on the branch | what the author meant to do | intent, not proof |
| this session's context | what was tried | the weakest of the three |

Get the diff from git rather than from memory —
`git diff --name-status <merge-base>...HEAD`, and read the hunks that matter.

**Do not mark a step done from the session context alone.** A session holds the
approach that was replaced, the work that was reverted, and the change that was
described and never written. The diff holds none of those. Where the session
says a step is done and the diff does not show it, the step is not done, and the
gap is itself a finding.

### Four verdicts per step

| verdict | the test | what to do |
| --- | --- | --- |
| **done** | the thing the step asked for works, and the diff shows it | remove the step |
| **advanced** | part of it shipped | rewrite the step to state what is left |
| **superseded** | the branch solved it another way | remove it, and name the decision that replaced it |
| **untouched** | no work reached it | leave it exactly as it stands |

**Done means the behaviour exists, not that a name exists.** A function called
`validate_rows` does not close the step "validate the rows". Step 3 of the
method applies here without change: check the assertion against what the code
does, never against a comment or a commit subject.

**Advanced is the verdict that goes wrong.** A step half shipped, rewritten as
though it were untouched, sends the next reader to re-diagnose work that is
already half done. Rewrite it to state the remainder. This is the same rule as
`docs issues`, and for the same reason.

### Before you remove a step, check what it carries

`housekeep` never deletes reasoning, and this is the one target that deletes on
purpose, so the rule needs care here.

Most steps are instructions and carry nothing. Some carry a why — a rejected
alternative, a constraint, an order that matters. If that reasoning exists
nowhere else, move it first, into the decisions record or into the MR
description, and then remove the step. A plan is allowed to lose its finished
instructions. It is not allowed to be the last copy of a reason.

### Look for the work the plan never asked for

A pass that only removes steps measures in one direction. Walk the diff the
other way: for each change on the branch, find the step that asked for it. What
has no step is one of two things, and they need different fixes.

* **Scope that grew.** The work belongs, and the plan never recorded it. Add the
  step, marked done, or record it in the decisions log — whichever the project's
  convention says. A plan that omits half the branch will under-state the next
  estimate.
* **Work that does not belong here.** Say so plainly and let the user decide
  whether it splits out.

### An empty plan is a finding, not an empty file

If every step goes, the plan is finished. Propose what the project's convention
says to do with a finished plan — archive it, delete it, close the item that
holds it. Do not leave a file of headings with nothing under them. That reads
like a plan that lost its content.

### If there is an MR, it is the second copy of the plan

An MR (a merge request; a pull request on GitHub is the same thing) carries a
title and a description. Both are claims about what the branch does. Both are
written when the branch opens, which is before most of the work exists, so both
drift the same way the plan does — and they drift where other people read them.

**First, read the MR's state from the platform.** Before you commit to, push to
or describe the branch of an existing MR, read the MR's state with the
platform's command-line tool. A summary or a memory can still call an MR a
draft after it merged. If it is merged or closed, say so, and propose a new
branch off the target branch.

Check three things against the diff you already have:

1. **Every claim in the description happened.** A bullet describing work that
   was later dropped is the common failure. It survives because nobody rereads
   the description after they write it. A follow-up that you carry forward is
   a claim too, so check its premise, not only its text. For each one that you
   keep, re-derive from today's code why it is necessary. Search the
   conversation for material or decisions that already settle it. Write a
   deferred idea with its trigger condition, such as "if the list grows past
   one page, add paging". When a commit closes a follow-up, or fixes a
   listed out-of-scope finding, remove it from the description in the same
   pass.
2. **Every change on the branch appears in the description.** What the
   description omits is what the reviewer does not know to look at. This half is
   skipped more often than the first. For each hunk that removes lines, read
   the target branch's history of that region, for example with
   `git log -S '<a removed line>' <branch point>..<target>`. Use the first
   branch point: after a merge of the target into the branch, the merge base
   moves past the target's commits, and a search from it finds nothing. If the
   target branch added those lines after the branch point, the hunk is a net
   revert of the target's own work, though it looks ordinary. Call it out in a section of
   its own, and ask before you publish.
3. **The title still states the scope.** If the branch grew a second concern,
   either the title widens or the work splits into two MRs. Propose one, and say
   which. Check that the structured identifiers in the title, such as ticket
   keys and epic tags, agree with the commit subjects. Collect the distinct keys from the
   commit subjects with the project's key pattern, and compare them with the
   title. A title is written once and rarely read again, so a wrong key can
   last as long as the branch. Propose the corrected title.

A description that holds its own checklist gets the same four verdicts as the
plan. A description that still says "WIP" while the branch is complete is a
finding on its own.

**Warning: an MR edit notifies every reviewer. Propose the new title and the
new description as full text, and let the user apply them.** An explicit
instruction to edit the MR, such as "update the MR description", authorises
the edit, and it wins over this rule. Run the three checks first, and show the
full proposed text in the reply before you apply it. A wrong edit costs a
second public edit and a second notification to each reviewer. Three things
stay out of scope, whatever the diff says:

* never rewrite a comment that a reviewer wrote
* never resolve or dismiss a review thread
* never edit an MR opened by somebody else

## `docs observations`

Two distinct jobs, in this order:

1. **Resolve.** For each OPEN observation, check whether the work it asked for
   has since been done — a skill updated, a rule folded into a CLAUDE.md, a
   guard added. If so, mark it ACTIONED and name where it landed. An observation
   whose fix exists but which still reads OPEN makes every future review
   re-examine it.
2. **Archive hygiene.** Resolved entries belong in the archive, by whatever rule
   the log states. Check the live log for entries that should have moved and did
   not, check the numbering is a single unbroken sequence, and check every entry
   carries the fields the convention requires.

**A partial fold is not a resolution.** Where a skill absorbs one instance of an
observation's principle but not the principle itself, say so in the entry and
leave it OPEN. Banking the closure is tempting because the work was real; the
cost is that the remaining half stops being visible to any future review.

Also check for a **second copy of the log**. A repo that keeps its own log
alongside a shared one splits every review in half, and each copy invents its
own numbering. If one exists, the proposal is to migrate its entries into the
shared sequence and delete the copy — never to merge the two files.

An observation the user has declined is not resolved. Mark it DECLINED with the
reason; do not delete it and do not leave it OPEN.

## `docs diagrams`

**Run the parser.** Every diagram format has one, and reading the source is a
guess that is most confident exactly where the syntax looks simplest. Parse
before anything else — and when the parser reports failures, confirm they are
the diagram's and not the harness's. A first run that reports every file broken
is usually a line-ending or a missing-DOM problem in the runner.

Then check the diagram against the code it draws:

* every node naming a constant, function or module — does it still exist under
  that name?
* every branch — does the code still branch there, and in that order?
* every artifact path — does the pipeline still write it there?
* the index or README listing the diagrams — does it list exactly the files that
  exist?

Respect what the diagrams deliberately omit. If the record says diagrams carry
constant *names* and not values, or carry no record counts, do not "improve" one
by inlining a number — that omission is what stops the diagram from disagreeing
with the module.

A diagram whose *claim* is now wrong is not a diagram to patch. Say the claim
has changed and propose redrawing it.

---

# The `code` half

These edit source. Everything in the propose-then-apply section below applies
with more force, and each carries a verification step the `docs` targets do not
need.

## `code structure`

Two modes, and they are different jobs.

```
housekeep code structure <package>      does this package hold a cluster
                                        that has earned a subfolder?
housekeep code structure --since <ref>  a move already happened; reconcile
                                        everything it left behind
```

**Do not take a destination as an argument.** A caller who supplies
`pkg/newthing/` has already made the decision the measurement exists to make,
and the pass degenerates into justifying a grouping picked by eye. The
destination is the output.

### Classify the package before measuring it

This is the step that makes the measurement mean anything.

| the package is | the instrument |
| --- | --- |
| **imported by other code** | the import graph: internal edges high, external fan-in low |
| **invoked by a human** | data flow between artifacts, shared name prefixes, the order an operator runs them, and the grouping the command runner's help text already asserts |

**State which instrument you are using and why.** The import graph returns *no
signal at all* for a package of entry points — every command has zero importers,
because commands are invoked, not imported. Applying it there concludes "no
cluster exists anywhere", which is a fact about the instrument and not about the
code. A zero-signal result has to be readable as "wrong instrument".

### Reconciling the move

The rename is the expensive part, not the move. Take the rename map from git —
`git diff --name-status --find-renames` against the merge base returns old path,
new path and a similarity score for every one. **Do not have it typed.** A typed
list is a list that silently omits the module someone forgot, and the omission
looks exactly like a clean run.

Then reconcile, in descending order of what tooling can find for you:

* imports and dotted references — the compiler and the suite find these
* documented file paths — a doc-path guard finds these, if one exists
* **bare module names in running prose** — nothing finds these. They are the
  class that gets rewritten by hand, and the count is usually larger than
  anyone expects
* command-runner targets, entry-point strings in configs, test filenames
* comments inside the moved modules describing where they used to sit

### Verify that it still runs — the suite will not tell you

This is why `structure` is a `code` target and not a `docs` one, and it is the
step most likely to be skipped, because the suite is green and green feels like
an answer.

1. **Suite green.** Necessary, and it proves imports resolve. It proves nothing
   about invocation: the modules that moved have zero importers, so no test
   invokes them.
2. **Every entry point resolves**, driven from the command runner's own target
   list rather than a list you wrote. Resolve the name without importing it
   where import has side effects.
3. **Run at least one moved command for real**, in its dry-run mode, against a
   real upstream artifact rather than a fixture. A fixture confirms the code
   matches its author's model of the data; only the real artifact can show the
   model is wrong.
4. **If something fails, do not diagnose it from the module's comments.** A
   moved module's header describes where it used to live and what used to call
   it. Multiple sufficient causes can be true at once while only one is
   operative, and evidence gathered by reading will confirm the wrong one
   indefinitely.

**A directory that something enumerates is shared state.** Where a fake
source or a loader globs a test-data directory, a new fixture there becomes a
record it serves. Two fixtures once broke three unrelated tests that asserted
exact counts, and two files that shared one key made one of them unreachable.
Propose that the enumerated directory holds only what the source serves, that
a test's own files live outside the glob, and that the rule is written beside
the directory.

**The move and the reconciliation land together or not at all.** A half-done
rename is worse than no rename: the suite passes, the docs lie, and the next
person to touch it inherits both.

## `code comments`

Narrow on purpose. This is **not** "find comments that describe changed code",
which is unbounded and mostly low value. It is one thing:

> Find comments that **restate a record** instead of citing it.

Those are findable. They are the comments reproducing a decision's reasoning,
its evidence, its numbers or its rule — often nearly verbatim, because they were
written by whoever wrote the record, on the same day.

Why they matter more than an ordinary stale comment: a comment restating a
record is a second copy that drifts, and **it drifts invisibly, because a reader
who finds the comment stops looking.** Worse, it reads as corroboration of the
document it has come to contradict.

The fix is a citation, never a better comment:

```
# null-only, and the column list is decision N -- see <the record>
```

What legitimately stays in a comment is what is true of *this* function and
nowhere else: a shape, a constraint it must satisfy, a trap at the call site, a
reason this call is not the obvious one. If the sentence would be equally true
in the record, it belongs only in the record.

Two cautions:

* **This is a preference, and it belongs to the project.** Check whether the
  project has stated one before proposing a rewrite. Some codebases deliberately
  keep long explanatory docstrings and have no external record to point at.
* **Do not strip a comment down to a pointer that points nowhere.** If the
  reasoning lives only in the comment, the proposal is to move it into the
  record first, then cite it.

## `code guards`

The audit of what the suite actually checks, as against what it appears to
check. Three questions per guard, and they are not the same question:

1. **Does a guard exist for this claim at all?**
2. **Does it read what you think it reads?** A guard over documented file paths
   may not read bare module names in prose. A guard that a diagram "opens with a
   diagram type" is not a parser. A guard matching lowercase names silently
   exempts every CONSTANT.
3. **Has it ever been observed refusing something?**

That third one is the one that costs. **A guard nobody has watched fire is not
known to work**, and the tests written for a guard naturally exercise the case
it permits, so a guard that fails open looks identical to a working one — while
telling every reader the case is handled.

So: **make each guard fail once, deliberately, and watch it.** Break the thing
it exists to catch, confirm the failure names it, restore. A guard verified this
way is worth more than three written on faith.

Failure modes to look for specifically:

* **Skip-if-toolchain-absent.** A test that silently skips when a dependency is
  missing is a guard that fails open, and it will sit green forever on a machine
  that never had the dependency. Fail loudly, or make it a command rather than a
  test.
* **The empty-collection pass.** A parametrised guard over a glob that stops
  matching passes every case. Assert the collection is non-empty — a guard on
  the guard.
* **The half-domain pass.** Non-empty is not enough. A guard that iterated one
  of a file's two collections passed, looked exercised, and was blind to the
  half where the constants appeared. Where a record holds more than one
  collection of the same kind, enumerate them from one place that the guard
  and the code both read, and fire the guard once per collection.
* **The per-site obligation.** "Every entry point must call the helper" is
  carried by prose, and prose is not read when a new site is created. Of four
  sibling commands, one called the helper and three did not. List the sites
  and assert the call at each one. Where that test is awkward, the finding is
  that the rule wants a decorator, a base class or a wrapper.
* **A classification derived from prose.** A label that code consumes is stored
  as data and checked against behaviour, never inferred from a description. A
  keyword search published a rule under the wrong kind, because its
  description said "it is a flag and not a rank". Prose names a category in
  the sentences that deny it too.
* **The over-broad match.** A guard that reads prose will match English. Choose
  the writing convention deliberately — a citation is in backticks, a historical
  reference is allowlisted with a stated reason — and **record that convention
  where the guard is defined.** Without one, the first person to document a
  rename either weakens the guard or writes a worse sentence.
* **The refusal text that states an old rule.** After a rule changes, search
  for the text of every guard, warning and refusal that states what the old
  rule did, in scripts too. For each one, run the case that the text describes
  and compare the result with the words. One rule changed, and a refusal in
  another file still told the user the old consequence.

Proposing a new guard is in scope here. Adding one is a code change, so it
carries the same propose-then-apply rule as everything else in this half.

---

## `code branches`

Where the merges went, as against where the record says they went. "Merged" is
a fact about a pull request, not about the default branch.

* **Every merged PR is on the default branch.** For each merged PR whose base
  was not the default branch, test whether its merge commit is an ancestor of
  the default branch, and list each one that is not. In one project three
  stacked PRs, each based on the branch of the one before, were merged within
  26 seconds. The first went to the default branch as a squash. The host did
  not move the base of the other two, so both merged into a finished branch,
  and the host marked both "merged". The fault surfaced two days later as a
  missing button. The ancestry check found exactly those two in under a
  minute. After a restore, run the type check and the tests: a clean text
  merge does not prove working code.
* **Retarget a stacked PR before you merge it.** Where a skill or a note opens
  a stacked PR, say before the merge: change the base of the next PR to the
  default branch, or merge from the top of the stack down.
* **A branch whose PR was squash-merged is spent.** Before you resolve a
  conflict on such a branch, read `MERGE_HEAD` to learn what is coming in, and
  diff the local tip against the default branch. If the default branch already
  holds the branch's content, abort, and move to the default branch or reset
  the branch. In one pull, three docs conflicted although the default branch
  already held every line of both sides, in newer versions. A conflict between
  two copies of the same change has no right answer to choose, only a duplicate
  history to drop.
* **A branch brought up to the default branch must meet its new rules.** List
  the rules that the default branch added since the merge base: new decisions
  and new guards. For each rule of the form "every X must Y", find every X on
  the merged tree and check Y. One old branch merged clean, passed the suite,
  and still added a read path that the default branch's new guard did not
  cover. Also read the branch's claims about a shared budget, such as a quota
  or a held-out window, against what the default branch spent since. Where the
  check is a search, propose it as a test.
* **A file that a tool writes is one unit in a merge.** When one side of a
  conflict is a tool's full rewrite of the file, keep that side and apply the
  other side's small edit again. Do not choose a side line by line. After the
  merge, check each value the tool wrote, by name, against the commit that
  wrote it. In one merge a generator's rewrite of a config file lost a value,
  and nothing failed. Prefer a rebase to a merge for such a branch.

These are reads, and the fixes move branches. Propose the fix first, as
everywhere in this half. Make each fix in the worktree that holds its branch,
or in a session of its own there. Never write into another worktree through a
script or an output path: a hook on the edit tool does not see that route.

---

## Propose, then apply

**Never edit before showing the proposal.** A supersession is a judgement, not a
derivation, and a wrongly-marked entry is hard to spot afterwards because the
entry still reads as coherent. For the `code` half the stakes are higher: a
proposal there changes what runs.

The proposal is one row per finding:

| entry | verdict | evidence | proposed edit |
| --- | --- | --- | --- |
| decision N | superseded | `<file>:<line>` now does Y instead | mark superseded by decision M, add the forward link |

Rules for the proposal:

* **Evidence is a file and a line, or it is not evidence.** "This looks
  outdated" is not a finding.
* **State which mode found it** — diff or full.
* **Findings you are unsure about go in a separate list**, not mixed with the
  confirmed ones. A maybe reported alongside a certainty devalues both.
* **Report which entries moved, not how many.** A count cannot separate a pass
  that changed nothing from one that rewrote the record. Name them.
* **A finding the record already ruled against is not a finding.** Withdraw it
  plainly and say what the record said. This happens most on `structure`.
* Apply only after the user says so, and apply the whole approved set in one
  edit pass so the record is never half-updated.

## Commit boundaries

When a session will hold several features, ask at the start whether to commit
each one when its tests pass. Interleaved edits to one file destroy the commit
boundaries afterwards: one session left 55 changes from seven features in one
file, and every split would have been a commit that does not build. When the
boundaries are gone, say so, and make one commit whose message carries the
structure.

## What housekeep never does

* **Never delete reasoning.** Superseded reasoning explains the current design.
  Move it, mark it, link it — do not remove it. `docs plan` is the one target
  that removes an entry on purpose, and it moves the reasoning out first.
* **Never invent a decision to justify code.** If code contradicts a decision,
  that may be a bug in the code. Report the contradiction; let the user choose
  which side moves.
* **Never loosen a guard to make a document pass.** If a test flags a documented
  path that is deliberately historical, the fix is an allowlist entry with a
  stated reason, not a weaker pattern.
* **Never smooth over an honest gap.** If an entry records no date, or says a
  value is unknown, leave it. A value that looks like the thing it is not is
  worse than a stated absence.
* **Never move code as a side effect of an audit.** A `code structure` move
  happens because it was proposed and approved on its own terms, never because a
  `docs` pass noticed something adjacent.
* **Never reset, abort, cherry-pick or retarget as a side effect of an audit.**
  A `code branches` fix happens because it was proposed and approved, the same
  as a move.
* **Never touch records in another repo** without being asked, even when the
  same drift is visible there.

## Recommended activation setup

Unlike a gate, this skill is invoked deliberately — there is no impulse to catch
and no moment it must fire on its own. Description matching is enough.

What helps is telling it where the records are, and which guards already exist.
A few lines in the repo's `CLAUDE.md` save a discovery pass every run:

```
`housekeep docs` maintains: docs/design-decisions.md (decisions),
docs/open-issues.md (issues), docs/implementation-plan.md (plan),
docs/diagrams/ (diagrams). Each states its own
maintenance convention at the top; follow it rather than inventing one.
Guards that already cover the mechanical half: <name them here>.
The suite going green is not evidence that a moved command still runs.
```

That last line is worth stating explicitly in any repo whose commands are
invoked rather than imported, because it is the assumption `code structure`
exists to break.

## Where this came from

Seven incidents on a project that keeps a design-decision log, an open-issues
list and a set of pipeline diagrams.

**Step 3** comes before narrative reading because an audit of that decision log
found six of its seven problems by checking the log's factual assertions against
source, and only one by reading. One of the six quoted a list of columns that
had since grown by four.

**Step 1** exists because a structural question was asked that the repo had
already ruled on, in writing, with its own measurement. It later caught this
skill mid-run: a pass proposed finishing a half-applied rename, and the record
had already decided to keep the operator-facing names — which was the decisive
row of that decision's cost table.

**Step 2 and `code guards`** come from a guard that scans prose for module
references and could not tell a citation from an example, and from a diagram
guard whose own docstring admitted it checked shape rather than parsing.

**`code structure`** combines three findings. An import-graph cohesion test
returns no signal for a package of entry points, because commands are invoked
rather than imported — a fact about the instrument, not the code. A fixture
confirms code matches its author's model of the data and cannot detect that the
model is wrong. And diagnosing from the comments around code, instead of running
it, confirmed the wrong cause twice in one session.

**Step 4** is the observation that documentation records the mechanics and
leaves the rules about what may be overwritten implicit, which is the half where
the damage lives.

**`code comments`** is a preference one project stated after a pass found two
comments restating documents they had drifted from, each reading as
corroboration of the document it contradicted.

**`docs plan`** did not come from an incident. A user asked for it. Its verdicts
are the `issues` outcomes with a fourth added, because a plan step and an open
issue go stale the same way: the work lands, and the sentence that asked for it
stays.
