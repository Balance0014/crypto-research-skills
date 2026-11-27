# Changelog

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
