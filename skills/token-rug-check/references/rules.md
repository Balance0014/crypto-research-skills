# Rules for token-rug-check

These are the rules of [telegram-rug-checker](https://github.com/Balance0014/telegram-rug-checker) (`src/card.js`, with unit tests for each rule), written out in full so an agent can apply them. Everything you need is on this page: you don't need to read the bot's code. The bot and this skill produce the same card, word for word; the last section lists the two things only one side does.

🔴 is a red flag, 🟡 a warning, ✅ a passed check. Lines with other emoji are plain facts and don't count toward the verdict. "N wallet(s)" means singular for 1 and plural otherwise ("1 wallet", "94 wallets"); the same goes for holders, buys, sells, warnings, red flags and checks.

## Line order

Write the lines in the order of this page: missing-data notes, contract checks, top holders, holder count, supply, liquidity lock, RugCheck full-report findings, then the market, project and link lines. Within each section, use the order of its table or list.

## Missing data

- Solana and the RugCheck lookup failed: `⚠️ The RugCheck lookup failed, so the insider and LP-lock checks are missing. Try again in a minute.`
- There's a pair but no contract data at all: `⚠️ The GoPlus lookup failed, so the contract checks are missing. Try again in a minute.` or, for GoPlus codes 2 and 2021, `⚠️ GoPlus has no data on this token yet (common for new tokens), so the contract checks are missing.`
- The honeypot.is fallback answered instead: `⚠️ The GoPlus lookup failed, so only the honeypot.is checks ran (sell simulation, taxes, source verification).` or `⚠️ GoPlus has no data on this token yet, so only the honeypot.is checks ran (sell simulation, taxes, source verification).`

## EVM chains: can you sell, taxes, owner powers

Taxes are ratios (`0.05` is 5%): times 100, rounded to a whole number.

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
| ownership and owner-only switches | see below |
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

- Renounced, and at least one switch above is `1`: one passed check that names them, so the user knows the functions are still in the code: `✅ Ownership renounced, so nobody can use these owner switches: <short names, in table order, joined with ", ">`. Example: `✅ Ownership renounced, so nobody can use these owner switches: pause transfers, blacklist wallets`.
- Renounced, and no switch is `1`: `✅ Ownership renounced, so owner-only functions can't be called`.
- Not renounced: the "Not renounced" column, one line per switch that is `1`.

## Solana

Flags are objects: read `status`. Fees are ratios: times 100, to one decimal place (`0.5%`, `25%`).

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
| the highest scheduled fee is above the current one | Transfer fee is scheduled to rise to X%: 🔴 if over 10%, else 🟡 |
| `transfer_fee_upgradable.status` = 1 | 🔴 The transfer fee can be added or raised later |
| `closable.status` = 1 | 🟡 Mint close authority is set |
| `metadata_mutable.status` = 1 | 🟡 Name and logo can be changed |

RugCheck's own risk list is not used: its entries overlap the checks above, and only rules that can be applied the same way every time go on the card.

## Holders (both)

GoPlus lists only the top 10 holders. Leave out the ones that can't dump on you: entries with `is_locked` = 1, an `address` equal to the pair's own pool (`pairAddress`) or to the zero or a `…dead` burn address, and entries whose `tag` names a DEX pool, LP, locker or burn (`pancake`, `uniswap`, `raydium`, `sushi`, `biswap`, `pool`, `lp`, `lock`, `locker`, `locked`, `burn`, `null`, `dead`). Never leave out an unlabeled wallet. Solana entries carry `account` and `token_account` instead of `address`, so on Solana the pool is left out only when it's locked or tagged.

Add up `percent` of the rest (a ratio on both EVM and Solana, so times 100 for a percentage) and round to a whole number before comparing, so the card never shows "30%" under a rule that starts above 30:

- over 50%: 🔴 Top holders own X% (pool, lockers and burn left out)
- over 30%: 🟡 same text
- over 0%: ✅ same text

**Exchange wallets.** GoPlus often leaves exchange wallets unlabeled, so they count toward this share. When the line is 🟡 or 🔴 and at least one counted wallet has an empty `tag`, add a fact line right under it:

`ℹ️ May include exchange wallets: <n> of <m> have no label (largest <x>%)`

where `<m>` is the number of counted wallets, `<n>` how many of them have no tag, and `<x>` the largest unlabeled one, to one decimal place. On EVM, if `is_in_cex.listed` = 1, append `; GoPlus lists it on <cex_list, joined with ", " and a final " and ">`. Example: `ℹ️ May include exchange wallets: 9 of 9 have no label (largest 11.9%); GoPlus lists it on Binance and Coinbase`. The warning itself stays: nothing in the data proves a wallet belongs to an exchange.

Then the facts:

- `👥 <holder_count> holders (GoPlus)`. Always GoPlus's `holder_count`, on every chain, and say so on the line. Other sources count differently (on 2026-11-27 RugCheck counted 2,118,440 BONK holders against GoPlus's 1,020,041), so never mix them.
- `🪙 Supply <total_supply>`: one decimal for trillions and billions, none below, with a trailing `.0` dropped (`420.7T`, `88T`, `1.2B`, `350M`).

