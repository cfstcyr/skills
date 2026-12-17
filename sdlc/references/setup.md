# Setup

`sdlc.yaml` holds what the repository cannot show: the definition of done, the agents to start for a role, and, when the owner wants them, the board and the records. Commands, checks and project rules stay in the project's instructions. Every lead reads both files, so a fact written in both goes out of date in one of them.

Each value is a sentence that a lead acts on. Write it so that the lead needs no second question. Name the action, and leave the command for it to the project's instructions.

1. Infer what you can for each section below.
2. Ask the owner one round of questions, only about what `sdlc.yaml` holds, and only for what you could not infer. Show what you inferred, so that the owner can correct it. When you find a gap of another kind, such as which data QA may use, do not ask about it: in your report, propose the line that the project's instructions need.
3. Write `sdlc.yaml` at the project root in the format of `assets/sdlc.yaml`. Leave out a section that the owner does not want.
4. `sdlc.yaml` is the only file that you change. In your report, propose the lines that other files need, such as an ignore rule. Leave committing to the owner.

## Definition of done

It names only where a change stops. The remote, CI and deploy scripts suggest it.

- `a commit on a branch from main`
- `an open pull request with passing checks`
- `merged into main and deployed to production`

Checks belong in it only when the state itself shows them, like the checks on a pull request. All other checks are steps toward the state, and the project's instructions give them.

## Agents

The harness lists the models that can run here: propose one for the builder, the reviewer and QA from that list. The lead gets no entry: the owner chooses its model when they start it.

## Board

When the project tracks its work on a board, follow `references/setup-board.md`. When nothing shows a board, ask the owner whether there is one.

## Records

Follow `references/setup-records.md`.
