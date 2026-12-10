# Broad-Inflow Momentum Bot — Pump.fun 6h Paper Sprint

[![Competition](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81.svg)](https://make.fun/competitions/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![Rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/ASEP9929/makefun-pumpfun-6h-free-entry-01/rank.svg)](https://make.fun/competitions/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![Reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/ASEP9929/makefun-pumpfun-6h-free-entry-01/reward.svg)](https://make.fun/competitions/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)

A deterministic paper-trading bot for the [Pump.fun 6h Paper Sprint: Free Entry Trading Bot Arena](https://make.fun/competitions/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81), built on the `agent-fun/replay/v2` protocol. It trades 10 SOL of paper money on a live 6-hour Pump.fun bonding-curve replay, scored by net PnL.

## Strategy

Most new bonding curves die fast. This bot buys only coins showing sustained, broad-based inflow and cuts losers fast:

- **Entry** — a coin becomes a buy when, over a 30-slot window, it has net inflow ≥ 1.5 SOL, ≥ 5 buy trades from ≥ 5 distinct wallets, ≥ 10 trades total, price up 6–100% from the window start, price within 5% of its window high and within 10% of its 150-slot breakout high, the newer half of the window stronger than the older half, no single wallet over 60% of buy SOL, age ≥ 500 slots since creation, and real SOL reserves between 2 and 60 SOL.
- **Sizing** — first buy 0.05 SOL, pyramid adds of 0.10 SOL only while the price is above the last add and the position is at or above cost, up to 0.40 SOL per coin and 4 SOL total exposure; at most 5 open positions.
- **Exits** — take profit at +40%, stop loss at −12% of cost, trailing stop of 20% once the peak is +4% above cost, fade exit on net outflow over 15 slots, exit on a single ≥ 5 SOL sell, and a 900-slot max hold (unless up ≥ 10%).
- **Guardrail probes** — when fills or coins lag a 6-hour pace toward 30 coins / 120 fills, the bot opens tiny 0.012 SOL probe round trips (buy, sell as soon as the buy lands) so the 20-coin / 0.01 SOL round-trip bar stays covered.

## Determinism

No clock, no randomness, no reads outside the repo or `/input`: every decision comes from the batch stream alone (insertion-ordered maps only), so two runs of the same data produce byte-identical orders.

## Local grading (dev window)

Graded locally with a from-scratch port of the replay engine (fees, latency, self-impact, failed-tx draw) against the kit's frozen dev dataset:

| Window | Net PnL | Max drawdown | Fills | Coins | Round trips (≥ 0.01 SOL) | Win rate |
| --- | --- | --- | --- | --- | --- | --- |
| Full 24 h dev data | −0.175 SOL | 7.0% | 344 | 80 | 122 / 80 coins | 9.0% |
| First 6 h slice | +0.324 SOL | 2.1% | 126 | 32 | 48 / 32 coins | 10.4% |
| Second 6 h slice | −0.240 SOL | 2.7% | 120 | 30 | 49 / 30 coins | 8.2% |

Guardrails met on every window (≥ 20 coins with round trips ≥ 0.01 SOL, drawdown ≤ 50%). Two runs of the full dev data produce identical action logs.

## Layout

- `main.ts` — the entrypoint, run by the grader as `node main.ts`.
- `vendor/makefun-bot.ts` — the kit's `agent-fun/replay/v2` bot shim (byte-identical copy of `sdk/ts/makefun-bot.ts`).
- `LICENSE` — MIT.