## Liquidity lock

Each reading names what it measured, so the user can tell a figure for one pool from a figure for all of them. Round it to a whole number before comparing.

**Solana:** the locked or burned share of the token's liquidity across **all** its pools, weighted by US-dollar value: RugCheck's summary `lpLockedPct`. (The full report gives the same number: for each market with a numeric `lp.lpLockedPct` and a dollar value `lp.quoteUSD` + `lp.baseUSD` above 0, weight its `lpLockedPct` by that value. Fetched at the same moment for BONK on 2026-11-27, the two agreed to 13 decimal places.) GoPlus's Solana LP data is not used, since it can call a burned pool unlocked.

- 90% or more: `✅ Liquidity X% locked or burned · all pools, by value (RugCheck)`
- 50% to 89%: `🟡 Only X% of the liquidity is locked or burned · all pools, by value (RugCheck)`
- under 50%, by `totalLPProviders` (the number of wallets providing liquidity, from the full report):
  - 1 to 9: `🔴 Most liquidity is unlocked and held by N wallet(s), so it can be pulled`
  - 10 or more: a fact line, because liquidity spread across many providers is normal for older tokens: `🔓 Liquidity X% locked or burned · all pools, by value (RugCheck); LP spread across N wallets` (at 0%: `🔓 No liquidity locked or burned · all pools, by value (RugCheck); LP spread across N wallets`). It doesn't count toward the verdict, but it is still a liquidity-lock reading.
  - missing or 0 (or no full report): `🟡 Only X% of the liquidity is locked or burned · all pools, by value (RugCheck)` (at 0%: `🟡 None of the liquidity is locked or burned · all pools, by value (RugCheck)`)

**EVM:** from GoPlus `lp_holders`, the holders of the pool's LP tokens. An LP holder is safe when `is_locked` = 1, or its address is a zero or `…dead` burn address, or it's the token's own contract and ownership is renounced. Add up the safe holders' `percent` (times 100) and round. Uniswap v3 and v4 style pools issue no LP tokens, so they aren't in this reading.

- 90% or more: `✅ Liquidity X% locked or burned · LP-token pools (GoPlus)`
- else, if the largest unsafe holder has 50% or more (rounded): `🔴 X% of liquidity is in one unlocked wallet, so it can be pulled`
- else: `🟡 Only X% of the liquidity is locked or burned · LP-token pools (GoPlus)` (at 0%: `🟡 None of the liquidity is locked or burned · LP-token pools (GoPlus)`)

With no `lp_holders` (EVM) or no lock figure (Solana), there is no liquidity-lock reading, so the card can't be green.

## RugCheck full report (Solana, shell only)

In this order, when the full report answered:

