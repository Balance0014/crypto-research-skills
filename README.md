# crypto-research-skills

**Crypto research skills for Claude Code and other AI agents: check a token for rug-pull signs, see where the Bitcoin cycle stands, and track how far a chain is on post-quantum security.**

[中文说明](README.zh-CN.md) · MIT · Markdown only: no code to run, no API keys · by [Balance Zhao](https://x.com/balance0014)

![A rug-pull check on PEPE flags one warning (top holders own 36%), and Bitcoin sits at 0.87x its 200-week average, a level after which price was higher a year later in 4 of 4 past cases](docs/demo.svg)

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
| [`post-quantum-readiness`](skills/post-quantum-readiness/SKILL.md) | "Is Bitcoin quantum-resistant?" or "Can I protect my ALGO with post-quantum signatures today?" | The chain's stage from 0 (nothing public) to 5 (post-quantum signatures by default), whether holders can use post-quantum signatures today, the scheme, the evidence with its primary source, the review date and the chain's page. Chains the tracker doesn't rate get primary sources only, with no stage | [Post-Quantum Blockchains](https://balance0014.github.io/post-quantum-blockchains/) data files |

## Sample answers

Real data from December 2, 2026, 11:47 UTC, laid out the way each skill tells the agent to answer (the post-quantum answers were fetched at 22:39 UTC and carry their own review dates). The rug-check cards are rendered by telegram-rug-checker's own card code, which uses the same rules, with the check time added.

<details>
<summary><b>token-rug-check</b> on PEPE (Ethereum) and BONK (Solana)</summary>

```text
🟡 Caution · 1 warning
$PEPE (Ethereum) · pool age 1327d · mcap $1.43B

✅ Not flagged as a honeypot
✅ Ownership renounced, so nobody can use these owner switches: pause transfers, blacklist wallets
🟡 Top holders own 36% (pool, lockers and burn left out)
ℹ️ May include exchange wallets: 9 of 9 have no label (largest 11.9%); GoPlus lists it on Binance and Coinbase
👥 582,729 holders (GoPlus)
🪙 Supply 420.7T
✅ Liquidity 99% locked or burned · LP-token pools (GoPlus)
💧 $22.9M liquidity · 24h vol $676K · 337 buys / 356 sells · 24h -5%
🔗 Site https://www.pepe.vip/ · X https://twitter.com/pepecoineth

Data from GoPlus and DexScreener, 2026-12-02 11:47 UTC. Not a prediction and not financial advice.
```

```text
🟡 Caution · 2 warnings
$Bonk (Solana) · pool age 1437d · mcap $190.9M

✅ Mint authority revoked
🟡 Name and logo can be changed
🟡 Top holders own 41% (pool, lockers and burn left out)
ℹ️ May include exchange wallets: 10 of 10 have no label (largest 10.4%)
👥 1,021,234 holders (GoPlus)
🪙 Supply 88T
🔓 Liquidity 21% locked or burned · all pools, by value (RugCheck); LP spread across 94 wallets
👀 48 linked insider wallets, 0.3% of supply
💧 $216K liquidity · 24h vol $2.2M · 32,452 buys / 27,852 sells · 24h -1%
📋 Project says: "The Official Bonk Inu token" (unverified)
🔗 Site https://www.bonkcoin.com · X https://twitter.com/bonk_inu

Data from GoPlus, RugCheck and DexScreener, 2026-12-02 11:47 UTC. Not a prediction and not financial advice.
```

BONK's card uses RugCheck's full report, which an agent with a shell reads. 94 wallets provide its liquidity, so the low lock share is a fact line rather than a warning, and the creator's leftover 146,082 BONK (far under 0.1% of supply) isn't flagged. Without a shell, the liquidity line stays a warning and the card shows 3.

PEPE's address also exists on PulseChain, a fork that copied Ethereum's state. On December 2, 2026, DexScreener returned 9 PulseChain pairs and 21 Ethereum pairs for it. The skill keeps only the chain the user names, or the supported chains, before it picks a pool.

</details>

<details>
<summary><b>crypto-cycle-position</b>: "Where is Bitcoin in its market cycle?"</summary>

```text
Bitcoin cycle · Cycle Board data as of 2026-11-30 (board ran 2026-12-02) · live BTC $59,932 (Coinbase, 2026-12-02 11:48 UTC)

Where price is
- $59,584 on Nov 30 = 0.87x its 200-week average (below it). At today's live price, about 0.87x (estimate using the board's average of about $68,583).
- 52% below this cycle's top ($124,824 close on 2025-10-06), 420 days after the top. Lowest close since: $58,525 on 2026-06-30 (-53%).
- The last three cycle bottoms sat at 0.91x, 1.00x and 0.66x the 200-week average.

What happened after similar moments (historical counts, not a forecast)
- Broke below the 200-week average: price higher 1 year later in 4 of 4 cases since 2014 (base rate 68%), and 2 years later in 4 of 4 (base rate 80%). Held up better than the base rate, but only 4 cases. After a break, price fell up to a further 29% within the year.
- Within a year of the top, fell more than 70% from it in 3 of 4 cycles (base rate 26%). Somewhat better than the base rate, not robust. This cycle's deepest so far is -53%.

Four-year cycle (calendar years)
- 2026, a midterm year: historically the weakest of the four (S&P 500 up in 21 of 38, Nasdaq 7 of 13); Bitcoin closed lower in 3 of 3.
- 2027, a pre-election year: S&P 500 up in the first quarter in 31 of 38, Nasdaq 13 of 13; Bitcoin closed the year higher in 4 of 4.

Alerts on now: Bitcoin is below its 200-week average. WTI's monthly average is up 68% from a year earlier; after past rises of 50% or more, a recession came at the time or within 2 years in 6 of 12 cases (base rate 34%).

Historical frequencies from small samples, not a prediction and not financial advice.
Data: Cycle Board (github.com/Balance0014/cycle-board-public), Coinbase.
```

</details>

<details>
<summary><b>post-quantum-readiness</b>: Bitcoin (stage 2) and QRL (stage 5)</summary>

```text
Not yet: Bitcoin holders can't use post-quantum signatures today, on mainnet or on a public testnet.

Bitcoin (BTC) · stage 2 of 5, Proposal · reviewed 2026-11-27

Stage 2 means: A quantum-related protocol change is merged into the proposal repository (BIP, EIP, ZIP and so on) at Draft status or later. A chain with no public proposal process counts a protocol specification published by its core team. A passing mention of a future quantum measure inside a proposal about something else does not count.
Holders today: No. No post-quantum signing for holders on mainnet or a public testnet. Coins already held: A proposal or roadmap describes how existing coins would move; it is not live.
Uses: None yet. BIP-360 hides keys but adds no signature
Why this stage: BIP-360 and BIP-361 are merged into the BIPs repository as Draft. Neither adds a post-quantum signature, so stage 3 needs one on a test network.
Source: https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki

Chain page: https://balance0014.github.io/post-quantum-blockchains/chains/bitcoin/
Data: Post-Quantum Blockchains · github.com/Balance0014/post-quantum-blockchains · by @balance0014 (x.com/balance0014). Not a security rating or a price signal.
```

```text
Yes, by default: every QRL 1.x mainnet account has signed with a post-quantum scheme since launch.

QRL (QRL) · stage 5 of 5, Default · reviewed 2026-11-27

Stage 5 means: New accounts use post-quantum signatures by default, or transfers require them.
Holders today: Yes. On mainnet, new accounts sign with a post-quantum scheme by default, or every transfer must. Coins already held: the current mainnet has signed post-quantum since its genesis block, so there are no classical-key coins to move.
Uses: XMSS (hash-based, stateful) (stateful hash-based, NIST SP 800-208)
Why this stage: Every QRL 1.x mainnet account has signed with XMSS since launch in June 2018.
Source: https://github.com/theQRL/QRL/blob/a98af67d8d525e4ae102f77dc41c0ec0fb66db80/src/qrl/crypto/xmss.py
Limits: XMSS is stateful. The RFC size example is not QRL transaction serialization. (reviewed 2026-11-28)

Chain page: https://balance0014.github.io/post-quantum-blockchains/chains/qrl/
Data: Post-Quantum Blockchains · github.com/Balance0014/post-quantum-blockchains · by @balance0014 (x.com/balance0014). Not a security rating or a price signal.
```

</details>

## Data sources

| Source | Used for | Key | Notes |
| --- | --- | --- | --- |
| [DexScreener](https://docs.dexscreener.com/api/reference) | Trading pair, liquidity, volume, pool age | none | |
| [GoPlus](https://docs.gopluslabs.io/) | Honeypot flag, taxes, owner powers, holders, LP lock | none | About 30 calls a minute without a key |
| [RugCheck](https://rugcheck.xyz) | Solana LP lock, insider wallets and creator holdings | none | |
| [honeypot.is](https://honeypot.is) | Buy and sell simulation on Ethereum, BSC and Base when GoPlus has nothing | none | |
| [Cycle Board](https://github.com/Balance0014/cycle-board-public) | Cycle statistics, already computed from FRED, Coin Metrics and other public data | none | Published JSON; each board carries its data date |
| [Coinbase](https://docs.cdp.coinbase.com/exchange/reference/exchangerestapi_getproductticker) / [Kraken](https://docs.kraken.com/api/docs/rest-api/get-ticker-information) | Live BTC price | none | |
| [Post-Quantum Blockchains](https://balance0014.github.io/post-quantum-blockchains/) | Post-quantum stage per chain, the evidence, review dates | none | Every chain it lists gets a stage from 0 to 5, with the evidence, its primary source and a review date. Shown with the credit its license asks for |

## Not financial advice

These skills report facts, risk signals and where each number came from. They don't tell you to buy, sell or hold, don't predict prices and don't rate how safe anything is. A token with no alarms can still go to zero: holders can dump a clean contract, and a team can walk away. Cycle statistics describe how often something happened in small historical samples; they say nothing certain about the next one.

## How it works

Each skill is a `SKILL.md` file with steps, rules and an answer format, plus reference files the agent reads only when it needs them. When you ask a question, the agent fetches the public data with whatever it has: `curl` in a shell, or a web-fetch tool. A shell is better, because the agent sees the raw JSON; a summarizing fetch tool can round numbers or drop fields.

What leaves your machine: the token address or chain name you asked about goes to the public APIs above. Nothing else. The skills never touch a wallet and never ask for a seed phrase or private key.

## Limits

- New tokens often have no GoPlus data yet, and the card then says the contract checks are missing.
- The top-holder share counts every unlabeled wallet, and exchange wallets are often unlabeled. The card says so when that may apply.
- DexScreener returns at most 30 pairs per request, so for a token with hundreds of pools the card reports the deepest of those 30, and a ticker search may not show every token using that ticker.
- The Cycle Board's public copy is rebuilt by a scheduled job twice a day (05:17 and 23:17 UTC), and its sources publish on their own schedules. The skill shows the data date, marks anything older than 7 days as stale and adds a live price.
- Post-Quantum Blockchains rates the largest chains by market cap and the networks that already use post-quantum cryptography. For a chain it doesn't list, the skill gives what the primary sources say, with no stage. A stage says what holders can use today; it isn't a security rating.

## Contributing

Open an issue for a wrong rule, a broken source or a question the skills answer badly. Project teams can [submit a project to the post-quantum map](https://github.com/Balance0014/post-quantum-blockchains/issues/new?template=new-project.yml) or [report a correction](https://github.com/Balance0014/post-quantum-blockchains/issues/new?template=correction.yml); the skill reads the map, so accepted changes show up in answers.

## License

[MIT](LICENSE). The data belongs to its sources; see each source's terms.

---

**More from [Balance Zhao](https://github.com/Balance0014):** [Post-quantum blockchain map](https://github.com/Balance0014/post-quantum-blockchains) (open for submissions) · [telegram-rug-checker](https://github.com/Balance0014/telegram-rug-checker) · [cycle-board-public](https://github.com/Balance0014/cycle-board-public) · [claim-check](https://github.com/Balance0014/claude-code-claim-check) · [when-to-clear](https://github.com/Balance0014/claude-code-when-to-clear)
