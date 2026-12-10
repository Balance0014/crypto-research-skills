---
name: post-quantum-readiness
description: Report how far a blockchain is on post-quantum (quantum-resistant) cryptography, from the open, source-checked Post-Quantum Blockchains tracker. For each rated chain, from Bitcoin and Ethereum to post-quantum-native networks, it gives the stage from 0 (no public work) to 5 (mainnet default), whether holders can use post-quantum signatures today, the scheme (ML-DSA, Falcon, SPHINCS+/SLH-DSA, XMSS and others), the evidence with its primary source, the review date and the chain's page. Use when the user asks whether a coin or chain is quantum-safe or quantum-resistant, which blockchains already use post-quantum signatures, or what Bitcoin, Ethereum and other large chains are doing about quantum computers. Not a security rating and not a price signal.
license: MIT
metadata:
  author: Balance Zhao
  version: "0.1.6"
  source: https://github.com/Balance0014/crypto-research-skills
  data-from: https://balance0014.github.io/post-quantum-blockchains/
---

# Post-quantum readiness

Answer "how far is this chain on post-quantum security?" from [Post-Quantum Blockchains](https://balance0014.github.io/post-quantum-blockchains/): an open tracker that rates each listed chain on a stage from 0 to 5, from primary sources, and shows when each chain was last reviewed.

## Ground rules

- **Not a security rating and not a price signal.** A stage says what holders can use today and what has been proposed, nothing more. Don't call a chain "safe", "the most secure" or "a good investment", and don't predict when quantum computers will break today's signatures.
- **Live is not the same as planned.** Keep mainnet, testnet and proposal apart. Plans and target dates are never rated; a roadmap date is a plan.
- **Sources and dates on every claim.** Give the chain's `last_reviewed` date and its `basis_source`. If a chain was last reviewed more than 90 days ago, say it may have changed.
- **Say exactly what is broken.** When the evidence mentions a break, name the parameter set it applies to and say which parameters are in use now and whether those have public analysis, as the file states it. Say a whole scheme is broken only if the file says so.
- **Credit the data.** The data may be reused with credit, under the license each chain file names in `license`: end every rated answer with the chain's page and its `attribution.text` (`text_zh` in Chinese), as written. The credit must carry the repository address; if the text lacks it, add the `repo` URL after it.
- **Quote, don't invent.** Use only what the files you fetched say. If something isn't there, say it isn't in the data.

## How to fetch

Every URL this skill uses is in [references/data.md](references/data.md), and nowhere else, together with what each field means. The index is a CSV of under 100 KB, each chain's file is a JSON of a few KB, and the other files are JSON and Markdown of about 20 KB. Prefer a fetch that shows the raw file (`curl -s <url>` in a shell); with a summarizing web-fetch tool, ask for the exact row and fields.

## Steps

1. **Find the chain.** Fetch `chain_index` and match the user's chain by `id`, `name` or `ticker`, ignoring case. Tickers are not unique (two chains use QTC): if more than one row matches, list them with their names and ask which one. If the index can't be fetched, say the stage data couldn't be read, give no stage, and go to step 4.
2. **Read its file.** Fetch `chain` with the row's `id` and report:
   - **Stage.** `stage` of 5 and the file's `stage_name` (`.zh` when answering in Chinese), word for word, with that stage's meaning from the stage table in data.md.
   - **Holders today.** What `coverage` means for them, and what `migration` means for coins they already hold (leave it out when it's null).
   - **What it uses.** `algorithm`, and each scheme's status from `schemes` in words (NIST standard, NIST-selected, unreviewed variant, own construction...).
   - **Why this stage.** `basis` in full, then `basis_source`.
   - **Checked.** `last_reviewed`.
   - If the chain's row in `chain_index` has `publicly_broken_parameters` = `yes`, keep the part of `basis` that says which parameters new keys use now and which older keys use parameters that were later broken, and so where the risk is: don't shorten it.
   - If the chain is also in `projects`, add its `caveat` as "Limits", with that entry's own `last_reviewed`. Never date it with the file's `snapshot_date`: entries are re-checked one by one, so the file date can be older than the entry.
3. **General questions** ("which chains use Falcon?", "which ones are post-quantum by default?"): filter `projects` as the list of networks that already use post-quantum cryptography, and give each one's stage from `chain_index`. For a question about stages ("which large chains can holders protect on mainnet today?"), filter `chain_index` by `stage` and `category` and say how many rows matched out of how many.
4. **If the chain isn't in `chain_index`**: say it isn't among the chains Post-Quantum Blockchains rates, so no stage is assigned. Then give the primary sources: first any entries for that chain in `resources` (with the date each was checked), then where the chain publishes protocol changes, from [references/primary-sources.md](references/primary-sources.md). You may open those sources and summarize what they say, with numbers, statuses, dates and links, but keep it labelled as "what the sources say", not a rating.
5. **Close** with the chain's `page` (`.zh` in Chinese) and the credit, and, if the user represents a project that's missing or wrong, the `submit_project` or `report_correction` link.

## Answer format (rated chain)

```text
<one sentence that answers the question from coverage: yes by default / yes, if holders opt in / only on testnet / not yet>

<Name> (<TICKER>) · stage <stage> of 5, <stage_name> · reviewed <last_reviewed>

Stage <stage> means: <the stage's meaning from data.md>
Holders today: <what coverage means>. Coins already held: <what migration means>.
Uses: <algorithm> (<scheme status in words>; leave the brackets out when `schemes` is only `none`)
Why this stage: <basis>
Source: <basis_source>
Limits: <caveat from projects, only if the chain is there> (reviewed <that entry's last_reviewed>)

Chain page: <page>
<attribution.text>. Not a security rating or a price signal.
```

## Answer format (chain not rated)

```text
<Chain> isn't among the chains Post-Quantum Blockchains rates, so no stage is assigned.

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
- Then give the facts in the usual format: the stage, what holders can use today, the evidence and its source.
