# What the user's answers show

principles.md comes from the user's request for this skill, and from reading the user's answers to AskUserQuestion in the transcripts from July to December 2026 (read on 2026-12-25). The principle about coherence comes from a message that the user sent later that day: "in general, do the right thing, do the best thing, don't let the code lose coherence", because "we don't want the code to become giant slop". This note has the numbers and says how to get them again.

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

## What the five models said about the first draft

On 2026-12-25, `ask-models` asked the five models about this skill itself. What changed because of their answers:

- The draft sent every design question to five models, unless the choice was small and easy to change later. All five objected, so step 1 now sorts the questions by whether other code or data will depend on the answer.
- The draft let the agent decide when one design was "clearly better" and could still be changed later. All five objected: every agent thinks that of its own design, and the user's general instructions ask for the choice between good designs, especially about state and types. So step 4 now lets the agent decide only when something checkable rules out the other options.
- The draft's SKILL.md opened with the 67% above. That reads as permission to skip the question, so the numbers are only here.
- The draft's example for removing an edge case was to insert a missing row with default values. All five pointed out that this can hide the difference between "unknown" and "default", which the pg-ddl skill tells agents to keep.
- Four of the five wanted to drop the second round of questions. It stays, once, and only for a disagreement about a fact, because the user has asked for such a round before.

Neon answered that it could write to the working tree. That was wrong, at least for shell commands: in agy's sandbox with the settings in `ask-models`, `touch` there failed with "Read-only file system".

All five answered within 7 minutes. Afterwards, the weekly limits of OpenAI and Google showed the same percentage left as before (38% and 48%), so that consultation probably cost less than about 1% of either. This was measured only once.

## How to read the answers again

In `~/.claude/projects/**/*.jsonl`, a `tool_use` named `AskUserQuestion` has the questions, and the message with the matching `tool_result` has `toolUseResult.answers`, from question to answer. Sessions are copied between files, so count each `tool_use` id once. An answer that isn't one of the labels is free text. After a rejected call, the user's next message is often the real answer.

The transcripts have private matters from many projects, and this repository may be published: keep names, quotes about private projects, and security details out of it.
