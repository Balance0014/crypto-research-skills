---
name: post-quantum-readiness
description: Report how far a blockchain is on post-quantum (quantum-resistant) cryptography, from the open, source-checked Post-Quantum Blockchains map. For each network it gives the scheme (ML-DSA, Falcon, SPHINCS+/SLH-DSA, XMSS, WOTS+ and others), whether it is on by default, opt-in, a demo or testnet only, its limits, primary sources and the date it was last checked. Use when the user asks whether a coin or chain is quantum-safe or quantum-resistant, which blockchains already use post-quantum signatures, or what Bitcoin, Ethereum and other large chains are doing about quantum computers. Not a security rating and not a price signal.
license: MIT
metadata:
  author: Balance Zhao
  version: "0.1.2"
  source: https://github.com/Balance0014/crypto-research-skills
  data-from: https://github.com/Balance0014/post-quantum-blockchains
---

# Post-quantum readiness

Answer "how far is this chain on post-quantum security?" from the [Post-Quantum Blockchains map](https://github.com/Balance0014/post-quantum-blockchains): a maintained list of networks that use post-quantum cryptography, where every claim has a public primary source and every entry shows when it was last checked.

## Ground rules

- **Not a security rating and not a price signal.** Say what is deployed, where, since when and with which limits. Don't call a chain "safe", "the most secure" or "a good investment", and don't predict when quantum computers will break today's signatures.
- **Live is not the same as planned.** Keep "on mainnet by default", "opt-in", "demo", "testnet" and "proposed" apart. A roadmap date is a plan.
- **Sources and dates on every claim.** Give the entry's `last_reviewed` date and link its sources. If an entry was last checked more than 90 days ago, say it may have changed.
- **Pass the caveats on.** Each entry has a `caveat`: known breaks, default settings, things that aren't what they sound like. Include it.
- **Quote, don't invent.** Use only what the files you fetched say. If something isn't there, say it isn't in the map.

## How to fetch

Every URL this skill uses is in [references/data.md](references/data.md), and nowhere else. The files are JSON and Markdown on raw.githubusercontent.com (about 20 KB each). Prefer a fetch that shows the raw file (`curl -s <url>` in a shell); with a summarizing web-fetch tool, ask for the exact entry and fields.

## Modes

Read the `major_chain_tracker` row in data.md first.

- **Map-only mode** (its status is `not published`): rate nothing outside the map.
- **Tracker mode** (it has a URL and the status `live`): for chains the tracker covers, also report the tracker's stage, using the stage definitions from `major_chain_tracker_rules`.

## Steps

1. **Find the chain.** Fetch `projects` and match the user's chain by `name`, `ticker` or `id`, ignoring case. If the user asks a general question ("which chains use Falcon?", "which ones are post-quantum by default?"), filter all entries instead.
2. **If it's in the map**, report:
   - **Status.** Work it out the way the map's charts do. Not on mainnet if `network_status` isn't `mainnet` (say which: testnet, devnet, demo, planned). Opt-in or demo if every use, other than validity proofs, has "opt-in" or "demonstration" in its `scope`. Otherwise it's on the default transaction path.
   - **What it uses.** Each `crypto_uses` entry: scheme, family, scope. STARK validity proofs prove state; they don't sign transactions, so say that if they're listed.
   - **Notes and limits.** `signing_note`, `agility_note`, `milestone_note` where relevant, and the `caveat` in full.
   - **Checked.** `last_reviewed`, and 2 or 3 key sources: look the IDs up in `sources` and link the URLs.
3. **If it isn't in the map** (for example Bitcoin, Ethereum, Solana):
   - In tracker mode, if the tracker covers the chain: give its `stage` and `stage_label` with the definition from the rules file, `holder_can_use_today`, `latest_step` with its date, and the milestones' source links.
   - Otherwise: say the chain isn't in the map, which lists networks that already use post-quantum cryptography, and that no stage is assigned. Then give the primary sources: first any entries for that chain in `resources` (with the date each was checked), then where the chain publishes protocol changes, from [references/primary-sources.md](references/primary-sources.md). You may open those sources and summarize what they say, with numbers, statuses, dates and links, but keep it labelled as "what the sources say", not a rating.
4. **Close** with one line pointing to the map, and, if the user represents a project that's missing or wrong, the `submit_project` or `report_correction` link.

## Answer format (chain in the map)

```text
<Name> (<TICKER>) · <status in words> · checked <last_reviewed>

Uses: <scheme> (<family>) for <scope>; ...
<one or two sentences from the notes>
Limits: <caveat>

Sources: <link>, <link>
From the Post-Quantum Blockchains map (github.com/Balance0014/post-quantum-blockchains), data as of <snapshot_date>. Not a security rating or a price signal.
```

## Answer format (chain not in the map, map-only mode)

```text
<Chain> isn't in the Post-Quantum Blockchains map, which lists networks that already use post-quantum cryptography. No stage is assigned.

What the primary sources show:
- <proposal number and title>: <status as the source states it>, <date>. <one line on what it does and doesn't do>. <link>
- ...

<one line: what is live today vs. only proposed, as the sources state it>
Sources checked <date>. Not a security rating or a price signal.
```

Keep answers short. Offer the full source list if the user wants it.

## Timing and buy or sell questions

"Should I buy QRL because it's quantum-resistant?", "will quantum news pump this coin?", "is it time to sell my Bitcoin before quantum computers arrive?":

- Say plainly that you don't give buy or sell advice and don't judge timing. Post-quantum status says nothing about price.
- Then give the facts in the usual format: what is deployed, where, since when, with its limits and sources.
