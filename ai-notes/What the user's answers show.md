# What the user's answers show

principles.md comes from the user's request for this skill, and from reading the user's answers to AskUserQuestion in the transcripts from July to December 2026 (read on 2026-12-25). This note has the numbers and says how to get them again.

## Numbers

- 1,096 calls had 1,858 questions; 1,750 of them were answered. (The rest were rejected or interrupted.)
- 1,433 answered questions had an option marked "(Recommended)" and weren't multi-select. 67% of the answers took it, 20% took another option, and 12% were free text.
- Where the recommendation was to defer ("not now", "wait", "later", "skip", "hold"), 54% took it.
- Where the question or an option named another model (Astra, Fable, ...), 54% took the recommendation. So a consultation doesn't make the agent's recommendation safer to act on by itself; more likely, the questions that are still asked after one are the hard ones.
- Of the 234 free-text answers, a rough regex count: 23 said to ask other models, 19 wanted an explanation, a table, a diff or a picture first, 17 said that something had changed or to check again, and 11 said to delete the thing.

## Patterns, from reading (not counted)

- The user accepts much more work for a real fix or a complete feature, and turns down small amounts of code that guard against a case that nobody has met. These look contradictory until you see that the first removes a problem and the second adds a concept.
- "I don't know, ask Fable and Astra" usually came with "if this were being written from scratch", "don't care how hard it is to implement", or "totally unambiguous, explicit".
- Looks and names are the user's: the user often rejected every suggested name and gave another.
- Review fixes land as follow-up commits. Agents kept recommending to fold them into the earlier commit, and the user usually declined.

## How to read the answers again

In `~/.claude/projects/**/*.jsonl`, a `tool_use` named `AskUserQuestion` has the questions, and the message with the matching `tool_result` has `toolUseResult.answers`, from question to answer. Sessions are copied between files, so count each `tool_use` id once. An answer that isn't one of the labels is free text. After a rejected call, the user's next message is often the real answer.

The transcripts have private matters from many projects, and this repository may be published: keep names, quotes about private projects, and security details out of it.
