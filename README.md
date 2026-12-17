# skills

Agent skills by [@cfstcyr](https://github.com/cfstcyr), in the open [Agent Skills](https://agentskills.io) format.
Each folder holds one skill: a `SKILL.md` with a name, a description that tells the agent when to load it, and the instructions.

## Skills

### `ai-prose`

Write and revise text that a model reads: system prompts, `AGENTS.md` files, skills, tool descriptions and error messages.

- Writes in Simplified Technical English: short sentences, one instruction each, active voice.
- States each rule once, in one place, and refers to it elsewhere.
- Keeps the always-loaded text small and moves details into files the agent loads on demand.
- Explains the intent behind a rule, so the model can handle cases the rule doesn't name.

### `sdlc`

Take a code change from the request to delivery.

- Five roles deliver a change, and each owns one result: the lead receives the request and decides, a scout proves the problem and finds its cause, a builder makes the change, a reviewer reads the plan or the code, and QA runs the product before and after the change.
- The process follows the parts of the work, where a part is something that QA can run by itself. On a trivial request, like a text or a layout, the lead takes the roles of builder and QA itself. On any other request, each role is a separate agent: one part goes to a builder, then to a reviewer and QA. With two parts or more, the lead plans, has the plan reviewed, starts one builder per part in parallel and merges.
- The scout, the reviewer and QA report in a fixed format (`assets/`), and the QA report goes to the owner unchanged, inside the lead's report, with its images shown.
- The lead sends back to the builder only what the reports mark as blocking, and lists the other problems for the owner to decide on. It decides by itself, and asks only for decisions that belong to the owner.
- Ask to work on the request together, and the lead stops for your decision after the scout's report, after the review of the plan, after the review and QA reports, and before a step that cannot be undone.
- An optional `sdlc.yaml` at the project root sets the definition of done, the agents to start for a role, the board where the card of a request moves, and the records to keep. The board can be a tracker such as Jira, a board file or one file for each card. Ask the agent to set it up: it infers what it can and asks only for the rest.

## Install

With the [`skills`](https://github.com/vercel-labs/skills) CLI:

```sh
# Pick the skill and the agents interactively
npx skills add cfstcyr/skills

# Or install one skill globally for chosen agents, without prompts
npx skills add cfstcyr/skills -g -s ai-prose -a claude-code codex opencode -y
```

Update later with `npx skills update -g`.

## License

MIT
