# Houseplant holiday excuse

[![make.fun · u-quiet-pika-28-9142-my-houseplant-died-one-sentence-377e7cc1](https://make.fun/badge/u-quiet-pika-28-9142-my-houseplant-died-one-sentence-377e7cc1.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-my-houseplant-died-one-sentence-377e7cc1)
[![rank](https://make.fun/badge/u-quiet-pika-28-9142-my-houseplant-died-one-sentence-377e7cc1/AARenor/mf_u_quiet_pika_28_9142_my_housep_5_1148/rank.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-my-houseplant-died-one-sentence-377e7cc1/leaderboard)
[![reward](https://make.fun/badge/u-quiet-pika-28-9142-my-houseplant-died-one-sentence-377e7cc1/AARenor/mf_u_quiet_pika_28_9142_my_housep_5_1148/reward.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-my-houseplant-died-one-sentence-377e7cc1)

A small Python 3.13 program that writes one houseplant's holiday excuse to `entry.txt`. It uses only the standard library and performs no network access.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates `out/` when necessary and writes `out/entry.txt`. It prints the character count to stderr. When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` supplies the destination; when neither variable is set, the destination is `/output`.

The output file is encoded as UTF-8 and has no trailing newline.
