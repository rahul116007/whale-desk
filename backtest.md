# Whale Desk backtest  2026-12-08 05:23Z

262 refresh snapshots over 91.3 days; 644 coin-days in the daily panel.

## Which factors predicted forward returns (rank correlation; +0.10 is a usable edge, below 0.05 is noise)

Daily panel (whale from trades.csv, momentum from prices, news where covered):
- momentum: 1d +0.23 (n=626), 3d +0.13 (n=590), 5d +0.10 (n=554)
- news: 1d -0.05 (n=626), 3d +0.00 (n=590), 5d +0.06 (n=554)
- whale: 1d +0.07 (n=487), 3d +0.17 (n=459), 5d +0.15 (n=431)

Refresh snapshots (every factor + the combined score, short history):
- whale: 1d +0.01 (n=4600), 3d -0.01 (n=4529), 5d -0.02 (n=4447)
- smart: 1d -0.04 (n=4600), 3d -0.03 (n=4529), 5d +0.02 (n=4447)
- news: 1d +0.05 (n=4600), 3d +0.09 (n=4529), 5d +0.16 (n=4447)
- sentiment: 1d -0.04 (n=4600), 3d -0.04 (n=4529), 5d -0.03 (n=4447)
- momentum: 1d -0.09 (n=4600), 3d -0.06 (n=4529), 5d -0.04 (n=4447)
- liquidity: 1d +0.02 (n=4600), 3d +0.00 (n=4529), 5d +0.01 (n=4447)
- score: 1d -0.09 (n=4600), 3d -0.08 (n=4529), 5d -0.04 (n=4447)
- lighter: 1d -0.07 (n=1518), 3d -0.14 (n=1476), 5d -0.02 (n=1448)
- vaults: 1d +0.00 (n=1112), 3d +0.10 (n=1100), 5d +0.22 (n=1094)
- cextop: 1d +0.00 (n=4006), 3d -0.01 (n=3898), 5d +0.00 (n=3816)
- funding: 1d +0.03 (n=3928), 3d +0.06 (n=3820), 5d +0.02 (n=3738)

## Second opinions (Lighter top traders, Hyperliquid vaults, exchange top traders, funding)

Recorded every refresh with no weight. One is promoted into the score after 14+ days of history with a consistent rank correlation of +0.10 or better.
- lighter: watching, 62.4 days of history, no consistent edge yet
- vaults: watching, 62.4 days of history, no consistent edge yet
- cextop: watching, 62.4 days of history, no consistent edge yet
- funding: live, 62.4 days of history, no consistent edge yet

## Entry / exit settings by category (daily simulation on whale + momentum + news only; informational, not applied)

### major  (BTC, ETH)
- current settings: thr 0.2 gate 0.15 target 5.0 stop 4.0 days 7 -> n=0 hit None% avg None% exits None
- buy everything, same exits: n=17 hit 35.3% avg -0.66%

### alt  (AAVE, ARB, BTW, ENA, ICP, LINK, LIT, MNT, MORPHO, ONDO, SKY, UNI, WLD, WLFI)
- current settings: thr 0.33 gate 0.15 target 8.0 stop 9.4 days 7 -> n=0 hit None% avg None% exits None
- buy everything, same exits: n=106 hit 41.5% avg -2.27%

### meme  (PEPE, SHIB)
- current settings: thr 0.4 gate 0.2 target 15.0 stop 10.0 days 5 -> n=0 hit None% avg None% exits None
- buy everything, same exits: n=15 hit 40.0% avg -1.63%

## Changes applied
- major.weights.whale 0.12->0.16 (daily IC +0.15)
- alt.weights.whale 0.30->0.38 (daily IC +0.15)
- meme.weights.whale 0.27->0.34 (daily IC +0.15)
- major.weights.momentum 1.53->1.92 (daily IC +0.10)
- alt.weights.momentum 0.23->0.29 (daily IC +0.10)
- meme.weights.momentum 1.00->1.25 (daily IC +0.10)
