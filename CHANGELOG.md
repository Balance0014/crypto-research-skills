# Changelog

## 0.1.0 (2026-11-27)

First release: three skills, Markdown only.

- `token-rug-check`: rug-pull and honeypot signs for a token on Solana and seven EVM chains, from DexScreener, GoPlus, RugCheck and honeypot.is. Rules from telegram-rug-checker. Picks the trading pair on supported chains only, so fork copies of an Ethereum address (such as PulseChain's) can't take over the check.
- `crypto-cycle-position`: Bitcoin's 200-week average, drawdown from the top, past cycles, the four-year cycle and macro context, from the Cycle Board's published results plus a live price. Marks data older than 7 days as stale.
- No `$` followed by a digit in any `SKILL.md`: Claude Code reads `$0`, `$1`, `$2`... as argument placeholders, so a money example like "$2.10B" reached the agent as "on.10B" in testing. CI now checks for it.
- `post-quantum-readiness`: post-quantum deployments from the Post-Quantum Blockchains map, with sources and review dates. Chains outside the map get primary sources only, no rating.
