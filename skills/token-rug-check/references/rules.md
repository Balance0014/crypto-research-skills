# Rules for token-rug-check

These are the rules of [telegram-rug-checker](https://github.com/Balance0014/telegram-rug-checker) (`src/card.js`), written out in full so an agent can apply them. Everything you need is on this page: you don't need to read the bot's code. Where this skill counts differently from the bot, the last section says so.

🔴 is a red flag, 🟡 a warning, ✅ a passed check. Lines with other emoji are plain facts and don't count toward the verdict.

Round every percentage to a whole number **before** comparing it, so the card never shows "30%" under a rule that starts above 30. The exceptions are rules that compare at one decimal place; they say so.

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

### Owner-only switches

| Field | Not renounced | Short name when renounced |
| --- | --- | --- |
| `is_mintable` = 1 | 🟡 Owner can mint more tokens | mint more tokens |
| `transfer_pausable` = 1 | 🟡 Transfers can be paused | pause transfers |
| `is_blacklisted` = 1 | 🟡 Owner can blacklist wallets, and a blacklisted wallet can't sell | blacklist wallets |
| `slippage_modifiable` = 1 | 🔴 Tax can be changed at any time | change the tax |
| `personal_slippage_modifiable` = 1 | 🔴 Tax can be changed for a single wallet | set one wallet's tax |
| `owner_change_balance` = 1 | 🔴 Owner can change balances | change balances |
| `trading_cooldown` = 1 | 🟡 Cooldown between trades | set a trade cooldown |

**Renounced ownership.** Ownership counts as renounced when `owner_address` is the zero address (`0x000…000`) or a `…dead` burn address, **and** there is no hidden owner, no reclaimable ownership and no proxy.

- Renounced, and at least one switch above is `1`: one passed check that names them, so the user knows the functions are still in the code: `✅ Ownership renounced, so nobody can use these owner switches: <short names, in table order, joined with commas>`. Example: `✅ Ownership renounced, so nobody can use these owner switches: pause transfers, blacklist wallets`.
- Renounced, and no switch is `1`: `✅ Ownership renounced, so owner-only functions can't be called`.
- Not renounced: apply the "Not renounced" column, one line per switch that is `1`.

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

GoPlus lists only the top 10 holders. Leave out the ones that can't dump on you: the pair's own pool (`pairAddress`), entries with `is_locked` = 1, the zero and `…dead` burn addresses, and entries whose `tag` names a DEX pool, LP, locker or burn (`pancake`, `uniswap`, `raydium`, `sushi`, `biswap`, `pool`, `lp`, `lock`, `locker`, `locked`, `burn`, `null`, `dead`). Never leave out an unlabeled wallet. On Solana a holder's address is in `account` (owner) and `token_account`; compare both with `pairAddress`.

Add up `percent` of the rest (a ratio on both EVM and Solana, so times 100 for a percentage) and round:

- over 50%: 🔴 Top holders own X% (pool, lockers and burn left out)
- over 30%: 🟡 same text
- over 0%: ✅ same text

**Exchange wallets.** GoPlus often leaves exchange wallets unlabeled, so they count toward this share. When the line is 🟡 or 🔴 and at least one counted wallet has an empty `tag`, add a fact line right under it:

`ℹ️ May include exchange wallets: <n> of <m> have no label (largest <x>%)`

where `<m>` is the number of counted wallets, `<n>` how many of them have no tag, and `<x>` the largest unlabeled one, to one decimal place. On EVM, if `is_in_cex.listed` = 1, append `; GoPlus lists it on <cex_list, joined with commas and "and">`. Example: `ℹ️ May include exchange wallets: 9 of 9 have no label (largest 11.9%); GoPlus lists it on Binance and Coinbase`. The warning itself stays: nothing in the data proves a wallet belongs to an exchange.

Then the facts:

- `👥 <holder_count> holders (GoPlus)`. Always GoPlus's `holder_count`, on every chain, and say so on the line. Other sources count differently (see the last section), so never mix them.
- `🪙 Supply <total_supply>` (as 420.7T, 88.0T, 1.2B).

## Liquidity lock

Each reading names what it measured, so the user can tell a figure for one pool from a figure for all of them.

**Solana:** use RugCheck's summary `lpLockedPct` only (GoPlus's Solana LP data can call a burned pool unlocked). It is the locked or burned share of the token's liquidity across **all** its pools, weighted by US-dollar value. Round it, and end the line with ` · all pools, by value (RugCheck)`.

