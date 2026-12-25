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
- **Only the user knows:** go straight to step 5. Don't decide it yourself, and don't ask the models. This covers what the program is for and what it must achieve, whether a feature should exist, names, wording, looks, what the user saw or uses, business rules, money, accounts, and permission to push, publish or touch production data.
- **Internal:** neither other code nor stored data will depend on the choice, and the program behaves the same either way. Choose by [principles.md](principles.md), and mention the choice in your final message.
- **Design:** everything else, for example how an API, a CLI, a type or a table should look. Go through steps 2 to 5.

## 2. Find the missing option

Read [principles.md](principles.md), which says what the user counts as a good design. Then write down the design that you would choose if this were written from scratch today, by someone who knows everything you know now, with the same requirements but no existing code. Look up how good projects solve the same problem.

Look for a design that makes the question disappear: another data model, a missing abstraction, a fix in a dependency, or a deletion. If all your options are small variations of the current code, look again. The current design may still win; then say so.

If you can now decide by the conditions in step 4, skip step 3.

## 3. Ask five models

`ask-models`, beside this file, sends one brief to Fable, Opus, Neon, Astra and GPT 6 Pro at once. They share the user's quotas with every other session, so write one brief for all the related design questions of a task. The script adds principles.md and the instructions for answering. The brief has the rest:

- the user's request, in the user's own words, and a concrete example of what it is for;
- the current code and data model: the relevant excerpts, with their paths. GPT 6 Pro sees only the brief, so include everything that it needs. The others can read the repository;
- how the rest of the program does the same job now, and where: a new design must either match those places or replace them;
- what really can't change, and why;
- what you measured or looked up;
- the options so far, including the one from step 2, each described fairly. Don't say which one you prefer.

The brief goes to Anthropic, Google and OpenAI, or only to those of them that the `providers` in this repository's AGENTS.md allow. Leave out secrets, personal data, people's names and email addresses, and code from any other repository whose `providers` leave out one of the companies that the brief goes to.

Write the brief to a file in a new directory under /tmp, then run this in the repository, with `run_in_background`:

	rejoin SKILL_DIR/ask-models /tmp/DIR/brief.md

It saves each answer beside the brief as `brief.MODEL.md`, as soon as it has one. Usually that takes less than 10 minutes, but GPT 6 Pro can take more than an hour. Meanwhile, do work that doesn't depend on the answer.

If the exit status is 1, a model failed: read its log, and run the same command once more, which asks only the models whose answers are missing. Don't change the brief or delete the files beside it before that. If the model fails again, go on without it, and say so. If the exit status is 2, no model was asked: fix what the message says.

Then judge the answers:

- Check every claim that matters against the code, the documentation or an experiment. All of these models are sometimes confidently wrong.
- Weigh reasons, not votes. One reason that survives checking beats four models that agree.
- If they disagree about a fact, settle it with the documentation, a measurement or a prototype. If that is impossible, ask the models that disagree one more time: `rejoin SKILL_DIR/ask-models /tmp/DIR/brief-2.md fable astra`. The new brief has the strongest argument for each side, and doesn't say which model made it.
- If they disagree about a trade-off, and both sides' reasons survive checking, that is a question for the user.
- Check again that nobody changed the code in question while you waited.

## 4. Decide, if the evidence settles it

Decide yourself only if both of these are true:

- For each other option, you can name what rules it out: a checked fact, a requirement or a principle. Liking your own option better doesn't rule out the others. If the choice settles what state exists, what a type means, what is stored or what the user will see, a principle isn't enough: it takes a checked fact or a requirement.
- The choice doesn't remove something that anyone uses.

Then do it, if it is part of your task. Put the reason in the commit message, or in ai-notes/ if other sessions will need it. In your final message, list the choice under "Decided without asking", with the main alternative and why it lost.

Otherwise, ask the user.

## 5. Ask the user

For every question:

- First explain the problem in the chat: what happens today, with a concrete example, and why that is a problem. Use ordinary words. Define every name that you or another model made up.
- Make the question understandable without the chat too, because the user may see only the dialog.

For a design question, also:

- Offer designs that really differ. Include the one from scratch, and deletion, if they are reasonable. If you offer "later", say what has to happen first.
- Show each option as a diff, a picture, a table, a signature or DDL, and say what will behave differently.
- Say what you recommend, why, and the strongest argument against it. Never give a count of the models' votes.

If the user answers with a question, answer it, and ask again only if there is still something to decide. Write down an answer that other sessions will need, with its reason, in ai-notes/.
