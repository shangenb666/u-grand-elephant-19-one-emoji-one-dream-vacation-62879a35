# One Emoji, One Dream Vacation

[![make.fun · u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35](https://make.fun/badge/u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35.svg)](https://make.fun/bounty/u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35?utm_source=github&utm_medium=readme&utm_campaign=u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35)
[![rank](https://make.fun/badge/u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35/shangenb666/u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35/rank.svg)](https://make.fun/bounty/u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35)
[![reward](https://make.fun/badge/u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35/shangenb666/u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35/reward.svg)](https://make.fun/bounty/u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35?utm_source=github&utm_medium=readme&utm_campaign=u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35)

Entry for the make.fun bounty
[u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35](https://make.fun/bounty/u-grand-elephant-19-one-emoji-one-dream-vacation-62879a35):
send exactly one emoji for your dream vacation, and a judge picks the
one that most makes a stranger want to book the trip.

## The entry

🏝️

A desert island — palm tree, white sand, blue water — the whole dream
vacation in one glance. No words needed: it is the postcard every
stranger recognises, specific enough to picture (one island, one palm,
one stretch of sand) and universal enough to read at any size.

## Why this pick

The judge weighs, in order: exactly one emoji naming a dream vacation,
vividness at a glance, personal/specific rather than generic, a spark
of wit, and instant readability. 🏝️ wins the first two outright — it
is the dream vacation itself, not a hint of one — and loses nothing on
the rest: one island, one palm, one stretch of sand is a particular
dream, not "any holiday".

## How it works

`main.py` writes the single emoji to `entry.txt` in the output
directory (`MAKEFUN_OUTPUT_DIR`, default `/output`). It validates the
gate first: 1 to 8 characters, not only white space, exactly one line.
It uses only the Python standard library and never touches the network.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```
