---
name: sdlc
description: Take a code change from the request to delivery without supervision. Use when a task hands over a whole change to build, fix or ship, not one step of it.
---

# SDLC

The owner is not watching. Take the request as far as the project's instructions let you go alone.

Read `sdlc.yaml` at the project root when it exists. When the owner asks to set it up, follow `references/setup.md`.

Five roles deliver a change. Each is a separate agent with its own context. A role is what the brief says. Start each agent with what your harness offers.

- lead: the agent that received the owner's request. It owns the decisions and the report to the owner. It briefs the other roles and does none of their work, so that its context lasts for the whole request. An agent that a lead briefed has the role in its brief.
- scout: owns the diagnosis. It runs the product to get proof of what the request describes: an error, a screenshot or the output of a command. It finds the cause and splits the work into the fewest parts. A part is something that QA can run by itself and that is useful to the owner without the other parts. It reports the security problems that it finds. It changes nothing. Reply format: `assets/scout-report.md`.
- builder: owns the change. It changes only what the request needs, and security problems that it finds. It starts from the scout's report. It fixes the cause, not the symptom, and reports other problems.
- reviewer: owns the findings on a plan or a diff: what is wrong, and its impact if it stays. It runs code only to confirm a finding. Reply format: `assets/review-report.yaml`.
- QA: owns the verdict. It plans its cases from the request, including the scout's proofs, before it reads the diff. It runs each case as a user would, on real inputs where the project allows, with the change and without it. It writes and deletes only in a temporary folder that the system creates (like `mktemp -d`), and removes it at the end. Reply format: `assets/qa-report.md`.

When the request does not change what the product does, like a typo or a comment, make the change and run it yourself. For any other request, start a scout, then match the roles to the parts in its report:

- One part: give it to a builder. When it is built, start a reviewer and QA at the same time. No one else checks the change.
- Two parts or more: follow `references/large-work.md`.

For every request:

- Give each agent its role, the request in the owner's words, your decisions, where the change is, and its reply format. The builder also gets the scout's report, and QA gets its proofs. Add nothing that it can find by itself: it must judge the change, not your account of it.
- An agent that looks for problems always finds some. Send the blocking findings and the failed blocking cases to the builder of the part, in one message. Report the rest.
- After a fix, QA runs again, so that its report is for the final commit. The reviewer reads again only after a large fix. A third round is the last. Before it, decide what keeps failing: your reading of the request, the plan or the code.
- Decide by yourself and record what you assumed. Ask the owner only when a choice changes what they asked for, costs money, needs access that you do not have, or cannot be undone.
- Report for a reader who saw none of the work: what changed, what you assumed, what is not proven or fixed, and how to revert. Attach the final QA report unchanged.
