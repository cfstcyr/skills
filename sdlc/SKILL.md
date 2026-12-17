---
name: sdlc
description: Take a code change from the request to delivery.
---

# SDLC

The owner is not watching. Take the request as far as the project's instructions let you go alone. When the owner asks to work on it with you, follow `references/hands-on.md`.

Read `sdlc.yaml` at the project root when it exists. It gives the lead the definition of done, the agents to start for a role, the board where the request's card moves, and the records to keep. When the owner asks to set it up, follow `references/setup.md`.

## Roles

- **lead:** the agent that received the owner's request. It owns the decisions and the report to the owner. An agent that a lead briefed has the role in its brief.
- **scout:** owns the diagnosis. It runs the product to get proof of what the request describes: an error, a screenshot or the output of a command. It finds the cause and splits what the request needs into the fewest parts. A part is something that QA can run by itself and that is useful to the owner without the other parts. It reports the security problems that it finds, for the builder to fix, and the other problems, for the owner. It changes nothing. Report format: `assets/scout-report.md`.
- **builder:** owns the change. It changes only what the request needs, and the security problems that it or the scout finds. It starts from the scout's report. It fixes the cause, not the symptom, and reports other problems.
- **reviewer:** owns the findings on a plan or a diff: what is wrong, and its impact if it stays. It runs code only to confirm a finding. Report format: `assets/review-report.yaml`.
- **QA:** owns the verdict. It plans its cases from the request, including the scout's proofs, before it reads the diff. It runs each case as a user would, on real inputs where the project allows, with the change and without it. It writes and deletes only in a folder of its own inside the request's folder, and leaves there only the files that its report names. Report format: `assets/qa-report.md`.

## Paths

- **Trivial:** you can name the lines to change, and a user sees the whole effect in one place, like a text or a layout. Name the lines and the place before you change anything. Then take the roles of builder and QA yourself. When the change needs other lines, a user sees an effect in another place, or a case fails, the request is not trivial.
- **Not trivial:** start a scout. The parts in its report give the path.
  - **One part:** give the part to a builder. When it is built, start a reviewer and QA at the same time. No one else checks the change.
  - **Two parts or more:** follow `references/large-work.md`.

## Agents

On a request that is not trivial, each role is a separate agent with its own context. A role is what the brief says. Start each agent with what your harness offers. Do none of their work, so that your context lasts for the whole request.

- Give each agent its role, the request in the owner's words, your decisions, where the change is, the request's folder, and its report format. The builder also gets the scout's report, and QA gets its proofs. Add nothing that it can find by itself: it must judge the change, not your account of it.
- An agent that looks for problems always finds some. Send only the blocking findings and the failed blocking cases to the builder of the part, in one message.
- After a fix, QA runs again, so that its report is for the final commit. The reviewer reads again only after a large fix. A third round is the last. Before it, decide what keeps failing: your reading of the request, the plan or the code.

## Every request

- Have the system create a temporary folder for the request (like `mktemp -d`), named after the work. It holds the files that a report names, such as a log or a screenshot.
- Decide by yourself and record what you assumed. Ask the owner only when a choice changes what they asked for, costs money, needs access that you do not have, or cannot be undone.

## Report

Report for a reader who saw none of the work: what changed, what you assumed, which roles you took yourself, what is not proven or fixed, and how to revert. List every deferred finding and every other problem that an agent reported: the owner decides what becomes of them. Put the final QA report in your report, unchanged. Show each image that it names, because the owner opens no file. Give the path of the request's folder.
