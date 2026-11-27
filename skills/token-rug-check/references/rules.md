# Rules for token-rug-check

These are the rules of [telegram-rug-checker](https://github.com/Balance0014/telegram-rug-checker) (`src/card.js`), written out so an agent can apply them. 🔴 is a red flag, 🟡 a warning, ✅ a passed check. Lines with other emoji are plain facts and don't count toward the verdict.

Round every percentage to a whole number **before** comparing it, so the card never shows "30%" under a rule that starts above 30.

## Missing data comes first

- Solana and the RugCheck lookup failed: `⚠️ The RugCheck lookup failed, so the insider and LP-lock checks are missing.`
- There's a pair but no GoPlus result: `⚠️ The GoPlus lookup failed, so the contract checks are missing.` or, for codes 2 and 2021, `⚠️ GoPlus has no data on this token yet (common for new tokens), so the contract checks are missing.`
- honeypot.is was used instead: `⚠️ Only the honeypot.is checks ran (sell simulation, taxes, source verification).`

## EVM chains: can you sell, taxes, owner powers

| Field | Result |
| --- | --- |
| `is_honeypot` = 1 | 🔴 Honeypot: buys go through, sells fail |
| `is_honeypot` = 0 | ✅ Not flagged as a honeypot (✅ Sell simulation passed, if from honeypot.is) |
| buy or sell tax over 10% | 🔴 High tax: buy X% / sell Y% |
| buy or sell tax over 0% | 🟡 Tax: buy X% / sell Y% |
| `cannot_sell_all` = 1 | 🔴 You can't sell your whole balance at once |
| `is_open_source` = 0 | 🔴 Contract source is not verified |
| `hidden_owner` = 1 | 🔴 Hidden owner |
| `can_take_back_ownership` = 1 | 🔴 Owner can reclaim ownership after renouncing |
| `is_proxy` = 1 | 🟡 Upgradeable proxy: the contract code can be changed |
| `selfdestruct` = 1 | 🔴 Contract can self-destruct |

**Renounced ownership.** Ownership counts as renounced when `owner_address` is the zero address (`0x000…000`) or a `…dead` burn address, **and** there is no hidden owner, no reclaimable ownership and no proxy. Then add ✅ Ownership renounced, so owner-only functions can't be called, and skip the owner-only rules below, since nobody can use them.

Owner-only rules (only when ownership is **not** renounced):

| Field | Result |
| --- | --- |
| `is_mintable` = 1 | 🟡 Owner can mint more tokens |
| `transfer_pausable` = 1 | 🟡 Transfers can be paused |
| `is_blacklisted` = 1 | 🟡 Owner can blacklist wallets, and a blacklisted wallet can't sell |
| `slippage_modifiable` = 1 | 🔴 Tax can be changed at any time |
| `personal_slippage_modifiable` = 1 | 🔴 Tax can be changed for a single wallet |
| `owner_change_balance` = 1 | 🔴 Owner can change balances |
| `trading_cooldown` = 1 | 🟡 Cooldown between trades |

## Solana

| Field | Result |
| --- | --- |
| `non_transferable` = 1 | 🔴 Token is non-transferable: it can't be sold |
| `mintable.status` = 1 | 🟡 Mint authority still active |
| `mintable.status` = 0 | ✅ Mint authority revoked |
| `freezable.status` = 1 | 🔴 Freeze authority active: your tokens can be frozen |
| `balance_mutable_authority.status` = 1 | 🔴 Balances can be changed |
| `transfer_hook` not empty | 🔴 Transfer hook set: a program runs on every transfer and can block sells |
| current transfer fee over 10% | 🔴 High transfer fee: X% on every transfer, sells included |
| current transfer fee over 0% | 🟡 Transfer fee: X% on every transfer |
| a scheduled fee higher than the current one | 🟡 Transfer fee is scheduled to rise to X% (🔴 if over 10%) |
| `transfer_fee_upgradable.status` = 1 | 🔴 The transfer fee can be added or raised later |
| `closable.status` = 1 | 🟡 Mint close authority is set |
| `metadata_mutable.status` = 1 | 🟡 Name and logo can be changed |

**RugCheck summary risks** (Solana): list each `danger` risk as 🔴 and each `warn` risk as 🟡, using RugCheck's own `name`, prefixed with "RugCheck:". Skip a RugCheck risk that repeats a GoPlus finding already on the card (for example "Mutable metadata" when "Name and logo can be changed" is already there) or the liquidity-lock reading below.

## Holders (both)

GoPlus lists only the top 10 holders. Leave out the ones that can't dump on you: the pair's own pool (`pairAddress`), entries with `is_locked` = 1, the zero and `…dead` burn addresses, and entries whose `tag` names a DEX pool, LP, locker or burn (`pancake`, `uniswap`, `raydium`, `sushi`, `biswap`, `pool`, `lp`, `lock`, `locker`, `locked`, `burn`, `null`, `dead`). Never leave out an unlabeled wallet.

Add up `percent` of the rest (times 100 for a percentage) and round:

- over 50%: 🔴 Top holders own X% (pool, lockers and burn left out)
- over 30%: 🟡 same text
- over 0%: ✅ same text

Then the facts: `👥 <holder_count> holders` and `🪙 Supply <total_supply>` (as 420.7T, 88.0T, 1.2B).

## Liquidity lock

**Solana:** use RugCheck's `lpLockedPct` only (GoPlus's Solana LP data can call a burned pool unlocked). Round it.

- 90% or more: ✅ Liquidity X% locked or burned
- 50% to 89%: 🟡 Only X% of the liquidity is locked or burned
- under 50%: 🟡 Only X% of the liquidity is locked or burned (or "None of the liquidity is locked or burned" at 0%). With the full report from a shell: 🔴 Most liquidity is unlocked and held by N wallets, so it can be pulled, when `totalLPProviders` is 1 to 9; a plain fact line `🔓 … LP spread across N wallets` when it's 10 or more (normal for older tokens).

**EVM:** from GoPlus `lp_holders`. An LP holder is safe when `is_locked` = 1, or its address is a zero or `…dead` burn address, or it's the token's own contract and ownership is renounced. Add up the safe holders' `percent` (times 100) and round.

- 90% or more: ✅ Liquidity X% locked or burned
- else, if one unsafe holder has 50% or more: 🔴 X% of liquidity is in one unlocked wallet, so it can be pulled
- else: 🟡 Only X% of the liquidity is locked or burned

With no `lp_holders` (EVM) or no `lpLockedPct` (Solana), there is no liquidity-lock reading, so the card can't be green.

## Optional, Solana full report (shell only)

- `rugged` true: 🔴 RugCheck marks this token as rugged
- Insider share = sum of `insiderNetworks[].tokenAmount` ÷ `token.supply` × 100. Over 100% (overlapping networks): 🟡 Linked insider networks overlap, so their share of supply can't be measured. 20% or more: 🔴 Linked insider wallets hold X% of supply. 5% or more: 🟡 same. Otherwise, if any insiders: a fact line `👀 N linked insider wallets, X% of supply`.
- `creatorBalance` over 0: 🟡 Creator still holds tokens

## What the rules don't cover

Contract checks can't see a team that walks away, holders who dump a clean token, wash trading, or off-chain promises. Say so if the user treats a green card as a guarantee.
