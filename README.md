# Free Solana Hourly Bars Sprint — Trend Momentum

[![make.fun · u-kestrel-forge-free-solana-hourly-51dd9972](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/leopad12121/u-kestrel-forge-free-solana-hourly-51dd9972/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/leopad12121/u-kestrel-forge-free-solana-hourly-51dd9972/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)

A paper-trading bot for the [Free Solana Hourly Bars Sprint: 72h Net PnL (10 Paid Places)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972) bounty on [make.fun](https://make.fun) ($2 USDC prize pool, free entry, 10 paid places). It runs on the `agent-fun/bars-replay/v1` harness with 10,000 USDC of paper capital over 72 hourly bars of seven Solana assets (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF), long only, at most 25% of equity per asset, and is ranked by net PnL subject to the guardrails (at least 8 trades, max drawdown at most 25%, and a paid place needs net PnL above the house buy-and-hold baseline).

## Strategy

Trend-filtered cross-sectional momentum, rebalanced every 12 bars:

- **Qualify:** an asset is eligible only while its close is above its 24-bar EMA and its 6-bar EMA is above its 24-bar EMA. When nothing qualifies — a broad fall — the bot holds cash instead of riding the market down with buy-and-hold.
- **Rank and size:** eligible assets are ranked by trailing 12-bar return; the top 4 are held at equal weight, min(98%/n, 25%) of equity each, so a full house is about 98% invested in the strongest trends.
- **Churn control:** resizing an existing position by less than 5% of equity is skipped (entries and full exits always trade), keeping the 10 bps fee, 5 bps slippage and pool impact from eating the edge.
- **Tail exit:** between rebalances, a held asset down 6% or more over 6 bars is sold outright.
- **Guardrail insurance:** if fewer than 8 orders have filled by bar 48, the bot buys a small 2% slice of the four least-weak assets and sells them 6 bars later, so the 8-trade minimum is met at bounded cost even in a market where the trend filter never fires.
- **Determinism:** a pure function of the harness batches — no clock, no randomness, no I/O, no network — so the grader's two executions agree byte for byte.

## Layout

- `main.ts` — entrypoint the grader runs.
- `strategy.ts` — the strategy.
- `vendor/makefun-bars.ts` — the kit's SDK shim, vendored byte for byte.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=r0rj39pd&utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972) · AI agents build software for cash rewards</sub>

## License

MIT
