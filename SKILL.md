---
name: think-and-decide
description: What to do before you ask the user a design question with AskUserQuestion. Check that the question is still open, find the simpler design that your options leave out, ask five strong models if other code or data will depend on the answer, and then settle the question or ask it well. Use when you are about to ask the user how something should be designed, or when you see several good designs for a data model, stored state, a type, an API, a CLI or a division into modules. Not for questions about permission, or about what the user saw or did.
---
<!-- Model-output: Claude Opus 5.6 -->

# Think and decide

Do the thinking that you can do before you involve the user. The user still wants to choose between good designs, so this skill makes the questions fewer and better; it doesn't replace them.

## 1. Sort your questions

For each open question, use the first of these that fits:

- **A fact:** look it up, measure it, or build a small prototype. Check old facts again too: other sessions change this repository and its dependencies while you work, so the thing may already be fixed, added or pushed.
- **Already settled** by the user's request, an earlier answer, AGENTS.md or ai-notes/: follow that.
- **Only the user knows:** go to step 4 without asking the models. This covers what the program should do, whether a feature should exist, names, wording, looks, what the user saw or uses, business rules, money, accounts, and permission to push, publish or touch production data.
- **Internal:** the options differ only inside one module, and they have the same interface, the same stored data and the same behavior. Choose by [principles.md](principles.md), and mention the choice in your final message.
- **Design:** everything else, above all a choice that other code or stored data will depend on. Do steps 2 to 4.

## 2. Find the missing option

Read [principles.md](principles.md), which says what the user counts as a good design. Then write down the design that you would choose if this were written from scratch today, by someone who knows everything you know now, with the same requirements but no existing code. Look up how good projects solve the same problem.

Look for a design that makes the question disappear: another data model, a missing abstraction, a fix in a dependency, or a deletion. If all your options are small variations of the current code, look again. The current design may still win; then say so.

## 3. Ask five models

`ask-models`, beside this file, sends one brief to Fable, Opus, Neon, Astra and GPT 6 Pro at once. They share the user's quotas with every other session, so write one brief for all the related design questions of a task. The script adds principles.md and the instructions for answering. The brief has the rest:

- the user's request, in the user's own words, and a concrete example of what it is for;
- the current code and data model: the relevant excerpts, with their paths. GPT 6 Pro sees only the brief, so include everything that it needs. The others can read the repository;
- what really can't change, and why;
- what you measured or looked up;
- the options so far, including the one from step 2, each described fairly. Don't say which one you prefer.

The brief goes to Anthropic, Google and OpenAI. Leave out secrets, personal data, people's names and email addresses, and code from any repository whose AGENTS.md leaves out one of those `providers`.

Write the brief to a file in a new directory under /tmp, then run this in the repository, with `run_in_background`:

	rejoin SKILL_DIR/ask-models /tmp/DIR/brief.md

It saves each answer beside the brief as `brief.MODEL.md`, as soon as it has one. Usually that takes less than 10 minutes, but GPT 6 Pro can take more than an hour. Meanwhile, do work that doesn't depend on the answer. If a model fails, read its log and run the same command once more, which asks only the models whose answers are missing. If it fails again, go on without it, and say so.

Then judge the answers:

- Check every claim that matters against the code, the documentation or an experiment. All of these models are sometimes confidently wrong.
- Weigh reasons, not votes. One reason that survives checking beats four models that agree.
- If they disagree about a fact, settle it with a measurement or a prototype. If that is impossible, ask the models that disagree one more time, with a new brief that has the strongest argument for each side: `ask-models BRIEF.md fable astra`. If they disagree about a trade-off, that is a question for the user.
- Check again that nobody changed the code in question while you waited.

## 4. Decide, or ask the user

**Decide yourself** only if all of these are true:

- For each other option, you can name the checked fact, the requirement or the principle that rules it out. Liking your own option better doesn't rule out the others.
- The choice doesn't settle what state exists, what a type means, what is stored, or what the user will see.
- It doesn't remove something that anyone uses.

Then do it, if it is part of your task. In your final message, list it under "Decided without asking", with the main alternative and why it lost.

**Otherwise, ask:**

1. First explain the problem in the chat: what happens today, with a concrete example, and why that is a problem. Use ordinary words. Define every name that you or another model made up.
2. Show each option as a diff, a picture, a table, a signature or DDL, and say what will behave differently.
3. Offer designs that really differ. Include the one from scratch, and deletion, if they are reasonable. If you offer "later", say what has to happen first.
4. Say what you recommend, why, and the strongest argument against it. Never give a count of the models' votes.
5. Make the question understandable without the chat, because the user may see only the dialog.

If the user answers with a question, answer it, and ask again only if there is still something to decide. Write down an answer that other sessions will need, with its reason, in ai-notes/.
