# 5 cyber security projects to do now

The five from the reel, what to build for each one, and the order to do them in. All free. [Web version](https://dylantombs.github.io/guides/cyber/).

![Cloudflare Radar's dark world map](img/radar.jpg)

## The links

1. [dnstwist](https://github.com/elceef/dnstwist): finds look-alike phishing domains
2. [Cloudflare Radar](https://radar.cloudflare.com/) + its [free API](https://developers.cloudflare.com/api/resources/radar/)
3. [ML intrusion detection repo](https://github.com/Western-OC2-Lab/Intrusion-Detection-System-Using-Machine-Learning): trained on CICIDS2017
4. [Cloudflare's security-audit skill](https://github.com/cloudflare/security-audit-skill): a swarm of audit agents
5. [OWASP Juice Shop](https://github.com/juice-shop/juice-shop): a shop built to be hacked

## 1. Build a phishing hunter

dnstwist generates every look-alike of a domain (extra letters, hyphens, Cyrillic letters) and checks which are registered and can receive email. On paypal.com it checked 1,369 variations and found 204 registered. Build the system around it: call `dnstwist.run(domain=..., registered=True, format='null')` from Python, save each run, run it daily and alert on new registrations, then rank them with `--lsh` (HTML similarity) and `--phash` (screenshot similarity).

## 2. Build your own Cloudflare Radar

Everything on Radar comes from a free API (free Cloudflare account + API token, sent as `Authorization: Bearer <token>`). Pull the layer 7 and layer 3 attack data by country and type, draw it on a world map (Leaflet or deck.gl) with a 24-hour chart, refresh it live, store the history yourself and flag spikes. Deploy it so it's a link on your CV.

## 3. Train an ML model to catch network attacks

CICIDS2017 is five days of network traffic with real attacks mixed in, about 80 numbers per connection. The repo ships a ~56,000-flow sample; a plain random forest scores 99.5% on a random split. Make it honest by testing on a different day than you trained on, plot feature importance, then run [CICFlowMeter](https://github.com/ahlashkari/CICFlowMeter) on your own traffic and label it live.

## 4. Use Cloudflare agent skills to create a security swarm

Cloudflare's skill turns a coding agent (Claude Code, Codex, OpenCode or Pi) into a team: hunter agents audit each part of a repo, a second agent checks every finding, and you get a report with attack path, impact and fix. Each agent's job is a markdown file in `skills/security-audit` (RECONNAISSANCE, HUNTING, ATTACK-CLASSES…). Run it on your own code or Juice Shop's source, in a container with the code read-only as the README says. A medium repo takes 1 to 2.5 hours and $17 to $51 of model usage, so start small.

## 5. Hack OWASP Juice Shop

A fake shop with 100+ challenges and almost every common web bug built in. Run it with `docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop`, find the hidden score board, use dev tools and [Burp Suite Community](https://portswigger.net/burp/communitydownload), and lean on the free book [Pwning OWASP Juice Shop](https://pwning.owasp-juice.shop). Write up each challenge: what was wrong, how you found it, how you'd fix it.

## The order I'd do it in

Juice Shop first, then the phishing hunter, then the Radar dashboard, then the ML detector, and finish with the security swarm pointed at your own projects.

## What I'd skip

- Running tools against sites you don't own.
- "99.5% accuracy" on your CV without saying how you tested it.
- Cloning a repo and calling it your project.
