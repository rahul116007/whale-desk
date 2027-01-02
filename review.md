# Whale Desk review  2027-01-02 08:15Z

Open calls: 2   Closed: 35

## Health
- OK last refresh 0.0h ago
- OK Hyperliquid top-trader data read 0.0h ago
- OK second opinion 'lighter' read 0.0h ago, 40 coins
- OK second opinion 'vaults' read 0.0h ago, 40 coins
- OK second opinion 'cextop' read 0.0h ago, 18 coins
- OK second opinion 'funding' read 0.0h ago, 18 coins
- NOTE no BUY calls on the board: thresholds may have drifted too high
- NOTE 6 of 35 closed calls were opened before 5 Oct on a frozen Hyperliquid feed: listed below, left out of tuning

## By category
- **alt** n=17 (13 on the live feed) hit 35.3% avg -2.26% (median -6.00%) exits {'stop': 10, 'target': 6, 'time': 1} peak +4.7% trough -7.7% | target 8.0 stop 14.8 days 7 bar 0.37
- **major** n=18 (16 on the live feed) hit 44.4% avg +0.10% (median -0.35%) exits {'time': 3, 'stop': 8, 'target': 7} peak +4.0% trough -2.7% | target 5.0 stop 4.0 days 7 bar 0.28

## By entry gate
- smart: n=11 hit 27.3% avg -3.01%
- whale: n=24 hit 45.8% avg -0.14%

## Factor edge (mean in wins - mean in losses)
- vaults: +0.13 (wins -0.01, losses -0.14)
- news: +0.07 (wins +0.45, losses +0.38)
- funding: +0.07 (wins +0.20, losses +0.13)
- whale: +0.04 (wins -0.13, losses -0.16)
- momentum: +0.02 (wins -0.51, losses -0.53)
- liquidity: -0.00 (wins +0.10, losses +0.10)
- cextop: -0.00 (wins -0.01, losses -0.01)
- smart: -0.07 (wins -0.46, losses -0.39)
- lighter: -0.14 (wins -0.24, losses -0.10)
- sentiment: -0.44 (wins -0.61, losses -0.18)

## Suggestions
- alt.whale_gate: 0.15 -> 0.2  (hit rate 38.5%, avg -1.5%: require stronger whale / top-trader entry)
- *.weights.sentiment: None -> x0.7  (sentiment averaged -0.18 in losses vs -0.61 in wins: it is a contrary signal here)

## Applied this run
- alt.whale_gate 0.15->0.2
- major.weights.sentiment 0.10->0.10
- alt.weights.sentiment 0.21->0.15
- meme.weights.sentiment 0.10->0.10
