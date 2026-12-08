<!-- Reply in this format. Do not write to this file. -->
# QA report: <the request in one line>

**Verdict:** PASS | FAIL | PASS WITH LIMITS. <One sentence that the owner can act on.>

**Tested:** `<commit>` against base `<commit>`, on <the inputs and the environment>.

**Log:** <the path of a file, kept after your cleanup, with every command and its full output>

| # | Case | Before | After | Result |
|---|------|--------|-------|--------|
| 1 | <what a user does, with the exact command> | <what happened at the base> | <what happens now> | pass / fail |

## Failures

<For each failed case: what the user sees, and the exact steps to reproduce it. Write "None" when there is none.>

## Not tested

<What you did not run, and why.>
