# Whale Desk review  2026-12-13 01:35Z

Open calls: 0   Closed: 29

## Health
- OK last refresh 0.0h ago
- OK Hyperliquid top-trader data read 0.0h ago
- OK second opinion 'lighter' read 0.0h ago, 40 coins
- OK second opinion 'vaults' read 0.0h ago, 40 coins
- OK second opinion 'cextop' read 0.0h ago, 18 coins
- OK second opinion 'funding' read 0.0h ago, 18 coins
- NOTE no BUY calls on the board: thresholds may have drifted too high
- NOTE 6 of 29 closed calls were opened before 5 Oct on a frozen Hyperliquid feed: listed below, left out of tuning

## By category
- **alt** n=13 (9 on the live feed) hit 38.5% avg -1.30% (median -6.00%) exits {'stop': 8, 'target': 5} peak +4.5% trough -7.2% | target 8.0 stop 9.4 days 7 bar 0.33
- **major** n=16 (14 on the live feed) hit 50.0% avg +0.61% (median +0.68%) exits {'time': 3, 'stop': 6, 'target': 7} peak +4.2% trough -2.5% | target 5.0 stop 4.0 days 7 bar 0.2

## By entry gate
- smart: n=9 hit 33.3% avg -1.72%
- whale: n=20 hit 50.0% avg +0.42%

## Factor edge (mean in wins - mean in losses)
- momentum: +0.17 (wins -0.59, losses -0.76)
- vaults: +0.17 (wins -0.01, losses -0.18)
- news: +0.09 (wins +0.40, losses +0.32)
- liquidity: +0.03 (wins +0.10, losses +0.06)
- funding: +0.02 (wins +0.16, losses +0.14)
- cextop: -0.02 (wins -0.02, losses +0.00)
- lighter: -0.04 (wins -0.24, losses -0.21)
- smart: -0.05 (wins -0.49, losses -0.45)
- whale: -0.08 (wins -0.17, losses -0.08)
- sentiment: -0.24 (wins -0.69, losses -0.45)

## Suggestions
- alt.stop_pct: 9.4 -> 11.8  (5/9 stopped out although avg peak was +4.5%)
- *.weights.sentiment: None -> x0.7  (sentiment averaged -0.45 in losses vs -0.69 in wins: it is a contrary signal here)

## Applied this run
- alt.stop_pct 9.4->11.8
- major.weights.sentiment 0.31->0.22
- alt.weights.sentiment 0.16->0.11
- meme.weights.sentiment 0.10->0.10
