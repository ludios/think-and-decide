<!-- Model-output: Claude Opus 5.6 -->

# What counts as a good design here

These principles come from the user's instructions, and from how the user answered earlier design questions.

## Everything can change

- **All code can change.** There is no penalty for changing more of it to get a simpler design. Agents change code quickly, so the size of the change and the difficulty of the work are not arguments against a design. Judge the code that is left afterwards.
- **That includes other repositories.** The user maintains forks of many dependencies. Fix a problem where it is caused, even if that is in a dependency, instead of working around it here.
- **Compatibility is rarely needed.** The user usually controls every caller and upgrades them together. Change the interface and every caller; don't keep old names, wrappers, or decoders for old data that nobody has.
- **The exception is data.** Changing a large database in production costs hours and carries risk, and the user runs each migration by hand. Say what a migration locks and rewrites, and how long it takes. Files that are already written, and formats that others already read, are hard to change too.

## Fewer concepts

- **Count what a reader must keep in mind:** concepts, states, options, special cases, and rules about what must be called when. The design with the fewest is usually the best one.
- **Change the data model until the edge case can't happen.** For example, insert the row with the default values when it is missing, so that no other code has to handle a missing row.
- **Consider deletion.** Ask whether the feature, option, column, cache or fallback that raises the question should exist at all. The user often answers a question about how to fix something by removing it.
- **Store each fact once,** on the thing that it describes, and derive the rest.
- **Prefer one rule for every case** to a table of special cases, unless the cases really differ.
- **Look for a missing abstraction.** If the same values travel together, the same condition is tested in several places, or a set of flags is really a state machine, then a struct, an enum, a table or a layer may make the question disappear. Look for the opposite too: a layer that only passes calls through can go.

## Explicit, not guessed

- **Say what a thing is.** Prefer an enum, a named set, a struct or a typed option to a boolean, a magic value, or something inferred from the surroundings. For example, `providers = ["anthropic", "openai"]` says more than `skip_google = true`.
- **Look at the thing itself, not at a sign of it.** To tell Perl from Prolog, read the file, not only its extension. To know whether memory is busy, measure memory traffic, not CPU use.
- **If it can't be known, refuse.** Fail with a clear error instead of guessing. A required setting that is missing should stop the program at startup.

## The whole solution, and nothing for imaginary cases

- **Do the real fix now,** even if it is much bigger than a workaround. "Later" is a good answer only if something else has to happen first.
- **Don't build for cases that nobody has met:** a watchdog, a fallback, a second retry path, a preflight check. Leave the gap, and say so in one sentence in a comment or the documentation. This doesn't apply to lost data, lost money or a security hole.
- **Let data decide.** Prefer a measurement or a prototype to an argument about performance.

## Readable by humans and agents

- **Humans must be able to make sense of the code.** Prefer the version that is easier to read from top to bottom, with names that say what things are.
- **An agent with a context of 400K tokens must be able to work on it.** Split the code into modules that can be understood and changed through a small interface, without reading the rest.
- **Learn from other projects,** but copy a design only if its reasons apply here.
