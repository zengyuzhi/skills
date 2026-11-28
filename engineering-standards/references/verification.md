# Verification

How to make a test prove something. The repo's TESTING.md and test commands win over this file.

## Pick what to observe

Name the changed path and what a caller can see of it: a return value, an output, a state transition, a message sent, a row written. Assert on that. A private call sequence, the shape of the source, or a snapshot of incidental output is supporting evidence only, unless that exact representation is the contract; when you rely on it, say so and narrow the claim.

## See it fail once

A new or changed test counts only after it has failed once. Use one of:

- run it before the fix and watch it fail;
- break the behavior for a moment (revert the fix, flip a condition) and watch it fail;
- feed it an input known to violate the rule;
- for a lint or architecture rule, plant one violation.

Check that it failed for the intended reason, then restore the exact state from before, including any uncommitted changes that were already there. When no safe way to make it fail exists, report the test green with "failure not shown".

## Take the expected value from the requirement

The expected value comes from the request, the contract, or a written characterization. A characterization test says which behavior it freezes and why. Copying the current output into an assertion freezes whatever bug the output has.

## Suppressions

A skipped test, a loosened assertion, a growing baseline or allowlist, a lint disable, and code moved out of a check's scope are all suppressions, whatever they are called. Fix the cause, or report the failure. A suppression is acceptable only when the failing source cannot be changed in this task and the repo has a place for exceptions; write at the site why it cannot be fixed, who owns it, when to remove it, and what it leaves unchecked.
