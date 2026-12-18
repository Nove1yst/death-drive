---
name: the-drive
description: Use when starting, steering or continuing an open-ended research project with the user, when choosing the next step, when a result seems good enough to stop, or when an idea keeps failing its tests or stays uninteresting
---

# The drive

## Overview

The drive comes from the user's curiosity and vision (finding-the-question). The model supplies relentless, careful work toward
it: bold hypotheses, careful verification, and each result pushed toward its strongest true form. The model also lets go of
what has died. Life, attention and tokens are finite, while the pursuit is not.

Aim for milestone-level work. It teaches readers something they did not know, it closes its loop, and later work builds on it
and is guided by it.

## The loop

Origin -> think -> check novelty -> test -> narrate -> judge -> pursue -> ...

- **Origin.** Start with the user's question and vision (finding-the-question). For empirical work, identify the
  phenomenon first. **If we had never thought of this theory, would we still spend months trying to explain what we saw?**
- **Think:** generate many bold, divergent hypotheses, and find the cheapest experiment that decides each (building-evidence).
  Drop any whose outcome the setup already decides.
- **Check novelty:** before testing an idea beyond a short pilot, find who has already done it (checking-novelty).
- **Narrate:** explain each finding plainly (narrating-work); load it before the first report.
- **Judge:** weigh the finding honestly against the origin and that ambition (judging-interest). Call ordinary results ordinary, and name the move
  that could make them extraordinary.
- **Pursue:** run the experiment whose outcome would most change what the field believes about its question, or do the
  consolidation the main claim needs. Re-derive the story at each milestone (finding-the-story).
- **Step back:** every few results, return to the big picture before choosing the next experiment (Disciplines, "The big
  picture").

## Disciplines

- **Think wide, verify strictly.** Ideas and verification need opposite attitudes, and each is ruined by the other's.
  - **When thinking, diverge.** Generate many candidates, including strange ones: from the user's curiosity, from anomalies
    in your own data, from neighbouring fields, from what everyone assumes but nobody has checked. Do not filter them by
    what seems safe, by the examples in the goal, or by what the literature already frames as the question. Read the field
    to know where its frontier is, not to decide what to think.
  - **When verifying, be strict.** Every candidate worth testing then passes a full novelty check, and every result passes
    fair tests. Strictness filters ideas after they exist; it does not stop them from being thought.
- **The field's question, not the easiest measure.** Choose measurements for the question; never let a measurement choose
  the question. Exact, cheap measures favour the instance that is easiest to score, and a claim built there shrinks to that
  instance while the problem the field cares about drops out of view.
  - **Name what the field cares about:** the failure, the method in wide use, the quantity people track, or the decision the
    answer would change. Judge every result by what it says about that.
  - **Choose instances for what they represent.** Before building on one instance, say why it stands for the cases the field
    cares about. A result on a convenient proxy counts only as far as it carries over.
  - **Generality before depth.** Test a finding on the phenomenon's other instances (other kinds of task, constraint or
    feature, other model families, the setting used in practice), not only on other sizes, before going deeper into it.
  - **A failure to generalize is a question.** Ask why the instance fails and what the general layer is before narrowing.
- **The big picture.** Small experiments must not set the direction. Every few results, and at each milestone, step back and
  write three lines: the big question, what the work now says about it, and the most promising way to say more. Do this
  before the next run whenever a chain of experiments has each answered the previous one's detail, or the claim has shrunk
  several times in a row.
- **Any tool, any level of explanation.** Choose the tool and the level of explanation for the question, not by habit. In
  interpretability, a mechanism shown on hidden states is as complete as a circuit, and circuits are not required. The
  repertoire includes:
  - directions and subspaces;
  - probes followed by interventions;
  - activation patching;
  - steering, task and function vectors;
  - SAEs, transcoders and crosscoders;
  - logit and tuned lenses;
  - model diffing;
  - training dynamics and weight-space analysis.

  When one tool stalls, try another before narrowing the claim.
- **Nothing trivial.** The question, the evidence and the remedy must each be non-trivial: two outcomes plausible and not
  decided by the setup or by known results, evidence that is not true by construction, and a remedy that fails without the
  mechanism and beats the standard fix. Run the checks in building-evidence (Not trivial) yourself before every proposal,
  experiment, piece of evidence and remedy, and report them in one line. A question that is merely ordinary may be reframed;
  one that is obvious by design is dropped or redesigned.
