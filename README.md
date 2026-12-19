# Learning Skills

Agent skills for learning anything new. **Differential learning** teaches a field, a technology, a language or a codebase as a **diff** against something you already know well. The agent teaches only the delta, makes you do the work, checks it against ground truth, and keeps a growing **learning atlas** so each new subject costs less than the last. **Effective learning** is the practice loop that sits beside it: retrieval, worked examples, spaced review, and short dyslexia-friendly turns.

## Skills

- **differential-learning** — learn something new as a diff against a baseline you already know, and grow a learning atlas so the next subject costs less.
- **effective-learning** — a retrieval-first, spaced, worked-example teaching loop, with one question at a time, voice answers, and no time pressure.
- **dyslexia-friendly** — makes every reply easy to read and easy to hear: answer first, short sentences, common words, lists, one question at a time, and no spelling corrections.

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

## How dyslexia-friendly works

It changes how the agent writes and talks to you, for the whole conversation:

- **Shape**: the main point first, short paragraphs, lists, headings, and a table or example in place of long text.
- **Words**: sentences of about 15 words, common words, active voice, and jargon explained.
- **Memory**: facts are restated, not "see above". One question at a time, with numbered choices.
- **Your writing**: it reads for meaning, works out sound-based spelling, and never corrects or comments on it.
- **Voice**: short spoken-style replies when you listen instead of read.

It is based on the British Dyslexia Association style guide, Dyslexia Scotland guidance, and reading research. Sources are listed in the skill.

## Install

Each skill is one folder with a `SKILL.md` file:

- [`skills/differential-learning/SKILL.md`](skills/differential-learning/SKILL.md)
- [`skills/effective-learning/SKILL.md`](skills/effective-learning/SKILL.md)
- [`skills/dyslexia-friendly/SKILL.md`](skills/dyslexia-friendly/SKILL.md)

**With the skills CLI**

From the project where you want the skill:

```bash
npx skills add siavashdelkhosh81/learning-skills --skill differential-learning
npx skills add siavashdelkhosh81/learning-skills --skill effective-learning
npx skills add siavashdelkhosh81/learning-skills --skill dyslexia-friendly
```

**Claude Code**

```bash
git clone https://github.com/siavashdelkhosh81/learning-skills.git
mkdir -p ~/.claude/skills
cp -r learning-skills/skills/differential-learning ~/.claude/skills/
cp -r learning-skills/skills/effective-learning ~/.claude/skills/
cp -r learning-skills/skills/dyslexia-friendly ~/.claude/skills/
```

The same folders can go in `.claude/skills` inside a project, instead of `~/.claude/skills`.

Then ask Claude to help you learn something, or mention "differential learning" or "effective learning". For dyslexia-friendly replies, say you are dyslexic or ask for dyslexia-friendly writing.

**Cursor**

Copy a skill folder into `.cursor/skills` in a project, or into `~/.cursor/skills` for every project:

```bash
mkdir -p .cursor/skills
cp -r skills/differential-learning .cursor/skills/
cp -r skills/effective-learning .cursor/skills/
cp -r skills/dyslexia-friendly .cursor/skills/
```

**Claude.ai / Claude desktop app**

Zip the skill folder (`skills/differential-learning`, `skills/effective-learning` or `skills/dyslexia-friendly`) and upload it under Settings → Capabilities → Skills.

**Other agents**

Any agent that supports the `SKILL.md` format can load these. You can also paste a file's contents into a system prompt.

## License

MIT. See [LICENSE](LICENSE).
