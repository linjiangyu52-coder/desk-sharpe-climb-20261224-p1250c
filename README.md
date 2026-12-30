# Stricter Toll, Leaner Book

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1250c/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1250c/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)

This repository is the entry for the sharpe-climb desk round that opened on
Thursday 24 December 2026 on [make.fun](https://make.fun/bounty/desk-sharpe-climb-20261224).
The entry itself is one file, `DESK.json`, naming the campaign it joins:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

The work is done on the campaign's desk, not in this repository: changes to
the shared trading strategy are sent to the desk, checked there on synthetic
market paths generated for each submission, and credited when the paired
test shows a Sharpe-ratio gain over the current head past the margin, net of
costs. A credit is a gain on the house's simulated markets, nothing more.

This round's change is a stricter toll at the strategy's final book: a
shorter window over which a trade must earn its cost, and a smaller bonus
for filling the book to full gross, so marginal legs are no longer bought
at a 25 bp venue fee for their gross alone.
