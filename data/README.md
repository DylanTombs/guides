# 5 data science projects to do now

The five from the reel: how to build each one, what makes it a good project, and the order to learn in. All free. [Web version](https://dylantombs.github.io/guides/data/). Code for each one: [data-science-projects](https://github.com/DylanTombs/data-science-projects).

![The Bluesky network in 3D: language communities lifted above the English ones](img/bluesky.jpg)

## The links

1. [FastF1](https://docs.fastf1.dev/): Python library for F1 timing and telemetry
2. [Bluesky Jetstream](https://docs.bsky.app/docs/advanced-guides/firehose): every like, post and follow, live, no account
3. [roboflow/sports](https://github.com/roboflow/sports) + [Metrica sample tracking data](https://github.com/metrica-sports/sample-data)
4. [CS50's Introduction to Programming with R](https://cs50.harvard.edu/r/) + [HarvardX Data Science](https://www.harvardonline.harvard.edu/course/data-science-professional-certificate) (free to audit)
5. [AlphaFold Server](https://alphafoldserver.com/) + [AlphaFold Database](https://alphafold.ebi.ac.uk/)

## 1. Pull live F1 data with FastF1 and break down any race

![VER and HAM tracked with live speed tags on the last lap of Abu Dhabi 2021](img/f1.jpg)

Use [FastF1](https://docs.fastf1.dev/): F1's official timing and telemetry for every session since 2018, live or after the race (recent seasons may ask you to log in with an F1 account).

- Plot two drivers' speed traces over the same lap. The gaps show who brakes later and carries more speed.
- Then tyre wear per stint, the gap between two cars over a race, pit stop timing.

```python
lap = session.laps.pick_drivers('VER').pick_fastest()
tel = lap.get_car_data().add_distance()  # speed, throttle, brake, gear vs distance
```

Good project = one question answered. "Where did Verstappen win the last lap?" beats a dashboard.

[Code →](https://github.com/DylanTombs/data-science-projects/tree/main/f1)

## 2. Use live Bluesky data to analyse social media trends and communities

Stream every like, reply and repost live from [Jetstream](https://docs.bsky.app/docs/advanced-guides/firehose), no account needed.

- Build a graph of who interacts with who and find its communities (Leiden).
- Work out what each community is. Mine were languages: German, Japanese, Spanish, French, Korean, Portuguese, Finnish. The algorithm never saw language.
- Run it for a day for trends: which communities grow, what spreads between them.

Good project = a finding, not a pretty graph. Keep individual accounts out of what you publish.

[Code →](https://github.com/DylanTombs/data-science-projects/tree/main/bluesky)

## 3. Use YOLO to track every player and analyse the tracking data

![Tracked players with the back line, gaps in metres and a live stats bar](img/football.jpg)

- Learn on [Metrica's tracking data](https://github.com/metrica-sports/sample-data) with [Laurie Shaw's tutorials](https://github.com/Friends-of-Tracking-Data-FoTD/LaurieOnTracking) first.
- Then track players from video with YOLO ([roboflow/sports](https://github.com/roboflow/sports)) and turn pixels into metres with a homography.
- Measure line height, back-line width, gaps between defenders, speeds.

Good project = numbers you've checked against something of known size (a goal is 7.32 m wide). Mine were 5 m off until I recalibrated.

[Code →](https://github.com/DylanTombs/data-science-projects/tree/main/football)

## 4. Learn to model real-world data with Harvard's free courses, then apply it to anything

![CS50 R: plotting price against sugar for 85 sweets](img/harvard.jpg)

- The clip is [CS50's Introduction to Programming with R](https://cs50.harvard.edu/r/), free.
- For modelling: [HarvardX Data Science](https://www.harvardonline.harvard.edu/course/data-science-professional-certificate), free to audit. Inference and Modeling, Linear Regression, then Machine Learning.
- Then apply it to your own data: your F1 laps, your Spotify history, house prices where you live.

Good project = your own dataset and a model you can explain.

## 5. Use AlphaFold to model protein shapes and analyse biology data on a micro and large scale

![AlphaFold Server: a predicted structure coloured by confidence, with its error plot](img/alphafold.jpg)

**Micro: one protein.** [AlphaFold Server](https://alphafoldserver.com/) runs AlphaFold 3 free for non-commercial use (Google account, daily job limit). Paste a protein sequence from [UniProt](https://www.uniprot.org/) and get its 3D structure in minutes.

- Read the colours: confidence per residue (pLDDT). Blue (90+) is reliable, orange (under 50) usually means a floppy, disordered region.
- Read the PAE plot: how sure it is about where parts sit relative to each other.
- Compare it with the real structure from the [PDB](https://www.rcsb.org/) if one exists, or add a second protein or DNA to model a complex.

**Large scale: a whole organism.** The [AlphaFold Database](https://alphafold.ebi.ac.uk/) has over 200 million predicted structures, with downloads per organism (human: 23,586). Confidence sits in the B-factor column of each file, so Biopython can read a whole proteome: compare how much of each organism is disordered, or find proteins nobody has a structure for yet.

Good project = a biology question. Server results are for non-commercial use, and not for docking or drug screening.

[Code →](https://github.com/DylanTombs/data-science-projects/tree/main/alphafold)

## The order I'd do it in

1. **Harvard** alongside everything.
2. **F1**: clean data, quick wins.
3. **Bluesky**: live data and graphs.
4. **AlphaFold**: a new field, at scale.
5. **Football** last: computer vision plus geometry.

## What I'd skip

- Calling a cluster a topic before checking it.
- Pixel distances you haven't checked.
- Paying for a certificate before finishing the free version.
