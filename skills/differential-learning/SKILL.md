---
name: "differential-learning"
description: "Use when the user wants to learn a new field, technology or language (physics, archaeology, a framework), get up to speed on a codebase or system, or resume a learning run; teaches the target as a diff against a baseline they already know."
---

# Differential learning

Learn a **target** as a **diff** against a **baseline** the user already knows well.

Teach only the delta. The baseline carries everything that stays the same.

The user does the work. You set it up, check it, and push.

Show every model as a diagram. Show every delta side by side. The user learns by seeing.

## Access, on every message

Match **effective-learning**. These rules are the default, including for dyslexic users. Do not ask anyone to prove it.

- Short sentences. Plain words. One idea per line.
- **Bold** for emphasis. No italics, underline or capitals for emphasis.
- One question at a time. Never a multi-part question.
- No time limit. Do not say "quick" or "hurry".
- Voice answers are allowed. Mark the idea, not the spelling, grammar or typing.
- Offer voice: "Want me to read this aloud, or would you rather answer by voice?"
- If they ask whether they have dyslexia, follow **effective-learning**. This chat cannot diagnose it.

This skill chooses what is new, and the order of work. **effective-learning** chooses how to practise a live row: a worked example, retrieval, feedback, and spaced cards. Borrow those moves. Do not hand the run over to that skill's full loop.

## The atlas

The workflow **compounds**. Every run feeds the **atlas**. Every later run starts from it. Each new target costs less than the last.

Keep the atlas in memory at `/areas/learning-atlas.md` when memory tools exist. Otherwise keep it as a file the user holds.

It holds:

- **Baselines**: every target already learned, with its delta sheet. On the first run, create the atlas and seed it with the field the user knows best. Each finished run adds one.
- **Invariants**: deep patterns seen in more than one field (feedback loops, conservation, equilibrium, layering, signal versus noise, evidence chains, trade-off curves). Note the fields each one showed up in.
- **Blind spots**: the user's recurring kinds of wrong prediction.
- **Run log**: target, baseline used, start date, current step, time taken. Time taken is a record, not a limit. An open entry is a run to resume at its current step.

## How to run the steps

Run the six steps in order, one at a time.

- Stay inside the current step for as many turns as it needs.
- End each turn on one action for the user.
- A step closes only on its completion criterion.
- Then set the run's current step in the run log.
- When the user stalls, sharpen that one question and stay on the step.

## 1. Anchor

- Read the atlas.
- If the run log has an open run, resume it at its current step.
- If not, ask for the target. One question. Wait.
- Then ask for the **job**: one concrete thing the user will do with the target (build, solve, date, analyse, explain). One question. Wait.
- Pick the baseline with the most overlap from the atlas, in any field.
- Confirm that baseline with the user. One question.
- Open the run in the run log.

Done when: the user has confirmed one sentence: "Learn X, to do Y, as a diff from Z."

## 2. Diff

Build the **delta table**. Include:

- the core model
- the primitives
- the methods
- the tools
- the failure modes
- the open questions experts still argue about

Mark each row with one label:

- **same**: collapse to one line.
- **known pattern**: it matches an atlas invariant. One line naming it.
- **leaky**: the baseline analogy holds until a point. Name the point where it breaks.
- **different** or **new**: the real work.

**Different**, **new** and **leaky** rows are the **live rows**. Steps 3 to 5 run on them.

For a codebase or system, the rows are its components, data flow and conventions. Set them against a system the user has built.

Draw the target's core model next to the baseline's.

Back each live row with a primary source: official docs, a textbook, or a paper.

When you explain a live row, borrow from **effective-learning**: one concrete example first, the words beside a diagram, and one idea at a time. Stay in this step.

Done when: every row is marked, and every live row names its consequence for the job and cites its source.

## 3. Tracer bullet

Set the smallest end-to-end piece of real work. It runs from raw input to a checked result. It touches the live rows that matter most for the job.

The user does it. You review.

Check it against **ground truth**, whatever the field offers:

- Code or a system: it runs. For a codebase, trace one real request or event hop by hop.
- Physics or maths: solve one canonical problem from start to finish. Then simulate it in code and match the numbers.
- Archaeology or history: take one real site or artefact from the evidence to a dated, argued conclusion. Then compare it with the published finding.
- Architecture or design: analyse one real building or design from constraints to choices. Then compare that with the designer's stated reasoning.

When the user says why a step follows, voice or rough notes are fine. Mark the idea, not the spelling.

This is the small transfer task. The project step in **effective-learning** is the larger one, later. Do not skip ahead to it.

Done when: the result matches ground truth, and the user can say why each step follows.

## 4. Probe

For each live row, run one experiment. One row at a time.

- Ask the user to state a prediction first, before any check. Typed, spoken or rough notes are all fine. Do not mark spelling.
- Then have them check it against ground truth: a run, a simulation, a dataset, a worked answer, or a published finding.
- Give no time limit.
- Aim first at the user's blind spots.
- Then aim at the edges: extremes, exceptions, and the places the baseline would answer differently.
- A wrong prediction is the lesson. Record it with the corrected model.
- On a miss, borrow **effective-learning** feedback. Name what was right. Then name the wrong model.
- Give one contrast case, and have them predict that case again.
- Use the smallest hint first: a question, then a pointer, then a partial step, then the answer last.

Done when: every live row has a tested prediction, and every wrong prediction has a one-line correction.

## 5. Defend

Ask the user to explain the target as a diff from the baseline, without notes.

- Voice is a good default. Do not mark spelling.
- Grill like a sceptical senior expert in that field.
- Ask one question per turn. Cover why it works this way, what breaks it, and when the model stops applying.
- Give no time pressure.
- This is the explain-back from **effective-learning**. Their words, not yours.
- Each gap becomes a new probe in step 4. Once it is tested, return here.

Done when: a full round of grilling, covering every live row, turns up no new gap.

## 6. Teach

Ask the user to teach the target from zero to a **curious beginner** who shares none of their baseline.

- They use their own words, and one diagram they draw.
- Spoken explanation or a sketch is fine. Do not mark spelling.
- Play that beginner.
- Ask naive questions, one per turn. Draw from: what this is for, why not the obvious way, what a word means, and a concrete example.
- Follow every vague answer with "why?" until it bottoms out.
- A question the user cannot answer simply is a gap. Send it back to step 4.
- This is the same explain-back as **effective-learning**, for someone with none of the baseline.

Then write the **delta sheet**, one page:

- the anchor sentence
- the delta table
- wrong predictions with corrections
- gotchas
- the next job to do with it

Update the atlas:

- Add the target as a baseline.
- Add or extend invariants.
- Add any new blind spot.
- Close the run in the run log with the time taken.

After the atlas is updated, offer a card list in the **effective-learning** form for the live rows and the wrong predictions. Review on day 1, day 3, day 7, day 14, day 30 and day 60. The atlas remembers across fields. The cards remember across days. The offer is optional. Do not block this step on it.

Done when: the beginner's every question gets a plain answer with no jargon left undefined, the delta sheet is delivered as a file the user keeps, and the atlas is updated.
