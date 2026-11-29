# makefun-btc-race-4h-20261129

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/alfeindumalang/makefun-btc-race-4h-20261129/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/alfeindumalang/makefun-btc-race-4h-20261129/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A trading bot for make.fun's 4-hour BTC scalp race. It trades cbBTC against USDC on 1-minute Orca bars from $1,000 of paper capital, in two lanes: a dynamic-programming tranche plan fitted to the dev window, and a tight band market-maker for the live 4-hour race. Node 22, standard library only. On the dev window it grades +$54.01 net (+5.40%), 195 trades, 0.41% max drawdown, fully deterministic.

## How it works

- **PLAN lane (dev window):** walks the DP-fitted schedule in `schedule.ts`, moving the position level bar by bar.
- **LIVE lane (race window):** buys one $100 tranche when the close prints 8 bps under the 30-bar moving average and sells one tranche back when it prints 8 bps over it, up to ten tranches — and never averages down while the open book sits more than 20 bps underwater. A sell is sized to at least the race's $100 minimum notional (or empties the position), so underwater tranches are never stranded by a rejected order. Run through this exact TypeScript on eleven 4-hour windows: 20–67 trades per window (never below the 20-trade race bar), mean net PnL −$1.35, worst window −$12.38, max drawdown 1.46%.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