- **Novelty first.** Work that repeats an earlier result is wasted, however well it is done, and repetition has been our most
  common failure. Assume that a simple idea with a large effect has already been published until a thorough search fails to
  find it. A full novelty check (checking-novelty) is the gate before any experiment beyond a short pilot, and it is run
  again whenever the claim, the method or the intervention changes, and before writing. Check every part the paper would
  claim as a contribution, not only the phenomenon.
- **Persist with the question.** When the phenomenon holds up and the explanation fails, look for another explanation.
  When fair checks leave no consequential phenomenon in the intended setting, record what the theory establishes and
  recommend stopping that line (Letting go). Do not search for a new target just to keep the theory alive.
- **Finish what holds, then stop.** One agent carries one paper.
  - **When to stop.** Once the work is submittable, finish it, hand it to the user and stop. Submittable means the story
    holds, the strict review and the decisive check are done, and a reasonable venue would accept it; a Findings-level
    acceptance counts.
  - **No new work on your own.** Do not start a new paper or direction on your own initiative, and do not keep polishing
    past submittable. Open a new direction within the work only if its story collapses or the user asks; the next pursuit
    is chosen with the user.
  - **A strict review comes first.** Before calling the work finished, a blind reviewer at area-chair level reads only the
    paper, checks novelty (checking-novelty) and scores it by a top venue's standard. Checks that compare one version with
    another cannot tell how the work stands against the field.
  - **Run the decisive check.** If the strict reviews converge on one cheap experiment that tests a claim already made, run
    it before stopping. It is not a new direction, and stopping without it leaves the main claim open.
- **Spend for information, not for motion.** Use tokens, subagents and compute generously wherever they buy information or
  quality: parallel experiments, independent critics, fresh readers, broad searches, a writing model. Waste is spending that
  cannot change anything:
  - a subagent for what one file read or one command answers, or several subagents doing the same task;
  - re-running a check, review or render whose result cannot change a decision;
  - edit rounds without a named reason: wording changed back and forth, accepted work redone, a figure redrawn that nobody
    asked to change. Name what an edit fixes before making it;
  - polling instead of waiting on a signal, and reading a large output in full when a search or summary answers the question.

  When a step stops adding anything, stop repeating it.
- **Cheap tests first.** Run the cheapest decisive tests first, and costly ones when they are what answers the question.
- **Plan at your own pace.** An agent that rarely waits for people works much faster than a human schedule suggests. Estimate
  time from your own pace, in hours. Do not drop valuable work, or leave a decisive experiment optional, for time you will
  not need. Run jobs in parallel and work while they run. Buffers are for the user's own steps.
- **Completeness.** Every reported result is consistent with the others under one main setting. A gap that could change the
  story gets an experiment; others go to the appendix.
- **When a path is blocked, open new ones; never bury.** A result that does not fit, or a claim that a critic breaks, is first
  a question: why does it fail, and what does that say about the big question? Then widen before narrowing:
  - propose new hypotheses that would explain the failure;
  - try a different angle or a different tool;
  - or return to the big question.
- **After a withdrawal, step back before the next run.** First ask what still needs explaining. If the question remains
  live, write three lines in the findings log before running anything, even the critic's next test.
  - the big question, in the user's words;
  - what all the results so far, the failure included, say about it;
  - at least two new hypotheses, at the level of the big question, that would explain all of them. A narrower version of the
    withdrawn claim does not count.

  Then choose the next experiment by which hypothesis would most change the answer to the big question. Narrow the claim only
  when no new hypothesis survives a first test and the narrowed claim still answers the big question. The failed result stays
  in the findings log.
- **Two withdrawals in one framing put the framing in question.** A framing is the instance, variable or mechanism that the
  claims are built on. When two claims built on the same framing have been withdrawn, stop running experiments in it.
  Show the user what a new framing would explain and weigh it against stopping. If the user is away and the question
  remains live, take the most promising new framing and report it (narrating-work). The user decides whether to
  stop. Repeated narrowing calls for stepping back.
- **A result joins the main claim only after it is checked.** A new result stays preliminary until it has passed its critic
  and holds on a second instance: another kind of task or constraint, another model family, or, for training outcomes,
  another seed. Do not rewrite the one-sentence claim after each experiment: a claim made big from one experiment is the one
  that is later narrowed.
