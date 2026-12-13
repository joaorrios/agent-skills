---
name: prompt-writing
description: Writes one-off prompts that ask a subagent, another agent, or another model for a specific output. Use when writing one, or when one returned the wrong output.
license: MIT
---

# Prompt Writing

A **brief** is a one-off prompt that asks a model or agent for a specific output: a subagent dispatch, a task handed to another agent, a request to another model. It runs once, so its whole value is getting the right output without wasted runs: give the goal, the context the recipient lacks, and the real constraints in the fewest tokens that do it, then leave the rest to the recipient's judgment. When a brief returned the wrong output, read [`references/wrong-output.md`](references/wrong-output.md).

## 1. Gather what the brief carries

Know the **recipient** first: the model or agent that will run the brief, its tier, its tools, and what it loads into context on its own. Then gather what the brief carries:

- **Goal**: what the output is for, who consumes it (you, a person, a parser), and why it matters.
- **What only you know**: facts and constraints that reach the recipient only through you, because this session found them, the user said them in your conversation, or they sit in a doc you were told to use. That covers the rules of skills you loaded, confirmations given for this task, and what is already done, dead ends included. Files the recipient loads on its own, such as `AGENTS.md` or `CLAUDE.md`, already reach it.
- **Coordinates**: the paths, URLs, ids, and branches of the real material, each with what it holds. A pasted or paraphrased copy spends the recipient's attention and drifts from the source.
- **Done**: what a finished output looks like and what to return in what shape, stated so the recipient can tell done from not done.

This step is complete when you know the recipient and can state each item in a few lines.

## 2. Zone the freedom

Decide how much latitude each part of the task gets, by how fragile it is:

- **Open field**: several outputs are valid and quality is a judgment call (grouping, generation, copywriting, research, design). Give the goal, the bar, and the context; trust the recipient to find the route.
- **Narrow bridge**: one output is correct and a small error breaks it (schemas, data formats, migrations, API calls, irreversible actions). Give exact steps and a fixed output shape.

Use a schema when one exists. Otherwise spell the format out in the brief, with three to five varied examples.

Most briefs mix both. A brief to an agent leaves the approach open and locks the return format; a generation request leaves the content open and locks the output schema. Zone each part rather than picking one mode for the whole brief.

Calibrate the zones to the recipient: the less capable the model, the more of the task becomes narrow bridge. The more capable, including a recipient more capable than you, the more stays open field, with the method left to it, since the steps you would take cap a stronger model. When the recipient is a small or fast model, read [`references/small-models.md`](references/small-models.md).

This step is complete when every part is open field or narrow bridge, and each narrow bridge has its schema or format.

## 3. Draft

Write the open-field parts at the right **altitude**: specific enough to guide, general enough to leave the recipient strong heuristics. Too low hardcodes brittle logic ("if the title contains a colon, split on it and capitalize the second half"). Too high gives no signal ("write good titles"). Between them: "make titles specific and punchy over comprehensive." Write the narrow-bridge parts as exact steps with their schema or format.

- **Intent over enumeration.** State the principle once and let the recipient handle the cases. "Match the register to the situation" covers the fifth case that four if-clauses miss. Examples of how to act or where to look enumerate too: give the goal, the full scope, and the completion criterion instead.
- **Reasons with constraints.** A constraint with its why generalizes to cases you did not list. "The response is read aloud by a text-to-speech engine, so write out symbols" beats "never use ellipses".
- **Chekhov's gun.** The recipient treats everything in the brief as something it is meant to use: a mentioned edge case gets handled, a named tool gets called, a detail mentioned in passing becomes the focus, and parallel runs given the same detail converge on it. Include only what should fire, and cut details that give a concern more weight than the user's intent calls for. Emphasis works the same way: CRITICAL and MUST make capable models overtrigger, so state a real constraint plainly with its reason.
- **Positive targets.** Say what to do. A prohibition puts the banned behaviour on stage too. Keep one only as a hard guardrail you cannot phrase positively, and pair it with the target behaviour.
- **Material and references.** A draft, mockup, or sample in context, whether text, image, video, or motion, can become a **mold** the output copies. Match what you pass to the aim:
  - **Copy**: pass the single sample.
  - **Quality bar**: name a body of work the recipient knows, such as a site, an author, a publication, a style, or a tool.
  - **Distill the reference.** If you already know what makes the reference work, pass those principles directly, such as its structure, tone, or priorities. If the recipient needs to see the reference, name the effect to study. Ask them to reason from first principles about what creates that effect and use those principles to design an original solution for the current task.

    For a list animation, ask “Study this animation from first principles. What makes the moving items easy to follow? Use what you find to design a transition for our list.”
  - **Work on the material** (review it, edit it, follow it): point to it.
- **Bounded demands.** Every superlative (best, all, every, until perfect) gets a stopping condition. The strongest completion criteria are both checkable and exhaustive: "every changed endpoint has a test" rather than "test thoroughly".
- **Literal reading.** Capable recipients do what the words say: "suggest changes" gets suggestions, "change it" gets changes. Choose the verb for the output you want. Name a method only when you need the work done exactly that way; otherwise the goal and done carry the request.
- **Current state.** Derive each rule from what the user wants now and from what could go wrong in this task, given this recipient's tools and access. Write the rule as it applies now; a past mistake earns a line only when this task carries the same risk.
- **Matching register.** The answer echoes the brief's register: plain words get plain answers, jargon gets jargon, a padded brief gets a padded answer. Its length comes from the deliverable in done, so a short brief can ask for a long report.

When you want an independent judgment, keep the brief **unprimed**: give the artifact and the coordinates, and keep your conclusions, suspicions, and preferred answer out.

This step is complete when each item from step 1 appears once, written as its zone calls for.

## 4. Check the draft

Read the draft line by line. Each line follows the step 3 rules and either changes behaviour against the recipient's default or carries something only you know; restated defaults such as "be helpful" or "think step by step" say nothing. Keep a line when unsure whether it carries something only you know; delete a whole sentence that fails rather than trimming words.

Say each thing once. A brief of about ten lines is normal; one past forty usually repeats itself, restates defaults, or carries inline material that belongs in a file the recipient can open.

Then check how the draft reads without your context. When a wrong start would waste real work, dispatch a subagent on the recipient's model, give it only the draft, unprimed, and ask how it understands the task and what it would do, without doing it. Compare that reading with the intent from step 1 and fix where they diverge. Trust the fresh reading over your own sense of ambiguity: the author tends to find ambiguity a fresh reader resolves. Otherwise, read the draft yourself as the recipient would, with only this brief and its tools.

This step is complete when every line passes, each thing is said once, and a reading without your context matches the intent.

## 5. Send

Send the brief as soon as it passes step 4, without showing it to the user first. Show the user the exact brief you sent only when they ask for it; when they change it, apply the change and send the revised brief.

This step is complete when the recipient has the brief that passed step 4.
