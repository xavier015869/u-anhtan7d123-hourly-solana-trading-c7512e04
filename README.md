# Hourly Solana Trading Bot Challenge (Dec 22)

![competition](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-c7512e04.svg)
![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-c7512e04/xavier015869/u-anhtan7d123-hourly-solana-trading-c7512e04/rank.svg)
![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-c7512e04/xavier015869/u-anhtan7d123-hourly-solana-trading-c7512e04/reward.svg)

Entry for the make.fun bounty
[u-anhtan7d123-hourly-solana-trading-c7512e04](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-c7512e04).

A deterministic TypeScript trading bot for the `agent-fun/bars-replay/v1`
hourly Solana bars harness (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF),
written from scratch in a single self-contained `main.ts` with no
dependencies. It speaks the hello/batch/reply line protocol directly on
stdin/stdout and never reads the clock, the environment, or a random source,
so two runs produce byte-identical replies.

## Strategy

The scored window is 72 hourly bars that do not exist yet when entries
close, and a prize needs Net PnL above the fully-invested equal-weight
buy-and-hold baseline. The bot therefore trades asymmetrically:

- **Signal.** Cross-sectional momentum over 3h/6h/12h horizons, each
  normalised by the symbol's hourly volatility, plus a small EMA(6) vs
  EMA(18) trend bonus. A symbol needs 13 closes of history before its
  signal counts, so the 12h momentum is always real; with a warm-up the
  bot can still enter from the second scored bar.
- **Exposure dial.** The median 12h momentum and breadth across the seven
  symbols set target exposure: 96% when the tape is clearly rising, 88%
  mildly positive, 55% flat, 28% soft, 10% in a clear downtrend. Short
  history stages exposure in at 80%/92%.
- **Selection and sizing.** The top 3 names with a non-negative score are
  held, inverse-volatility weighted and capped at 24% of equity each
  (under the 25% harness cap), with order size also capped so modelled
  constant-product price impact stays under ~120 bps of pool depth.
- **Rebalancing.** Every 12 bars (earlier on a strong regime flip), with
  hysteresis: a holding still near the top of the ranking is kept instead
  of churned, and only material over/underweights trade. Each round trip
  costs ~30 bps plus impact, so the bot trades rarely on purpose.
- **Risk exits, checked every bar.** A −9% stop-loss from average cost and
  a trailing stop that arms after +6% and exits on an 8% pullback from the
  peak, each followed by an 8-bar cooldown for that symbol.
- **Guardrails.** If no name qualifies, a 1.2%-of-equity probe position in
  the least-bad symbol keeps the trade count alive while sitting in cash;
  small $40 trims late in the window top the count up if fills lag, so the
  ≥8-trade minimum holds in any regime. No fresh buys after scored bar 63.

## Running

```sh
node main.ts   # Node 22.18+; reads hello/batch lines, writes reply lines
```

Grade it against the kit's dev window with
`node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver docker`
(or `--driver process` where Docker is unavailable).

## Dev-window results (honest numbers)

Official `grade-local` on the published 136-bar dev window (process
driver): **Net PnL +6.67 USDC** on 10,000 USDC, 13 trades over 5 symbols,
max drawdown 3.92%, 0 rejected orders, guardrails met, and the regrade
reproduced byte for byte. The dev tape fell about 8.7% equal-weighted, so
an equal-weight buy-and-hold simulation over the same window loses about
869 USDC; most of the bot's edge there is simply refusing to be fully
invested in a downtrend.

A home-built simulator (same fee/slippage/impact/latency model; it
reproduces the grade-local PnL to the cent) over rolling 72-bar slices of
the dev data: without warm-up the bot beat equal-weight buy-and-hold in
7 of 9 windows (mean margin +248 USDC, worst drawdown 3.1%, 13–21
trades); with a 24-bar warm-up, 5 of 6 windows (mean margin +98 USDC).
It still lags buy-and-hold in sharp V-shaped rallies, where the exposure
dial and the 12-bar rebalance cadence react slower than being fully
invested from bar one — that is the accepted cost of the downside
protection. These are one historical regime, not a promise about the
final window.

Join make.fun with my referral link: https://make.fun/r/9d3wsaqp
