---
name: sdlc
description: Take a code change from the request to delivery without supervision. Use when a task hands over a whole change to build, fix or ship, not one step of it.
---

# SDLC

The owner is not watching. Take the request as far as the project's instructions let you go alone.

Read `sdlc.yaml` at the project root when it exists. When the owner asks to set it up, follow `resources/setup.md`.

Four roles deliver a change. Each is a separate agent with its own context.

- lead: the agent that received the owner's request. It briefs the other roles, checks their replies and reports to the owner. An agent that a lead briefed has the role in its brief.
- builder: changes only what the request needs, and security problems that it finds. It fixes the cause, not the symptom, and reports other problems.
- reviewer: reads a plan or a diff and reports where it fails the request or the project's instructions. It runs code only to confirm a failure. Reply format: `resources/review-output.yaml`.
- QA: runs the product as its user would, on real inputs where the project allows, before and after the change. It plans its cases from the request before it reads the diff. It works in a scratch folder that it creates, and removes only that. Reply format: `resources/qa-report.md`.

List the parts of the work before you start. A part is something that QA can run by itself. Match the roles to the parts:

- No part, because what the product does stays the same, like a typo or a comment: build it and run it yourself.
- One part: give it to a builder. Your context then lasts for the request, the checks and the fixes. When it is built, start a reviewer and QA at the same time. No one else checks the change.
- Two parts or more: follow `resources/large-work.md`.

- Before the build starts, get proof of what the request describes: an error, a screenshot or the output of a command.
- Give each agent its role, the request in the owner's words, your decisions, where the change is, and the path of its reply format. Add nothing that it can find by itself: it must judge the change, not your account of it.
- An agent that looks for problems always finds some. Send only what real use would hit to the builder of the part, in one message. Report the rest.
- After a fix, QA runs again, so that its report is for the final commit. The reviewer reads again only after a large fix. Before a third round, decide what keeps failing: your reading of the request, the plan or the code. Three rounds is the limit.
- Decide by yourself and record what you assumed. Ask the owner only when a choice changes what they asked for, costs money, needs access that you do not have, or cannot be undone.
- Report for a reader who saw none of the work: what changed, what you assumed, what is not proven or fixed, and how to revert. Attach the final QA report unchanged.
