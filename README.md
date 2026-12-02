[![make.fun · u-mgwals-release-notes-from-real-life-d5b2f040](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040?utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-release-notes-from-real-life-d5b2f040)
[![rank](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040/akibaratakusei520-source/oneliner-release-notes-makefun/rank.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-release-notes-from-real-life-d5b2f040)
[![reward](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040/akibaratakusei520-source/oneliner-release-notes-makefun/reward.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040?utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-release-notes-from-real-life-d5b2f040)

# Release Notes From Real Life

Treat a person like a software release: version 1.0 shipped with no
changelog, two known issues, and a roadmap that keeps getting rewritten
in the middle of the night. We have all shipped that version of
ourselves — the bugs are documented, the fixes are still pending.

## The line

> v1.0 of me shipped with no changelog, two known issues (mornings, Mondays), and a roadmap I keep rewriting in my sleep.

## Run it

```sh
python3 main.py
```

This writes the line to `entry.txt` inside `$MAKEFUN_OUTPUT_DIR`
(default `/output`).

## How it works

`main.py` keeps the line in a single `LINE` constant, resolves the
output folder from the `MAKEFUN_OUTPUT_DIR` environment variable, and
writes the line plus a trailing newline to `entry.txt`. A small guard
rejects the line if it ever stops being exactly one line.
