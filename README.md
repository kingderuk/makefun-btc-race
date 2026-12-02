# makefun-btc-race

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/kingderuk/makefun-btc-race/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/kingderuk/makefun-btc-race/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A cycle bot for the BTC race. It holds Coinbase Wrapped BTC (cbBTC) in a single slot. The position is sold whole when its value at a one-minute close reaches 105% of its cost (take profit) or falls to 80% of its cost (the stop); once a sale fills, the flat slot is bought back on a later batch, so the cycle repeats for the whole window. Every comparison is exact integer arithmetic on the account the harness reports — no floats, no clock, no randomness — so two runs on the same bars send the same orders. On the published dev window it graded +25.26 USDC net (1 trade, max drawdown 1.94%), which passes the dev gate; cbBTC rose 2.87% that day without ever reaching 5% above the entry, so the take-profit exit never triggered there.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=6hw7pzx3&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
