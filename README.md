# Differential Learning — an AI skill

An agent skill for learning anything new (a field, a technology, a language, a codebase) as a **diff** against something you already know well. The agent teaches only the delta, makes you do the work, checks it against ground truth, and keeps a growing **learning atlas** so each new subject costs less than the last.

## How it works

Six steps, one at a time, each with a clear completion criterion:

1. **Anchor**: "Learn X, to do Y, as a diff from Z."
2. **Diff**: a delta table marking each part as *same*, *known pattern*, *leaky* or *different/new*, backed by primary sources.
3. **Tracer bullet**: the smallest end-to-end piece of real work, checked against ground truth.
4. **Probe**: predict, then test, every real difference; wrong predictions become the lessons.
5. **Defend**: explain it without notes to a sceptical expert.
6. **Teach**: explain it to a curious beginner, write a one-page delta sheet, and update the atlas.

## Install

The skill is a single file: [`skills/differential-learning/SKILL.md`](skills/differential-learning/SKILL.md).

**Claude Code**

```bash
git clone https://github.com/siavashdelkhosh81/differential-learning-.git
mkdir -p ~/.claude/skills
cp -r differential-learning-/skills/differential-learning ~/.claude/skills/
```

Then ask Claude to help you learn something, or mention "differential learning".

**Claude.ai / Claude desktop app**

Zip the `skills/differential-learning` folder and upload it under Settings → Capabilities → Skills.

**Other agents**

Any agent that supports the `SKILL.md` format can load it. You can also paste the file's contents into a system prompt.

## License

MIT. See [LICENSE](LICENSE).
