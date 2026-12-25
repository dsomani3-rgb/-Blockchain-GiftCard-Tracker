# 🎁 Blockchain Gift Card Tracker

> Bringing transparency, traceability, and verifiable trust to digital asset management through permissioned blockchain technology.

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Hyperledger Fabric](https://img.shields.io/badge/Hyperledger_Fabric-2F3134?style=for-the-badge&logo=hyperledger&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Blockchain](https://img.shields.io/badge/Blockchain-121D33?style=for-the-badge)
![REST API](https://img.shields.io/badge/REST_API-009688?style=for-the-badge)

## 🚀 Project Overview

What if every gift card transaction could be independently verified, securely tracked, and permanently recorded?

This project implements a blockchain-based gift card lifecycle management system using Hyperledger Fabric and Go. It replaces reliance on a single centralized registry with a shared, permissioned ledger that enables multiple stakeholders to coordinate through authenticated transactions.

Developed as a collaborative graduate-level engineering project at Arizona State University.

## ✨ Key Features

- End-to-end gift card lifecycle management
- Permissioned multi-organization blockchain network
- Organization-based access control and ownership validation
- Smart contract-driven business logic
- Tamper-evident transaction history
- Partial and complete gift card redemption
- Gift card suspension and reactivation
- REST API and interactive web interface
- Real-time balance and ownership queries

## 📊 Project at a Glance

| Component | Details |
|---|---|
| Blockchain platform | Hyperledger Fabric |
| Programming language | Go |
| Stakeholder roles | 4 |
| Blockchain organizations | 2 |
| State-changing transactions | 6 |
| Read-only query functions | 3 |
| World state database | LevelDB |
| Deployment | Local Fabric test network |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Issuer] --> E[Web Interface]
    B[Retailer] --> E
    C[Customer] --> E
    D[Admin] --> E
    E --> F[Go Backend and REST API]
    F --> G[Fabric Gateway]
    G --> H[Smart Contract - Chaincode]
    H --> I[Organization 1 Peer]
    H --> J[Organization 2 Peer]
    I --> K[Blockchain Ledger and World State]
    J --> L[Blockchain Ledger and World State]
    M[Ordering Service] --> I
    M --> J
    ```

The architecture separates the off-chain application from on-chain business logic through the Fabric Gateway.

## 👥 Stakeholder Interaction

| Role | Responsibilities |
|---|---|
| 🏭 Issuer | Creates gift cards and assigns initial balances |
| 🛒 Retailer | Activates and transfers gift cards |
| 👤 Customer | Redeems gift cards and checks balances |
| 🛡️ Administrator | Suspends and reactivates gift cards |

Issuer, Retailer, and Administrator share Org1MSP membership, while Customer corresponds to Org2MSP.

## 🔄 Gift Card Lifecycle

```mermaid
flowchart LR
    A[Created] --> B[Activated]
    B --> C[Transferred]
    C --> D[Partially Redeemed]
    D --> E[Fully Redeemed]
    C --> E
```

Administrative suspension and reactivation provide additional lifecycle controls.

## ⚙️ Smart Contract Operations

| Function | Purpose |
|---|---|
| `CreateGiftCard` | Issues a new gift card |
| `ActivateGiftCard` | Enables a card for use |
| `TransferGiftCard` | Transfers card ownership |
| `RedeemGiftCard` | Deducts redeemed value |
| `SuspendGiftCard` | Restricts card usage |
| `ReactivateGiftCard` | Restores card functionality |
| `GetGiftCard` | Retrieves current card information |
| `GetCurrentBalance` | Queries remaining balance |
| `GetGiftCardHistory` | Retrieves lifecycle event history |

## 🔐 Security & Data Integrity

- Certificate-based participant authentication
- Membership Service Provider (MSP) authorization
- Card ownership verification
- Smart contract state-transition validation
- Multi-organization transaction endorsement
- Append-only blockchain transaction history
- Lifecycle event logging for auditability

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Blockchain | Hyperledger Fabric |
| Smart Contracts | Go Chaincode |
| Backend | Go HTTP Server |
| Communication | Fabric Gateway and REST API |
| Frontend | HTML, CSS, JavaScript |
| Database | LevelDB |
| Infrastructure | Docker |
| Version Control | Git and GitHub |

## 📂 Repository Structure

```text
Blockchain-GiftCard-Tracker/
├── application/
│   ├── api/
│   ├── cmd/
│   ├── core/
│   ├── frontend/
│   └── roles/
├── chaincode/
│   ├── auth.go
│   ├── constants.go
│   ├── events.go
│   ├── giftCardSmartContract.go
│   ├── models.go
│   ├── state.go
│   └── validation.go
├── Dockerfile
└── README.md
```

## 📈 Results & Validation

- Successfully deployed chaincode on the Hyperledger Fabric test network.
- Demonstrated gift card lifecycle transactions.
- Validated organization-level access permissions.
- Verified balance updates and ownership information.
- Demonstrated transaction history retrieval.
- Tested interactions through CLI and web interfaces.

The project demonstrates a functional academic prototype for permissioned digital asset management.

## 👩‍💻 My Contributions

**Dhanashree Nilesh Somani**

- Coordinated smart contract and chaincode testing.
- Supported validation of blockchain functionality and transaction workflows.
- Integrated technical documentation and project findings.
- Collaborated with team members on system verification and final project deliverables.

## 🔮 Future Enhancements

- Comprehensive automated testing
- Private data collections and enhanced privacy
- Granular stakeholder authorization
- Performance and scalability benchmarking
- Further frontend and backend integration
- Production deployment and monitoring

## 🎓 Academic Information

| | |
|---|---|
| University | Arizona State University |
| Course | CSE 540 — Engineering Blockchain Applications |
| Semester | Spring 2026 |
| Team | Group 22 |

## 🤝 Contributors

- Mathm Alkaabi
- Andrew Le
- Shreya Marria
- Shashank Singh
- Dhanashree Nilesh Somani

## 🔗 Original Repository

[Group 22 — Gift Card Blockchain](https://github.com/Ruze-alt/G22_CSE540_GiftCard_Blockchain)

This repository is a portfolio fork of the original collaborative academic project.

---

**Building trust through distributed systems, one transaction at a time.**
