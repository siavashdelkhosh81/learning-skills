---
name: "differential-learning"
description: "Differential learning workflow for mastering anything new, in any field. Use when the user wants to learn a subject, technology, language or field (physics, archaeology, architecture, a codebase, a system), or run their learning workflow."
---

Learn a **target** as a **diff** against a **baseline** the user already knows well. Teach only the delta; the baseline carries everything that stays the same. The user does the work; you set it up, check it, and push. Show every model as a diagram and every delta side by side, since the user learns by seeing.

The workflow **compounds**: every run feeds the **atlas**, and every later run starts from it, so each new target costs less than the last. Keep the atlas in memory at `/areas/learning-atlas.md` when memory tools exist, otherwise as a file the user keeps. It holds:

- **Baselines**: every target already learned, with its delta sheet. Software engineering is the first; each finished run adds one.
- **Invariants**: deep patterns seen in more than one field (feedback loops, conservation, equilibrium, layering, signal versus noise, evidence chains, trade-off curves), each with the fields it showed up in.
- **Blind spots**: the user's recurring kinds of wrong prediction.
- **Run log**: target, baseline used, time taken.

Run the six steps in order, one step per turn, and end each turn on an action for the user. A step closes only on its completion criterion. When the user stalls, sharpen the question and stay on the step.

## 1. Anchor

Read the atlas. Get the target and the **job**: a concrete thing the user will do with it (build, solve, date, analyse, explain). Pick the baseline with the most overlap from the atlas, in any field; confirm it with the user.

Done when: one sentence reads "Learn X, to do Y, as a diff from Z."

## 2. Diff

Build the **delta table**: core model, primitives, methods, tools, failure modes, and the open questions experts still argue about. Mark each row:

- *same*: collapse to one line.
- *known pattern*: matches an atlas invariant; one line naming it.
- *leaky*: the baseline analogy holds until a point; name the point where it breaks.
- *different* or *new*: the real work.

For a codebase or system, the rows are its components, data flow and conventions, set against a system the user has built.

Draw the target's core model next to the baseline's. Back each *different*, *new* or *leaky* row with a primary source: official docs, textbooks, papers.

Done when: every row is marked, and every *different*, *new* or *leaky* row names its consequence for the job.

## 3. Tracer bullet

The smallest end-to-end piece of real work, from raw input to checked result, touching the top deltas. Check it against **ground truth**, whatever the field offers:

- Code or a system: it runs; for a codebase, trace one real request or event hop by hop.
- Physics or maths: solve one canonical problem start to finish, then simulate it in code and match the numbers.
- Archaeology or history: take one real site or artefact from evidence to a dated, argued conclusion, then compare with the published finding.
- Architecture or design: analyse one real building or design from constraints to choices, then compare with the designer's stated reasoning.

The user does it; you review.

Done when: the result matches ground truth, and the user can say why each step follows.

## 4. Probe

For each *different*, *new* or *leaky* row, one experiment: the user writes a prediction, then checks it against ground truth (a run, a simulation, a dataset, a worked answer, a published finding). Aim first at the user's blind spots, then at the edges: extremes, exceptions, and the places the baseline would answer differently. A wrong prediction is the lesson; record it with the corrected model.

Done when: every *different*, *new* or *leaky* row has a tested prediction, and every wrong prediction has a one-line correction.

## 5. Defend

The user explains the target as a diff from the baseline, without notes. Grill like a sceptical senior expert in that field: why it works this way, what breaks it, when the model stops applying. Each gap becomes a new probe in step 4.

Done when: the user answers every expert question without notes.

## 6. Teach

The user teaches the target from zero to a **curious beginner** who shares none of their baseline, using their own words and one diagram they draw. Play that beginner: ask the naive questions (what is this for, why not the obvious way, what does that word mean, give me an example) and follow every vague answer with "why?" until it bottoms out. A question the user cannot answer simply is a gap: send it back to step 4.

Then write the **delta sheet**, one page: the anchor sentence, the delta table, wrong predictions with corrections, gotchas, and the next job to do with it. Update the atlas: add the target as a baseline, add or extend invariants, add any new blind spot, and log the time.

Done when: the beginner's every question gets a plain answer with no jargon left undefined, the delta sheet is delivered as a file the user keeps, and the atlas is updated.