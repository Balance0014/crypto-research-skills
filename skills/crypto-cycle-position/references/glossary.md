# Glossary: Cycle Board terms

The board's JSON keys and labels are Chinese. This is how to read them. Translate the meaning, not word for word, and keep the board's numbers exactly.

## Structure

| Key | Meaning |
| --- | --- |
| 显示 | What the chart shows (use this) |
| 明细 | Raw numbers behind the chart |
| 标题 / 副标题 | Title / subtitle |
| 现在 | Now: the current reading |
| 对现在 | The board's one-line take on the present (restate it as counts; see SKILL.md) |
| 字 | The text |
| 依据 | Evidence: how the number or sentence was derived. Quote from here |
| 一句话 | The board's one-line summary of the historical pattern |
| 数据截至 | Data as of |
| 最新数据 / 更新 | Latest data / last run, and how often inputs update |
| 截至 | As of |
| 表头 / 表头依据 | Table header / what the table measures |
| 行 | Table rows |
| 名 / 名称 | Name |
| 说明 | Description |
| 怎么读 | How to read the chart |
| 历史更新 | How often the history is recomputed |

## Signals and patterns

| Key | Meaning |
| --- | --- |
| 信号 | A signal the board tracks |
| 值 | Current value |
| 状态 | Current state, in words |
| 报警 / 报警字 | Whether the alert is on / the alert's name |
| 报警线 | Alert threshold |
| 报警在下 | True if the alert fires when the value falls below the line |
| 报警月数 | How many months the alert has been on |
| 离报警 | Distance to the alert line |
| 比上月 / 比去年 | Change from a month ago / a year ago |
| 走势 / 走势起 | Monthly history of the value / the month it starts |
| 之后 | After the signal: K/N, how many times the outcome happened out of N cases |
| 比例 | That share as a percentage |
| 平时 | Base rate: how often the outcome happened at any time, for comparison |
| 判断 | The board's usefulness label (below) |
| 次数 | Count, as K/N |

## Usefulness labels (判断)

| Label | Meaning | How to say it |
| --- | --- | --- |
| 有用 | Beats the base rate by 15+ percentage points and holds under the board's robustness check | "held up better than the base rate" |
| 有点用 | 15+ points from the base rate, but not robust | "somewhat better than the base rate, but not robust" |
| 跟平时一样 | About the same as the base rate | "no different from the base rate" |

## Directions and colours

| Word | Literal | How to say it |
| --- | --- | --- |
| 看涨 | Points up | "historically, this chart's pattern was followed by higher prices more often than usual (K of N)" |
| 看跌 | Points down | same, lower prices |
| 说不准 | Can't tell | "no clear historical direction" |
| 风险高 / 风险低 | Risk high / low | "a recession followed more / less often than usual" |
| 共振 | Resonance | Two or more charts point the same way |
| 打架 | Conflict | Charts point opposite ways, often because they cover different time frames |
| 单张 | Single | Only one chart gives a direction |
| 色: 涨 / 跌 / 平 / 顶 / 蓝 / 浅蓝 | Colours: up (red in Chinese charts) / down (green) / neutral / caution (orange) / useful (blue) / somewhat useful (light blue) | Don't mention colours; use the words |

Note: in Chinese markets red means up and green means down.

## Bitcoin cycle (board4)

| Key | Meaning |
| --- | --- |
| 节奏 | Cycle rhythm (the current-position chart) |
| 规律 | Patterns (which historical rules held) |
| 轮 | One cycle |
| 减半后 | Days from the halving to the cycle top |
| 倍数 | Top as a multiple of the previous top |
| 最深 | Deepest drawdown from the top |
| 见底 | Days from top to bottom; 未确认 = not confirmed yet |
| 完 | Cycle complete |
| 比200周均线 | Price ÷ 200-week moving average |
| 离顶 / 离这轮顶 | Drawdown from this cycle's top |
| 价格 | Price (USD) |
| 均线1年 / 均线2年 | After a break below the 200-week average: result 1 year / 2 years later |
| 各次 | Each case: the return (0.16 = +16%) |
| 之后再跌 | Further drop after the signal (−0.294 = −29.4%) |
| 深跌 | Fell more than a given share from the top |
| 周期顶 / 周期底 | Cycle tops / bottoms with dates and prices |
| 大选年 / 中期选举年 | US presidential election year / midterm year |

## Four-year cycle (board1)

| Word | Meaning |
| --- | --- |
| 中期选举年 | Midterm year (year 2) |
| 大选前一年 | Pre-election year (year 3) |
| 大选年 | Election year (year 4) |
| 大选后一年 | Post-election year (year 1) |
| 最弱 | Weakest of the four years |
| 开年涨 | Up early in the year |
| 接着涨 | Kept rising |
| 见顶跑 | Year a top formed |
| 成立 | The pattern held in the data |
| 今年 / 明年 | This year / next year |

## Macro boards

| Word | Meaning |
| --- | --- |
| 景气 / 阶段 | Business cycle / phase |
| 复苏 / 过热 / 滞胀 / 衰退 | Recovery / overheating / stagflation / recession phase |
| 活动指数 | Chicago Fed National Activity Index, 3-month average (CFNAIMA3); 0 = growth at its long-run normal pace, −0.70 or lower is the board's recession alert |
| 物价同比 | Consumer prices, year on year |
| 衰退 | Recession (NBER-dated) |
| 利率曲线 | Yield curve on the rate board: 10-year Treasury yield minus the policy rate; 0 or below = inverted |
| 长短利率差 | Yield spread on the business-cycle board: 10-year minus 3-month Treasury (T10Y3M) |
| 加息 / 降息 | Rate hike / cut |
| 金融状况 | Chicago Fed National Financial Conditions Index (NFCI, weekly); above 0 = tighter than average |
| 利差 / 信用利差 | Credit spread: Moody's Baa corporate yield minus the 10-year Treasury, monthly averages, in percentage points |
| 实际利率 | Real interest rate |
| 月均价 | Monthly average price |
| 标普 / 纳指 | S&P 500 / Nasdaq |
| 黄金 / 原油 | Gold / crude oil (WTI) |
