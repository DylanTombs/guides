# 5 projects to get cracked at quant

The five from the reel: how to build each one, what makes it a good project, and the order to do them in. All free. [Web version](https://dylantombs.github.io/guides/quant/).

## The links

1. [How Climate TRACE reads a steel plant from space](https://climatetrace.org/news/views-from-above-gary-works-us-steel-gary-in-usa) + [free Landsat heat data](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2)
2. [Oil-Tank-Volume-Estimation](https://github.com/kheyer/Oil-Tank-Volume-Estimation) + [the video](https://www.youtube.com/watch?v=K3JUFrhIyA4)
3. [quant-simulations](https://github.com/DylanTombs/quant-simulations): my Monte Carlo code
4. [PyPortfolioOpt](https://github.com/PyPortfolio/PyPortfolioOpt): group stocks and size a portfolio
5. [Deribit's API](https://docs.deribit.com/): old Bitcoin option trades, no account

## 1. Track factory heat by satellite to help predict company earnings

![Gary Works, the largest US Steel plant, in Landsat's heat band](img/heat.jpg)

A steel plant that slows down gets cooler, and satellites pass over long before the company reports. The clip is Gary Works in Indiana, US Steel's largest plant.

- **See it done:** [Climate TRACE](https://climatetrace.org/news/views-from-above-gary-works-us-steel-gary-in-usa) shows this exact plant going quiet when three of its four blast furnaces ramped down by May 2020.
- **Get the data:** Landsat 8 and 9 surface temperature, free on [Planetary Computer](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2). This [notebook](https://docs.digitalearthafrica.org/en/latest/sandbox/notebooks/Datasets/Landsat_Surface_Temperature.html) shows how to load it and mask the clouds.
- **Remove the seasons:** this is the whole project. Raw heat mostly follows the weather, so measure the plant against the land around it. [This paper](https://www.mdpi.com/2071-1050/10/6/1935) does it for five steel plants.
- For the furnaces themselves, use Sentinel-2's bands 11 and 12, which pick out very hot spots.

```python
celsius = band * 0.00341802 + 149.0 - 273.15   # Landsat surface temperature band
signal = celsius[plant].mean() - celsius[nearby_land].mean()
```

Good project = test it on a shutdown you already know about, like spring 2020, before you predict anything.

## 2. Measure the shadows in oil tanks to help predict oil prices

![A real tank from above, with simulated shadows](img/oil.jpg)

Many big oil tanks have a roof that floats on the oil. As the tank empties the roof sinks, and the shadow inside gets bigger.

- Start with [this repo](https://github.com/kheyer/Oil-Tank-Volume-Estimation) for the method and its [labelled images](https://www.kaggle.com/datasets/towardsentropy/oil-storage-tanks). It's from 2019, so expect to update some code. [This one](https://github.com/PantosThn/Satellite-Oil-Storage-Monitoring) does the same for a refinery in Greece.
- Find the tanks (YOLO), cut out the two shadows, compare them.
- Add up a whole site over time, then compare it with the [official US stock figures](https://www.eia.gov/petroleum/supply/weekly/), out every week.

```python
fullness = 1 - inside_shadow_area / outside_shadow_area
```

Good project = one site tracked over time and checked against the official numbers. More oil in storage often goes with lower prices, but it's one clue of many.

## 3. Simulate 100,000 futures of a stock with Monte Carlo

![100,000 simulated price paths and where they end up](img/monte-carlo.jpg)

Simulate a price thousands of times and look at the spread of results. The best first project here, because you can check your answer.

- Price a call option, then compare it with the Black-Scholes formula. They should nearly match.
- Then price something with no simple formula, like an option on the average price.
- My code: [quant-simulations](https://github.com/DylanTombs/quant-simulations). Prefer a video? [Monte Carlo of a stock portfolio](https://www.youtube.com/watch?v=6-dhdMDiYWQ).

```python
import numpy as np
S, K, T, r, sigma = 100, 100, 1, 0.04, 0.2
Z = np.random.default_rng(0).standard_normal(100_000)
end = S * np.exp((r - sigma**2 / 2) * T + sigma * np.sqrt(T) * Z)
print(np.exp(-r * T) * np.maximum(end - K, 0).mean())  # 9.91, Black-Scholes gives 9.93
```

Good project = show the error shrinking. Four times the paths should halve it.

## 4. Group stocks that move together to spread your risk

![How 41 stocks move together, sorted into groups](img/stock-grid.jpg)

Ten stocks that all move together are really one bet. Hierarchical risk parity groups them first, then splits the risk between the groups.

- [PyPortfolioOpt](https://github.com/PyPortfolio/PyPortfolioOpt) has it built in. Get that working, then write it yourself: it's three steps (cluster, reorder, split).
- Draw the correlation grid before and after sorting. The blocks you see are the groups.
- The original paper: [Building Diversified Portfolios that Outperform Out of Sample](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2708678), by Marcos López de Prado.

```python
# pip install PyPortfolioOpt yfinance "scipy<1.17"   (it breaks on the newest SciPy)
import yfinance as yf
from pypfopt import HRPOpt
prices = yf.download(["JPM", "BAC", "NVDA", "AMD", "XOM", "CVX", "KO", "PEP"], period="3y")["Close"]
hrp = HRPOpt(prices.pct_change().dropna())
hrp.optimize()
print(hrp.clean_weights())
```

Good project = compare it with putting the same amount in every stock, on dates the model never saw. Equal weights are harder to beat than you'd think.

## 5. Replay a Bitcoin options crash to analyse how volatility spreads

Implied volatility is how big a move option prices are expecting. Plot it for every strike and expiry and you get a surface. Replay it through a crash and you see where panic hits first.

- The reel uses 10 October 2025, when Bitcoin fell from about $121,000 to $105,000 in a day.
- That evening, the volatility on short-dated options that pay out in a crash went from about 55% to 95%. Options months from expiry moved far less.
- Deribit's old trades are free, and each one comes with its volatility and the Bitcoin price.
- Fit a smooth surface every few minutes, then animate it. New to surfaces? [This video](https://www.youtube.com/watch?v=5JEeAsQqlro) builds a live one (for US stocks, with an Interactive Brokers account).

```python
import pandas as pd, requests
url = "https://history.deribit.com/api/v2/public/get_last_trades_by_currency_and_time"
start = int(pd.Timestamp("2025-10-10 21:00", tz="UTC").timestamp() * 1000)
r = requests.get(url, params={"currency": "BTC", "kind": "option", "count": 1000, "sorting": "asc",
                              "start_timestamp": start, "end_timestamp": start + 600_000}).json()
trades = pd.DataFrame(r["result"]["trades"])  # instrument_name, iv, index_price, timestamp
```

Good project = compare two crashes. Which options reacted first, and how long did they take to calm down?

## The order I'd do it in

1. **Monte Carlo**: the simplest, and you can check the answer.
2. **Stock groups**: real prices and your first proper test.
3. **Bitcoin crash**: options and messy trade data.
4. **Oil tanks**: computer vision.
5. **Factory heat** last: easy to plot, hard to prove.

## What I'd skip

- Predicting tomorrow's price with a neural network. Everyone has one, and most don't hold up on new data.
- Any backtest without trading costs.
- Paid data. Everything here is free.

For learning, not investment advice.
