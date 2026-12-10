---
name: token-rug-check
description: Check a crypto token contract for rug-pull and honeypot signs before buying, on Solana and EVM chains (Ethereum, BSC, Base, Polygon, Arbitrum, Optimism, Avalanche). Reports the honeypot flag, buy and sell tax, what the owner can still change, holder concentration and whether liquidity is locked, from free public APIs (DexScreener, GoPlus, RugCheck, honeypot.is) with no API key. Use when the user pastes a token address or asks whether a token is a scam, a honeypot or a rug. States facts and sources only; never gives buy or sell advice.
license: MIT
metadata:
  author: Balance Zhao
  version: "0.1.6"
  source: https://github.com/Balance0014/crypto-research-skills
  rules-from: https://github.com/Balance0014/telegram-rug-checker
---

# Token rug check

Check a token contract for the on-chain signs that show up before many rug pulls: a token you can't sell, a high sell tax, an owner who can still change the rules, a few wallets holding most of the supply, liquidity that can be pulled. Then report what you found as one card, with the sources and the time of the check.

The rules come from [telegram-rug-checker](https://github.com/Balance0014/telegram-rug-checker), an open-source bot with unit tests for every rule. This skill applies the same rules through your own web tools, and the card comes out word for word the same as the bot's.

## Ground rules

- **Not financial advice.** Never say buy, sell, hold, "safe", "a good entry" or "a scam". Never predict price. Report what each source returned and which rule it triggered.
- **A clean card is not a safe token.** Holders can still dump a token with a clean contract, and the team can still walk away. When nothing fires, the verdict is "no alarms raised", never "safe".
- **A failed lookup is never "no risk".** If a source doesn't answer, say which checks are missing.
- **Quote, don't invent.** Every number on the card must come from a response you actually received in this conversation. If you didn't get it, leave the line out or say it's missing.
- Never ask for a seed phrase or private key, and never connect to a wallet.

## How to fetch

All endpoints are free, need no key and return JSON. Details, fields and error codes are in [references/sources.md](references/sources.md).

Prefer a fetch that shows you the raw JSON, such as `curl -s <url>` in a shell. If you only have a web-fetch tool that summarizes pages, ask it for the exact fields you need and the raw values, since a summary can round numbers or drop fields. Keep the time you made the calls (UTC) for the card's footer.

## Steps

1. **Get the address.** An EVM address is `0x` plus 40 hex characters. A Solana mint is 32 to 44 base58 characters (almost always 43 or 44). If the user gave only a name or ticker, search DexScreener, show the top matches with chain, address and liquidity, and ask which one they mean. Tickers are copied by fake tokens all the time, so never pick one yourself. The search returns at most 30 pairs, so say there may be more tokens with that ticker than the list shows.
2. **Market data (DexScreener).** Look up the address. Pick the pair exactly as described in sources.md: supported chains first (only the user's chain, if they named one), then the price-outlier filter, then the deepest pool. DexScreener returns at most 30 pairs, so for a token with many pools this is the deepest of those returned. Take the chain from the pair's `chainId`, and the real token address from `baseToken.address`: people often paste a pair address copied from a chart. If there is no pair, stop and say so (and say whether DexScreener failed or answered with nothing). If the chain isn't one of the eight supported, say so and stop.
3. **Contract security (GoPlus).** Query the EVM or Solana endpoint for the token address. Code `1` with data is a result. Codes `2` and `2021` mean GoPlus has no data yet (common for new tokens). Code `4029`, `5000`, a timeout or any other code is a failed lookup.
4. **Second sources.**
   - Solana: fetch the RugCheck summary for the mint (the locked share of liquidity across all pools). With a shell, also fetch the filtered full report from sources.md: the rugged, insider, creator and LP-provider rules need it.
   - Ethereum, BSC and Base: only if GoPlus failed or had no data, run the honeypot.is simulation as a fallback. Other EVM chains have no fallback.
5. **Apply the rules** in [references/rules.md](references/rules.md). Each rule gives a red flag (🔴), a warning (🟡), a passed check (✅) or a plain fact line. Every rule and its exact wording is written out there; you don't need the bot's source code.
6. **Write the card** in the format below, with each line worded exactly as rules.md gives it, then one or two plain sentences that restate the biggest flags. Nothing more: no opinion on the project, no price talk.

## Card format

```text
<verdict line>
$<SYMBOL> (<Chain>) · pool age <age> · mcap <market cap>

<the finding lines, in the order rules.md lists them: missing data, contract checks, top holders, holder count, supply, liquidity lock, RugCheck full report>
💧 <liquidity> liquidity · 24h vol <volume> · <buys> buys / <sells> sells · 24h <change>%
📋 Project says: "<description>" (unverified)
🔗 Site <url> · X <url>

Data from <sources used, in the order GoPlus, honeypot.is, RugCheck, DexScreener>, <YYYY-MM-DD HH:MM> UTC. Not a prediction and not financial advice.
```

The verdict line, the number formats and when each line appears are in rules.md ("Head and verdict", "Market, project and links"). In short: any red flag makes it `🔴 High risk`, any warning `🟡 Caution`, and only a full set of checks with nothing found gives `🟢 No alarms raised`, never "safe". When too few checks ran, the verdict says so and the card lists what's missing.

## When the user asks for more

- "Is it safe?" Answer with the card and say plainly that these checks can't prove a token is safe; they can only show known warning signs.
- "Should I buy?", "is now a good time?": see the next section.
- Several addresses: check each one separately, one card each. Wait about two seconds between GoPlus calls (it rate-limits at about 30 a minute without a key).

## Timing and buy or sell questions

"Should I buy now?", "is it too late?", "will it go up?", "when should I sell?", "is this the dip?":

- Say plainly that you don't give buy or sell advice and don't judge timing.
- Then give the facts only: the card, or an offer to run it. If the user named only a ticker, still ask which contract they mean (step 1).
- Don't bring in anything that reads as a timing hint: price trend, momentum, news, or the market cycle. Don't use another skill, such as a cycle or price skill, to answer a timing question about a token.
