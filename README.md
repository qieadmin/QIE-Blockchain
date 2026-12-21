# QIE Blockchain

**QIE (pronounced "chie")** is a digital trust and economic ecosystem that owns its blockchain infrastructure. This repository contains the source code of QIE Blockchain, an EVM-compatible Layer 1 built on the Cosmos SDK and CometBFT.

**QIE Blockchain** is a high-performance, EVM-compatible blockchain built for scalability, interoperability, and developer-friendly decentralized application deployment.

It provides fast consensus, low transaction costs, and cross-chain capabilities to support next-generation Web3 infrastructure and applications.

---

## 🌐 Overview

QIE Blockchain offers a powerful platform for building decentralized applications using familiar Ethereum tools while leveraging a modern and scalable blockchain architecture.

### Key Features

* ⚡ Fast block finality
* 💰 Low transaction fees
* 🧠 Ethereum smart contract compatibility
* 🔗 Cross-chain interoperability support
* 🛠 Developer-friendly infrastructure
* 🌍 Open-source and community-driven

---

## 🧱 Technology Stack

* Cosmos SDK-based architecture
* CometBFT consensus engine
* Ethereum Virtual Machine (EVM) compatibility
* IBC-enabled cross-chain communication

---

## 🚀 Getting Started

### Prerequisites

Ensure the following are installed:

* Go **1.21+**
* Git
* Make

---

### Clone Repository

```bash
git clone https://github.com/qieadmin/QIE-Blockchain.git
cd QIE-Blockchain
```

---

### Build (Recommended)

```bash
make install
```

---

### Alternative Build Method

```bash
cd cmd/qied
go build
```

---

### Add Binary to Global Path

```bash
cp qied /usr/bin/
```

*(You may need `sudo` depending on your system permissions.)*

---

### Initialize Node

```bash
qied init my-node --chain-id qie_1990-1
```

---

### Start Node

```bash
qied start
```

---

## 🔧 Configuration

After initialization, node configuration files are stored in:

```
~/.qied/
```

Important configuration files:

* `config/config.toml`
* `config/app.toml`
* `genesis.json`

---

## 🧪 Testing

Run the test suite:

```bash
make test
```

---

## 📡 Network Information

| Parameter | QIE Mainnet | QIE Testnet |
| --- | --- | --- |
| **Cosmos chain ID** | `qie_1990-1` | — |
| **EVM chain ID** | 1990 (`0x7c6`) | 1983 (`0x7bf`) |
| **Token Symbol** | QIE | QIE |
| **Consensus** | CometBFT | CometBFT |
| **Smart Contracts** | EVM compatible | EVM compatible |
| **JSON-RPC** | https://rpc1mainnet.qie.digital | https://rpc1testnet.qie.digital |
| **Explorer** | [mainnet.qie.digital](https://mainnet.qie.digital/) | [testnet.qie.digital](https://testnet.qie.digital/) |

### Official node binaries

Prebuilt mainnet `qied` binaries are published as releases in [qieadmin/qiev3-mainnet](https://github.com/qieadmin/qiev3-mainnet). The latest is [v7](https://github.com/qieadmin/qiev3-mainnet/releases/tag/v7); see the [release changelog](https://github.com/qieadmin/qiev3-mainnet/blob/main/CHANGELOG.md). The mainnet genesis file is in [qieadmin/qie](https://github.com/qieadmin/qie).

---

## 🤝 Contributing

We welcome contributions from the community.

1. Fork the repository
2. Create a new branch for your feature or fix
3. Commit your changes with clear messages
4. Open a Pull Request

Please ensure:

* The project builds successfully
* Tests pass
* Code follows clean standards

---

## 📜 License

This project is licensed under the **Apache 2.0 License**.
See the `LICENSE` file for full details.

---

## 📬 Contact & Resources

* GitHub: https://github.com/qieadmin/QIE-Blockchain
* About QIE Blockchain: https://www.qie.digital
* Documentation: https://docs.qie.digital
* Security reports: see [SECURITY.md](SECURITY.md) (email info@qie.digital)

---

## ⚠️ Disclaimer

QIE Blockchain is under active development and may change frequently.
Use in production environments at your own discretion.
