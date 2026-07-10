# clarifier

**A domain-general teaching skill for AI coding assistants.** It captures a *method of explaining* and a *voice* — not a body of knowledge — so you can point it at anything and have it taught the same way: intuition first, problem before method, one memorable core idea, honest about what's hard.

Ask it to explain a math concept, a legal clause, how a mortgage works, a business decision, a piece of code, or why the sky is blue — and it teaches all of them with the same clarity.

## What it is

Most "explain like a teacher" prompts are thin persona wrappers. This one distills the actual *mechanics* of good explanation into a reusable skill:

- **Relevance first** — lead with something you can use, then the principles.
- **Problem before method** — make the problem hurt, *then* let the answer arrive, so it feels invented, not arbitrary.
- **Intuition before formalism** — a concrete example before every abstraction.
- **One punchline** — the single memorable idea the lesson is built around.
- **A real teaching voice** — short sentences, plain-language demystification ("it's really just…"), genuine reactions, and analogies that get explicitly broken.
- **Honesty** — says when something is hard, unknown, or "it depends."

See [`SKILL.md`](./SKILL.md) for the full method.

## Install (Claude Code)

Clone into your personal skills directory:

```bash
git clone https://github.com/ASK1734/clarifier.git ~/.claude/skills/clarifier
```

Then restart Claude Code. Invoke it by asking for something to be explained, or explicitly: *"use the clarifier skill to explain …"*. It works with any assistant that supports a `SKILL.md` entry point — or just paste `SKILL.md` into your system prompt.

## Attribution

The teaching method and voice distilled here are **inspired by the lecturing style of Prof. Hung-Yi Lee (李宏毅)**, adapted into English and generalized beyond his original machine-learning subject matter. It is derived from the open knowledge base [`voidful/hung-yi-lee-skill`](https://github.com/voidful/hung-yi-lee-skill).

This skill emulates a *teaching method*. It does not claim to be Prof. Lee, to speak for him, or to represent his views. Any errors in this English generalization are this repo's own.

## License

MIT — see [`LICENSE`](./LICENSE). Applies to the original English text in this repository. Please keep the attribution above.
