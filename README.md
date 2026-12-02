# Micro for CS – Coding Assignment

**Repeated Prisoner's Dilemma: Strategy Tournaments and Noise**
Microeconomics for CS, University of St. Gallen, Fall 2026

**Authors:** Bruno Marinho, Roswitha Gobbo

## Contents

`RepeatedPD_Tournament.ipynb` contains the full assignment:

1. **Simulator:** `play_match` runs a repeated Prisoner's Dilemma with random stopping time (continuation probability δ) and implementation noise ε. Includes checks.
2. **Benchmark strategies:** ALLC, ALLD, Tit-for-Tat and Grim Trigger, tested on hand-made histories.
3. **Tournament:** δ = 0.95, 1,000 matches per ordered pair, ε ∈ {0, 0.05, 0.10}. Pairwise score tables, tournament scores, plot, rankings and discussion.
4. **Own strategy:** *Cautious Generous Tit-for-Tat (CGTFT)*. It forgives an opponent's D with probability 1/2, but only if the opponent cooperated in at least 70% of the last 10 rounds. Includes prediction, five-strategy tournament and comparison.
5. **AI-use note**

## How to run

Requires Python 3.10+ with `numpy`, `pandas`, `matplotlib` and Jupyter.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install numpy pandas matplotlib jupyter
jupyter notebook RepeatedPD_Tournament.ipynb
```

Then run all cells (about 10 seconds). All random draws use fixed seeds, so the results are reproducible.
