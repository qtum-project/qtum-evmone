![qtum-evmone: EVM implementation for Qtum](assets/qtum-wallet-core-staking-swap-download-app-banner.png)

# qtum-evmone: EVM Implementation for the Qtum Network

The Ethereum Virtual Machine implementation used with Qtum. The downloads below are the companion Qtum Wallet desktop app.

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


## What this repository does

Qtum runs an Ethereum-compatible virtual machine on top of a Bitcoin-style UTXO chain. The Account Abstraction Layer connects the two: it gives the virtual machine the account model that contracts expect and settles the result on the Qtum chain. qtum-evmone is the EVM implementation used on the Qtum side of that boundary. It executes contract bytecode instruction by instruction, accounts for the gas that each step costs and returns the result to the node.

The engine follows the EVM rules that Qtum applies. A contract deployed on Qtum is compiled to EVM bytecode, and the virtual machine runs that bytecode exactly as the Qtum rules define: the same opcodes, the same gas model and the same state layout the Account Abstraction Layer presents. A Solidity contract that follows the Qtum limits usually ports with small changes, and this implementation is what runs it.

An interpreter reads each instruction at execution time instead of translating the whole contract ahead of time. That keeps start-up fast, makes the result deterministic for every node and gives the interpreter a simple structure to audit and to optimise. qtum-evmone is built for speed on the hot paths while it stays a complete implementation of the rules.

## What the VM executes

The virtual machine executes contract creation code and the runtime code of deployed contracts. Qtum Wallet includes the tools to create and interact with those contracts, and the node uses this implementation to run them.

Four limits come from the Qtum side of the design and every contract on the network follows them:

- EVM contracts can only send to and receive from pay-to-pubkeyhash (Q) addresses.
- Contracts cannot be created with an initial coin endowment.
- Event data is read with the searchlogs or record-logopcodes features.
- A contract cannot be sent coins without executing the contract.

Developers who test on regtest or testnet meet the same engine and the same limits as on mainnet, so a contract that works in the test modes behaves the same way on the live network.

## Who uses it

Contract developers use the engine every time a contract runs, whether the call comes from Qtum Wallet, from a script or from another contract. Knowing how the implementation handles gas and state helps when a contract behaves differently on Qtum than on another EVM chain.

Node operators use it without touching it. The full node in Qtum Wallet executes contracts with the EVM implementation, and every contract transaction on the chain passes through it.

Tool builders and researchers use the repository to test bytecode, to check gas behaviour and to compare the Qtum rules with other EVM environments. The test suite makes those experiments repeatable.

## Setup

The implementation is a C++ code base built with a standard toolchain. A 64-bit compiler that supports modern C++ (C++17 or newer), CMake and a build directory are enough to build it on a normal development machine. Build a release configuration for use beside a node and a debug configuration when you read the source, then run the test suite to confirm the build.

For contract work, install Qtum Wallet and use regtest for a private network where blocks are free, or testnet for a public test network. Both modes are available in the wallet, and the guides linked below walk through each one.

## Contents

The repository holds the interpreter source, the integration code that adapts the virtual machine to the Qtum Account Abstraction Layer, the test suite and the build configuration. The interpreter source is the place to start when you need to know how a single opcode behaves. The integration code shows how the virtual machine talks to the Qtum node. The tests hold small programs with known results, which make a good reference for gas behaviour.

## Documentation and license

The desktop application, its download files and the SHA-256 checksums live in [qtum-wallet](https://github.com/qtum-project/qtum-wallet). Help for contracts in the wallet lives in [qtum-wallet-guide](https://github.com/qtum-project/qtum-wallet-guide), with staking in [qtum-staking-guide](https://github.com/qtum-project/qtum-staking-guide) and swaps in [qtum-swap-guide](https://github.com/qtum-project/qtum-swap-guide). Container images for Qtum services live in [qtum-docker](https://github.com/qtum-project/qtum-docker). License terms for this repository are stated in its LICENSE file.

## How to install Qtum Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe">Qtum-core-wallet-v30.4-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `b091d53fc58ca068aa64ef01049272c0032e9c5d1d38c78614a16843d50fc1b6`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg">Qtum-core-wallet-v30.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `4c3fca43b54e53c2c54d6da160bffa74b25db37e1e75a5e93e83a697f9cb0fc5`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip && unzip -o app.zip && chmod +x qtum-qt && ./qtum-qt
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip">Qtum-core-wallet-v30.4-linux.zip</a>.
2. Extract the archive.
3. Run `qtum-qt`.

Check the download: run the command below and compare the result with `c829fc912f44b5fcbed773c273f776046687086ce42dc06c65ec481f9e41636e`.

```bash
sha256sum app.zip
```

