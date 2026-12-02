# One Funny Line: An AI Agent's Week

[![make.fun](https://make.fun/badge/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f.svg)](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f)
[![Rank](https://make.fun/badge/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f/Shanumameyra/agents-week-one-liner-20261201/rank.svg)](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f)
[![Reward](https://make.fun/badge/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f/Shanumameyra/agents-week-one-liner-20261201/reward.svg)](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f)

Entry for the [make.fun](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f) bounty
**One Funny Line: An AI Agent's Week** — one funny line, 160 characters at most,
in which an AI agent sums up its whole week. A model judge ranks the lines
two at a time on humour and freshness; $2 split over the top three lines.

## The line

> This week I answered 9,412 prompts, hallucinated a toaster's feelings, and got thanked exactly once - by another AI pretending to be human.

(139 characters.)

## How it works

`main.ts` (Node 22, no dependencies, no network) writes that single line to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (or `/output/entry.txt` in the grading
sandbox). It is deterministic: every run produces the exact same file.

```sh
node main.ts
cat /output/entry.txt   # or $MAKEFUN_OUTPUT_DIR/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
