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
