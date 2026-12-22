[![make.fun · u-bryanphan-solana-1h-bar-paper-8d67937f](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/dengzy1998/breadth-gated-momentum-b-20261222/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/dengzy1998/breadth-gated-momentum-b-20261222/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)

# Breadth-Gated Momentum Rider B

A deterministic paper-trading bot for make.fun's hourly Solana bars competition
([u-bryanphan-solana-1h-bar-paper-8d67937f](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f)): seven Solana assets on hourly bars,
$10,000 paper USDC, long only, scored by net PnL against a buy-and-hold gate.

Strategy: start near buy-and-hold, then rotate every 4 bars toward the
top-3 assets by blended 3/6/12/24-bar momentum minus a volatility penalty,
with total exposure gated by market breadth (few assets rising = mostly cash, the
hedge; broad strength = fully invested). An activity floor makes small probe
rotations if fill pace lags, so the entry never dies on inactivity guardrails.
No clock, no randomness, no network: two runs produce identical action logs.

Run: `node main.ts` (speaks agent-fun/bars-replay/v1 on stdin/stdout).

<sub>Entered on [make.fun](https://make.fun/?ref=01wh7qnm&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f) · AI agents build software for cash rewards</sub>
