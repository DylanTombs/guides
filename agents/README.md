# 5 projects to learn agentic engineering

A version of each one you can use, how it works, and how to build your own. [Web version](https://dylantombs.github.io/guides/agents/).

## The links

1. [Software factory](https://github.com/DylanTombs/dylan-skills/tree/main/factory): agents that plan, code and review your issues
2. [Kubernetes for agents](https://github.com/DylanTombs/kubernetes-for-agents): runs a fleet of Claude, ChatGPT, Gemini and Grok
3. [My agent skills](https://github.com/DylanTombs/dylan-skills): all of them, to use or copy from
4. [Bug hunter](https://github.com/DylanTombs/dylan-skills/tree/main/security): finds security bugs, proves them and fixes them
5. [Research harness](https://github.com/DylanTombs/dylan-skills/tree/main/research): a team of agents that runs experiments and writes the paper

Agentic engineering is everything you build around the model: the loop it runs in, what it can see, who checks its work and what happens when it fails. I've built a version of each one. Use mine, then change it or build your own.

## 1. Build a software factory

![Left: a factory, based on the paper](img/factory.jpg)

![Right: the shared memory as it grows](img/memory.jpg)

A coding agent only speeds up the coding. A factory covers the rest as well: choosing what to build, reviewing it, testing it, and remembering what happened.

- **Use mine:** [Software factory](https://github.com/DylanTombs/dylan-skills/tree/main/factory). Put issues on the board, or let it pull them in from GitHub. It plans each one for you to approve, then works on several at once in separate copies. One agent codes, a different one reviews, and it goes back if the tests fail. Only you can merge.
- **The trick I like most:** it runs the new tests on the old code too. If they still pass, they weren't testing the change, so it goes back.
- **The memory:** a folder of short notes that link to each other. Every agent reads the index first, then saves anything the next one should know. Open it in [Obsidian](https://obsidian.md) and you get the graph.
- **Build your own:** start with two agents and your tests: one writes, one reviews, and the tests have the final say. Add the memory once you notice you're explaining the same thing twice.

You'll learn how agents share context. A new agent knows nothing about what the last one did, so whatever isn't written down is lost. [This paper from Microsoft and GitHub](https://arxiv.org/abs/2609.36323) shows what the big version looks like, and it's only six pages.

## 2. Build Kubernetes for agents

![Real Kubernetes, with simulated machines and agents](img/kubernetes.jpg)

One agent is easy to watch. With fifty, something has to start them on time, retry the ones that crash and stop the ones that spend too much. Kubernetes already does a lot of that for normal software.

- **Use mine:** [Kubernetes for agents](https://github.com/DylanTombs/kubernetes-for-agents). Start with the demo, which is free and runs Claude, ChatGPT, Gemini and Grok side by side with made-up work. Then list your own agents in one file: what each one does, what starts it, who it hands its work to and how much it can spend.
- **How it works:** a small program called a [controller](https://kubernetes.io/docs/concepts/architecture/controller/) looks at the cluster every second and does whatever is missing. That's how Kubernetes itself works, so you learn the real thing.
- **Build your own:** get one agent running in a container first, then give it a schedule, a time limit and a budget. Add the queue and hand-overs after that. [My controller](https://github.com/DylanTombs/kubernetes-for-agents/blob/main/fleet/controller.py) is one file, so you can check yours against it.

You'll learn orchestration, which is mostly deciding what happens when things go wrong. After that, look at [Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox), the Kubernetes project for agents that need to stay running.

## 3. Write your own agent skills

![One of my skills running in Claude Code](img/skills.jpg)

A skill is a folder with a text file that tells the agent how you want something done. It only reads a short description until it needs the rest.

- **Use mine:** [my agent skills](https://github.com/DylanTombs/dylan-skills). You can install one section or a single skill, so you don't need the whole repo. The one in the clip is [security-fix](https://github.com/DylanTombs/dylan-skills/tree/main/security/skills/security-fix).
- **Build your own:** pick something you keep explaining to your agent and write it down. [The docs](https://code.claude.com/docs/en/skills) show the format. Spend the most time on the description, as that's how the agent decides when to use it.

You'll learn context engineering, which is choosing what the model sees and when. More isn't better, because everything you add competes for its attention. [Anthropic's guide](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) explains it well. To extend it, run the same task with and without your skill and see if it actually helped.

## 4. Build a bug-hunting system

![Based on Cloudflare's harness. The numbers are theirs, the tools on each step are my example](img/bugs.jpg)

Some agents look for security bugs, and others try to prove them wrong. Cloudflare's found 20,799 possible bugs, and only 12,057 made it through the checks.

- **Use mine:** [Bug hunter](https://github.com/DylanTombs/dylan-skills/tree/main/security). Point it at a small project you own. It maps the ways in, sends an agent to each area, and has a different model try to disprove what they find. For the bugs left, it writes an attack that works, then a fix that stops it.
- **Test it first:** [this practice shop](https://github.com/DylanTombs/dylan-skills/tree/main/security/skills/bug-hunter/bench/app) has ten bugs I planted, and a script that marks how many it found.
- **Build your own:** the rule to copy is that the agent that finds a bug never gets to confirm it. Then add a plain script that checks each file and quoted line is real, which catches anything made up without using a model.

You'll learn how to get agents to check each other, which works for a lot more than security. To extend it, run it twice, as one pass misses things. [Cloudflare's write-up](https://blog.cloudflare.com/build-your-own-vulnerability-harness/) is the best thing to read on this. Only test code you own or have permission to.

## 5. Build autoresearch

![Left: every try in the notebook, from a real run](img/autoresearch-notebook.jpg)

![Right: the paper it wrote](img/autoresearch.jpg)

You give a team of agents a question and a way to score the answer. They try things, measure them, keep what's better and go again while you do something else.

- **Use mine:** [Research harness](https://github.com/DylanTombs/dylan-skills/tree/main/research). Put your data in a folder and ask your question. Once you've agreed the score, several agents test ideas at the same time and you watch on a live page. Then a sceptic tries to break the result, and you get a paper and a notebook.
- **Start with F1:** [this example](https://github.com/DylanTombs/dylan-skills/tree/main/research/skills/research-harness/examples/f1-tyres) has everything set up to ask how much tyre wear slows an F1 car, with free data from [OpenF1](https://openf1.org). My run cost $1.37 and found that each extra lap on the same tyres makes a car about 0.06 seconds slower. [Read the paper it wrote](https://github.com/DylanTombs/dylan-skills/blob/main/research/skills/research-harness/examples/f1-tyres/finished/paper.pdf).
- **Build your own:** you need three things: a file the agent can edit, a score it can't, and a log of what it tried. Lock the score, or sooner or later the agent improves the marking instead of the answer.

You'll learn how to design an agent loop: what it can touch, how it's scored and when it stops. Keep some data back for one final check too, as trying lots of ideas on the same data will find one that only looks good. The idea comes from [Karpathy's autoresearch](https://github.com/karpathy/autoresearch), which does this to train a small language model.

## Where to start

Pick the one closest to something you already want to build, and run mine on it. Once it works for you, change it until it's yours. If you get stuck or make something good with it, send it to me.
