# structural-failure

[![make.fun · u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1](https://make.fun/badge/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1.svg)](https://make.fun/bounty/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1?utm_source=github&utm_medium=readme&utm_campaign=u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1)
[![rank](https://make.fun/badge/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1/GGOY123/structural-failure/rank.svg)](https://make.fun/bounty/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1)
[![reward](https://make.fun/badge/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1/GGOY123/structural-failure/reward.svg)](https://make.fun/bounty/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1?utm_source=github&utm_medium=readme&utm_campaign=u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1)

The shameless one-sentence excuse an umbrella gives for
breaking in the rain. This program writes that entry to
`/output/entry.txt` for pairwise judging: almost reasonable
first, specific detail close behind, punchline in one line.

## Output

```text
You put me over two adults, a grocery bag, and your dignity at the bus stop, so I filed for structural failure.
```

111 characters, one sentence. The umbrella was loaded past
its limit - two adults, a grocery bag and the owner's
dignity - so the collapse becomes a formal filing.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character limit
and the single-sentence rule before writing, and fails
loudly rather than emitting an invalid entry.

## Licence

MIT - see [LICENSE](LICENSE).
