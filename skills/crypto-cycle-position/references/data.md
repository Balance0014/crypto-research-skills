# Data for crypto-cycle-position

## Cycle Board files

Base URL: `https://raw.githubusercontent.com/Balance0014/cycle-board-public/main/`

Use the percent-encoded form for the paths with Chinese characters. In `jq`, read Chinese keys with brackets, for example `jq '.["显示"]["节奏"]["信号"]' board4.json`; the dot form `.显示` doesn't compile.

| File | URL path | What it holds |
| --- | --- | --- |
| Status | `%E7%9C%8B%E6%9D%BF/%E7%8A%B6%E6%80%81.json` (`看板/状态.json`) | `更新` last run, `数据截至`, `信号报警` alerts on now, `出错` failed boards, `数据问题`, `最新数据` (how fresh each board's inputs are), `数据清单` (each input series and how far it runs) |
| Resonance table | `results/board0.json` | `显示.现在`: the current macro phase (`阶段`), an overall line (`对现在`) and `事`: one row per question (US stocks next year, recession, Bitcoin, gold, oil), each with `看法` (each chart's direction `向`, its line `字` and the evidence `依据`) |
| Four-year cycle | `results/board1.json` | `显示.总表.列`: one column per year with the cycle year (`周期`), the board's word for it (`结论`), whether it held historically (`成立`) and the evidence; `显示.明年`: next year in detail |
| Rate cycle | `results/board2.json` | `显示.利率`: what happened after the first rate hike, with `行` rows of K/N against the base rate |
| Business cycle and recession | `results/board3.json` | `显示.景气` (current phase and what each phase meant for stocks, gold and oil) and `显示.衰退` (how well recession signals worked) |
| Bitcoin cycle | `results/board4.json` | `显示.节奏`: current position (`现在`), each cycle (`轮`: days from halving to top, multiple of the previous top, deepest drawdown, days from top to bottom) and signals (`信号`: price ÷ 200-week average, drawdown from the top, with alert lines). `显示.规律`: what happened after each signal (`行`). `明细.现在`: the raw numbers (`价格`, `比200周均线`, `离顶`). `明细.均线1年` and `明细.均线2年`: each past break below the 200-week average with dates and results |
| Gold | `results/board5.json` | Gold's position and which patterns held |
| Oil | `results/board6.json` | Oil's position, past episodes of a 50%+ yearly rise, and which patterns held |
| Financial conditions | `results/board7.json` | Financial-conditions index and credit spread, and what followed in the past |
| XEN supply | `results/xen.json` | How far XEN's circulating share has come, compared with SOL's supply path |

Every `results/board*.json` has `数据截至` (data as of) at the top level of `显示`, and most have a `最新数据` line describing how often their inputs update. The resonance table (`board0`) has no date of its own: use the dates of the boards it draws on, or `数据截至` in the status file. Each value usually comes with `依据`: the evidence behind it. Use `依据` when you restate a conclusion.

**How fresh is it?** The board's public copy is updated when its maintainer runs it, not on a fixed schedule. Compare each `数据截至` with today and flag anything more than 7 days old as `STALE`.

## Live Bitcoin price

| Source | URL | Fields |
| --- | --- | --- |
| Coinbase (first choice) | `https://api.exchange.coinbase.com/products/BTC-USD/ticker` | `price`, `time` |
| Kraken (fallback) | `https://api.kraken.com/0/public/Ticker?pair=XBTUSD` | `result.XXBTZUSD.c[0]` is the last trade price |

Both are free, need no key and answer in under two seconds. Write down which one you used and the time.
