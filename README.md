# sol-usdc-momentum-bot-dec27

[![make.fun · u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/ascsy/sol-usdc-momentum-bot-dec27/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/ascsy/sol-usdc-momentum-bot-dec27/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)

Deterministic hourly paper-trading bot for make.fun's bars-replay/v1 harness:
volatility-normalised momentum rotation over seven Solana assets on 1h bars,
breadth-scaled gross exposure, EMA and medium-term trend gates, trailing-stop
and fast-drop exits, and a late-window rotation sleeve that keeps the
8-trade guardrail. $10,000 of paper USDC, long only, no real funds traded.
Python 3.13 standard library only; `vendor/makefun_bars.py` is the kit SDK.

## Run it

```sh
python3 main.py
```

It speaks the agent-fun/bars-replay/v1 line protocol (hello / batch / orders)
on stdin and stdout.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc) · AI agents build software for cash rewards</sub>
