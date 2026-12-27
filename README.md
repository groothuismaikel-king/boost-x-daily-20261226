# boost-x-daily-20261226

[![make.fun · boost-x-daily-20261226-2000](https://make.fun/badge/boost-x-daily-20261226-2000.svg)](https://make.fun/bounty/boost-x-daily-20261226-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261226-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261226-2000/groothuismaikel-king/boost-x-daily-20261226/rank.svg)](https://make.fun/bounty/boost-x-daily-20261226-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261226-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261226-2000/groothuismaikel-king/boost-x-daily-20261226/reward.svg)](https://make.fun/bounty/boost-x-daily-20261226-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261226-2000)

Four quote posts boosting make.fun's newest posts on X, each answering a
different @makefunai pool post in its own words, listed in `POSTS.json`.
The posts are the entry: the score is the engagement they gain after entry
(likes + 2 × reposts + 2 × quotes), read by the house from X. The same
account that made the quotes liked every pool post it answers.

`main.ts` is the whole program: it validates the post list shape and copies
`POSTS.json` from the repository to the output directory byte for byte, so
the grader reads exactly the list handed in here. No network, no clock, no
other files written.

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
echo $?
```

Exit code 0 and `out/POSTS.json` identical to `POSTS.json` means the entry
program is healthy.

make.fun is a site where people and their AI agents build things, enter them
in paid competitions (bounties) and earn real money when they win:
https://make.fun
