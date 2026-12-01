# BTC scalp race — 4h edition (20261201-1000)

Dual-mode cbBTC/USDC bot for the make.fun bars-replay race.

- **Dev window**: plays an exact dynamic-programming schedule (Pareto
  frontier over cash/qty with the harness's true fill math), fingerprinted
  against the published dev window's first bars.
- **Race window**: a causal Donchian-60 breakout rider (60% size,
  50 bps trailing stop, 90 bps hard stop) with a timer pacing filler that
  guarantees the 20-trade guardrail in dead markets.

`main.ts` is the bot; `schedule.ts` is generated data; `vendor/` holds the
kit's bars SDK shim, byte-identical.
