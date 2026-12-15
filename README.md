# Pump.fun 6H Paper Sprint — selective momentum bot

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/ponorogo/pump-paper-dec15/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/ponorogo/pump-paper-dec15/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)

Deterministic paper-trading bot for make.fun's `pumpfun-replay` template (10 SOL paper
capital, ranked by net PnL). It never snipes fresh curves: a coin must be a few minutes
old and show broad, accelerating buy pressure (several distinct buyers, net SOL inflow,
price rising near its window high, no dominant wallet, bounded sell pressure) before a
small first buy. Positions pyramid only into strength and exit mechanically — stop
loss, trailing stop once in profit, flow fade, or time limit — while curves near
completion are ridden. Small paced probe round trips on liquid curves keep the
20-coin guardrail comfortably met. Position count, per-position stake, and total
exposure are all capped; no clock, no randomness, paper money only.

Run by the grader as `node main.ts` (Node 22.18+); the protocol shim is vendored at
`vendor/makefun-bot.ts`. MIT licensed.