- `rugged` true: 🔴 RugCheck marks this token as rugged
- Insiders. N = `graphInsidersDetected`; share = sum of `insiderNetworks[].tokenAmount` ÷ `token.supply` × 100 (0 if there's no supply), compared unrounded and shown as a whole number. `(N wallets)` below appears only when N is over 1.
  - over 100% (networks overlap): `🟡 Linked insider networks (N wallets) overlap, so their share of supply can't be measured`
  - 20% or more: 🔴, 5% or more: 🟡, with `One linked insider wallet holds X% of supply` when N is 1, else `Linked insider wallets hold X% of supply (N wallets)`
  - otherwise, if N is over 0: `👀 N linked insider wallet(s), X% of supply`, with X to one decimal place
- Creator. Share = `creatorBalance` ÷ `token.supply` × 100 (both are raw units, so no decimals step), rounded to one decimal place. 0.1% or more: `🟡 Creator still holds X% of supply`. Under 0.1%: no line; creators often keep a dust balance, and a warning for it would only inflate the count. With no supply figure, any balance over 0 gives `🟡 Creator still holds tokens`.
- More than one entry in `creatorTokens`: `🧬 Creator has launched N tokens`

If no line at all has been written by this point: `⚠️ Not enough data on this token yet (very new, or DexScreener has no trading pair for it).`

## Market, project and links

- `💧 <liquidity> liquidity · 24h vol <volume> · <buys> buy(s) / <sells> sell(s) · 24h <change>%`, leaving out any part DexScreener didn't return. Money, with a dollar sign: two decimals for trillions and billions, one for millions, none below (1.50B, 23.8M, 219K). The 24h change is a whole number with a `+` when positive, and is left out at ±10,000% or more (almost always a stale pool).
- `📋 Project says: "<description>" (unverified)`, from GoPlus `metadata.description` or else DexScreener `info.description`, cut at 140 characters with `…`.
- `🔗 Site <url> · X <url>`: the first website, and the social whose `type` is `twitter` or `x` (or whose URL is on twitter.com or x.com).

## Head and verdict

Head line: `$<SYMBOL> (<Chain>) · pool age <age> · mcap <market cap>`. Pool age from `pairCreatedAt`: whole days (`1322d`), whole hours under a day (`5h`), or `<1h`. Use `FDV <fdv>` when there's no market cap. With no symbol, use the address's first six characters and `…`.

Verdict line, first match wins:

1. Any red flag: `🔴 High risk · N red flag(s)`, plus ` + N warning(s)` if any.
2. Any warning: `🟡 Caution · N warning(s)`.
3. Only the honeypot.is fallback ran: `⚠️ Only the honeypot, tax and source-code checks ran (backup source). Check again later for the full list.`
4. At least two passed checks, a trading pair, a liquidity-lock reading and contract data from GoPlus (and, on Solana, the RugCheck lookup didn't fail): `🟢 No alarms raised · N checks passed`. Never "safe".
5. Contract data came back, but rule 4 isn't met: `⚠️ No red flags, but too few checks ran or passed to call it clean (new token, no liquidity-lock data, or a source didn't answer). Don't read this as safe.`
6. No contract data, but a pair: `⚠️ The contract checks are missing. Don't read this as safe.`
7. No pair: `⚠️ Token not found. The address may be wrong, or DexScreener has no trading pair for it.`

Footer: `Data from <sources used, in the order GoPlus, honeypot.is, RugCheck, DexScreener, joined with ", " and a final " and ">. Not a prediction and not financial advice.`

## What the rules don't cover

Contract checks can't see a team that walks away, holders who dump a clean token, wash trading, or off-chain promises. Say so if the user treats a green card as a guarantee.

## The bot and this skill

The rules above are one rule set: a change goes into the bot (with a test) and into this page together. Two things differ by design:

- **Check time.** The skill adds the time of the check to the footer (`Data from …, 2026-11-27 11:10 UTC.`), because an agent's answer carries no timestamp; a Telegram message does.
- **Watch memory.** The bot can also say its own watch saw a token's liquidity disappear earlier. A skill has no memory between conversations, so it never writes that line.
