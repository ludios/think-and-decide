(LLM-authored)

# think-and-decide

A Claude Code skill for agents that are about to ask the user a design question. The agent sorts its questions, looks for the design that its options leave out, asks five models if other code or data will depend on the choice, decides if evidence rules out the other options, and otherwise asks the user.

- `SKILL.md` is the process.
- `principles.md` is what the user counts as a good design. The five models get it too.
- `ask-models` sends one brief to Fable, Opus, Neon, Astra and GPT 6 Pro at once, and saves their answers beside the brief.

`ask-models` needs `claude`, `codex`, `agy` and `noapi`, each logged in, and `jq`. SKILL.md tells agents to run it through `rejoin`, which comes with clank-right. In a repository whose AGENTS.md is managed by clank-right, it also needs `clank-right`, and asks only the models of the `providers` that AGENTS.md allows.

To install the skill, run this in this directory:

	mkdir -p ~/.claude/skills && ln -sfn "$PWD" ~/.claude/skills/think-and-decide
