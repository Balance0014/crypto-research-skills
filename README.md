# crypto-research-skills

**Crypto research skills for Claude Code and other AI agents: check a token for rug-pull signs, see where the Bitcoin cycle stands, and track how far a chain is on post-quantum security.**

[中文说明](README.zh-CN.md) · MIT · Markdown only: no code to run, no API keys · by [Balance Zhao](https://x.com/balance0014)

```text
npx skills add Balance0014/crypto-research-skills
```

In Claude Code you can also install it as a plugin:

```text
/plugin marketplace add Balance0014/crypto-research-skills
/plugin install crypto-research@crypto-research-skills
```

Then ask in plain words, for example "Check 0x… on Base for rug-pull signs" or "Where is Bitcoin in its cycle?". The right skill picks up the question.

## What it is

Three [Agent Skills](https://agentskills.io) for people who research tokens and market cycles with an AI agent: traders who check a contract before they buy, analysts and writers who need sourced numbers, and developers who want their agent to answer crypto questions with data instead of guesses.

What's different from other crypto bots and prompts:

- **No code and no keys.** The skills are instructions. Your agent calls free public APIs with its own fetch tools, so there's nothing to run or trust beyond Markdown files you can read.
- **Rules that already run in public.** Each skill reuses one of my open-source projects, with its own data and tests: [telegram-rug-checker](https://github.com/Balance0014/telegram-rug-checker), [cycle-board-public](https://github.com/Balance0014/cycle-board-public) and [post-quantum-blockchains](https://github.com/Balance0014/post-quantum-blockchains).
- **Every number has a source and a time.** A source that doesn't answer is reported as missing, never as "no risk".
- **No calls.** The skills never say buy or sell, never predict a price and never call a token "safe".

## The three skills

| Skill | Ask it | It reports | Data |
| --- | --- | --- | --- |
| [`token-rug-check`](skills/token-rug-check/SKILL.md) | "Check `<address>` for rug-pull signs" | Honeypot flag, buy and sell tax, what the owner can still change, top-holder share, liquidity lock and a market line, as one red, yellow or green card. Solana plus Ethereum, BSC, Base, Polygon, Arbitrum, Optimism and Avalanche | DexScreener, GoPlus, RugCheck, honeypot.is |
| [`crypto-cycle-position`](skills/crypto-cycle-position/SKILL.md) | "Where is Bitcoin in its cycle?" | Price against the 200-week average, the drop from the cycle top, past cycles, what happened after similar moments (K of N, next to the base rate), the US four-year cycle and macro context | [Cycle Board](https://github.com/Balance0014/cycle-board-public) results, live price from Coinbase |
| [`post-quantum-readiness`](skills/post-quantum-readiness/SKILL.md) | "Is Algorand quantum-resistant?" or "What is Bitcoin doing about quantum computers?" | The scheme a chain uses, whether it's on by default, opt-in or testnet only, its limits, sources and review date. For chains not in the map: what the primary sources say, with no rating | [Post-Quantum Blockchains map](https://github.com/Balance0014/post-quantum-blockchains) |

## Data sources

| Source | Used for | Key | Notes |
| --- | --- | --- | --- |
| [DexScreener](https://docs.dexscreener.com/api/reference) | Trading pair, liquidity, volume, pool age | none | |
| [GoPlus](https://docs.gopluslabs.io/) | Honeypot flag, taxes, owner powers, holders, LP lock | none | About 30 calls a minute without a key |
| [RugCheck](https://rugcheck.xyz) | Solana risk list and LP lock | none | |
| [honeypot.is](https://honeypot.is) | Buy and sell simulation on Ethereum, BSC and Base when GoPlus has nothing | none | |
| [Cycle Board](https://github.com/Balance0014/cycle-board-public) | Cycle statistics, already computed from FRED, Coin Metrics and other public data | none | Published JSON; each board carries its data date |
| [Coinbase](https://docs.cdp.coinbase.com/exchange/reference/exchangerestapi_getproductticker) / [Kraken](https://docs.kraken.com/api/docs/rest-api/get-ticker-information) | Live BTC price | none | |
| [Post-Quantum Blockchains](https://github.com/Balance0014/post-quantum-blockchains) | Post-quantum deployments, sources, review dates | none | 17 projects, each checked against primary sources |

## Not financial advice

These skills report facts, risk signals and where each number came from. They don't tell you to buy, sell or hold, don't predict prices and don't rate how safe anything is. A token with no alarms can still go to zero: holders can dump a clean contract, and a team can walk away. Cycle statistics describe how often something happened in small historical samples; they say nothing certain about the next one.

## How it works

Each skill is a `SKILL.md` file with steps, rules and an answer format, plus reference files the agent reads only when it needs them. When you ask a question, the agent fetches the public data with whatever it has: `curl` in a shell, or a web-fetch tool. A shell is better, because the agent sees the raw JSON; a summarizing fetch tool can round numbers or drop fields.

What leaves your machine: the token address or chain name you asked about goes to the public APIs above. Nothing else. The skills never touch a wallet and never ask for a seed phrase or private key.

## Limits

- New tokens often have no GoPlus data yet, and the card then says the contract checks are missing.
- The Cycle Board's public copy updates when it's run, not on a fixed schedule. The skill shows the data date, marks anything older than 7 days as stale and adds a live price.
- The post-quantum map lists networks that already use post-quantum cryptography. For large chains such as Bitcoin and Ethereum, the skill gives what the primary sources say, without a rating.

## Contributing

Open an issue for a wrong rule, a broken source or a question the skills answer badly. Project teams can [submit a project to the post-quantum map](https://github.com/Balance0014/post-quantum-blockchains/issues/new?template=new-project.yml) or [report a correction](https://github.com/Balance0014/post-quantum-blockchains/issues/new?template=correction.yml); the skill reads the map, so accepted changes show up in answers.

## License

[MIT](LICENSE). The data belongs to its sources; see each source's terms.

---

**More from [Balance Zhao](https://github.com/Balance0014):** [Post-quantum blockchain map](https://github.com/Balance0014/post-quantum-blockchains) (open for submissions) · [telegram-rug-checker](https://github.com/Balance0014/telegram-rug-checker) · [cycle-board-public](https://github.com/Balance0014/cycle-board-public) · [claim-check](https://github.com/Balance0014/claude-code-claim-check) · [when-to-clear](https://github.com/Balance0014/claude-code-when-to-clear)
