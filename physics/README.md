# 5 physics projects to code from scratch

What each one is, what you'll learn, and how to take it further. All free, code included. [Web version](https://dylantombs.github.io/guides/physics/).

## The links

1. [desk-rocket](https://github.com/DylanTombs/desk-rocket): works on your own video
2. [physics-projects](https://github.com/DylanTombs/physics-projects): the code for the other four
3. [Galactic Bridges and Tails](https://articles.adsabs.harvard.edu/pdf/1972ApJ...178..623T): the 1972 galaxy paper
4. [CERN's Higgs events](https://opendata.cern.ch/record/5200): real data, no account
5. [LIGO's learning path](https://gwosc.org/path/): real black hole recordings

## 1. Land a rocket on your desk

![A simulated rocket landing on a real shelf, filmed with a phone](img/rocket.jpg)

A rocket with one engine that has to brake, tilt and land upright. You write the controller that flies it.

- **Code:** [desk-rocket](https://github.com/DylanTombs/desk-rocket). It lands 60 at once, and sliders change the wind, gravity and engine. With the wind at 2, only about a third land.
- **Put it on your desk:** give it a video from your phone and it lands the rocket there. [COLMAP](https://colmap.github.io/) works out where your phone was.
- **New to control?** Steve Brunton's [Control Bootcamp](https://www.youtube.com/playlist?list=PLMrJAkhIeNNR20Mz-VpzgfQs5zrYi085m) is free on YouTube.

You'll learn control theory, which is how real rockets and drones stay upright, and the basics of computer vision. To extend it, make it land on something that's moving, or train a reinforcement learning agent to fly it and race it against the controller.

## 2. Crash two galaxies into each other

![180,000 simulated stars after a close pass](img/galaxies.jpg)

Two galaxies fly past each other and gravity pulls their stars into long tails.

- **Code:** [physics-projects/galaxies](https://github.com/DylanTombs/physics-projects/tree/main/galaxies). Change the mass, speed and tilt. Spin one backwards and it loses about half as many stars.
- **The shortcut:** stars feel the two centres but not each other, so it runs on a laptop. It comes from [a 1972 paper](https://articles.adsabs.harvard.edu/pdf/1972ApJ...178..623T) by two brothers, Alar and Juri Toomre.

You'll learn how to simulate gravity and keep it fast with thousands of stars. To extend it, recreate a photo of a real pair, like the Mice, or let every star pull on every other one so the galaxies actually merge.

## 3. Find the Higgs boson in real CERN data

![A real collision from 20 July 2012, inside the CMS detector](img/cern.jpg)

A Higgs falls apart instantly, sometimes into four particles. Simulate that, then lay it over the real events CERN gives away.

- **Code:** [physics-projects/cern](https://github.com/DylanTombs/physics-projects/tree/main/cern). Change the Higgs mass and the detector's blur. Your bump only lines up with the real events near 125.
- **The data:** [CERN's record 5200](https://opendata.cern.ch/record/5200), no account needed.
- **See one in 3D:** open a collision in CMS's own [viewer](https://ispy-webgl.web.cern.ch/). Its [code](https://github.com/cms-outreach/ispy-webgl) is where the detector in the clip comes from.

You'll learn how physicists find a particle they can't see, and how to compare a simulation with real data. To extend it, simulate the background too, or train a classifier to pick out the Higgs events.

## 4. Release 40 pendulums and watch the chaos

![40 double pendulums, released almost identically](img/pendulums.jpg)

Hang one pendulum off another and it becomes chaotic. Forty that start almost the same swing together, then completely split. Start with this one.

- **Code:** [physics-projects/pendulums](https://github.com/DylanTombs/physics-projects/tree/main/pendulums). Change the angles, lengths, weights and gravity. Start them low and there's no chaos, they stay together.
- **Write your own:** [Matplotlib has a short example](https://matplotlib.org/stable/gallery/animation/double_pendulum.html) with the equations to start from.

You'll learn how to turn equations of motion into code, and why tiny differences make some things impossible to predict. To extend it, add a third arm, or write a controller that balances it upright.

## 5. Collide two black holes

![The real recording is underneath. The discs and stars are made up for looks](img/ligo.jpg)

Two black holes spiral in and merge, and the wave they make reaches Earth. LIGO recorded a real one in 2015, so you can lay yours on top.

- **Code:** [physics-projects/black_holes](https://github.com/DylanTombs/physics-projects/tree/main/black_holes). Change the masses until your wave matches the recording. LIGO's answer was about 36 and 31 times the Sun.
- **New to this?** Start with LIGO's own [learning path](https://gwosc.org/path/), then [the discovery paper](https://arxiv.org/abs/1602.03837).

You'll learn signal processing, which is pulling a tiny signal out of a lot of noise, and what gravitational waves tell us. To extend it, try LIGO's other events, or write a search that finds the best masses for you.

## The order I'd do it in

1. **Pendulums**: one set of equations.
2. **Galaxies**: the same idea with more stars.
3. **CERN**: your first real data.
4. **Black holes**: real data with a lot of noise.
5. **Rocket**: do the landing first, then the video.
