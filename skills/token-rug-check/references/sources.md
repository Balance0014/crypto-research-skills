# Data sources for token-rug-check

All four are free and need no API key. Each answers with JSON. Send a plain GET; no headers are required.

## DexScreener: pair, liquidity, market

- By token or pair address (any chain): `https://api.dexscreener.com/latest/dex/tokens/<address>`
- Search by name, ticker or address: `https://api.dexscreener.com/latest/dex/search?q=<text>`

Both return `{ "pairs": [ ... ] }`. If the token lookup returns no pairs, try the search with the address, because a pasted pair address sometimes only shows up there.

**At most 30 pairs per request.** Both endpoints stop at 30 pairs (on 2026-11-27: 30 for PEPE's address, 30 for BONK's, whose RugCheck report lists 1,287 pools, and 30 for a search for "PEPE"). So:

- When exactly 30 pairs come back, the list may be cut off. The card's pool is the deepest of the pairs returned, and its liquidity figure is that one pool's, not the token's total.
- A name or ticker search shows only the first 30 pairs. Tell the user other tokens with the same ticker may exist beyond them.

**Pick one pair, in this order:**

1. Keep only pairs on the eight supported chains below. If the user named a chain, keep only pairs on that chain. Do this first: forks such as PulseChain copy Ethereum token addresses, so the same address can return more copycat pools on the fork than real ones on Ethereum (on 2026-11-27, PEPE's address returned 16 PulseChain pairs and 14 Ethereum pairs).
2. If three or more of the remaining pairs have a price, find their median `priceUsd` and drop pairs priced more than 10x above or below it. One stale pool can throw the market cap off by orders of magnitude.
3. Of the rest, take the pair with the deepest `liquidity.usd`.

If no pair is left after step 1, say which chains the token does trade on and that this skill doesn't cover them.

**Fields used:** `chainId`, `baseToken.address`, `baseToken.symbol`, `pairAddress`, `liquidity.usd`, `volume.h24`, `txns.h24.buys`, `txns.h24.sells`, `priceChange.h24`, `pairCreatedAt` (milliseconds), `marketCap` (fall back to `fdv` and label it FDV), `info.websites[0].url`, `info.socials` (each has `type` and `url`; take the one whose type is `twitter` or `x`).

**Supported chains** (`chainId` → GoPlus chain ID): `ethereum` 1, `bsc` 56, `base` 8453, `polygon` 137, `arbitrum` 42161, `optimism` 10, `avalanche` 43114, and `solana` (its own endpoint).

## GoPlus: contract security

- EVM: `https://api.gopluslabs.io/api/v1/token_security/<chainId>?contract_addresses=<address in lowercase>`
- Solana: `https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=<mint, case as given>`

The answer is `{ "code": ..., "message": ..., "result": { "<address>": { ... } } }`.

| `code` | Meaning |
| --- | --- |
| `1` with a non-empty result | A result |
| `2`, `2021` | No data yet (data syncing, or contract not found). Common for new tokens |
| `4029` | Rate-limited. Wait 30 seconds before calling GoPlus again |
| `5000` or a timeout | Server problem: a failed lookup |
| anything else | A failed lookup |

If a healthy answer has no data and came back fast, it's fine to try once more after a second. Without a key GoPlus allows roughly 30 calls a minute.

Flags come back as strings: `"1"` means yes, `"0"` means no. On Solana most flags are objects like `{"status": "1", "authority": [...]}`: read `status`.

**EVM fields:** `is_honeypot`, `buy_tax`, `sell_tax` (ratios: `0.05` is 5%), `cannot_sell_all`, `is_open_source`, `hidden_owner`, `can_take_back_ownership`, `is_proxy`, `owner_address`, `is_mintable`, `transfer_pausable`, `is_blacklisted`, `slippage_modifiable`, `personal_slippage_modifiable`, `owner_change_balance`, `trading_cooldown`, `selfdestruct`, `holders` (top 10: `address`, `tag`, `is_locked`, `percent` as a ratio), `holder_count`, `total_supply`, `lp_holders` (`address`, `is_locked`, `percent`; holders of the pool's LP tokens, so Uniswap v3 and v4 style pools aren't included), `is_in_cex` (`listed` and `cex_list`: centralized exchanges that list the token).

**Solana fields:** `non_transferable`, `mintable`, `freezable`, `balance_mutable_authority`, `transfer_hook` (a list; non-empty means set), `transfer_fee.current_fee_rate.fee_rate` and `transfer_fee.scheduled_fee_rate[].fee_rate` (ratios), `transfer_fee_upgradable`, `closable`, `metadata_mutable`, `holders` (top 10: `account` is the owner, `token_account` the token account, plus `tag`, `is_locked` and `percent` as a ratio: `0.1040` is 10.4%), `holder_count`, `total_supply`, `metadata.description`.

## RugCheck: Solana only

- Summary (small, works with any fetch tool): `https://api.rugcheck.xyz/v1/tokens/<mint>/report/summary`

Returns `risks`, `score` and `score_normalised` (not used: see rules.md) and `lpLockedPct`: the locked or burned share of the token's liquidity across all its pools, weighted by US-dollar value, 0 to 100. (Checked on 2026-11-27 against the full report for BONK: locked dollars over total dollars in all 1,287 pools gave 21.26%, the same as the summary. The deepest single pool read 0%.)

Optional, only with a shell: the full report at `https://api.rugcheck.xyz/v1/tokens/<mint>/report` adds the rugged flag, insider wallets, creator holdings, the creator's other tokens and the number of LP providers. Its `totalHolders` counts differently from GoPlus (2,118,440 against 1,020,041 for BONK on 2026-11-27); the card uses GoPlus's count only. It can be several megabytes, so filter it, for example:

```text
curl -s https://api.rugcheck.xyz/v1/tokens/<mint>/report | jq '{rugged, totalLPProviders, creatorBalance, creatorTokens: (.creatorTokens // [] | length), graphInsidersDetected, supply: .token.supply, insiderAmounts: [.insiderNetworks[]?.tokenAmount]}'
```

Any answer other than a 2xx with JSON is a failed lookup. If RugCheck rate-limits you (HTTP 429) or times out, wait a minute before trying again.

## honeypot.is: fallback on Ethereum, BSC and Base

`https://api.honeypot.is/v2/IsHoneypot?address=<address>&chainID=<1|56|8453>`

Use it only when GoPlus failed or had no data, and only if the answer's `chain.id` matches the chain you asked for and `simulationSuccess` is `true`. Fields: `honeypotResult.isHoneypot`, `simulationResult.buyTax` and `simulationResult.sellTax` (in percent: `5` is 5%), `contractCode.openSource`.

When this fallback is used, only the sell simulation, the taxes and source verification ran. Say so on the card.
