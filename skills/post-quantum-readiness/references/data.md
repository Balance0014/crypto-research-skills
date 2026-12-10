# Data for post-quantum-readiness

This file is the only place the skill's data addresses are written. To point the skill at new data, change the URLs here.

| Key | URL | Status |
| --- | --- | --- |
| `chain_index` | `https://balance0014.github.io/post-quantum-blockchains/data/chains.csv` | live |
| `chain` | `https://balance0014.github.io/post-quantum-blockchains/data/chains/<id>.json`, with the chain's `id` from `chain_index` in place of `<id>` | live |
| `stage_rules` | `https://balance0014.github.io/post-quantum-blockchains/method/` | live |
| `projects` | `https://raw.githubusercontent.com/Balance0014/post-quantum-blockchains/main/data/projects.json` | live |
| `sources` | `https://raw.githubusercontent.com/Balance0014/post-quantum-blockchains/main/data/sources.json` | live |
| `resources` | `https://raw.githubusercontent.com/Balance0014/post-quantum-blockchains/main/docs/resources.md` | live |
| `submit_project` | `https://github.com/Balance0014/post-quantum-blockchains/issues/new?template=new-project.yml` | live |
| `report_correction` | `https://github.com/Balance0014/post-quantum-blockchains/issues/new?template=correction.yml` | live |
| `site_home` | `https://balance0014.github.io/post-quantum-blockchains/` | live |
| `map_home` | `https://github.com/Balance0014/post-quantum-blockchains` | live |

## What each file holds

**`chain_index`** (CSV, under 100 KB): one row per rated chain, from Bitcoin and Ethereum to post-quantum-native networks. Its first three columns are `id`, `name` and `ticker`, so `curl -s <url> | cut -d, -f1-3` lists every chain; read other columns with a CSV parser, because some fields are quoted and contain commas. Columns this skill uses:

| Column | Meaning |
| --- | --- |
| `id`, `name`, `ticker` | Identity. `id` names the chain's own file. Tickers are not unique |
| `category` | `needs_upgrade` (a mainnet that launched with classical signatures), `native` (post-quantum by default since its genesis) or `pre_mainnet` (testnet or devnet only) |
| `market_cap_rank` | CoinGecko rank, empty when the chain isn't ranked |
| `group` | Old field, kept for existing users: use `category` |
| `stage`, `stage_name` | 0 to 5, see the stage table below |
| `publicly_broken_parameters` | `yes` when keys made before an upgrade use parameters that were later publicly broken; nodes still verify those keys so their coins can move, so coins left on them are at risk |

**`chain`** (JSON, a few KB, one file per chain):

| Field | Meaning |
| --- | --- |
| `stage`, `stage_name.en`, `stage_name.zh` | The stage and its name in English and Chinese |
| `algorithm.en`, `algorithm.zh` | The post-quantum scheme in words, or what exists instead |
| `schemes[]` | Each scheme with its status: `std` NIST standard, `sel` NIST-selected but not final, `var` a variant whose version no outside body has reviewed, `hash` stateful hash-based (NIST SP 800-208), `nonstd` a published scheme outside the NIST and IETF standards, `custom` the project's own construction, `none` |
| `coverage` | Who can use post-quantum signatures today, see the table below |
| `migration` | How existing coins move to post-quantum keys, see the table below; null when the site records none |
| `audit` | Whether the post-quantum code has an outside audit: `audited`, `partial`, `none_found`, `unknown`, or null when there is no post-quantum code |
| `post_quantum_mainnet_since` | The day post-quantum signatures became usable on the current mainnet, or null |
| `basis.en`, `basis.zh`, `basis_source` | The sentence the stage rests on, and its primary source |
| `last_reviewed`, `data_checked` | When a person last reviewed this chain; when the network data was read |
| `page.en`, `page.zh` | The chain's page on the site |
| `category` | As in `chain_index` |
| `attribution` | The credit to show. `text` and `text_zh` are the credit line as plain text: they name the repository as `github.com/Balance0014/post-quantum-blockchains`, the author's handle and X address, as plain text without `https://`. `site`, `repo` and `author` are the full URLs, `handle` the X handle. If `text` lacks the repository address, add `repo` after it |
| `license` | The terms the data is shared under: `name`, `url`, `commercial_use`. Reuse needs the credit |

