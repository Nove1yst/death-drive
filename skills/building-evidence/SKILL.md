---
name: building-evidence
description: Use when proposing a question, an experiment or a remedy, designing experiments, testing a hypothesis or causal claim, checking whether a result generalizes, resolving results that conflict with each other or with prior work, and before calling a result finished
user-invocable: false
---

# Building evidence

## Overview

Hypothesize boldly, verify carefully. A claim is strong when it meets four tests:
- an intervention demonstrates it;
- controls exclude the obvious alternatives;
- independent methods agree;
- it predicts cases it has not seen.

Before any of these, the question, the evidence and the remedy must each be non-trivial (Not trivial, below).

## Not trivial

A result the setup guarantees teaches nothing, however carefully it is measured. Trivial proposals are a common failure of
agents, and the user should not have to catch them. Run these checks yourself before proposing a question or experiment,
before presenting a result as evidence, and before proposing a remedy. When you propose, report the outcome in one line, e.g.
"checked: two outcomes plausible, not predictable from the existing accuracy numbers, the remedy fails without the mechanism".

**The question is not obvious by design.**
- **Two outcomes are plausible, and each teaches something different.** If every outcome leads to the same conclusion, drop
  the question.
- **The setup does not decide the outcome.** Ask whether someone would predict the result from how the experiment is set up.
  Models trained on the same data share the same errors; a larger model trained on the same data contains a smaller one.
  Drop such a question, or redesign it so the outcome is open.
- **Known results do not already give the answer.** Compute the prediction from numbers you already have before running
  anything. A result that is a composition of known parts (e.g. probe accuracy times patch accuracy) is not new evidence.
- **The distinction is well-posed.** A dichotomy whose answer depends on a normalization, basis or threshold choice ("misaligned
  or too weak") is not a finding.

**The evidence is not true by construction.**
- **No circularity.** Evidence must not re-measure the outcome. A correlation between a component's attention to the answer and
  the answer, or a gradient that reproduces the preference already known to track accuracy, shows nothing. The test needs an
  outcome that was open, such as an intervention that does not use the answer.
- **Know what an intervention carries.** Before patching or swapping a state, ask what that state already contains (the answer,
  the identity of the item) and whether later layers can recompute it. A patch that carries the answer guarantees its effect,
  and one whose content is the same in source and target guarantees no effect.
- **Rule out a trivial equivalent.** Check whether an intervention is, for these stimuli, the same as a simple input change. A
  remap of patch positions on images whose patches are mostly rotation-invariant is just rotating the image back.
- **A "why" is answered by a mechanism.** The answer names a component whose ablation or insertion changes the behavior. A
  restatement in another basis ("the weights do not align with the direction") only renames the observation.

**The remedy works because the mechanism is right.**
- **Mechanism-dependence.** Disable the mechanism, or aim the remedy at a matched but wrong component: the remedy must then
  lose its effect. If it still works, it does not support the mechanism and is not a contribution of the paper.
- **Beyond the standard fix.** Compare with the obvious fixes at matched cost: more training or fine-tuning on the task,
  prompting, a larger model, steering with a direction computed from the labels. A remedy that only matches them is trivial.
- **No access to the answer.** The remedy must not use the answer, the labels of the evaluation items, or anything computed
  from them.
- **It predicts where it helps.** The mechanism says which cases the remedy should fix and which it should not; check both.

## Designing experiments

- **Establish the phenomenon first.** Use the baseline, population and outcome that made the question matter. Report
  how often the effect occurs and what it changes. If you select cases where the theory predicts a large effect,
  also report how common those cases are in the original population.
- **Missing or unused?** Ask whether a failure comes from a missing ability or from an ability that is present but unused.
  Decide with the smallest intervention that could reveal it, with everything else held fixed.
- **Isolate the mechanism, then return to the original outcome.** Use a controlled setting to vary the proposed cause
  directly and measure its effect precisely. Predict where the effect should be strong and weak in fresh cases from the
  original setting. Test both. For example, a training rule may sometimes favor a worse answer within a batch. To
  explain a loss of accuracy, check whether that preference persists across batches and whether removing its cause
  recovers accuracy at matched cost.
- **Breadth, before depth.** Test across the systems, scales and conditions that matter, and across more than one kind of task
  or data. That means the phenomenon's other instances, not only other sizes, and before going deeper into one instance. Add
  an independent replication, e.g. a system built from scratch, to see whether the account emerges on its own.
- **Repeat training runs from the start.** Identical training runs can end differently; the order of GPU sums alone has
  flipped whether a model generalized. Run at least two seeds per arm from the first design, and compare arms across seeds.

- **Explore, then freeze.** Explore with cheap tests, each with its matched control, until a result surprises or kills the
  idea; then freeze the design and the predictions to confirm it.

Load the skills for experimental design, statistics and the field's tools before designing (the-drive, Other skills).

## Causal claims

- **Use needs intervention.** Observations show what is present; interventions show what is used or what causes what. Base
  every causal claim on an intervention.
- **Matched controls.** Give each intervention a matched control:
  - a random change of equal size;
  - the same change applied elsewhere;
  - no change.
- **Convergence.** Look for agreement across observations, interventions and independent replications.

## Predictions

1. Turn the explanation into a rule for new cases.
2. Before testing, commit the rule, the predicted values and the result that would kill the idea. Design the test so that
   either outcome points to the next question.
3. Report the hits and the misses.

## Before a result counts as finished

- **Measures.** Run each measure where its answer is known, and check it against blind labels made by reading raw cases, with
  a second annotator for the key ones.
- **Inputs.** Check on raw items that every item contains what the task needs, in the intended format and order; nothing
  needed is dropped or truncated.
- **Independent re-implementation.** An agent that has not seen the reported values recomputes the key numbers from raw files
  with its own code.
- **Matched control and replication.** A change of matched size on an unrelated target, and a replication on new items with a
  new seed.
- **Raw cases.** Read 10-20 raw cases behind each number a claim rests on. Numbers come only from finished runs.

## Records

- **Every run** records its settings, seeds and per-item outputs.
- **Comparisons** run all methods on the same items, and report paired intervals.
- **The findings log** is written as results land, including those that do not fit.
- **Traceability.** Every claim traces to its result files and commands.
- **Main-setting changes.** When the main setting changes, re-run everything reported under it.

## Conflicts

When results disagree (ours with ours, or ours with prior work), compare the setups line by line: systems, data, order,
protocol and measurement. Existing controls often settle the question; otherwise, design the experiment that does.
