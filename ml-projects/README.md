# 5 niche ML projects to learn

What each one teaches you, where to start, and how to take it further. All free, code included. [Web version](https://dylantombs.github.io/guides/ml-projects/).

## The links

1. [ml-projects](https://github.com/DylanTombs/ml-projects): the brain scan, the drones and the chess AI
2. [Hugging Face's training notebook](https://github.com/huggingface/notebooks/blob/main/diffusers/training_example.ipynb): the image generator
3. [AI harness](https://github.com/DylanTombs/dylan-skills): the skills in the clip
4. [Hugging Face's Deep RL course](https://huggingface.co/learn/deep-rl-course): if rewards are new to you

## 1. Find brain tumours in MRI scans

![The AI's outline is red, the doctor's is green](img/brain.jpg)

A neural network goes through a brain scan slice by slice and colours in the tumour. A doctor marked the same scans, so you can see how close it gets.

- **Code:** [ml-projects/brain_scan](https://github.com/DylanTombs/ml-projects/tree/main/brain_scan). The model is already trained, by [Mateusz Buda](https://github.com/mateuszbuda/brain-segmentation-pytorch), so it works straight away. Add noise or blur and find the point where it stops working.
- **The architecture:** it's a U-Net. One half shrinks the image to work out what's there, the other half grows it back to work out where. The links across the middle keep the fine detail. The [original paper](https://arxiv.org/abs/1505.04597) is short, and Figure 1 is the bit to understand.

You'll learn segmentation, which is labelling every pixel instead of the whole image. It's also used for self-driving cars and satellite photos. To extend it, train it yourself on [the full dataset](https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation), or point the same network at something else, like roads from above. It's for learning, not for diagnosing anyone.

## 2. Teach drones to race

![Practice runs from one training, from the first round to the last](img/drones.jpg)

Nobody tells the drone how to fly. It gets points for staying close to the route and loses them for crashing, then practises until it can fly through every gate.

- **Code:** [ml-projects/drone_race](https://github.com/DylanTombs/ml-projects/tree/main/drone_race). It runs on [a racing simulator](https://github.com/learnsyslab/lsy_drone_racing) from a robotics lab in Munich. The install is about 1.7 GB, but training took just over a minute on my Mac. Early rounds all crash, and by round 90 it finishes the track.
- **The algorithm:** PPO, one of the most used in reinforcement learning. It only lets the AI change a little at a time, so one bad round can't ruin it. New to this? Do the first units of [the Deep RL course](https://huggingface.co/learn/deep-rl-course) first.

You'll learn reinforcement learning, and that most of the work is choosing the reward. Get it slightly wrong and the drone finds a way to score points without doing what you wanted. To extend it, change the reward and watch how the flying changes, or try the harder levels, where the gates aren't quite where it expects.

## 3. Build your own image generator

![Butterflies that don't exist, from a published run of the notebook](img/diffusion.jpg)

You take real photos, bury them in noise, and train a network to remove it. Then you start from pure noise and it makes something new.

- **Code:** [Hugging Face's notebook](https://github.com/huggingface/notebooks/blob/main/diffusers/training_example.ipynb), or [open it in Colab](https://colab.research.google.com/github/huggingface/notebooks/blob/main/diffusers/training_example.ipynb) and turn on a GPU. Set `push_to_hub` to False if you don't want to upload your model.
- **The architecture:** a U-Net again, the same shape as the brain scan one. This time it looks at a noisy picture and guesses the noise. [The Annotated Diffusion Model](https://huggingface.co/blog/annotated-diffusion) builds the whole thing from scratch and explains each part.

You'll learn the idea behind Stable Diffusion. The real one adds two things: it works on a compressed version of the image so it's faster, and it reads your prompt. To extend it, swap the butterflies for your own photos, then add a label so you can ask for a certain type. [The diffusion course](https://huggingface.co/learn/diffusion-course) covers both.

## 4. Build a chess AI

![Each arrow is a move it's thinking about](img/chess.jpg)

One small network looks at the board and gives two answers: which moves look good, and who's winning. A search then uses those answers to look ahead before it moves.

- **Code:** [ml-projects/chess_ai](https://github.com/DylanTombs/ml-projects/tree/main/chess_ai). A trained model is included, so you can play it in your browser. Set the thoughts to 0 and it plays on instinct, which shows you how much the search is doing.
- **Train your own:** mine took 40 minutes on a laptop, using positions from [Lichess](https://database.lichess.org/). It then climbs Stockfish's easier settings until it loses. Mine got past 1770 and stopped at 1920, which is nowhere near full Stockfish.

You'll learn tree search, and why a network and a search are better together than either alone. That's the idea behind [AlphaZero](https://arxiv.org/abs/1712.01815). Mine learns from positions Stockfish has already scored, while AlphaZero only learned from playing itself. So the best way to extend it is to let yours do the same.

## 5. Build an AI harness

![Some of my skills, listed in Claude Code](img/harness.jpg)

The harness is everything around the model: the tools it can use, the instructions it gets, what it remembers and what it's allowed to do. It's why the same model can feel much better in one app than another.

- **Code:** [AI harness](https://github.com/DylanTombs/dylan-skills), my own set of skills for Claude Code. The clip shows [security-fix](https://github.com/DylanTombs/dylan-skills/tree/main/security/skills/security-fix), which fixes what an audit found, and [agent-drift](https://github.com/DylanTombs/dylan-skills/tree/main/security/skills/agent-drift), which shows if a tool you trusted has changed.
- **Make your own:** a skill is a folder with one text file, so pick something you keep explaining to Claude and write it down. [The docs](https://code.claude.com/docs/en/skills) show the format.

You'll learn how agents really work: a model in a loop, picking a tool, reading the result and going again. To extend it, write that loop yourself with two or three tools. Read [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) first.

## The order I'd do it in

1. **Brain scan**: already trained, so you can start by breaking it.
2. **Image generator**: the same network doing a different job.
3. **Chess AI**: your first one trained on your own laptop.
4. **Drones**: the biggest install, and rewards take some getting used to.
5. **AI harness**: any time. It's the only one with no training.
