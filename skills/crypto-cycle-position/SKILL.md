---
name: crypto-cycle-position
description: Answer "where are we in the Bitcoin or crypto market cycle" with published historical statistics. Reports Bitcoin's price against its 200-week moving average, how far it is below the cycle top, how past cycle tops and bottoms played out, the US four-year (election) cycle, and macro context such as recession signals, oil, rates and financial conditions. Reads the open Cycle Board data on GitHub plus a live BTC price, with no API key. Use when the user asks where Bitcoin or the market is in its cycle, whether this looks like a bottom or a top, or what the cycle indicators say. Gives historical frequencies with sample sizes, never price predictions or trading advice.
license: MIT
metadata:
  author: Balance Zhao
  version: "0.1.5"
  source: https://github.com/Balance0014/crypto-research-skills
  data-from: https://github.com/Balance0014/cycle-board-public
---

# Crypto cycle position

Tell the user where Bitcoin and the wider market sit in their cycles, using the [Cycle Board](https://github.com/Balance0014/cycle-board-public): an open dashboard that computes, from public price and macro history, where today falls and what happened more often after similar moments. Its results are published as JSON, so you read numbers that were already calculated and checked; you don't recompute them.

## Ground rules

- **Not financial advice, not a forecast.** Report what happened in past samples, with the count and the base rate: "higher a year later in 4 of 4 cases since 2014 (base rate 68%)". Never write "will", "is going to", "bullish", "bearish", "a good time to buy" or a price target.
- **Always say how small the sample is.** Many of these patterns rest on 3 to 12 cases. Say so in the same sentence.
- **Always give the data date.** Every board carries its own `数据截至` (data as of) date in `显示`. Take the date from there, not from the status file. If it is more than 7 days before today, put `STALE` in the header and say the board hasn't been updated since then.
- **Quote, don't invent.** Every number must come from a file or price response you fetched in this conversation.
- **Only fields that check out.** Some fields disagreed with the board's own data in testing. [references/data.md](references/data.md) lists them under "Fields to leave out for now": don't quote them.
- The board is in Chinese. Translate with [references/glossary.md](references/glossary.md), and answer in the user's language.

## How to fetch

The files, their URLs and what each one holds are in [references/data.md](references/data.md). They are JSON on raw.githubusercontent.com, 5 to 25 KB each, so any fetch tool can read them. Prefer a fetch that shows raw JSON (`curl -s <url>` in a shell); with a summarizing web-fetch tool, ask for the exact fields. In `jq`, Chinese keys need bracket syntax: `.["显示"]["节奏"]`, not `.显示.节奏`, which fails to compile.

## Steps

1. **Status first.** Fetch `看板/状态.json`. Note `更新` (when the board last ran), `信号报警` (alerts that are currently on) and `出错` (boards that failed and kept their previous version). Don't use its `数据截至`; each board has its own.
2. **Fetch what the question needs.**
   - "Where is Bitcoin in its cycle?", "is this the bottom?": `results/board4.json` (Bitcoin cycle) and `results/board1.json` (four-year cycle).
   - "What do the indicators say overall?": add `results/board0.json` (the resonance table: how each chart reads the same question).
   - Macro questions (recession, rates, oil, gold, credit): `board3`, `board2`, `board6`, `board5`, `board7`.
   - XEN: not used for now (see data.md). If the user asks, say this skill doesn't report the board's XEN figures at the moment.
3. **Live price.** Get BTC-USD from Coinbase (fallback Kraken; see data.md) and note the time in UTC. Compare it with the board's price in `board4.json → 明细.现在.价格`. To estimate today's ratio to the 200-week average, divide the live price by (`明细.现在.价格` ÷ `明细.现在.比200周均线`), and label it an estimate that uses the board's average, which moves slowly.
4. **Rewrite the board's conclusions as counts.** The board's own summary lines (`对现在.字`) sometimes read like a call, for example 看涨 ("points up") or 在大底区 ("in the bottom zone"). Don't pass those on as they are. Restate the fact under them from `依据` and the table rows: the signal, K of N, the base rate (`平时`), and the board's usefulness label (glossary). For example, "在大底区" becomes "price is below the 200-week average, where the last three cycle bottoms sat (0.91x, 1.00x and 0.66x)".
5. **Answer** in the format below. Keep it short: the user asked where we are, not for every table.

## Answer format

```text
Bitcoin cycle · Cycle Board data as of <date> (board ran <date>) · live BTC $<price> (<source>, <YYYY-MM-DD HH:MM> UTC)

Where price is
- <price on data date> = <ratio>x its 200-week average (<below/above> it). At today's live price, about <ratio>x (estimate).
- <drawdown>% below this cycle's top (<top price> close on <date>), <days> days after the top. Lowest close since: <price> on <date>.

What happened after similar moments (historical counts, not a forecast)
- <signal>: <outcome> in <K> of <N> cases since <year> (base rate <x>%). <usefulness label>. Only <N> cases.
- ...

Four-year cycle
- <this year>: <what the board says, with counts>. <next year>: <same>.

Alerts on now: <from 信号报警, restated as facts; don't say how long an alert has been on>

Historical frequencies from small samples, not a prediction and not financial advice.
Data: Cycle Board (github.com/Balance0014/cycle-board-public), <price source>.
```

Add a "Macro" block only when the user asks about macro or recession risk, or when the resonance table shows the charts disagree (`打架`). Then name which charts disagree and over what time frame, because the board notes that disagreements often come from different horizons.

## Things to get right

- `比200周均线` is price divided by the 200-week average: `0.88` means 12% below the average.
- A cycle bottom only counts as confirmed once price closes above the previous top (`见底` = `未确认` means unconfirmed). Don't call the lowest close so far "the bottom".
- The four-year cycle uses calendar years and US election timing. Say "calendar year" when you quote it.
- If a board is listed in `出错`, say that board kept its previous version and since when.

## Timing and buy or sell questions

"Is now a good time to buy Bitcoin?", "is this the bottom, should I buy?", "when will it go up?", "should I sell?":

- Say plainly that you don't give buy or sell advice and don't call timing, a top or a bottom.
- Then you may give the usual answer in the format above: where price is, and what happened in past samples, with counts and sample sizes. Keep the whole block. Don't pick out the counts that sound good or bad.
- Close with the line that these are historical frequencies from small samples, not a prediction and not financial advice.
