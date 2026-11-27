# Data for post-quantum-readiness

This file is the only place the skill's data addresses are written. To point the skill at new data, change the URLs here.

| Key | URL | Status |
| --- | --- | --- |
| `projects` | `https://raw.githubusercontent.com/Balance0014/post-quantum-blockchains/main/data/projects.json` | live |
| `sources` | `https://raw.githubusercontent.com/Balance0014/post-quantum-blockchains/main/data/sources.json` | live |
| `resources` | `https://raw.githubusercontent.com/Balance0014/post-quantum-blockchains/main/docs/resources.md` | live |
| `major_chain_tracker` | none | not published |
| `major_chain_tracker_rules` | none | not published |
| `submit_project` | `https://github.com/Balance0014/post-quantum-blockchains/issues/new?template=new-project.yml` | live |
| `report_correction` | `https://github.com/Balance0014/post-quantum-blockchains/issues/new?template=correction.yml` | live |
| `map_home` | `https://github.com/Balance0014/post-quantum-blockchains` | live |

`major_chain_tracker` is a stage-by-stage tracker for the largest chains (Bitcoin, Ethereum and so on). While its status is `not published`, the skill runs in **map-only mode**: it rates nothing outside the map. Once a URL and the status `live` are filled in, the skill switches to **tracker mode** for chains the tracker covers.

## What each file holds

**`projects`** (JSON): `snapshot_date` and `projects`, one entry per network that already uses post-quantum cryptography. Fields:

| Field | Meaning |
| --- | --- |
| `id`, `name`, `ticker` | Identity |
| `network_status` | `mainnet`, `testnet`, `devnet`, `demo` or `planned` |
| `consensus` | Consensus type |
| `crypto_uses[]` | Each use: `scheme` (such as ML-DSA-44, Falcon-512, XMSS, SPHINCS+), `family` (lattice, hash-based, multivariate...) and `scope` (what it's used for: transaction signing, opt-in accounts, validity proofs...) |
| `chart_cryptography`, `chart_agility`, `chart_note` | Short labels used on the map's charts |
| `timeline_year`, `timeline_milestone`, `milestone_note` | The milestone shown on the timeline, and what it does and doesn't mean |
| `signing_note`, `agility_note`, `consensus_note` | Details |
| `caveat` | Limits and known problems: read it and pass it on |
| `last_reviewed` | Date the entry was last checked against its sources |
| `sources[]` | Source IDs; look each up in `sources` |

**`sources`** (JSON): `sources[]`, each with `id`, `url`, `supports` (which claim it backs) and `source_type`.

**`resources`** (Markdown): standards (FIPS 203, 204, 205) and chain proposals such as Bitcoin's BIP-360 and BIP-361, each with a one-line summary and the date it was checked.

**`major_chain_tracker`** (JSON, once published): one entry per chain with `stage`, `stage_label`, `holder_can_use_today`, `latest_step` (`date`, `text`) and `milestones[]` (`name`, `status`, `date`, `source_url`, `verified`). **`major_chain_tracker_rules`** (Markdown) defines the stages; quote the stage definition from there, never from memory.