**`stage_rules`** (HTML): the method page, the authority for what each stage means. The meanings below are copied from it (site version 0.7.0). Name a stage with the chain file's `stage_name`, never with a name from this table or from memory: the site renames stages for display without changing the rules. The names here are the ones the live data uses (checked against `chains.csv` on 2026-12-09, site data version 0.7.7).

| Stage | Name (en / zh) | What it means |
| --- | --- | --- |
| 0 | No public work / 暂无公开进展 | No public post-quantum research, roadmap or proposal from the core developers, the foundation or the main client teams. |
| 1 | Research / 研究 | Research, a roadmap, an open proposal or prototype code from the core developers, the foundation or the main client teams exists, but nothing is merged into the proposal repository yet. Outside contributors' proposals are shown on the timeline and do not set a stage. |
| 2 | Proposal / 提案 | A quantum-related protocol change is merged into the proposal repository (BIP, EIP, ZIP and so on) at Draft status or later. A chain with no public proposal process counts a protocol specification published by its core team. A passing mention of a future quantum measure inside a proposal about something else does not count. |
| 3 | Testnet / 测试网 | On the chain's public testnet, holders can authorize a transfer with a post-quantum signature. |
| 4 | Mainnet opt-in / 主网可选 | On mainnet, holders can choose post-quantum signatures for their funds (on Starknet, through account classes; see rule 3 on the method page). |
| 5 | Mainnet default / 主网默认 | New accounts use post-quantum signatures by default, or transfers require them. |

A chain gets the highest stage that primary sources support on the check date. Stages 3 to 5 need a post-quantum way to authorize spending: hiding public keys or making funds recoverable later is recorded, but caps a chain at stage 2. Plans and target dates are shown and never rated.

| `coverage` | Can holders use it today? |
| --- | --- |
| `default` | Yes. On mainnet, new accounts sign with a post-quantum scheme by default, or every transfer must. |
| `optin` | Yes, if they choose it. On mainnet, holders can choose post-quantum signatures; the default is still classical. |
| `testnet` | Not on mainnet. Only on the chain's public testnet. |
| `none` | No. No post-quantum signing for holders on mainnet or a public testnet. |

| `migration` | Existing coins |
| --- | --- |
| `native` | The current mainnet has signed post-quantum since its genesis block, so there are no classical-key coins to move. |
| `available` | On mainnet today, a holder can move existing coins to post-quantum keys (a new key, account type or address). |
| `testnet` | A way to move existing coins works only on a public testnet. |
| `planned` | A proposal or roadmap describes how existing coins would move; it is not live. |
| `none` | No published way to move existing coins to post-quantum keys. |
| `unknown` | Primary sources and project statements do not settle it. |

**`projects`** (JSON): `snapshot_date` (when the file was first built; entries are re-checked one by one, so date an entry by its own `last_reviewed`) and `projects`, one entry per network that already uses post-quantum cryptography, with more detail per scheme than the chain files. Fields:

| Field | Meaning |
| --- | --- |
| `id`, `name`, `ticker` | Identity |
| `network_status` | `mainnet`, `testnet`, `devnet`, `demo` or `planned` |
| `crypto_uses[]` | Each use: `scheme` (such as ML-DSA-44, Falcon-512, XMSS, SPHINCS+), `family` (lattice, hash-based, multivariate...) and `scope` (what it's used for: transaction signing, opt-in accounts, validity proofs...) |
| `signing_note`, `agility_note`, `milestone_note` | Details |
| `caveat` | Limits and known problems: read it and pass it on |
| `last_reviewed` | Date the entry was last checked against its sources |
| `sources[]` | Source IDs; look each up in `sources` |

**`sources`** (JSON): `sources[]`, each with `id`, `url`, `supports` (which claim it backs) and `source_type`.

**`resources`** (Markdown): standards (FIPS 203, 204, 205) and chain proposals such as Bitcoin's BIP-360 and BIP-361, each with a one-line summary and the date it was checked.
