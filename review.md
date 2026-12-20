# Whale Desk review  2026-12-20 02:17Z

Open calls: 1   Closed: 33

## Health
- OK last refresh 0.0h ago
- OK Hyperliquid top-trader data read 0.0h ago
- OK second opinion 'lighter' read 0.0h ago, 40 coins
- OK second opinion 'vaults' read 0.0h ago, 40 coins
- OK second opinion 'cextop' read 0.0h ago, 18 coins
- OK second opinion 'funding' read 0.0h ago, 18 coins
- NOTE 6 of 33 closed calls were opened before 5 Oct on a frozen Hyperliquid feed: listed below, left out of tuning

## By category
- **alt** n=15 (11 on the live feed) hit 40.0% avg -1.38% (median -6.00%) exits {'stop': 9, 'target': 6} peak +4.8% trough -7.3% | target 8.0 stop 11.8 days 7 bar 0.33
- **major** n=18 (16 on the live feed) hit 44.4% avg +0.10% (median -0.35%) exits {'time': 3, 'stop': 8, 'target': 7} peak +4.0% trough -2.7% | target 5.0 stop 4.0 days 7 bar 0.28

## By entry gate
- smart: n=10 hit 30.0% avg -2.73%
- whale: n=23 hit 47.8% avg +0.36%

## Factor edge (mean in wins - mean in losses)
- momentum: +0.19 (wins -0.51, losses -0.70)
- vaults: +0.15 (wins -0.01, losses -0.16)
- news: +0.12 (wins +0.45, losses +0.33)
- funding: +0.07 (wins +0.20, losses +0.13)
- whale: +0.01 (wins -0.13, losses -0.14)
- liquidity: +0.01 (wins +0.10, losses +0.09)
- cextop: +0.01 (wins -0.01, losses -0.02)
- smart: -0.00 (wins -0.46, losses -0.46)
- lighter: -0.07 (wins -0.24, losses -0.17)
- sentiment: -0.27 (wins -0.61, losses -0.34)

## Suggestions
- *.weights.sentiment: None -> x0.7  (sentiment averaged -0.34 in losses vs -0.61 in wins: it is a contrary signal here)

## Applied this run
- major.weights.sentiment 0.12->0.10
- alt.weights.sentiment 0.38->0.27
- meme.weights.sentiment 0.10->0.10
