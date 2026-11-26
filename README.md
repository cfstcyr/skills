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
