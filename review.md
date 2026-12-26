# Whale Desk review  2026-12-26 16:51Z

Open calls: 1   Closed: 34

## Health
- OK last refresh 0.0h ago
- OK Hyperliquid top-trader data read 0.0h ago
- OK second opinion 'lighter' read 0.0h ago, 40 coins
- OK second opinion 'vaults' read 0.0h ago, 40 coins
- OK second opinion 'cextop' read 0.0h ago, 18 coins
- OK second opinion 'funding' read 0.0h ago, 18 coins
- NOTE no BUY calls on the board: thresholds may have drifted too high
- NOTE 6 of 34 closed calls were opened before 5 Oct on a frozen Hyperliquid feed: listed below, left out of tuning

## By category
- **alt** n=16 (12 on the live feed) hit 37.5% avg -2.03% (median -6.00%) exits {'stop': 10, 'target': 6} peak +4.7% trough -7.7% | target 8.0 stop 11.8 days 7 bar 0.33
- **major** n=18 (16 on the live feed) hit 44.4% avg +0.10% (median -0.35%) exits {'time': 3, 'stop': 8, 'target': 7} peak +4.0% trough -2.7% | target 5.0 stop 4.0 days 7 bar 0.28

## By entry gate
- smart: n=10 hit 30.0% avg -2.73%
- whale: n=24 hit 45.8% avg -0.14%

## Factor edge (mean in wins - mean in losses)
- vaults: +0.14 (wins -0.01, losses -0.15)
- news: +0.11 (wins +0.45, losses +0.34)
- momentum: +0.08 (wins -0.51, losses -0.58)
- funding: +0.08 (wins +0.20, losses +0.12)
- liquidity: +0.03 (wins +0.10, losses +0.07)
- cextop: +0.01 (wins -0.01, losses -0.01)
- whale: -0.02 (wins -0.13, losses -0.11)
- smart: -0.04 (wins -0.46, losses -0.42)
- lighter: -0.10 (wins -0.24, losses -0.15)
- sentiment: -0.36 (wins -0.61, losses -0.25)

## Suggestions
- alt.stop_pct: 11.8 -> 14.8  (7/12 stopped out although avg peak was +4.8%)
- *.weights.sentiment: None -> x0.7  (sentiment averaged -0.25 in losses vs -0.61 in wins: it is a contrary signal here)

## Applied this run
- alt.stop_pct 11.8->14.8
- major.weights.sentiment 0.10->0.10
- alt.weights.sentiment 0.10->0.10
- meme.weights.sentiment 0.10->0.10
