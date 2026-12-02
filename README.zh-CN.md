# crypto-research-skills

**给 Claude Code 和其他 AI agent 用的加密研究技能包：查一个代币有没有跑路迹象，看比特币走到周期的哪一段，查一条链的抗量子进展。**

[English](README.md) · MIT · 只有 Markdown：没有要运行的代码，不要 API key · by [Balance Zhao](https://x.com/balance0014)

![PEPE 的防跑路检查报出 1 条警告（前十大持仓占 36%）；比特币价格是 200 周均线的 0.87 倍，历史上跌破这条线之后，4 次里 4 次一年后价格更高](docs/demo.svg)

```text
npx skills add Balance0014/crypto-research-skills
```

在 Claude Code 里也可以按插件装：

```text
/plugin marketplace add Balance0014/crypto-research-skills
/plugin install crypto-research@crypto-research-skills
```

装好后直接用大白话问，比如「Check 0x… on Base for rug-pull signs」「Where is Bitcoin in its cycle?」，中文提问也行。agent 会自己挑对应的技能。

## 这是什么

三个 [Agent Skills](https://agentskills.io)，给用 AI agent 做加密研究的人：买币前想先查合约的交易者，需要带出处数字的分析师和写作者，以及想让自己的 agent 用数据而不是猜来回答加密问题的开发者。

和别的加密机器人、提示词有什么不同：

- **没有代码，不要 key。** 技能只是说明书。agent 用它自己的抓取工具去调免费的公开接口，你装的只是几份能直接读的 Markdown。
- **规则已经公开跑过。** 每个技能都复用我一个现成的开源项目，各有数据和测试：[telegram-rug-checker](https://github.com/Balance0014/telegram-rug-checker)、[cycle-board-public](https://github.com/Balance0014/cycle-board-public)、[post-quantum-blockchains](https://github.com/Balance0014/post-quantum-blockchains)。
- **每个数字都有出处和时间。** 某个数据源没回话，就写明缺了哪项，不会当成「没风险」。
- **不喊单。** 不说买卖，不预测价格，不说哪个币「安全」。

## 三个技能

| 技能 | 怎么问 | 给出什么 | 数据 |
| --- | --- | --- | --- |
| [`token-rug-check`](skills/token-rug-check/SKILL.md) | 「Check `<地址>` for rug-pull signs」 | 是不是蜜罐、买卖税、owner 还能改什么、前十大持仓占比、流动性锁了多少、行情一行，合成一张红黄绿卡片。支持 Solana 以及 Ethereum、BSC、Base、Polygon、Arbitrum、Optimism、Avalanche | DexScreener、GoPlus、RugCheck、honeypot.is |
| [`crypto-cycle-position`](skills/crypto-cycle-position/SKILL.md) | 「Where is Bitcoin in its cycle?」 | 价格对 200 周均线、离这轮顶跌了多少、历轮顶底、类似时刻之后历史上发生了什么（N 次里 K 次，对照平时的比例）、美国四年周期和宏观背景 | [周期看板](https://github.com/Balance0014/cycle-board-public)已发布的结论，加 Coinbase 实时币价 |
| [`post-quantum-readiness`](skills/post-quantum-readiness/SKILL.md) | 「Is Bitcoin quantum-resistant?」「Can I protect my ALGO with post-quantum signatures today?」 | 这条链在 0（无公开进展）到 5（默认抗量子签名）里排第几档，持币人今天能不能用上抗量子签名，用的什么算法，定档的依据和一手出处，核对日期，以及这条链在网站上的页面。网站没收录的链只列一手出处，不定档 | [Post-Quantum Blockchains](https://balance0014.github.io/post-quantum-blockchains/) 的数据文件 |

2026 年 12 月 2 日 11:47（UTC）的真实数据样例见[英文说明的 Sample answers](README.md#sample-answers)；防跑路检查的卡片用 telegram-rug-checker 自己的卡片代码按同一套规则生成。

## 不是投资建议

这些技能只报事实、风险信号和每个数字的出处。不叫你买、卖或拿着，不预测价格，不评哪个安全。没有警报的币也可能归零：持币大户可以砸干净的合约，团队也可以跑路。周期统计说的是小样本里某件事发生过几次，下一次会怎样，它说不准。

## 怎么运作

每个技能是一份 `SKILL.md`，写着步骤、规则和回答格式，另有几份参考文件，agent 需要时才读。你提问时，agent 用手头有的工具去拿公开数据：有 shell 就用 `curl`，没有就用网页抓取工具。shell 更好，因为 agent 能看到原始 JSON；会做摘要的抓取工具可能把数字四舍五入或漏掉字段。

会离开你电脑的只有你问的代币地址或链名，发给上面那些公开接口，别的都不发。技能不碰钱包，也从不索要助记词或私钥。

## 局限

- 新币在 GoPlus 上常常还没数据，这时卡片会写明合约检查缺失。
- 前十大持仓占比会算进所有没标签的钱包，而交易所钱包常常没标签。可能是这种情况时，卡片会写明。
- DexScreener 每次最多返回 30 个交易对。池子上百个的币，卡片报的是这 30 个里最深的那个；按代币符号搜索也可能列不全同名的币。
- 周期看板的公开版每天定时重算两次（UTC 05:17 和 23:17），各数据源按各自的时间发布。技能会写明数据日期，超过 7 天标「旧」，并补一个实时币价。
- Post-Quantum Blockchains 收录市值最大的那批链，和已经用上抗量子密码的网络，每条按 0 到 5 档评级。网站没收录的链，技能只转述一手出处，不定档。档位说的是持币人今天能用上什么，不是安全评级。

## 参与

规则不对、数据源坏了、某类问题答得不好，欢迎开 issue。项目方可以[向抗量子地图提交项目](https://github.com/Balance0014/post-quantum-blockchains/issues/new?template=new-project.yml)或[报告错误](https://github.com/Balance0014/post-quantum-blockchains/issues/new?template=correction.yml)；技能读的就是这张地图，合并后的改动会直接出现在回答里。

## 许可

[MIT](LICENSE)。数据归各数据源所有，使用条款见各数据源。

---

**[Balance Zhao](https://github.com/Balance0014) 的其他项目：** [抗量子区块链地图](https://github.com/Balance0014/post-quantum-blockchains)（开放投稿）· [telegram-rug-checker](https://github.com/Balance0014/telegram-rug-checker) · [cycle-board-public](https://github.com/Balance0014/cycle-board-public) · [claim-check](https://github.com/Balance0014/claude-code-claim-check) · [when-to-clear](https://github.com/Balance0014/claude-code-when-to-clear)
