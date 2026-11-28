# Where large chains publish protocol changes

For a chain that isn't in `chain_index` (no stage assigned), look for its post-quantum work in the places where its protocol changes are actually proposed and merged. Report only what these primary sources say, with links and dates. Don't assign a stage or a score.

| Chain | Official proposal track | Other primary sources |
| --- | --- | --- |
| Bitcoin | [bitcoin/bips](https://github.com/bitcoin/bips) (BIPs) | [Bitcoin Core](https://github.com/bitcoin/bitcoin) pull requests, the [bitcoindev mailing list](https://groups.google.com/g/bitcoindev) |
| Ethereum | [ethereum/EIPs](https://github.com/ethereum/EIPs) and [eips.ethereum.org](https://eips.ethereum.org) | [Ethereum Foundation blog](https://blog.ethereum.org), [ethereum/pm](https://github.com/ethereum/pm) (core dev calls) |
| BNB Chain | [bnb-chain/BEPs](https://github.com/bnb-chain/BEPs) | [BNB Chain blog](https://www.bnbchain.org/en/blog) |
| Solana | [solana-foundation/solana-improvement-documents](https://github.com/solana-foundation/solana-improvement-documents) (SIMDs) | [Anza](https://www.anza.xyz/blog), [Firedancer](https://github.com/firedancer-io/firedancer) |
| XRP Ledger | [XRPLF/XRPL-Standards](https://github.com/XRPLF/XRPL-Standards) (XLS) | [rippled](https://github.com/XRPLF/rippled) |
| Cardano | [cardano-foundation/CIPs](https://github.com/cardano-foundation/CIPs) | |
| TRON | [tronprotocol/tips](https://github.com/tronprotocol/tips) (TIPs) | [java-tron](https://github.com/tronprotocol/java-tron) |
| Zcash | [zcash/zips](https://github.com/zcash/zips) (ZIPs) | |
| Dogecoin | [dogecoin/dogecoin](https://github.com/dogecoin/dogecoin) (Dogecoin Core) | [Dogecoin Foundation](https://github.com/dogecoinfoundation) |
| Monero | [monero-project/research-lab](https://github.com/monero-project/research-lab) | [monero-project/monero](https://github.com/monero-project/monero) |
| Polkadot | [polkadot-fellows/RFCs](https://github.com/polkadot-fellows/RFCs) | |
| Avalanche | [avalanche-foundation/ACPs](https://github.com/avalanche-foundation/ACPs) | |

How to report what you find:

- Name each item with its official number and status as the source shows it (for example "BIP-360, Draft"), its date, and a link.
- Separate what is **live** (on mainnet, on a public testnet) from what is **proposed** (a draft, an open pull request, research, a roadmap target). A target date is a plan, not progress.
- Third-party wallets, vaults and press reports aren't the chain's own protocol. Mention them only as such, and only with a primary link.
- If you can't open a source, say so. Don't fill the gap from memory.