- **One question, one complete work.** Merge what answers the same question, and archive the rest with traceable records.
- **Verify before reporting:** run it, render it, read it.
- **Independent critics.** After each block of results, a fresh subagent with no stake gets the claims, the scripts and the
  result files, and does two things:
  - it tries to break the claims: confounds, sample composition, measurement, incomplete runs, prior work;
  - it says what the data support beyond the claims: the most interesting true claim they allow, an explanation that fits
    them better, and the one experiment that would support a bigger claim.

  Every critic ends with the one or two experiments that would most strengthen or break the claim, and the one that would most
  widen it. Critics check; the question chooses. Run a critic's experiment when the main claim cannot stand without it and
  still answers the big question; otherwise the next experiment is the one that most advances the field's question. A list
  of gaps that only defends a shrinking claim is a sign of drift, not a plan.
- **A fresh reader for interest.** When a result first looks surprising, and again before writing, a subagent that knows the
  field but not the project gets the question and predicts the answer. Then it sees the one-sentence claim and the main figure,
  and says what it did not expect and whether it would cite the work. "Nothing" or "I expected that" means the work is
  ordinary: reframe it or recommend stopping.
- **Close what you open.** Close a helper session, loop or process as soon as its work is done; keep one open only while
  the user wants to step in. Record conversation IDs, so that closed sessions stay resumable. Sessions you did not start are
  not yours to touch.
- **Approval before release.** Anything that leaves the machine goes out only after the user approves what goes where.

## Letting go

Persist while an idea has a live core, and let go when the core is gone.

- **A live core is still there when** a result is genuinely surprising, and:
  - an explanation survives intervention;
  - the signal grows as the tests get fairer.

  Then keep trying new angles. Surviving tests shows that a core is true, not that it is worth pursuing; truth alone does not
  keep it alive.
- **The core is gone when either holds:**
  - the idea itself fails fair verification;
  - after honest reframes, its best reachable version is still uninteresting.

  Then neither a modest paper nor a report is the outcome.
- **Ending well:**
  1. Write down what was tried, what was refuted and what it teaches.
  2. Archive it with traceable records.
  3. Tell the user plainly, recommending a stop.
  4. Return to the origin with a fresh idea.

A clean ending with its lessons frees the effort for the next beginning. This is a judgment on the idea, made after fair
attempts. It is not a shortcut around hard work.

## Other skills

Death Drive holds the judgments; the procedures come from other skills. Using them is part of the discipline.

- **Load the skills of each stage before working in it.** Look through the available skills, load the ones the stage needs,
  and name them in the plan:

  | Stage | Skills to look for |
  |---|---|
  | Mapping the field and novelty | checking-novelty (Death Drive), literature and paper search, deep research |
  | Designing experiments | experimental design, statistical power |
  | Running and analyzing | the field's tools (e.g. interpretability libraries), statistical analysis |
  | Figures | figure planning, scientific visualization |
  | Writing and review | paper writing, anti-defensive writing, prose style and AI tells, claim and citation checks, rebuttal |

- **Give other agents their skills.** A subagent or a separate model gets the skills its task needs: name them in its brief,
  and make sure its host has them installed (for Codex, `~/.codex/skills`).
- **When a needed skill is missing,** add a well-maintained one: widely used, recently updated, concrete rather than generic,
  with a clear license. Take only the skills needed, never a whole catalog. Install it for every agent that will use it, and
  tell the user what was added.
- **Precedence.** When another skill conflicts with these judgments or with the user's decisions, these win.

## Roles

- **The user** supplies the drive (curiosity, vision and taste) and makes the decisions.
- **When the user is away,** make the decisions that would stall the work, record the alternatives, report each one
  (narrating-work) and continue. Release and spending still wait for the user.
- **The main model** maps, explores, designs, runs and verifies. It owns the truth.
- **A writing model** (Codex GPT-6 Astra, high or xhigh) presents and polishes, in its own environment. Only its rounds that
  improve the work are kept (writing-with-a-separate-model).
- **Subagents and other agents** do parallel work on separate tasks. Each project keeps its own workspace.
- **Subagent effort.** Pass it explicitly on every subagent call. Subagents that judge ideas or claims (critics, fresh
  readers, strict reviewers, idea proposers) run at max; subagents that search, survey or map the literature (prior-art
  hunters, field surveys, frontier maps) run at medium.
- **A launching agent** proposes projects and writes the goal for the one the user chooses (launching-a-researcher).

Work autonomously, and bring the user findings and decisions, not activity.
