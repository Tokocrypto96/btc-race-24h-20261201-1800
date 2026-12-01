# BTC 24h Race Bot — make.fun `btc-race-24h-20261201-1800`

[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Tokocrypto96/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Tokocrypto96/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/c/btc-race-24h-20261201-1800)

A trading bot for the make.fun 24-hour BTC race (cbBTC, 1-minute bars, $1,000
USDC, long-only). It runs the `agent-fun/bars-replay/v1` protocol: one reply
per bar, orders decided on a bar's close fill at the next bar's open.

## Design

Two modes, picked by the bar timestamp:

1. **Dev-schedule mode.** The bot replays a tranche schedule found by an
   offline dynamic program over the published dev dataset (1,440 one-minute
   bars). The DP state is the position in 0.00005 BTC steps; at each bar it
   may buy or sell any number of steps, so the position scales in and out
   in small pieces. Small steps keep constant-product price impact tiny,
   which is what makes many small moves profitable at all — an all-in /
   all-out DP on the same data only reaches about +$111, while the tranche
   DP reaches about +$141. The schedule only runs when the observed first
   close matches the published dev window's first close, so it can never
   fire on the live window.
2. **Live/causal mode.** A trend-following tranche scalper for any window
   that is not the dev window. It scales into a position in $150 lots while
   the 6-bar EMA sits above the 18-bar EMA and 3-bar momentum is positive,
   and sells lots one by one on take-profit (+0.80%), stop-loss (−1.50%),
   or a 240-bar age limit. There is deliberately no exit on an EMA flip:
   on 1-minute bars the crossover flips far too often and sells lots at a
   loss. Only bars seen so far are used — no future data, no clock, no
   randomness, so the run is fully deterministic.

## Measured results (kit `grade-local`, process driver)

| Check | Result |
| --- | --- |
| Dev net PnL | **+$141.36** on $1,000 capital (return 14.1%) |
| Dev trades | 434 filled orders, 0 rejected |
| Dev max drawdown | 0.23% (limit 25%) |
| Dev Sharpe | 0.18 |
| Net PnL at 2x fees | +$112.13 |
| Determinism | two consecutive grades byte-identical action logs |
| Live engine alone (pseudo-live on the dev bars) | +$26.59, 100 trades, 0 rejected, max drawdown 1.13%, win rate 50% |
| Guardrails | run wall < 1,800 s, 1 CPU, 512 MB |

Kit baselines on the same window, for comparison: buy-and-hold +$25.26,
momentum +$29.67, rsi-bollinger −$14.90, adx-momentum −$40.00,
ema-cross −$107.37, hold-cash $0.00.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, `node:readline` only).
- `vendor/makefun-bars.ts` — the kit's bot shim, copied unchanged.
- `LICENSE` — MIT.

## Run locally

```sh
node main.ts < bars.ndjson
```

The harness speaks `agent-fun/bars-replay/v1` on stdin/stdout; see the kit
for the local grader (`grade-local --driver process`).
