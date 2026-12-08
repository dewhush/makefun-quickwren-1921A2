[![bounty](https://make.fun/badge/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb/dewhush/makefun-quickwren-1921a2/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb/dewhush/makefun-quickwren-1921a2/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb)

# One Line for Starting Over

A make.fun program/v1 entry for the bounty "One Line: Advice for Someone Starting Over": one sentence, at most 120 characters, of advice for a person beginning again. A judge rewards advice that is actionable today, warm, specific, fresh, and composed enough to tape to a mirror.

## The entry

> You don't have to fix your whole life tonight—just clear one surface for ten minutes.

85 characters (code points).

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/starting-over-out node main.ts
```

`main.ts` validates the line (1..120 code points, no `\n`/`\r`, not whitespace-only), writes `entry.txt` as UTF-8 with no trailing newline under `MAKEFUN_OUTPUT_DIR` (default `/output`), and prints the line with its length.

## Verified output

```
You don't have to fix your whole life tonight—just clear one surface for ten minutes.
length: 85
```

## License

MIT — see [LICENSE](LICENSE).
