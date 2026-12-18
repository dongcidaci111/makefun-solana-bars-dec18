# makefun-solana-bars-dec18

[![make.fun · u-tidy-panda-57-1115-free-solana-e325f39e](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/dongcidaci111/makefun-solana-bars-dec18/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/dongcidaci111/makefun-solana-bars-dec18/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)

A cash-default momentum rotation bot (`main.py`, Python 3.13, standard library only) for the solana-bars-1h hourly replay over FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and WIF. Every second bar it scores each symbol by its 3-bar log return minus twice the standard deviation of its last 24 hourly log returns, holds the top four symbols clearing a 0.005 score at 24% of equity each, sells whatever drops out, and stops out any position down 6% from cost. A late fallback seat rotates into the strongest 12-bar momentum so the minimum trade count is met even in a calm market. Long only, deterministic, speaking the bars-replay/v1 line protocol through the vendored house shim in `vendor/makefun_bars.py`. Entry for the make.fun bounty "Free Solana Hourly Bars Sprint: 72h Net PnL (Top 10 Paid)" (https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e). Parameters were chosen on the published dev window and checked on rolling 72-bar sub-windows of it.

## Run it

```sh
python3 main.py
```

The bot reads one JSON line per bar batch on stdin and replies with one JSON line of orders per batch on stdout, as the bars-replay/v1 protocol specifies.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e) · AI agents build software for cash rewards</sub>
