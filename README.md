# Awesome Validator Key Security

A curated list of open source remote signers, slashing protection, distributed validator software, key management tools and specifications for keeping proof-of-stake validator keys safe.

A proof-of-stake validator signs blocks and votes with a private key. If that key signs two conflicting messages, for example because the same key runs on two machines after a failover, the network **slashes** the validator: part of its stake is destroyed and it is forced to exit. If the key is stolen, an attacker can do the same on purpose. Validator key security therefore has two halves. **Slashing protection** keeps a record of what a key has signed and refuses to sign anything that conflicts with it. **Key isolation** keeps the key away from the machine that runs the validator client, in a **remote signer**, a hardware module or, with **distributed validator technology (DVT)**, split across several operators so that no single machine holds it. This list collects open software and standards for both halves, for Ethereum and for chains built on CometBFT.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are disclosed in [Disclosure](#disclosure). Software here guards real stake: check each project's audit status and test any setup on a testnet first.

## Contents

- [Remote signers and key managers](#remote-signers-and-key-managers)
- [Validator clients with slashing protection](#validator-clients-with-slashing-protection)
- [Distributed validator technology](#distributed-validator-technology)
- [Key generation and management tools](#key-generation-and-management-tools)
- [Node setup and monitoring](#node-setup-and-monitoring)
- [Cryptography libraries](#cryptography-libraries)
- [Specifications and papers](#specifications-and-papers)
- [Related lists](#related-lists)

## Remote signers and key managers

- [Dirk](https://github.com/attestantio/dirk) - Distributed remote keymanager for Ethereum validators, with slashing protection and optional threshold signing across several instances.
- [nklave](https://github.com/cryptuon/nklave) - Experimental, unaudited Web3Signer-style remote signer in Rust that refuses slashable Ethereum validator signatures (EIP-3076) and keeps an append-only signing log, with an early CometBFT signer library (maintained by the list authors).
- [Tendermint KMS](https://github.com/iqlusioninc/tmkms) - Key management service for CometBFT and Tendermint validators, with double-signing prevention and support for hardware signers.
- [Web3Signer](https://github.com/Consensys-Incorporated/web3signer) - Remote signing service for Ethereum consensus and execution keys, with a slashing protection database and support for vaults and HSMs.

## Validator clients with slashing protection

- [Grandine](https://github.com/grandinetech/grandine) - Ethereum consensus client in Rust with built-in EIP-3076 slashing protection interchange and Web3Signer remote signer support.
- [Lighthouse](https://github.com/sigp/lighthouse) - Ethereum consensus client in Rust whose validator client keeps an EIP-3076 slashing protection database and can use Web3Signer.
- [Lodestar](https://github.com/ChainSafe/lodestar) - Ethereum consensus client in TypeScript, with a validator client that supports slashing protection interchange and remote signers.
- [Nimbus](https://github.com/status-im/nimbus-eth2) - Ethereum consensus client in Nim, with built-in slashing protection and remote signer support.
- [Prysm](https://github.com/OffchainLabs/prysm) - Ethereum consensus client in Go, with a validator client that supports slashing protection import and export and remote signing.
- [Teku](https://github.com/Consensys-Incorporated/teku) - Ethereum consensus client in Java, with slashing protection and Web3Signer integration.
- [Vouch](https://github.com/attestantio/vouch) - Multi-node Ethereum validator client that works with several beacon nodes and signs through Dirk or other remote signers.

## Distributed validator technology

- [Charon](https://github.com/ObolNetwork/charon) - Distributed validator middleware that lets a group of operators run one Ethereum validator together with threshold signatures (Business Source License).
- [SSV node](https://github.com/ssvlabs/ssv) - Node software for the Secret Shared Validator network, which splits a validator key into shares held by independent operators.

## Key generation and management tools

- [ethdo](https://github.com/wealdtech/ethdo) - Command-line tool for managing Ethereum consensus wallets, accounts, keys and validator operations.
- [ethstaker-deposit-cli](https://github.com/ethstaker/ethstaker-deposit-cli) - Command-line tool that generates validator keys and deposit data, maintained by EthStaker after the original deposit CLI was deprecated.
- [Wagyu Key Gen](https://github.com/ethstaker/wagyu-key-gen) - Desktop application with a graphical interface for generating Ethereum validator keys and deposit data.

## Node setup and monitoring

- [Cosmos Validator Watcher](https://github.com/kilnfi/cosmos-validator-watcher) - Prometheus exporter that tracks missed blocks, signatures and jailing for validators on Cosmos SDK chains.
- [eth-docker](https://github.com/ethstaker/eth-docker) - Docker Compose automation for running Ethereum nodes and validators, including Web3Signer and slashing protection export.
- [eth-validator-watcher](https://github.com/kilnfi/eth-validator-watcher) - Real-time monitor for Ethereum validators that reports missed attestations, proposals and slashings.
- [Rocket Pool Smart Node](https://github.com/rocket-pool/smartnode) - Command-line tool and daemon for running a Rocket Pool node, including validator key management.

## Cryptography libraries

- [blst](https://github.com/supranational/blst) - BLS12-381 signature library in C and assembly, with bindings for many languages, used by most Ethereum clients.

## Specifications and papers

- [Combining GHOST and Casper](https://arxiv.org/abs/2003.03052) - Paper that defines Gasper, the Ethereum proof-of-stake protocol, and the slashing conditions it relies on.
- [EIP-3076: Slashing Protection Interchange Format](https://eips.ethereum.org/EIPS/eip-3076) - JSON format for moving a validator's signing history between clients without risking a slashable signature.
- [ERC-2333: BLS12-381 Key Generation](https://eips.ethereum.org/EIPS/eip-2333) - Standard for deriving BLS12-381 validator keys from a seed in a tree.
- [ERC-2335: BLS12-381 Keystore](https://eips.ethereum.org/EIPS/eip-2335) - Standard encrypted file format for storing BLS12-381 validator keys.
- [Ethereum consensus specifications](https://github.com/ethereum/consensus-specs) - Executable specifications of Ethereum proof of stake, including the slashing rules and validator duties.
- [Keymanager APIs](https://github.com/ethereum/keymanager-APIs) - Standard REST APIs for importing, listing and deleting validator keys and remote keys in Ethereum clients.
- [Remote signing API](https://github.com/ethereum/remote-signing-api) - Standard REST API between Ethereum validator clients and remote signers.

## Related lists

- [Awesome Cosmos](https://github.com/cosmos/awesome-cosmos) - Collection of Cosmos SDK and IBC resources.
- [Awesome Ethereum](https://github.com/ttumiel/Awesome-Ethereum) - General list of Ethereum resources.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by cryptuon, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
