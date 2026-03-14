# ⛓️ Block Hire — Decentralized Freelance Platform

> A blockchain-based dApp built on Ethereum that eliminates intermediaries from freelance transactions using smart contracts, escrow payments, and MetaMask wallet integration.

---

## Overview

**Block Hire** is a decentralized freelance marketplace built on the Ethereum blockchain. It addresses the core limitations of traditional platforms — high service fees (10–20%), payment delays, and lack of transparency — by replacing intermediaries with self-executing smart contracts.

The platform enables clients to post jobs with locked escrow payments, and freelancers to accept, complete, and receive funds automatically — all without a central authority.

> *Developed as part of the Special Topics in Information Security: Blockchain course at Princess Sumaya University for Technology (PSUT), Winter 2024.*

---

## Features

- 💼 **Job Posting** — Clients post jobs and lock payment funds in escrow via `postJob`
- 🤝 **Job Acceptance** — Freelancers accept available tasks via `acceptJob`
- ✅ **Automatic Payments** — Funds are released instantly upon task completion via `markCompleted`
- ⚖️ **Dispute Resolution** — Either party can flag a dispute via `disputeJob`, pausing operations until resolved
- 🔐 **Wallet Authentication** — MetaMask integration for secure transaction signing
- 🔄 **Real-time Updates** — Frontend reflects live blockchain state changes

---

## Tech Stack

| Layer | Technology |
|---|---|
| Smart Contracts | Solidity |
| Frontend | React, CSS, Web3.js |
| Wallet | MetaMask |
| Blockchain | Ethereum (Sepolia Testnet) |
| IDE | Remix IDE |

---

## Architecture

```
Block Hire
├── Frontend (React + Web3.js)
│   ├── MetaMask wallet authentication
│   ├── Job posting / acceptance / completion UI
│   └── Real-time blockchain state updates
│
├── Smart Contract (Solidity)
│   ├── postJob()        → locks funds in escrow
│   ├── acceptJob()      → assigns job to freelancer address
│   ├── markCompleted()  → releases payment to freelancer
│   └── disputeJob()     → pauses job, flags for resolution
│
└── Blockchain Layer (Ethereum / Sepolia)
    ├── Immutable job + payment records
    ├── Publicly verifiable transactions
    └── No single point of failure
```

---

## Smart Contract

**Deployed Contract Address (Sepolia Testnet):**
```
0x17c055D8CAC5905D6521BadC4Ae536d5e652e1E4
```

The contract uses the **checks-effects-interactions** pattern to prevent reentrancy attacks and Solidity's SafeMath library to prevent overflow vulnerabilities.

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v16+
- [MetaMask](https://metamask.io/) browser extension
- Sepolia testnet ETH (via a faucet)

### Installation

```bash
# Clone the repository
git clone https://github.com/batarseh-lgtm/freelance-dapp.git
cd freelance-dapp

# Install frontend dependencies
cd frontend
npm install

# Start the frontend
npm start
```

### Smart Contract Deployment

1. Open [Remix IDE](https://remix.ethereum.org/)
2. Load the contract from `contracts/FreelancePlatform.sol`
3. Compile with Solidity compiler
4. Deploy to **Sepolia** testnet via MetaMask injected provider
5. Copy the deployed contract address into `frontend/src/config.js`

---

## Testing

Three levels of testing were conducted:

- **Functional Testing** — Each contract function (`postJob`, `acceptJob`, `markCompleted`, `disputeJob`) tested with valid and invalid inputs
- **Stress Testing** — High transaction volumes simulated to verify system performance under load
- **User Testing** — Frontend usability tested with MetaMask and Web3.js integration

---

## Project Structure

```
freelance-dapp/
├── contracts/
│   └── FreelancePlatform.sol    # Core smart contract
├── frontend/
│   ├── src/
│   │   ├── App.js
│   │   ├── config.js            # Contract address + ABI
│   │   └── components/
│   └── package.json
├── docs/
│   └── Decentralized_Freelance_Platform.pdf   # Research paper
└── README.md
```

---

## Research Paper

This project is documented as an academic paper:

**"Decentralized Freelance Platform: A Blockchain-Based dApp Using Solidity and MetaMask on the Sepolia Test Network"**

Available in [`/docs`](./docs/).

---

## Authors

**Issa Batarseh** — Networks & Information Security, PSUT / Oakland University
[LinkedIn](https://linkedin.com/in/issa-batarseh-4259b3221) · [Email](mailto:issasalehbatarseh03@gmail.com)

**Salah Aldin AbuKhalaf** — Networks & Information Security, PSUT

*Supervised by Dr. Haitham Alani — PSUT*

---

## Future Work

- Reputation and rating system for freelancers and clients
- On-chain arbitration mechanisms for dispute resolution
- Performance analytics dashboard
- Mainnet deployment
