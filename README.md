# makefun-token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/zidnammc/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/zidnammc/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar (radar-2): ranks pre-token DeFi protocols by implied token value from a sealed DefiLlama snapshot, with a farm plan for each protocol. The watchlist is every protocol with at least $50M of TVL and no token on record; the early radar adds pre-token protocols below that floor, ranked by the same model. Implied value is TVL times a category multiple (median mcap / TVL of live-token protocols in the same category, shrunk toward the global median), times growth, maturity and chain multipliers. No protocol name is special-cased anywhere in the model.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts --input /input/snapshot.json
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=dp969zqh&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
