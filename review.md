# Whale Desk review  2026-12-04 22:54Z

Open calls: 1   Closed: 26

## Health
- OK last refresh 0.0h ago
- OK Hyperliquid top-trader data read 0.0h ago
- OK second opinion 'lighter' read 0.0h ago, 40 coins
- OK second opinion 'vaults' read 0.0h ago, 40 coins
- OK second opinion 'cextop' read 0.0h ago, 18 coins
- OK second opinion 'funding' read 0.0h ago, 18 coins
- NOTE no BUY calls on the board: thresholds may have drifted too high
- NOTE 6 of 26 closed calls were opened before 5 Oct on a frozen Hyperliquid feed: listed below, left out of tuning

## By category
- **alt** n=13 (9 on the live feed) hit 38.5% avg -1.30% (median -6.00%) exits {'stop': 8, 'target': 5} peak +4.5% trough -7.2% | target 8.0 stop 7.5 days 7 bar 0.33
- **major** n=13 (11 on the live feed) hit 53.8% avg +0.98% (median +1.55%) exits {'time': 3, 'stop': 4, 'target': 6} peak +3.9% trough -2.2% | target 5.0 stop 4.0 days 7 bar 0.2

## By entry gate
- smart: n=9 hit 33.3% avg -1.72%
- whale: n=17 hit 52.9% avg +0.67%

## Factor edge (mean in wins - mean in losses)
- vaults: +0.19 (wins -0.01, losses -0.20)
- momentum: +0.16 (wins -0.57, losses -0.73)
- news: +0.10 (wins +0.37, losses +0.27)
- funding: +0.04 (wins +0.17, losses +0.13)
- liquidity: +0.03 (wins +0.11, losses +0.08)
- cextop: +0.03 (wins -0.04, losses -0.07)
- smart: -0.05 (wins -0.49, losses -0.44)
- whale: -0.08 (wins -0.18, losses -0.10)
- lighter: -0.08 (wins -0.20, losses -0.11)
- sentiment: -0.22 (wins -0.74, losses -0.52)

## Suggestions
- alt.stop_pct: 7.5 -> 9.4  (5/9 stopped out although avg peak was +4.5%)
- *.weights.sentiment: None -> x0.7  (sentiment averaged -0.52 in losses vs -0.74 in wins: it is a contrary signal here)

## Applied this run
- alt.stop_pct 7.5->9.4
- major.weights.sentiment 0.49->0.35
- alt.weights.sentiment 0.23->0.16
- meme.weights.sentiment 0.10->0.10
