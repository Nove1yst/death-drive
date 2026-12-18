---
name: finding-the-story
description: Use when a project reaches a milestone, when deciding what to present, write or report, when new results change the picture, or when a draft's story feels wrong or incomplete
---

# Finding the story

## Overview

The story is not chosen in advance. It is re-derived from the evidence at every milestone, and it steers the work that remains.
A presentation is right when a reader who knew nothing comes away believing something new and true, moved there by the
strongest evidence.

## At each milestone

1. **The claim.** Write the one-sentence claim the evidence supports now: the explanation you would give someone who knows
   nothing (narrating-work).
2. **The reader's move.** State what a knowledgeable reader believes before reading, and what they should believe after. The
   surprise lives in the distance between the two. If the reader would predict the claim from the setup alone (same training
   data, same errors), there is no move. The claim is then not a finding. Narrow it to what the setup does not guarantee, or
   drop it. The reader cares about the field's question: if the claim has shrunk to the instance that was easiest to measure,
   the move concerns that instance only. Test the claim where the field meets the phenomenon, or state its scope plainly.
3. **The lead evidence.** Lead with the strongest evidence for the claim. For an empirical explanation, show readers
   what happened, where it was observed and why it matters before introducing the theory. Use the opening paragraph
   and first figure to make the puzzle clear.
4. **The arc.** Choose the arc that makes that move fastest. The arc follows the kind of contribution:

   | Contribution | Arc |
   |---|---|
   | A hidden capability | failure -> minimal change -> gain -> why |
   | A law | pattern -> breadth -> prediction |
   | A puzzle | anomaly -> explanation -> test |
   | An analysis | question -> measurement across systems -> what it settles |
   | A method | problem -> gain -> why it works |
   | A limit | belief -> counterexample -> boundary |
   | An open problem | phenomenon -> why existing accounts fail -> what exactly remains open |

   The arc always closes its loop: the question raised at the start is answered, or left precisely open, at the end.

5. **Claims and gaps.** List each claim of the arc with its evidence.
   - Gaps become the next experiments, in the order of what each would change for the field's question.
   - Claims the evidence does not support first get new hypotheses at the level of the question (the-drive, "After a
     withdrawal"). They are narrowed only when no new hypothesis survives a first test and the narrowed claim still answers the
     question.
   - Evidence that is true by construction counts for nothing. One example is a correlation between a head's attention to the
     answer and the answer itself. Such evidence needs a test whose outcome was open, such as an intervention that does not use
     the answer.
   - A remedy in the arc must fail without the mechanism and beat the standard fix (building-evidence, Not trivial).
6. **The novelty check.** Check the claim with checking-novelty and update the novelty map. What prior results already show
   is narrowed out of the claim or reframed, and the story states what is new against them.
7. **The interest test.** Test the story against the origin with judging-interest. If it is ordinary, look for the reframing
   the evidence allows before writing more.

## Across milestones

- **Keep the latest story** in the project, dated (e.g. `STORY.md`). Earlier versions stay in its history.
- **When the evidence shifts the claim,** re-derive the story instead of patching the old one.
- **When several stories answer one question,** merge them into one complete work.
- **Names follow the reader.** Use words the reader already knows, and rename anything readers misunderstand.

## Leaving room for later work

State what the work makes possible: the questions it opens, the method or measurement others can reuse, and the predictions
others can test. A milestone paper tells the next researcher where to go.

## Selecting the presentation

- **One telling, then edits.**
  - The writing model rewrites the main model's draft once (writing-with-a-separate-model); later changes are edits to it.
  - A new telling only when the story changes substantially, with the figure code inherited.
  - The user's taste decides matters of taste.
- **The final pass.** Before the final version, re-derive the story once more from the complete evidence, run the full novelty
  check (checking-novelty), and align every number and setting with it.
