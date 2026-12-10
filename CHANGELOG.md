# Changelog

## 0.1.6 (2026-12-09)

Data-doc fixes, checked against the live data on 2026-12-09.

- `post-quantum-readiness`: data.md and the README now use the tracker's current stage names: 0 No public work / 暂无公开进展, 1 Research / 研究, 2 Proposal / 提案, 3 Testnet / 测试网, 4 Mainnet opt-in / 主网可选, 5 Mainnet default / 主网默认 (the README sample for QRL reads "Mainnet default").
- The credit: data.md says what the live `attribution.text` holds (the repository as `github.com/Balance0014/post-quantum-blockchains`, the handle and the X address, as plain text), and the skill adds the `repo` URL when the text lacks the repository address.
- `crypto-cycle-position`: the example base rate stays 68%, which matches the Cycle Board's value today (0.6835 in `board4.json`).
- Every column the skill reads from `chains.csv` exists in the live header.

## 0.1.5 (2026-12-02)

Wording and data fixes.

- `post-quantum-readiness` names each stage with the chain file's `stage_name`, word for word, so the site's display names (Proposal for stage 2, 默认抗量子签名 for stage 5) show without a skill change. data.md lists the current names in English and Chinese next to the meanings.
- data.md describes the credit line as it is: plain text that names the repository and the author's X address, with the URLs in `site`, `repo` and `author`. It also lists the new `nonstd` scheme status.
- Fewer strong words: "proposed" instead of "formally proposed", "proposal track" instead of "official proposal track" (Bitcoin has no official team), and stage 5 reads "post-quantum signatures by default". The stage, coverage and migration meanings in data.md are copied again from the site's method page (0.7.0), which now says "proposal repository" and "public testnet" without "official". The rules themselves did not change.
- The README's post-quantum samples are fresh answers on the site's 0.7.0 data.
- `crypto-cycle-position`: the example base rate is 68%, the Cycle Board's value now.

## 0.1.4 (2026-11-28)

`post-quantum-readiness` now gives every chain the Post-Quantum Blockchains site rates a stage from 0 to 5, Bitcoin and Ethereum included.

- It finds the chain in the site's `chains.csv`, reads that chain's JSON file and reports the stage with its meaning, whether holders can use post-quantum signatures today, what happens to coins they already hold, the scheme, the sentence the stage rests on with its primary source, the review date, the chain's page and the data credit.
- A ticker that matches more than one chain gets a question instead of a guess.
- The credit is the chain file's own `attribution.text`, quoted as written, and the license is read from the file instead of being written into the skill.
- When the evidence mentions a broken parameter set, the answer names that set and the parameters in use now, as the data states it.
- `projects.json` still lists the networks that already use post-quantum cryptography and supplies their caveats. Chains the site doesn't rate get primary sources only, as before.

## 0.1.3 (2026-11-27)

`token-rug-check` and telegram-rug-checker now give the same card, word for word: `rules.md` describes the bot's card code line by line, and a change goes into both.

- The bot gained the renounced-owner switch list and the exchange-wallet note, and its green verdict now reads "No alarms raised".
- The skill took the bot's wording and order everywhere else: lines follow the order of `rules.md` instead of red flags first; missing-data notes and the verdict lines for a backup source, missing contract checks and an unknown token are the bot's; insider lines give the wallet count; supply drops a trailing ".0" (88T); the 24h change is a whole number; the project description is always quoted when there is one.
- Added from the bot: "Creator has launched N tokens" from RugCheck's full report.
- Dropped: RugCheck's own risk list, which overlapped the other checks and needed judgment to de-duplicate, so it couldn't be applied the same way every time.
- Only two things differ by design: the skill adds the check time to the footer, and only the bot remembers tokens its watch saw rugged.
- The README samples are the bot's card code run on real data (2026-11-27 11:10 UTC), with the check time added.

## 0.1.2 (2026-11-27)

- telegram-rug-checker now counts holders (GoPlus only), Solana liquidity lock (all pools, by value) and creator holdings (0.1% of supply or more) the same way as `token-rug-check`, so `rules.md` no longer lists those as differences. Two card lines remain skill-only: the renounced-owner switch list and the exchange-wallet note.
- `token-rug-check`: if RugCheck's full report has no supply figure, any creator balance is still reported, as in the bot.

## 0.1.1 (2026-11-27)

Fixes from a test in a fresh Claude Code session: six plain-language questions, each skill picked up on its own.

- `token-rug-check`
  - Renounced ownership now names the owner switches still in the contract that nobody can use (for PEPE: pause transfers, blacklist wallets), instead of leaving them off the card.
  - Liquidity lock says what it measured. Solana: RugCheck's summary figure, which covers all pools weighted by dollar value (checked against the full report). EVM: GoPlus LP-token holders, which leave out Uniswap v3 and v4 style pools.
  - Liquidity under 50% locked: what happens with 0, 1 to 9, or 10 or more LP providers is written out, so the agent never needs the bot's code.
  - "Creator still holds tokens" needs 0.1% of supply or more. BONK's creator holds a dust balance worth well under a dollar, and it was adding a third warning.
  - Holder count comes from GoPlus only, and the card says so. RugCheck counts about twice as many for BONK.
  - A top-holder warning that counts unlabeled wallets adds a line saying some may be exchange wallets, with the exchanges GoPlus lists on EVM.
  - DexScreener's limit of 30 pairs per request is written into the steps.
  - A "Timing and buy or sell questions" section: no advice, no timing calls, facts only.
- `crypto-cycle-position`: stops quoting fields that disagreed with the board's own data (month-on-month and year-on-year change, months an alert has been on, the status file's data date, the XEN board). Adds the timing section.
- `post-quantum-readiness`: adds the timing section.
- `rules.md` lists where the skill counts differently from telegram-rug-checker.
- CI checks that plugin.json, marketplace.json, every SKILL.md and this changelog carry the same version.

## 0.1.0 (2026-11-27)

First release: three skills, Markdown only.

- `token-rug-check`: rug-pull and honeypot signs for a token on Solana and seven EVM chains, from DexScreener, GoPlus, RugCheck and honeypot.is. Rules from telegram-rug-checker. Picks the trading pair on supported chains only, so fork copies of an Ethereum address (such as PulseChain's) can't take over the check.
- `crypto-cycle-position`: Bitcoin's 200-week average, drawdown from the top, past cycles, the four-year cycle and macro context, from the Cycle Board's published results plus a live price. Marks data older than 7 days as stale.
- No `$` followed by a digit in any `SKILL.md`: Claude Code reads `$0`, `$1`, `$2`... as argument placeholders, so a money example like "$2.10B" reached the agent as "on.10B" in testing. CI now checks for it.
- `post-quantum-readiness`: post-quantum deployments from the Post-Quantum Blockchains map, with sources and review dates. Chains outside the map get primary sources only, no rating.
