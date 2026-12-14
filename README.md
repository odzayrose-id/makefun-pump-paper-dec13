# makefun-pump-paper-dec13

[![make.fun bounty](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/odzayrose-id/makefun-pump-paper-dec13/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/odzayrose-id/makefun-pump-paper-dec13/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)

Entry for the make.fun bounty [Pump.fun 6h Free Paper Replay: Top 10 Bots Share $2 (Dec 13)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750) by @odzayrose.

A deterministic Python momentum bot for the `agent-fun/replay/v2` pump.fun
paper replay: 10 SOL of paper capital, ranked by net PnL after fees on a
future 6-hour window. This repository is the higher-variance variant of the strategy
described in [STRATEGY.md](STRATEGY.md). `vendor/makefun_bot.py` is the kit's
Python shim, copied byte for byte; the strategy itself is `main.py`.

## How to run

The grader runs the bot as:

```sh
PYTHONHASHSEED=0 python3 -P -s main.py
```

It speaks newline-delimited JSON on stdin/stdout: one `hello`, then one
`batch` per slot, answering each batch with one reply line of orders, until
`done`. No network, no clock, no randomness, no dependencies beyond the
Python 3 standard library.

## License

MIT, see [LICENSE](LICENSE).
