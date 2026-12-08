# Setup

`sdlc.yaml` holds what the repo cannot show: the definition of done and the agents of each role. Commands, checks and project rules stay in the project's instructions. Every lead reads both files, so a fact written in both goes out of date in one of them.

1. Infer what you can. The remote, CI and deploy scripts suggest the definition of done. The harness lists the models that can run here: propose one for the builder, the reviewer and QA from that list. The lead gets no entry: the owner chooses its model when they start it.
2. Ask the owner one round of questions, only about the definition of done and the agents, and only for what you could not infer. Show what you inferred, so that the owner can correct it. When you find a gap of another kind, such as which data QA may use, do not ask about it: in your report, propose the line that the project's instructions need.
3. Write `sdlc.yaml` at the project root in the format of `assets/sdlc.yaml`. The definition of done names only where a change stops, such as a commit on a branch, an open pull request or a deploy. Checks belong in it only when the state itself shows them, like the checks on a pull request. All other checks are steps toward the state, and the project's instructions give them.
4. Leave committing it to the owner.
