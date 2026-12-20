# Whale Desk backtest  2026-12-20 20:24Z

285 refresh snapshots over 104.3 days; 648 coin-days in the daily panel.

## Which factors predicted forward returns (rank correlation; +0.10 is a usable edge, below 0.05 is noise)

Daily panel (whale from trades.csv, momentum from prices, news where covered):
- momentum: 1d +0.25 (n=630), 3d +0.15 (n=594), 5d +0.11 (n=558)
- news: 1d +0.03 (n=630), 3d +0.10 (n=594), 5d +0.12 (n=558)
- whale: 1d +0.08 (n=490), 3d +0.13 (n=462), 5d +0.21 (n=434)

Refresh snapshots (every factor + the combined score, short history):
- whale: 1d +0.00 (n=4950), 3d -0.02 (n=4876), 5d -0.02 (n=4770)
- smart: 1d -0.05 (n=4950), 3d -0.05 (n=4876), 5d -0.00 (n=4770)
- news: 1d +0.07 (n=4950), 3d +0.11 (n=4876), 5d +0.17 (n=4770)
- sentiment: 1d -0.03 (n=4950), 3d -0.04 (n=4876), 5d -0.03 (n=4770)
- momentum: 1d -0.08 (n=4950), 3d -0.08 (n=4876), 5d -0.05 (n=4770)
- liquidity: 1d +0.01 (n=4950), 3d +0.00 (n=4876), 5d +0.01 (n=4770)
- score: 1d -0.07 (n=4950), 3d -0.08 (n=4876), 5d -0.03 (n=4770)
- lighter: 1d -0.06 (n=1641), 3d -0.15 (n=1609), 5d -0.04 (n=1578)
- vaults: 1d -0.02 (n=1150), 3d +0.06 (n=1140), 5d +0.18 (n=1128)
- cextop: 1d +0.02 (n=4356), 3d +0.01 (n=4264), 5d +0.00 (n=4158)
- funding: 1d +0.04 (n=4278), 3d +0.07 (n=4186), 5d +0.05 (n=4080)

## Second opinions (Lighter top traders, Hyperliquid vaults, exchange top traders, funding)

Recorded every refresh with no weight. One is promoted into the score after 14+ days of history with a consistent rank correlation of +0.10 or better.
- lighter: watching, 75.4 days of history, no consistent edge yet
- vaults: watching, 75.4 days of history, no consistent edge yet
- cextop: watching, 75.4 days of history, no consistent edge yet
- funding: live, 75.4 days of history, no consistent edge yet

## Entry / exit settings by category (daily simulation on whale + momentum + news only; informational, not applied)

### major  (BTC, ETH)
- current settings: thr 0.28 gate 0.15 target 5.0 stop 4.0 days 7 -> n=0 hit None% avg None% exits None
- buy everything, same exits: n=18 hit 38.9% avg -0.4%

### alt  (AAVE, ARB, BTW, ENA, ICP, LINK, LIT, MNT, MORPHO, ONDO, SKY, UNI, WLD, WLFI)
- current settings: thr 0.33 gate 0.15 target 8.0 stop 11.8 days 7 -> n=1 hit 100.0% avg 5.26% exits {'target': 0, 'stop': 0, 'time': 1}
- buy everything, same exits: n=99 hit 50.5% avg -0.77%
- grid: thr 0.2 gate 0.0 target 15 stop 3 days 7 -> n=29 hit 41.4% avg +3.59% exits {'target': 8, 'stop': 15, 'time': 6}
- grid: thr 0.2 gate 0.0 target 15 stop 3 days 10 -> n=29 hit 41.4% avg +3.54% exits {'target': 8, 'stop': 16, 'time': 5}
- grid: thr 0.2 gate 0.0 target 15 stop 3 days 3 -> n=31 hit 41.9% avg +2.99% exits {'target': 4, 'stop': 16, 'time': 11}

### meme  (PEPE, SHIB)
- current settings: thr 0.4 gate 0.2 target 15.0 stop 10.0 days 5 -> n=0 hit None% avg None% exits None
- buy everything, same exits: n=15 hit 40.0% avg -1.13%

## Changes applied
- major.weights.whale 0.20->0.24 (daily IC +0.13)
- alt.weights.whale 0.30->0.38 (daily IC +0.13)
- meme.weights.whale 0.42->0.52 (daily IC +0.13)
- major.weights.momentum 1.24->1.54 (daily IC +0.11)
- alt.weights.momentum 0.21->0.26 (daily IC +0.11)
- meme.weights.momentum 1.00->1.25 (daily IC +0.11)
- major.weights.news 0.30->0.37 (daily IC +0.10)
- alt.weights.news 0.52->0.64 (daily IC +0.10)
- meme.weights.news 0.25->0.31 (daily IC +0.10)
