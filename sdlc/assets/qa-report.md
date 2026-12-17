<!-- Report in this format. Do not write to this file. -->
# QA report: <the request in one line>

**Verdict:** PASS | FAIL | PASS WITH LIMITS. <One sentence that the owner can act on. FAIL when a blocking case fails. PASS WITH LIMITS when only other cases fail, or when something was not tested.>

**Tested:** `<commit>` against base `<commit>`, on <the inputs and the environment>.

**Log:** <the path of a file in the request's folder, with every command and its full output>

| # | Case | Blocking | Before | After | Result |
|---|------|----------|--------|-------|--------|
| 1 | <what a user does, with the exact command> | yes / no <yes when the request asks for it, users do it in normal use, or a failure does harm> | <what happened without the change. For a result on a screen, add the path of a screenshot. Add the id of the scout's proof that the case repeats, like (P1).> | <what happens now, in the same form> | pass / fail |

## Failures

<For each failed case: what the user sees, and the exact steps to reproduce it. Write "None" when there is none.>

## Not tested

<What you did not run, and why.>
