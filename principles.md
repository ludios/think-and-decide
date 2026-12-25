<!-- Model-output: Claude Opus 5.6 -->

# What counts as a good design here

These principles come from the user's instructions, and from how the user answered earlier design questions. Correct results and correct stored data come before all of them. Where two principles conflict in a choice that other code or stored data will depend on, the trade-off is for the user to decide.

In the user's words: "in general, do the right thing, do the best thing, don't let the code lose coherence." So a large change that removes a problem is welcome. A small change that a concept should be scrutinized: better with than without?

## Everything can change

- **All code can change.** There is no penalty for changing more of it to get a simpler design. Agents change code quickly, so neither the size of a change nor the difficulty of the work is an argument against a design. Judge the code that is left afterwards. (This is about the design in question, not a license to rewrite unrelated code.)
- **That includes dependencies.** The user maintains forks of many of them. Fix a problem where it is caused, even if that is in a dependency, instead of working around it here.
- **Find out who depends on the old behavior.** Look for the callers, the stored data and the published versions. Usually, the user controls all of them and can upgrade them together. If so, change them together, and don't keep old names, wrappers or decoders.
- **Data in production is the exception.** Changing a large database costs hours and carries risk, and the user runs each migration by hand. Say what a migration locks and rewrites, and how long it could take. Files that are already written, and formats that others already read, are hard to change too. Small tables, and tables that aren't in production yet, can change freely.
- **In a fork that still follows its upstream,** each changed line can conflict in every later merge, so there a small difference is worth something.

## Fewer concepts

- **Count what a reader must keep in mind:** concepts, states, options, special cases, and rules about what must be called when. Count it over the whole solution, including what the callers must know.
- **Change the data model until the edge case can't happen.** For example, one enum with the variants Pending, Running, Succeeded and Failed(error) can't be running and failed at once, but two booleans and an optional error can. Don't remove an edge case by hiding a difference that matters: a missing value that means "never measured" isn't 0.
- **Consider deletion.** Ask whether the feature, option, column, cache or fallback that raises the question should exist at all.
- **Store each fact once,** on the thing that it describes, and derive the rest.
- **Prefer one rule for every case** to a table of special cases, unless the cases really differ.
- **Keep the code coherent, so that it doesn't become giant slop.** Code becomes slop through many changes that each look reasonable alone, when nobody fits them into the whole. So judge the whole program as it will be after the change, not only the part that changes. The same thing should have the same name, the same shape and the same handling everywhere, so that someone who has read one part can predict how the others work. If your design is better than the pattern that the code follows now, convert every place that follows the old pattern, instead of leaving two ways to do the same thing.
- **Look for a missing abstraction.** If the same values travel together, the same condition is tested in several places, or a set of flags is really a state machine, then a struct, an enum, a table or a layer may make the question disappear. Look for the opposite too: a layer that only passes calls through can go.

## Explicit, not guessed

- **Say what a thing is.** Prefer an enum, a named set, a struct or a typed option to a magic value, a flag with a hidden second meaning, or something inferred from the surroundings. For example, `providers = ["anthropic", "openai"]` says more than `skip_google = true`. A boolean is fine for a real yes or no.
- **Look at the thing itself, not at a sign of it.** To tell Perl from Prolog, read the file, not only its extension. To know whether memory is busy, measure memory traffic, not CPU use.
- **Never invent a fact that matters.** If it can't be known, show it as unknown, or stop with a clear error. A required setting that is missing should stop the program at startup.

## The whole solution, and nothing for imaginary cases

- **Prefer the real fix to a workaround,** even if it is much bigger.
- **Fail loudly, but don't build a recovery that nobody needs.** An assert or an error that states an invariant is welcome. A watchdog, a fallback, a second retry path or a preflight check needs a failure that has happened or that clearly will. Lost data, lost money, a security hole, and a wrong result that nobody would notice are reason enough.
- **Let data decide.** Prefer a measurement, a count of the existing rows or a prototype to an argument.

## Readable by humans and agents

- **Humans must be able to make sense of the code.** Prefer the version that is easier to read from top to bottom, with names that say what things are.
- **An agent with a context of 400K tokens must be able to work on it.** Think of a typical later change, and count what must be read to make it safely. Split the code where the interface between the parts is small, not to reach a number of lines.
