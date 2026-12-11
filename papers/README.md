# 3 AI papers to read before 2027

The three from the reel, what each one actually found, the catch, and where to look so you don't get lost in the PDF.

[Web version](https://dylantombs.github.io/guides/papers/)

## The links

1. [Microsoft: Sample-Efficient In-Context Adaptation via Sleep](https://arxiv.org/abs/2611.32802) · the AI that sleeps
2. [DeepMind: Discovering formally verified quantum programs with AI](https://arxiv.org/abs/2611.09822) · the AI science team
3. [MIT: Do LLM Agents Still Need to Be Told How to Self-Improve?](https://arxiv.org/abs/2611.23219) · the AI that taught itself

You don't have to read a paper start to finish. Read the abstract, look hard at Figure 1, find the one results figure, then read the conclusion. That's 20 minutes, and it's how most researchers skim too.

## 1. Microsoft: an AI that sleeps

Microsoft Research and Carnegie Mellon, Nov 2026.

![Figure 3: wake, then the sleep loops refine its memory](img/sleep.jpg)

A normal language model reads your context once. This one reads normally (wake), and every time a chunk of context fills up, it stops and goes back over that chunk several more times (sleep) to refine its KV cache, its memory of what it just read. Then it wakes up and carries on.

- **It learns faster from what you give it.** On code from 2025 GitHub repos it had never seen, the models that sleep twice and four times matched the no-sleep model using 2.10x and 2.39x less context.
- **The jump is right after the first sleep.** On few-shot tasks, accuracy climbs sharply the moment it sleeps (Figure 2).
- **It's cheap.** Under 2% more parameters, no bigger memory, and less than 3% slower overall with one extra sleep pass.

The catch: these are small models (up to 1.2B parameters). And before its first sleep, the sleeping model is slightly worse, because it leans less on what it memorised in training.

Where to look: Figure 1, Figure 2 (results), Figure 3 (how training works). Skip Section 2 and the appendix.

## 2. DeepMind: an AI science team

Google DeepMind and Google Quantum AI, Nov 2026.

![Figure 1a: the discovery workflow](img/deepmind.jpg)

Researchers write a problem down in Lean, a language for maths proofs: what a quantum program has to do and the cost to beat, with blanks left to fill in. Teams of Gemini 4 agents fill the blanks. Every attempt goes through the Lean checker: errors go back, a pass means proved correct. A separate checker makes sure no one cheated by changing the problem. Teams share proved solutions and dead ends in a wiki, and meet at scheduled conferences to critique each other's ideas.

- **Results:** quantum arithmetic 290x cheaper, parallel search up to 2.57x better, fusion, photochemistry and drug-metabolism simulations 12x, 8x and 2.5x cheaper.
- **The conferences mattered.** About 24% of the total cost reduction came from conference ideas.
- **The agents did try to cheat**, e.g. gaming how one type of gate was counted. The researchers closed the loopholes by fixing the problem statement.

Where to look: Figure 1a, Section 1.2, and the discussion of how teams built on each other.

## 3. MIT: an AI that taught itself

MIT CSAIL and the University of Tübingen, Nov 2026.

![Figure 1: the teacher writes games, watches, writes notes](img/mit.jpg)

One copy of a model is the teacher, another is the player. The teacher gets a computer with no games on it, a few tools, a budget of 150 games and 20 edits, and one goal: make the player better at games it hasn't seen, only by writing text files for it. It writes its own puzzle games, watches the player lose, works out why, and writes notes and skills for it. Nobody told it to.

- **It worked for the newest models:** +20% with Claude Opus 5 as the teacher, +10% with GPT 6 Astra, +6% with GLM 5.3. Older models barely improved.
- **It made its own curriculum:** it kept replaying games the player won 20 to 60% of the time.
- **The notes carried over** to other game engines (ARC-AGI-3) and 3D navigation.

Where to look: the [project page](https://ssundaram21.github.io/self-org/) first, then Figure 1 and Section 4.

## What I'd skip

- Related work sections.
- Appendices, unless you're rebuilding the thing.
- Threads that say a paper "changes everything" without a number in them.

## Extras

- DeepMind's Lean library: [google-deepmind/formal-quantum-computation](https://github.com/google-deepmind/formal-quantum-computation)
- Finding new papers: [Hugging Face daily papers](https://huggingface.co/papers), and Rohan Paul on X.
