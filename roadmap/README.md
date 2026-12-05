# How I'd learn AI before 2027

The roadmap from the reel, with the detail it didn't have time for: what to read, what to build, and which certificate first. Almost everything here is free.

[Open the web version](https://dylantombs.github.io/guides/roadmap/)

**Rough 12-week plan:** weeks 1–4 maths (code every idea in NumPy), weeks 5–8 one ML course with your first project started in week 5, weeks 9–11 the other projects, week 12 one certificate.

## 1. The maths
- **Linear algebra**: [Introduction to Applied Linear Algebra](https://web.stanford.edu/~boyd/vmls/) (Boyd & Vandenberghe, free PDF): Parts I–II, then ch. 12–14 on least squares
- **Deep learning**: [Understanding Deep Learning](https://udlbook.github.io/udlbook/) (Simon Prince, free PDF): ch. 1–9, then ch. 12 on transformers; do the notebooks
- **Statistics**: [An Introduction to Statistical Learning](https://www.statlearning.com/) (James, Witten, Hastie & Tibshirani, free PDF): ch. 2–6 and 10; there's a Python edition
- Course option: [Mathematics for Machine Learning](https://www.coursera.org/specializations/mathematics-machine-learning) (Imperial, Coursera, free to audit)

## 2. Machine learning principles
Training, attention and fine-tuning. One course is enough: MIT for theory, Google for quick and hands-on, Stanford for LLMs. Then train a tiny network from scratch in NumPy to check it stuck.
- [Introduction to Machine Learning (6.036)](https://openlearninglibrary.mit.edu/courses/course-v1:MITx+6.036+1T2019/about) (MIT)
- [Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) (Google)
- [CME295: Transformers & LLMs](https://cme295.stanford.edu/) (Stanford, lecture 5 on tuning)

## 3. Side projects
- **Visual ML**: hand tracking with [MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/vision/gesture_recognizer): 21 points per hand, map gestures to actions
- **Object detection**: [Ultralytics YOLO](https://docs.ultralytics.com/) on your webcam, then fine-tune it on your own labelled photos
- **AIs learning Mario**: [gym-super-mario-bros](https://github.com/Kautenja/gym-super-mario-bros) with evolution or PPO ([Stable-Baselines3](https://stable-baselines3.readthedocs.io/)); pin the versions in its README

Make each count: GitHub README + a 20-second demo video.

## 4. Certificates
After the projects, not instead of them. Order: Anthropic Academy (free courses), then NVIDIA (1 h, 50–60 questions, $125, valid 2 years), IBM (exam C1000-185) if you're aiming at companies using watsonx.

- [Claude Certified Architect](https://www.claude.com/blog/four-role-based-claude-certifications) (Anthropic; free prep on [Anthropic Academy](https://anthropic.skilljar.com/), exam currently for partner companies)
- [IBM Certified watsonx Generative AI Engineer (Associate)](https://www.credly.com/org/ibm-professional-certification-program/badge/ibm-certified-watsonx-generative-ai-engineer-associ)
- [NVIDIA-Certified Associate: Generative AI LLMs (NCA-GENL)](https://www.nvidia.com/en-us/learn/certification/generative-ai-llm-associate/)

## What I'd skip
- Doing all three ML courses
- Waiting to finish the maths before building
- Paying for a bootcamp before trying the free material
