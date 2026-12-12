Concatena Labs builds Sequentia, a Bitcoin sidechain for asset tokenization and disintermediated exchanges.

Every Sequentia block references a Bitcoin block header, and the chain follows Bitcoin's reorganizations. Addresses are transparent by default, with confidentiality chosen per transfer, and fees are payable in any asset a block producer accepts. Blocks are produced by proof of stake: only the Sequence token (SEQ) can be staked, and for everything else it is one asset among equals.

Sequentia runs as a public testnet at [sequentiatestnet.com](https://sequentiatestnet.com), with a block explorer, a faucet and a web wallet. There is no mainnet. Sequentia Core (the node, with a desktop wallet) and Ambra for Android are released on the [download page](https://sequentiatestnet.com/download/core/).

### Where to start

- [Sequentia](https://github.com/ConcatenaLabs/Sequentia): Sequentia Core, the node. Its [`doc/sequentia/`](https://github.com/ConcatenaLabs/Sequentia/tree/master/doc/sequentia) directory is the protocol documentation.
- [SWK](https://github.com/ConcatenaLabs/SWK): the Sequentia Wallet Kit, a Rust library for wallets that hold Bitcoin and Sequentia assets.
- [sequentia-web-wallet](https://github.com/ConcatenaLabs/sequentia-web-wallet): the web wallet.
- [ambra](https://github.com/ConcatenaLabs/ambra): Ambra, the mobile wallet.

### Built on

Sequentia builds on [Bitcoin Core](https://github.com/bitcoin/bitcoin), [Elements](https://github.com/ElementsProject/elements), the [Liquid Wallet Kit](https://github.com/Blockstream/lwk), [Simplicity](https://github.com/BlockstreamResearch/simplicity) and [SimplicityHL](https://github.com/BlockstreamResearch/SimplicityHL), [Core Lightning](https://github.com/ElementsProject/lightning), [Esplora](https://github.com/Blockstream/esplora) and [electrs](https://github.com/Blockstream/electrs). Each repository names its upstream and keeps its licence.

### Security

Report a vulnerability privately through GitHub's vulnerability reporting on the [Sequentia repository](https://github.com/ConcatenaLabs/Sequentia/security/advisories/new), naming the repository it concerns. Each repository's `SECURITY.md` gives the details.

### Licence

Each repository carries its own licence; Sequentia Core is released under the MIT licence.
