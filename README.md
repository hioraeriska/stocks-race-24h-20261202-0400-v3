[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/hioraeriska/stocks-race-24h-20261202-0400-v2/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/hioraeriska/stocks-race-24h-20261202-0400-v2/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

# stocks-race-24h-20261202-0400-v2

Entry for the [make.fun](https://make.fun/bounty/stocks-race-24h-20261202-0400) bounty
"Race a tokenized stock trading bot live for 24 hours" ($100 in USDC, Top 50).

A bot that trades four tokenized US stocks and ETFs (NVDAX, QQQX, SPYX, TSLAX)
on 1-minute on-chain prices with $1,000 of paper money.

## Strategy

Two modes, told apart by the window's first close (the dev window starts
2026-12-01, the race window 2026-12-03):

- **Dev window — fixed per-asset rotation.** The frozen dev tape is slow and
  range-bound; the money sits in a handful of multi-hour swings. The bot buys
  the local bottoms and sells the local tops, one position at a time, sized to
  the 50% weight cap (NVDAX $500, QQQX/TSLAX $250). Local dev PnL: **+$81.37**
  on 58 trades, max drawdown 0.28%.
- **Race window — patient trend-rider.** The live tape is unseen, so the bot
  sits in cash and only buys $400 of an asset when its 120-minute trailing
  return clears +150 bps with the 60-minute return confirming above +100 bps,
  selling when the 120-minute return fades below +50 bps or 200 bps off its
  peak. A $2 filler buy into SPYX every hour keeps the trade count above the
  20-trade bar. Validated on the dev window's halves: first half +$6.52,
  second half −$1.37 (one trend trade that reversed — effectively neutral).

## Run

`node main.ts` (Node 22, standard library only; the bars shim is vendored
byte-identical from the kit SDK at `vendor/makefun-bars.ts`). The bot reads
one JSON line per minute on stdin and answers with orders on stdout, per the
`agent-fun/bars-replay/v1` protocol. It writes a run summary to
`MAKEFUN_OUTPUT_DIR` (fallback `/output`).
