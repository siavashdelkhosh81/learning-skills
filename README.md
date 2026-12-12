# Differential Learning — agent skills

Agent skills for learning anything new. **Differential learning** teaches a field, a technology, a language or a codebase as a **diff** against something you already know well. The agent teaches only the delta, makes you do the work, checks it against ground truth, and keeps a growing **learning atlas** so each new subject costs less than the last. **Effective learning** is the practice loop that sits beside it: retrieval, worked examples, spaced review, and short dyslexia-friendly turns.

## Skills

- **differential-learning** — learn something new as a diff against a baseline you already know, and grow a learning atlas so the next subject costs less.
- **effective-learning** — a retrieval-first, spaced, worked-example teaching loop, with one question at a time, voice answers, and no time pressure.

Use them together. Differential learning decides what is new. Effective learning decides how to practise it.

## How differential learning works

Six steps, one at a time, each with a clear completion criterion:

1. **Anchor**: "Learn X, to do Y, as a diff from Z."
2. **Diff**: a delta table marking each part as **same**, **known pattern**, **leaky** or **different** / **new**, backed by primary sources.
3. **Tracer bullet**: the smallest end-to-end piece of real work, checked against ground truth.
4. **Probe**: predict, then test, every real difference. Wrong predictions become the lessons.
5. **Defend**: explain it without notes to a sceptical expert.
6. **Teach**: explain it to a curious beginner, write a one-page delta sheet, and update the atlas.

## How effective learning works

Teach one chunk at a time. Start from a worked example, then make the learner recall, explain it back, and mix in older problems. Fix the wrong model, not just the wrong answer. Space the review. Voice answers are fine, spelling is not marked, and there is no clock.

## Install

Each skill is one folder with a `SKILL.md` file:

- [`skills/differential-learning/SKILL.md`](skills/differential-learning/SKILL.md)
- [`skills/effective-learning/SKILL.md`](skills/effective-learning/SKILL.md)

**With the skills CLI**

From the project where you want the skill:

```bash
npx skills add siavashdelkhosh81/differential-learning- --skill differential-learning
npx skills add siavashdelkhosh81/differential-learning- --skill effective-learning
```

**Claude Code**

```bash
git clone https://github.com/siavashdelkhosh81/differential-learning-.git
mkdir -p ~/.claude/skills
cp -r differential-learning-/skills/differential-learning ~/.claude/skills/
cp -r differential-learning-/skills/effective-learning ~/.claude/skills/
```

The same folders can go in `.claude/skills` inside a project, instead of `~/.claude/skills`.

Then ask Claude to help you learn something, or mention "differential learning" or "effective learning".

**Cursor**

Copy a skill folder into `.cursor/skills` in a project, or into `~/.cursor/skills` for every project:

```bash
mkdir -p .cursor/skills
cp -r skills/differential-learning .cursor/skills/
cp -r skills/effective-learning .cursor/skills/
```

**Claude.ai / Claude desktop app**

Zip the skill folder (`skills/differential-learning` or `skills/effective-learning`) and upload it under Settings → Capabilities → Skills.

**Other agents**

Any agent that supports the `SKILL.md` format can load these. You can also paste a file's contents into a system prompt.

## License

MIT. See [LICENSE](LICENSE).
