---
name: think-and-decide
description: How to settle a design question yourself, or make it worth the user's time, before calling AskUserQuestion. Find the design that your options leave out, ask five strong models, check what they say, decide what can be decided, and ask only what is left. Use before every AskUserQuestion about code, data models, schemas, APIs, CLIs or behavior, and whenever you are about to choose between several reasonable implementations.
---
<!-- Model-output: Claude Opus 5.6 -->

# Think and decide

The user has answered about 1,750 questions from AskUserQuestion. Two times out of three, the answer was the option that the agent already recommended. Most of the other answers named something that the agent could have found: a simpler design, a feature to delete, a fix in the dependency, or a question that was too unclear to answer. So think first; then ask fewer and better questions.

[principles.md](principles.md) says what the user counts as a good design. Read it now. The other models get it too.

## 1. Check that there is a question

- **Check the facts again.** Other sessions change this repository and its dependencies while you work. Often, the user's answer was that the thing had already been fixed, added or pushed.
- **Look it up or measure it** if the source, the documentation, a command, a benchmark or a prototype can answer it.
- **Leave out what is already settled** by AGENTS.md, by an earlier answer, or by an ordinary default.
- **If the choice is small and easy to change later,** choose according to principles.md, and tell the user what you chose. Don't ask five models about it.
- **If only the user can know the answer,** skip to "Ask the user". That covers their taste (names, wording, looks), what they saw or use, their business rules, their accounts and money, and permission to push, publish, or touch production data.

Every other question goes through steps 2 to 4.

## 2. Find the missing option

Write down the design that you would choose if this were written from scratch today, by someone who knows everything you know now, with no existing code or callers. Then go through principles.md, and look for a design that makes the question disappear. If your options are all variations of the current code, you haven't found it yet.

## 3. Ask five models

`ask-models`, beside this file, sends one brief to Fable 5.2, Opus 5.6, Neon, Astra 6.3 at its "Pro" effort, and GPT 6 Pro, all at once. It adds principles.md and the instructions for answering, so the brief has only what is specific to this question:

- what the user is trying to do, with a concrete example;
- the current code and data model: the relevant excerpts, with their paths. GPT 6 Pro sees only the brief, so include everything that it needs. The others can read the repository;
- what really can't change, and why;
- what you measured or looked up;
- the options so far, including the one from step 2, each described fairly. Don't say which one you prefer.

The brief goes to Anthropic, Google and OpenAI. Leave out secrets, personal data, and people's names and email addresses.

Write the brief to a file in a new directory under /tmp, then run this from the repository's top directory, with `run_in_background`:

	rejoin SKILL_DIR/ask-models /tmp/DIR/brief.md

It saves each answer beside the brief, as `brief.MODEL.md`, and prints a line when it has one. Most models take minutes; GPT 6 Pro can take more than an hour. Meanwhile, do work that doesn't depend on the answer. If a model fails, run the same command again: it asks only the models whose answers are missing.

Then judge the answers:

- Check every claim that matters against the code. All of these models are sometimes confidently wrong.
- Weigh reasons, not votes. One reason that survives checking beats four models that agree.
- If they disagree about something that matters, try to settle it with a measurement or a prototype. Otherwise, write a second brief that has the strongest argument for each side, without saying which model made it, and ask the models again (`ask-models BRIEF fable astra` asks only those two).

## 4. Decide, or ask the user

**Decide yourself** if one design is now clearly better and it can still be changed later. Build it. In your final message, say what you decided, what the main alternative was, and why it lost. Put the reason where the next agent will look: in the commit message, or in ai-notes/.

**Ask the user** if two or more good designs are left and the choice depends on what the user wants, if only the user can know the answer, or if the choice is hard to undo: the schema of a large production database, a format that others already read, or the deletion of something that is in use.

When you ask:

1. Explain the problem in the chat before you call AskUserQuestion: what happens today, with a concrete example, and why that is a problem. Define every term that the user might not know, including every name that you or another model made up.
2. Show the choice instead of describing it: a diff for wording, a picture or a mockup for looks, a table for numbers, a signature or DDL for an interface.
3. Offer designs that really differ. Include the one from scratch, and deletion, if they are reasonable. Offer "not now" only if something else has to happen first.
4. Say what you recommend and why, and where the models disagreed.
5. Make the question understandable on its own, because the user may see only the dialog.

If the user answers with a question, answer it, then ask again.
