[![Pump.fun 6H Paper Sprint](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![Rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/Kkajasd/pump-fun-6h-20261209/rank.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![Reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/Kkajasd/pump-fun-6h-20261209/reward.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)

# Early-tail rider — Pump.fun 6H Paper Sprint

A deterministic paper-trading bot for make.fun's `pumpfun-replay` template
(`pumpfun-forward-6h`, ranked by net PnL). Paper money only; no real funds.

## Strategy

Most pump.fun coins bleed, but a small tail runs 5–15x, and the tail lives in
small-reserve launches: on the dev window, coins starting with ≤ 1 SOL of real
reserves average +47% buy-and-hold, while coins starting above 5 SOL average
−24%. So the bot:

- enters within the first few slots after a launch, only with real reserves of
  1–2 SOL, a small creator buy, no creator sell, and at least two distinct
  early buyers;
- starts tiny (buys are capped at 1% of real reserves per batch) and pyramids
  into the coin as its reserve and price grow, up to 0.5 SOL per coin;
- exits on a 30% stop, a 50% trailing stop once up 25%, or a 250-slot max
  hold — tight in time, loose in price, so the few runners pay for the many
  small losers;
- runs a probe tier (fixed 0.011 SOL, fast exit, max 2 at once) on looser
  coins so the run clears the 20-coin minimum bar even in a quiet window.

## Local backtest (kit simulator, dev window)

Net **+0.116 SOL**, 92 coins traded, 89 qualifying round trips (≥ 0.01 SOL),
19 wins, max drawdown 0.7%; still +0.027 SOL at 2x fees. Halves: −0.015 /
+0.080 — a thin edge; the final window is fresh data.

## Layout

- `main.ts` — entrypoint (`node main.ts` on Node 22)
- `strategy.ts` — the strategy (own work, written for this bounty)
- `vendor/agentfun-bot.ts` — the kit's replay SDK shim, vendored byte for byte
- `LICENSE` — MIT
