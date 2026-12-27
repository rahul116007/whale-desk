# Whale Desk backtest  2026-12-27 15:47Z

311 refresh snapshots over 110.9 days; 648 coin-days in the daily panel.

## Which factors predicted forward returns (rank correlation; +0.10 is a usable edge, below 0.05 is noise)

Daily panel (whale from trades.csv, momentum from prices, news where covered):
- momentum: 1d +0.19 (n=630), 3d +0.11 (n=594), 5d +0.11 (n=558)
- news: 1d -0.00 (n=630), 3d -0.04 (n=594), 5d -0.00 (n=558)
- whale: 1d +0.08 (n=490), 3d +0.10 (n=462), 5d +0.13 (n=434)

Refresh snapshots (every factor + the combined score, short history):
- whale: 1d +0.01 (n=5396), 3d -0.02 (n=5252), 5d -0.04 (n=5126)
- smart: 1d -0.05 (n=5396), 3d -0.05 (n=5252), 5d -0.02 (n=5126)
- news: 1d +0.07 (n=5396), 3d +0.12 (n=5252), 5d +0.17 (n=5126)
- sentiment: 1d -0.03 (n=5396), 3d -0.04 (n=5252), 5d -0.02 (n=5126)
- momentum: 1d -0.06 (n=5396), 3d -0.05 (n=5252), 5d -0.03 (n=5126)
- liquidity: 1d +0.02 (n=5396), 3d +0.00 (n=5252), 5d +0.01 (n=5126)
- score: 1d -0.07 (n=5396), 3d -0.06 (n=5252), 5d -0.02 (n=5126)
- lighter: 1d -0.06 (n=1773), 3d -0.15 (n=1720), 5d -0.04 (n=1685)
- vaults: 1d -0.02 (n=1204), 3d +0.02 (n=1186), 5d +0.11 (n=1172)
- cextop: 1d +0.01 (n=4802), 3d +0.03 (n=4640), 5d +0.03 (n=4514)
- funding: 1d +0.03 (n=4724), 3d +0.06 (n=4562), 5d +0.04 (n=4436)

## Second opinions (Lighter top traders, Hyperliquid vaults, exchange top traders, funding)

Recorded every refresh with no weight. One is promoted into the score after 14+ days of history with a consistent rank correlation of +0.10 or better.
- lighter: watching, 82.1 days of history, no consistent edge yet
- vaults: watching, 82.1 days of history, no consistent edge yet
- cextop: watching, 82.1 days of history, no consistent edge yet
- funding: live, 82.1 days of history, no consistent edge yet

## Entry / exit settings by category (daily simulation on whale + momentum + news only; informational, not applied)

### major  (BTC, ETH)
- current settings: thr 0.28 gate 0.15 target 5.0 stop 4.0 days 7 -> n=0 hit None% avg None% exits None
- buy everything, same exits: n=17 hit 47.1% avg 0.34%

### alt  (AAVE, ARB, BTW, ENA, ICP, LINK, LIT, MNT, MORPHO, ONDO, SKY, UNI, WLD, WLFI)
- current settings: thr 0.33 gate 0.15 target 8.0 stop 14.8 days 7 -> n=2 hit 100.0% avg 7.44% exits {'target': 1, 'stop': 0, 'time': 1}
- buy everything, same exits: n=93 hit 53.8% avg -1.04%
- grid: thr 0.25 gate 0.0 target 15 stop 3 days 7 -> n=27 hit 40.7% avg +3.47% exits {'target': 8, 'stop': 15, 'time': 4}
- grid: thr 0.25 gate 0.0 target 15 stop 3 days 10 -> n=27 hit 40.7% avg +3.45% exits {'target': 8, 'stop': 15, 'time': 4}
- grid: thr 0.25 gate 0.0 target 15 stop 3 days 3 -> n=32 hit 50.0% avg +2.73% exits {'target': 5, 'stop': 15, 'time': 12}

### meme  (PEPE, SHIB)
- current settings: thr 0.4 gate 0.2 target 15.0 stop 10.0 days 5 -> n=0 hit None% avg None% exits None
- buy everything, same exits: n=13 hit 61.5% avg 1.75%

## Changes applied
- major.weights.whale 0.24->0.30 (daily IC +0.10)
- alt.weights.whale 0.31->0.39 (daily IC +0.10)
- meme.weights.whale 0.52->0.66 (daily IC +0.10)
- major.weights.momentum 1.54->1.93 (daily IC +0.11)
- alt.weights.momentum 0.10->0.12 (daily IC +0.11)
- meme.weights.momentum 1.25->1.56 (daily IC +0.11)
- major.weights.smart 0.39->0.31 (snapshot IC -0.05)
- alt.weights.smart 0.10->0.10 (snapshot IC -0.05)
- meme.weights.smart 0.33->0.26 (snapshot IC -0.05)