- 90% or more: `✅ Liquidity X% locked or burned · all pools, by value (RugCheck)`
- 50% to 89%: `🟡 Only X% of the liquidity is locked or burned · all pools, by value (RugCheck)`
- under 50%: it depends on `totalLPProviders`, the number of wallets providing liquidity, which only the full report has (see the optional section):
  - no full report, or `totalLPProviders` missing or 0: `🟡 Only X% of the liquidity is locked or burned · all pools, by value (RugCheck)` (at 0%: `🟡 None of the liquidity is locked or burned · …`)
  - 1 to 9: `🔴 Most liquidity is unlocked and held by N wallet(s), so it can be pulled`
  - 10 or more: a fact line instead of the warning, because liquidity spread across many providers is normal for older tokens: `🔓 Liquidity X% locked or burned · all pools, by value (RugCheck); LP spread across N wallets` (at 0%: `🔓 No liquidity locked or burned · …; LP spread across N wallets`). It doesn't count toward the verdict, but it is still a liquidity-lock reading.

**EVM:** from GoPlus `lp_holders`, the holders of the pool's LP tokens. An LP holder is safe when `is_locked` = 1, or its address is a zero or `…dead` burn address, or it's the token's own contract and ownership is renounced. Add up the safe holders' `percent` (times 100), round, and end the line with ` · LP-token pools (GoPlus)`. Uniswap v3 and v4 style pools issue no LP tokens, so they aren't in this reading.

- 90% or more: `✅ Liquidity X% locked or burned · LP-token pools (GoPlus)`
- else, if one unsafe holder has 50% or more: `🔴 X% of liquidity is in one unlocked wallet, so it can be pulled`
- else: `🟡 Only X% of the liquidity is locked or burned · LP-token pools (GoPlus)`

With no `lp_holders` (EVM) or no `lpLockedPct` (Solana), there is no liquidity-lock reading, so the card can't be green.

## Optional, Solana full report (shell only)

- `rugged` true: 🔴 RugCheck marks this token as rugged
- Insider share = sum of `insiderNetworks[].tokenAmount` ÷ `token.supply` × 100. Over 100% (overlapping networks): 🟡 Linked insider networks overlap, so their share of supply can't be measured. 20% or more: 🔴 Linked insider wallets hold X% of supply. 5% or more: 🟡 same. Otherwise, if any insiders: a fact line `👀 N linked insider wallets, X% of supply`.
- Creator share = `creatorBalance` ÷ `token.supply` × 100 (both are in raw units, so no decimals step), compared at one decimal place. 0.1% or more: `🟡 Creator still holds X% of supply`. Under 0.1%: no line. Creators often keep a leftover dust balance, and a warning for it would only inflate the count.
- `totalLPProviders`: used by the liquidity-lock rule above.

## What the rules don't cover

Contract checks can't see a team that walks away, holders who dump a clean token, wash trading, or off-chain promises. Say so if the user treats a green card as a guarantee.

## Where this skill differs from telegram-rug-checker

The verdict rules are the bot's. These readings differ, so the card works with any fetch tool and says where each number comes from:

| Reading | This skill | The bot | Example, BONK on 2026-11-27 |
| --- | --- | --- | --- |
| Holder count | GoPlus `holder_count` on every chain | RugCheck's `totalHolders` on Solana when it has the full report | GoPlus 1,020,041; RugCheck 2,118,440 |
| Solana liquidity lock | RugCheck summary: all pools, by value | Full report: only the pool with the most liquidity | 21% (all 1,287 pools); 0% (the deepest pool) |
| Creator still holds tokens | Only at 0.1% of supply or more | Any balance | 146,082 BONK, about 0.0000002% of supply: no line here, a warning in the bot |
| Renounced owner, exchange wallets | Names the switches nobody can use, and notes unlabeled wallets may be exchanges | Neither line | Card text only; the counts don't change |
