<!-- clank-right
languages = []
-->

# Project map

A skill for agents that are about to ask the user a design question:

- `SKILL.md` is the process. The `description` in its frontmatter is all that an agent sees before it loads the skill.
- `principles.md` says how the user judges a design. `ask-models` also sends it to the models, so it must make sense without SKILL.md.
- `ask-models` asks the five models. The models' names are in it, in SKILL.md and in README.md.
- `ai-notes/What the user's answers show.md` says where the principles come from.

# Before committing

- Run `shellcheck ask-models`.
- After a change to `ask-models`, run it with programs named `claude`, `codex`, `agy` and `noapi` in a temporary directory at the front of `PATH`, which print a fixed answer or fail. After a change to how it calls one of the models, also ask that model a short question for real.
