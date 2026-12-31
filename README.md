<p align="center"><picture><source media="(max-width: 640px)" srcset="assets/banner-phone.svg"><img src="assets/banner.svg" width="100%" alt="DriftBook. Notices when a market changes, and stays out when unsure."></picture></p>

<p align="center">
  <img src="https://img.shields.io/badge/tested_on-20_simulated_markets-0f766e?style=for-the-badge&labelColor=0a0f1e" alt="tested on: 20 simulated markets">
  <img src="https://img.shields.io/badge/real_data-Kraken_BTC%2FUSD-1d5fc4?style=for-the-badge&labelColor=0a0f1e" alt="real data: Kraken BTC/USD">
  <img src="https://img.shields.io/badge/tests-17_pass-15803d?style=for-the-badge&labelColor=0a0f1e" alt="tests: 17 pass">
  <img src="https://img.shields.io/badge/status-research-a15c00?style=for-the-badge&labelColor=0a0f1e" alt="status: research">
</p>

Models that forecast a market often fail without a sign when the market changes. **DriftBook forecasts the next short move of a price, notices when the market has changed, learns again, and gives no answer when it isn't sure.**

<p align="center">
  <a href="#try-it"><img src="assets/button-run.svg" height="48" alt="Try it"></a>
  <a href="#results"><img src="assets/button-results.svg" height="48" alt="See the results"></a>
</p>

<p align="center"><img src="assets/dashboard.webp" width="820" alt="The DriftBook dashboard: the state of the market, how sure the model is, and the accuracy of five models over time"></p>

## How it works

1. **Reads the order book:** who wants to buy and sell, at which price, and how much.
2. **Forecasts:** down, flat or up.
3. **Watches for change** in two ways: do the numbers look different (KS test), and do the mistakes grow (ADWIN)?
4. **Learns again** from fresh data when something changed.
5. **Says "I don't know"** when more than one answer is likely.

## Results

### Simulated markets that change twice

The average of 20 runs, each with other random numbers. Three answers are possible, so guessing gives about 33%.

| Model | Correct | Correct when it answers | Gives no answer |
|---|:---:|:---:|:---:|
| Never learns again | 41.1% | 41.1% | 0% |
| Learns again on a timetable | 44.4% | 44.4% | 0% |
| **DriftBook with KS** | **48.2%** | **53.5%** | 42.7% |
| **DriftBook with ADWIN** | **48.8%** | **53.6%** | 41.9% |
| Router (an experiment) | 39.8% | 51.0% | 56.9% |

KS needs about 395 steps to notice the first change and gives 0.55 false alarms per run. ADWIN is faster, about 195 steps, but gives 2.90 false alarms.

### Real prices

2.8 hours of Bitcoin prices from Kraken without a gap, recorded in October 2026.

| Model | Correct | Correct when it answers | Gives no answer |
|---|:---:|:---:|:---:|
| Always says "flat" | 57.9% | 57.9% | 0% |
| Never learns again | 57.2% | 57.2% | 0% |
| **DriftBook with KS** | 57.2% | **60.0%** | 20.6% |
| DriftBook with ADWIN | 55.0% | 57.7% | 25.3% |
| Router (an experiment) | 55.4% | 59.0% | 23.8% |

**What this shows:** staying out when unsure helps, in both tests. But the price mostly stood still in these hours, so always saying "flat" is about as good as the models, and only DriftBook with KS and the router beat it when they answer. The market also didn't change enough to test learning again. Both need days of data. All numbers: [docs/abstract_facts.md](docs/abstract_facts.md).

## Try it

```bash
git clone https://github.com/coder-mrjk/driftbook.git
cd driftbook
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt pytest
```

| Command | What it does |
|---|---|
| `python pipeline.py` | Tests all five models on a simulated market |
| `python pipeline.py --data longest_segment.parquet` | Tests them on the recorded Bitcoin prices |
| `open dashboard.html` | Shows the last run, step by step (on a Mac) |
| `python recorder.py` | Records live prices from Kraken |
| `pytest tests/ -v` | Runs the 17 tests |

Everything else: [the full guide](docs/GUIDE.md).

## Next

- Beat "always flat" on several days of prices, with real changes in them
- Count trading costs
- Make the router better or remove it

## About

Built by [Jai Karthick T.S](https://github.com/coder-mrjk) for the Perceptron Hackathon of IIT Bombay and the Optiver AI Innovation Lab: Theme 3, Problem 4, forecasting an order book when the market changes.

This is research, not advice on what to buy or sell.

© 2026 Jai Karthick T.S. The code is open under the [MIT licence](LICENSE): use it, change it, share it, and keep the copyright line.
