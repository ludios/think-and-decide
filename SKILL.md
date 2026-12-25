---
name: think-and-decide
description: What to do before you ask the user a design question with AskUserQuestion. Use when you are about to ask the user how something should be designed, or when you see several good designs for a data model, stored state, a type, an API, a CLI or a division into modules. Also use when the user tells you to ask other models about a design. Not for questions about permission, or about what the user saw or did.
---
<!-- Model-output: Claude Opus 5.6 -->

# Think and decide

The user wants to choose between good designs. This skill makes the questions fewer and better; it doesn't replace them.

## 1. Sort your questions

For each open question, use the first of these that fits:

- **A fact:** look it up, measure it, or build a small prototype. Check earlier facts again too, wherever they came from: other sessions change this repository and its dependencies while you work, so the bug may already be fixed, the feature added, or the commit pushed.
- **Already settled** by the user's request, an earlier answer, AGENTS.md or ai-notes/: follow that.
- **About the user's goals, knowledge, taste or permission:** go straight to step 5. Don't decide it yourself, and don't ask the models. This covers what the program is for and what it must achieve, whether a feature should exist, names, wording, looks, what the user saw or uses, business rules, money, accounts, and permission to push, publish or touch production data.
- **Internal:** neither other code nor stored data will depend on the choice, and the program behaves the same either way. Use [principles.md](principles.md) to choose, and mention the choice in your final message.
- **Design:** everything else, for example how an API, a CLI, a type or a table should look. Go through steps 2 to 5.

## 2. Find the missing option

Read [principles.md](principles.md). Then write down the design that you would choose if you wrote this from scratch today, knowing everything you know now, with the same requirements but no existing code. Look up how good projects solve the same problem.

Look for a design that makes the question disappear: another data model, a missing abstraction, a fix in a dependency, or a deletion. If all your options are small variations of the current code, look again. The current design may still win; then say so.

If both conditions in step 4 are already met, skip step 3.

## 3. Ask five models

`ask-models`, beside this file, sends one brief to Fable, Opus, Neon, Astra and GPT 6 Pro at once. They share the user's quotas with every other session, so write one brief for all the related design questions of a task. The script adds principles.md and the instructions for answering. The brief has the rest:

- the user's request, in the user's own words, and a concrete example of what it is for;
- the current code and data model: the relevant excerpts, with their paths. GPT 6 Pro sees only the brief, so include everything that it needs. The others can read the repository;
- how the rest of the program does the same job now, and where: a new design must either match those places or replace them;
- what really can't change, and why;
- what you measured or looked up;
- the options so far, including the one from step 2, each described fairly. Don't say which one you prefer.

The brief goes to Anthropic, Google and OpenAI, except those that the `providers` setting in this repository's AGENTS.md leaves out. Don't put secrets, personal data, people's names or email addresses in the brief. Don't put code from another repository in it either, if the `providers` setting there leaves out any company that the brief goes to.

Write the brief to a file in a new directory under /tmp, then run this in the repository, with `run_in_background`:

	rejoin SKILL_DIR/ask-models /tmp/DIR/brief.md

It saves each answer beside the brief as `brief.MODEL.md`, as soon as it has one. Usually that takes less than 10 minutes, but GPT 6 Pro can take more than an hour. Meanwhile, do work that doesn't depend on the answer.

If the exit status is 1, a model failed: read its log, and run the same command once more, which asks only the models whose answers are missing. Don't change the brief or delete the files beside it before that. If the model fails again, go on without it, and say so. If the exit status is 2, no model was asked: fix the problem that the message describes.

Then judge the answers:

- Check every claim that matters against the code, the documentation or an experiment.
- Weigh reasons, not votes. One reason that survives checking beats four models that agree.
- If they disagree about a fact, settle it with the documentation, a measurement or a prototype. If that is impossible, ask the models that disagree one more time, for example with `rejoin SKILL_DIR/ask-models /tmp/DIR/brief-2.md fable astra`. In the new brief, give the strongest argument for each side, and don't say which model made it.
- If they disagree about a trade-off, and both sides' reasons survive checking, that is a question for the user.
- Check again that nobody changed the code in question while you waited.

## 4. Decide, if the evidence settles it

Decide yourself only if both of these are true:

- For each other option, you can name what rules it out: a checked fact, a requirement or a principle. Liking your own option better doesn't rule out the others. If the choice settles what state exists, what a type means, what is stored or what the user will see, a principle alone can't rule out an option: that takes a checked fact or a requirement.
- The choice doesn't remove anything that anyone uses.

Then do it if it is part of your task; if it isn't, propose it in your final message. Put the reason in the commit message, or in ai-notes/ if other sessions will need it. In your final message, list the choice under "Decided without asking", with the main alternative and why it lost.

If either condition isn't met, ask the user.

## 5. Ask the user

For every question:

- First explain the problem in the chat: what happens today, with a concrete example, and why that is a problem. Use ordinary words. Define every name that you or another model made up.
- Make the question understandable without the chat too, because the user may see only the dialog.

For a design question, also:

- Offer designs that really differ. Include the one from scratch if it is reasonable, and deletion if that is reasonable. If you offer "later", say what has to happen first.
- Show each option as a diff, a picture, a table, a signature or DDL, and say what will behave differently.
- Say what you recommend, why, and the strongest argument against it. Never give a count of the models' votes.

If the user answers with a question, answer it, and ask again only if there is still something to decide. If other sessions will need the user's answer, write it down in ai-notes/, with the user's reason. If the user didn't give one, write down the trade-off that you described in the question, and say that the description is yours.
