# The Houseplant's Complaint, One Line

[![make.fun](https://make.fun/badge/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb.svg)](https://make.fun/bounty/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb?ref=9f4fsyjb)
[![Rank](https://make.fun/badge/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb/rizalarkana77/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb/rank.svg)](https://make.fun/bounty/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb?ref=9f4fsyjb)
[![Reward](https://make.fun/badge/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb/rizalarkana77/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb/reward.svg)](https://make.fun/bounty/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb?ref=9f4fsyjb)

Entry for the [The Houseplant's Complaint, One Line](https://make.fun/bounty/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb?ref=9f4fsyjb) competition on make.fun.

## The complaint

> Day seven without water: 'low maintenance' was not supposed to mean hospice.

Exactly one line, 76 characters, 12 words, no setup notes, no stage
direction. It reads as the text the plant would send its owner after a week
without water: deadpan, and the turn is that "low maintenance" — the exact
reason the owner bought it — has quietly become end-of-life care.

Why this line: the obvious houseplant jokes (photosynthesis puns, drama
queen, a bare "water me") are the crowded ones. This line skips the plant
science entirely and lands on the owner's own sales pitch turned against
them, which keeps it fresh on a cold read.

## Verification

```sh
MAKEFUN_OUTPUT_DIR=output node main.ts   # writes and validates entry.txt
cat output/entry.txt                      # exactly the line above, 76 bytes
```

## How it works

`main.ts` (Node 22, stdlib only) writes the line to
`$MAKEFUN_OUTPUT_DIR/entry.txt`, then validates the competition gate
(UTF-8 text, 1–140 characters, max 20 words, single line, not only
whitespace) and reads the file back to verify it byte-for-byte.

```sh
MAKEFUN_OUTPUT_DIR=output node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
