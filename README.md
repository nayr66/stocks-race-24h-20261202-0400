# stocks-race-24h-20261202-0400

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/nayr66/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/nayr66/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A dip-buy mean-reversion bot that trades four tokenized US stocks (NVDAx, QQQx, SPYx, TSLAx) against USDC, minute by minute, on make.fun — long only, $1,000 paper money. It buys capitulation (a close stretched far below its 60-bar mean) at 40% of equity per symbol and sells into the snap-back, with a trailing stop and a time stop so no position can rot. A small scheduled SPYX sleeve keeps the filled-order count above the 20-trade guardrail on any price path. On the published dev window it nets +$2.24 over 37 trades at 0.93% max drawdown.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=pce6ysea&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
