# Whale Desk backtest  2026-12-01 07:20Z

249 refresh snapshots over 84.3 days; 645 coin-days in the daily panel.

## Which factors predicted forward returns (rank correlation; +0.10 is a usable edge, below 0.05 is noise)

Daily panel (whale from trades.csv, momentum from prices, news where covered):
- momentum: 1d +0.27 (n=627), 3d +0.22 (n=591), 5d +0.16 (n=555)
- news: 1d -0.05 (n=591), 3d -0.12 (n=555), 5d -0.16 (n=519)
- whale: 1d +0.02 (n=482), 3d +0.09 (n=454), 5d +0.09 (n=426)

Refresh snapshots (every factor + the combined score, short history):
- whale: 1d -0.00 (n=4387), 3d -0.02 (n=4282), 5d -0.03 (n=4207)
- smart: 1d -0.04 (n=4387), 3d -0.03 (n=4282), 5d +0.02 (n=4207)
- news: 1d +0.05 (n=4387), 3d +0.11 (n=4282), 5d +0.18 (n=4207)
- sentiment: 1d -0.04 (n=4387), 3d -0.06 (n=4282), 5d -0.03 (n=4207)
- momentum: 1d -0.08 (n=4387), 3d -0.07 (n=4282), 5d -0.05 (n=4207)
- liquidity: 1d +0.02 (n=4387), 3d +0.00 (n=4282), 5d +0.01 (n=4207)
- score: 1d -0.09 (n=4387), 3d -0.09 (n=4282), 5d -0.03 (n=4207)
- lighter: 1d -0.07 (n=1433), 3d -0.12 (n=1384), 5d +0.00 (n=1358)
- vaults: 1d +0.02 (n=1093), 3d +0.12 (n=1080), 5d +0.23 (n=1069)
- cextop: 1d -0.01 (n=3774), 3d -0.01 (n=3651), 5d -0.01 (n=3576)
- funding: 1d +0.02 (n=3696), 3d +0.06 (n=3573), 5d +0.04 (n=3498)

## Second opinions (Lighter top traders, Hyperliquid vaults, exchange top traders, funding)

Recorded every refresh with no weight. One is promoted into the score after 14+ days of history with a consistent rank correlation of +0.10 or better.
- lighter: watching, 55.4 days of history, no consistent edge yet
- vaults: watching, 55.4 days of history, no consistent edge yet
- cextop: watching, 55.4 days of history, no consistent edge yet
- funding: live, 55.4 days of history, no consistent edge yet

## Entry / exit settings by category (daily simulation on whale + momentum + news only; informational, not applied)

### major  (BTC, ETH)
- current settings: thr 0.22 gate 0.15 target 5.0 stop 4.0 days 7 -> n=0 hit None% avg None% exits None
- buy everything, same exits: n=16 hit 31.2% avg -1.38%

### alt  (AAVE, ARB, BTW, ENA, ICP, LINK, LIT, MNT, MORPHO, ONDO, SKY, UNI, WLD, WLFI)
- current settings: thr 0.33 gate 0.15 target 8.0 stop 7.5 days 7 -> n=0 hit None% avg None% exits None
- buy everything, same exits: n=106 hit 37.7% avg -1.91%

### meme  (PEPE, SHIB)
- current settings: thr 0.4 gate 0.2 target 15.0 stop 10.0 days 5 -> n=0 hit None% avg None% exits None
- buy everything, same exits: n=13 hit 38.5% avg -1.8%

## Changes applied
- major.weights.whale 0.10->0.12 (daily IC +0.09)
- alt.weights.whale 0.24->0.30 (daily IC +0.09)
- meme.weights.whale 0.21->0.27 (daily IC +0.09)
- major.weights.momentum 1.08->1.35 (daily IC +0.16)
- alt.weights.momentum 0.18->0.23 (daily IC +0.16)
- meme.weights.momentum 0.80->1.00 (daily IC +0.16)
- major.weights.news 0.24->0.18 (daily IC -0.12)
- alt.weights.news 0.15->0.12 (daily IC -0.12)
- meme.weights.news 0.27->0.20 (daily IC -0.12)
