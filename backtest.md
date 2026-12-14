# Whale Desk backtest  2026-12-14 06:49Z

270 refresh snapshots over 97.3 days; 644 coin-days in the daily panel.

## Which factors predicted forward returns (rank correlation; +0.10 is a usable edge, below 0.05 is noise)

Daily panel (whale from trades.csv, momentum from prices, news where covered):
- momentum: 1d +0.24 (n=626), 3d +0.09 (n=590), 5d +0.00 (n=554)
- news: 1d +0.02 (n=626), 3d +0.13 (n=590), 5d +0.18 (n=554)
- whale: 1d +0.11 (n=486), 3d +0.15 (n=458), 5d +0.17 (n=430)

Refresh snapshots (every factor + the combined score, short history):
- whale: 1d +0.01 (n=4730), 3d -0.01 (n=4712), 5d -0.02 (n=4636)
- smart: 1d -0.04 (n=4730), 3d -0.04 (n=4712), 5d +0.00 (n=4636)
- news: 1d +0.05 (n=4730), 3d +0.11 (n=4712), 5d +0.17 (n=4636)
- sentiment: 1d -0.04 (n=4730), 3d -0.04 (n=4712), 5d -0.03 (n=4636)
- momentum: 1d -0.09 (n=4730), 3d -0.08 (n=4712), 5d -0.06 (n=4636)
- liquidity: 1d +0.02 (n=4730), 3d +0.00 (n=4712), 5d +0.01 (n=4636)
- score: 1d -0.09 (n=4730), 3d -0.08 (n=4712), 5d -0.04 (n=4636)
- lighter: 1d -0.07 (n=1572), 3d -0.16 (n=1558), 5d -0.04 (n=1530)
- vaults: 1d -0.00 (n=1126), 3d +0.08 (n=1122), 5d +0.19 (n=1114)
- cextop: 1d +0.00 (n=4136), 3d +0.00 (n=4100), 5d +0.01 (n=4024)
- funding: 1d +0.04 (n=4058), 3d +0.08 (n=4022), 5d +0.04 (n=3946)

## Second opinions (Lighter top traders, Hyperliquid vaults, exchange top traders, funding)

Recorded every refresh with no weight. One is promoted into the score after 14+ days of history with a consistent rank correlation of +0.10 or better.
- lighter: watching, 68.4 days of history, no consistent edge yet
- vaults: watching, 68.4 days of history, no consistent edge yet
- cextop: watching, 68.4 days of history, no consistent edge yet
- funding: live, 68.4 days of history, no consistent edge yet

## Entry / exit settings by category (daily simulation on whale + momentum + news only; informational, not applied)

### major  (BTC, ETH)
- current settings: thr 0.2 gate 0.15 target 5.0 stop 4.0 days 7 -> n=0 hit None% avg None% exits None
- buy everything, same exits: n=17 hit 41.2% avg -0.49%

### alt  (AAVE, ARB, BTW, ENA, ICP, LINK, LIT, MNT, MORPHO, ONDO, SKY, UNI, WLD, WLFI)
- current settings: thr 0.33 gate 0.15 target 8.0 stop 11.8 days 7 -> n=0 hit None% avg None% exits None
- buy everything, same exits: n=104 hit 44.2% avg -2.58%

### meme  (PEPE, SHIB)
- current settings: thr 0.4 gate 0.2 target 15.0 stop 10.0 days 5 -> n=0 hit None% avg None% exits None
- buy everything, same exits: n=14 hit 42.9% avg -1.42%

## Changes applied
- major.weights.whale 0.16->0.20 (daily IC +0.15)
- alt.weights.whale 0.38->0.47 (daily IC +0.15)
- meme.weights.whale 0.34->0.42 (daily IC +0.15)
- major.weights.news 0.22->0.28 (daily IC +0.13)
- alt.weights.news 0.12->0.14 (daily IC +0.13)
- meme.weights.news 0.20->0.25 (daily IC +0.13)
- major.weights.momentum 1.70->1.36 (snapshot IC -0.08)
- alt.weights.momentum 0.29->0.23 (snapshot IC -0.08)
- meme.weights.momentum 1.25->1.00 (snapshot IC -0.08)
