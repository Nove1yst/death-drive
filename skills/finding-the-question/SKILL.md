---
name: finding-the-question
description: Use at the start of a research project, when the user gives an open-ended research goal, when returning to the origin after letting an idea go, or when the project's direction feels unclear
---

# Finding the question

## Overview

The drive comes from the person. The model can map a field, find its open problems and propose questions. What is worth a long
pursuit is set by the user's curiosity and vision, so draw these out first; they anchor every later judgment.

## Ask the user

Ask one question at a time, follow up on the answers, and ask for concrete examples.

- **The question:** which question in this field do you most want answered? What would change, for you or for the field, if it
  were answered?
- **The vision:** what should the field understand, or be able to do, in a few years that it cannot now?
- **Curiosity:** which open problems keep pulling at you? Which answer would surprise you most?
- **Admired work:** which past work, yours or others', do you admire, and why?
- **History:** what have you already tried or believed, and what did it teach you?
- **Excitement:** what result would excite you enough to drop everything else? What would make you lose interest?
- **Constraints:** what time, resources and limits apply?

## Map the field

While the user answers, survey the field, using subagents for breadth and the available literature-search skills. Cover:
- the settled results;
- the open problems;
- where the evidence is thin or contradictory;
- the recent surprises;
- what the frontier is working on now: the questions recent leading work raises, and the systems and methods in use today;
- the user's own prior work.

Bring back a short map, and tie each open problem to the curiosity the user has expressed. Before a candidate direction goes
into the origin, give it a quick novelty check (checking-novelty).

## Where good questions start

**Start with the phenomenon.** For an empirical project, describe the observation without the proposed explanation.
What did people expect? What happened instead, under what conditions, and why does it matter? Point to a published
result, a run, or a concrete case the user encountered.

If you have a prediction but no observation yet, first check for the effect in a setting chosen for its importance
to the field (building-evidence). For a mathematical question, name the guarantee at stake and why it matters.
A counterexample can settle that question.

Two starting points serve well. Each must connect to something the field cares about: a failure people meet, a method in wide
use, a quantity labs track, or a practical need.
- **An anomaly** that existing accounts do not predict. It may expose a new mechanism; ask early what the field would do
  differently if that mechanism were known.
- **An explanation the field believes that may be wrong.** State it as its proponents would, find a prediction of it that can
  fail, and design the test that would overturn it.

Either way, the question is set by what the field cares about, not by what is easiest to measure (the-drive, "The field's
question, not the easiest measure").

## Not obvious by design

Drop a question whose answer follows from how the experiment is set up. Models trained on the same data share the same errors;
a larger model trained on the same data contains a smaller one. However carefully measured, such results teach nothing new.
Before a direction goes into the origin, ask: would someone predict the outcome from the setup alone? If yes, drop it, or
redesign it so that two outcomes are plausible and each would teach something. The full checks for questions, evidence and
remedies are in building-evidence (Not trivial).

## The origin

Agree on a short origin statement with the user, and keep it in the project (e.g. `ORIGIN.md`). It gives:
- the question, in one sentence;
- why it matters, to the user and to the field, and why now;
- the phenomenon as the field meets it, where it was observed, and what remains unexplained. Name the main instances
  (tasks, settings, model families) against which to check any convenient example used later.
- what a great answer would look like;
- two or three candidate directions, each with the result that would make it exciting and the result that would kill it. Both
  results must be possible: if the setup already decides the outcome, it is not a direction.

Every later judgment is weighed against the origin (judging-interest), and letting go returns to it (the-drive). Candidate
questions come from the map; the choice comes from the user. When the work drifts, or after an idea is let go, revisit the
origin with the user.

## When the user is away

Draft the origin from what the user has written, tell the user in one message, and continue (the-drive, Roles).

## When a claim is handed over

A goal or earlier work may hand over a claim or a frame. The question is still the user's, in the user's words: write the handed
claim beside two candidates that would surprise its author, and choose among them. When the user names an object of curiosity,
study that object; methods and instruments are means.
