# 3 projects to become an AI engineer

Build your own AI model, turn it into a live AI system, then make it improve itself. Do them in order: each one builds on the last. Everything is free to download; the bigger training runs need a rented GPU.

[Open the web version](https://dylantombs.github.io/guides/projects/)

1. **[nanoGPT](https://github.com/karpathy/nanoGPT)** (Andrej Karpathy): build your own AI model
   A small GPT you can read end to end. Train it and you'll learn the architecture behind Claude and ChatGPT, then fine-tune it on your own data. Once you've outgrown it, move up to [nanochat](https://github.com/karpathy/nanochat).
   Free data: the Shakespeare set in the repo, OpenWebText (fetch script in the repo), [FineWeb-Edu](https://huggingface.co/datasets/HuggingFaceFW/fineweb-edu).
2. **[World Monitor](https://github.com/koala73/worldmonitor)** (open source, [live demo](https://www.worldmonitor.app)): build it into a real-life AI system
   A live world map with ships, flights, news and an AI panel writing analysis. Build your own version with free feeds:
   - [AISStream](https://aisstream.io): live ships, free API key.
   - [OpenSky Network](https://opensky-network.org/data/api): live flights.
   - [GDELT](https://www.gdeltproject.org): world news events, every 15 minutes.
   - [Open-Meteo](https://open-meteo.com): weather, no key.
3. **[autoresearch](https://github.com/karpathy/autoresearch)** (Andrej Karpathy): make it improve itself (RSI)
   An AI agent edits the model's code, trains for 5 minutes, keeps the change only if the score improved, and repeats. Needs an NVIDIA GPU (rent one by the hour).

## Extras

- [Build a Large Language Model (From Scratch)](https://github.com/rasbt/LLMs-from-scratch), Sebastian Raschka: the step-by-step version of project 1.
- [build-nanogpt](https://github.com/karpathy/build-nanogpt), Andrej Karpathy: video + code, nanoGPT from an empty file.
- [Darwin Gödel Machine](https://github.com/jennyzzt/dgm), Sakana AI: an agent that rewrites its own code and tests each change on benchmarks.
