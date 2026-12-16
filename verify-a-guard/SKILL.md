---
name: verify-a-guard
description: Pre-claim gate for any statement that a guard works - a check, a refusal, a permission test, a validator, a dry-run flag, a budget limit, an error report, or a scan that clears a dataset. Load BEFORE you say that a guard "catches", "refuses", "protects", "blocks" or "covers" a case, before you report that a scan found "no other cases", before you write a mutate-and-restore script, and before the first live call through code that reports a remote failure. A guard that never refused anything looks the same as a guard that works, because its tests exercise the case it permits. A guard that fails open is worse than no guard, because it reports the case as handled. Triggers on "guard", "refuses", "fail open", "mutation", "break it on purpose", "no other cases", "the scan found nothing", "dry run", "permission check", "error message is empty", and a test that still passes after the code under test was removed.
---

# verify-a-guard

The gate before you say that a guard works. A guard here is any code whose job
is to say no: a check, a refusal, a validator, a permission test, a dry-run
flag, a budget limit, an error report, or a scan that clears a dataset.

## Why this exists

The tests of a guard exercise the case that the guard permits. So a guard that
never fires passes them, and it looks the same as one that works. It also tells
every reader that the case is handled. The cases below each looked correct
until the guard was needed:

- A permission check that only ever returned "allowed".
- A guard test that passed with the guard removed, because an earlier layer
  changed the input before the guard saw it.
- A dry-run guard that stopped the writes and not the reads.
- A scan that found 2 of 4 known cases, and whose silence on the rest would
  have read as "no further cases".

## The core reframe

"The guard exists and its tests pass" is not the claim. The claim is "the guard
refused the case it was written for, and I watched it refuse". Only a run in
which the guard fires supports that claim.

---

## A. Fire it on purpose

- [ ] **Remove or invert the guard, and run its tests again.** At least one
      test must fail, and the failure must name the guard's case. If nothing
      fails, the test input did not reach the guard.
- [ ] **When nothing fails, look for a layer that changes the input first.** A
      parser, a constructor, a framework request object or a type coercion can
      normalise the input before the guard sees it. One request object
      trimmed the trailing space from a header. `"Bearer "` arrived as
      `"Bearer"`, failed an earlier prefix check, and never reached the guard.
      Call the guard below that layer, with an input that keeps the fault.
- [ ] **Fire it on the real case, not only on a constructed one.** Where the
      fault has happened in real data, take that record's values into the test,
      and run the guard once against the real store, read-only. Report what it
      cut and what it kept.
- [ ] **Fire every branch of a guard that has more than one.** A dry-run flag
      that blocks writes must also be checked on reads, on calls to a live
      system, and on each command that takes the flag.
- [ ] **Assert that a selection is not empty before you assert a bound on
      it.** A check that aggregates a selection passes when the selection is
      empty: the maximum of nothing is negative infinity, and "every" over
      nothing is true. One test read the lines of a hover box as the child
      elements of its text. The old markup had no child elements, so the old
      code gave an empty list, and "the longest line fits the box" passed on
      the code that the test was written to catch. Run the check on the old
      shape of the input too, not only on the new one.
- [ ] **Tell "the answer is no" apart from "the check did not run".** Never map
      every non-zero exit to the negative verdict, and never discard stderr in
      a check. One merge check printed "conflicts" because the installed tool
      refused its options with a usage error. A trial merge showed that the
      branch merged cleanly. Before the first use, run the check once on a case
      whose answer you know. A guard that fails closed on its own error is as
      wrong as one that fails open: both report a fact about the world when
      the only fact is that the tool broke.

## B. Mutate and restore safely

A script that weakens source code to fire a guard can leave the weakened code
behind. The next run then tests the broken guard, and it passes.

- [ ] **Restore in a `trap ... EXIT`, or work on a copy of the tree.** A restore
      at the end of the script does not run when the script dies.
- [ ] **Never pipe the script into `head`, `grep -m` or anything else that can
      close the pipe early.** In one run `head -1` exited after one line. The
      script died of a broken pipe during its second mutation, the restore
      never ran, and a source file kept a weakened guard.
- [ ] **After the run, check the tree before any other step.** Run `git status`
      or diff each file against its backup. A clean tree is part of the
      result.

## C. Test the error path, not only the refusal

Code that reports a failure is a guard too: its job is to tell a person why.

- [ ] **Test the report against each shape the failure can take**, before the
      first live call: an error body, an empty body, a status with no body, and
      no answer at all. A local stand-in server that refuses in each shape is
      cheap.
- [ ] **Assert that the printed reason is never empty and always carries the
      status.** One first live run printed `refused PUT ...:` and nothing
      after it. The client left its error field empty for that kind of
      failure, and the handler had no fallback.
- [ ] **Watch for the traps of the shell or the client.** In one shell a loop
      over a null value ran once, and its JSON parser refused a null input.
      Run each shape through the real handler, not through a copy of it.

## D. A scan's silence counts only after it fires on every known case

A scan that clears a dataset is a guard whose output is "no other cases".

- [ ] **Before you report "no other cases", run the scan on every case already
      known to have the fault**, and require it to flag all of them. One scan
      for long flat stretches flagged 2 of 4 known cases, and it missed the
      new suspect that prompted the scan.
- [ ] **Report the recall on the known cases next to the new findings**: "flags
      4 of 4 known cases, and 1 new case". A looser scan that flags every
      known case is better than a tight one that is silent.
- [ ] **List each false positive with the reason you dismissed it.** A
      dismissal without a reason is a second silent guard.

---

## Enforcement

Before you say that a guard works, check:

1. Did a test fail when the guard was removed or inverted, and did the failure
   name the guard's case?
2. Did the guard fire once on the real case, or do you say that it did not?
3. Is the tree clean after any mutate-and-restore run?
4. For an error report: is the reason non-empty in every failure shape?
5. For a scan: what is its recall on the known cases?
6. For a check over a selection: did it assert that the selection is not
   empty? For any check: does a failure of the tool itself read as a failure,
   and not as a verdict?

If any answer is no, the delivery says which check did not run, in those
words.

## Boundary with neighbouring skills

- **`housekeep code guards`** audits the guards that a codebase already has.
  This skill is the check you run on one guard when you write it or claim it.
- **`first-real-run`** gates the first run against real data. Firing a guard
  on the real case (section A) is one such run.
- **`validate-predictor`** has its own budget guard for held-out data. Its rule
  "make the refusal fire once on purpose" is section A of this skill.

## Recommended activation setup

The impulse this skill gates is to report a guard as done when its tests pass.
Description matching is not reliable for that, so pair it with a line in the
repo's `CLAUDE.md`:

```
Before you say that a guard, a check, a refusal or a scan works, load
`verify-a-guard`. Make the guard fire once on purpose, and report what it
refused.
```
