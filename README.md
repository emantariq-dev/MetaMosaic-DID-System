# MetaMosaic – Decentralized Identity System

**A Blockchain-Based Identity Management System Using Decentralized Identifiers and Zero-Knowledge Proofs**

## Project Overview

MetaMosaic is a decentralized identity management system developed as a **Final Year Project (FYP)** to explore secure and privacy-preserving digital identity management for metaverse and virtual reality (VR) environments.

The project integrates **Decentralized Identifiers (DIDs), Ethereum smart contracts, and Zero-Knowledge Proofs (ZKPs)** to enable users to create and manage digital identities and support identity verification without directly disclosing the underlying secret used in the proof process.

The system combines a React-based dashboard, Solidity smart contracts, blockchain integration, and VR interfaces to demonstrate how decentralized identity management and cryptographic verification can be applied to virtual environments.

By using blockchain-based identity records and smart contract functionality, MetaMosaic explores an alternative to traditional centralized identity management approaches.

## Table of Contents

1. [Key Features](#key-features)
2. [System Architecture and Workflow](#system-architecture-and-workflow)
3. [Technology Stack](#technology-stack)
4. [Application Screenshots](#application-screenshots)
5. [Project Structure](#project-structure)
6. [Installation and Setup](#installation-and-setup)
7. [Configuration](#configuration)
8. [Running the Application](#running-the-application)
9. [Project Scope](#project-scope)
10. [Docker Usage](#docker-usage)

---

## Key Features

### 1. Decentralized Identity Management

- Create and manage Decentralized Identifiers (DIDs).
- Register identity records through Ethereum smart contracts.
- Support identity verification and revocation.
- Maintain identity status through blockchain-based operations.

### 2. Zero-Knowledge Proof Verification

- Integrate ZoKrates for zero-knowledge proof workflows.
- Generate and submit cryptographic proofs.
- Verify proofs through smart contract functionality.
- Support verification without directly disclosing the underlying secret.

### 3. Blockchain-Based Identity Security

- Implement identity management logic using Solidity smart contracts.
- Use Ethereum-compatible blockchain infrastructure for identity operations.
- Apply smart contract access restrictions to administrative functions.
- Maintain verifiable identity status through on-chain records.

### 4. Role-Based Functionality

The application provides separate functionality for administrators and users.

| Role | Functionality |
|---|---|
| Admin | Manage identity verification and revocation through administrative functionality. |
| User | Create a DID, submit proofs for verification, and access identity-related application features. |

### 5. Virtual Reality Integration

- Include dedicated student and teacher interfaces.
- Explore identity-related functionality in virtual classroom environments.
- Demonstrate the integration of decentralized identity concepts with VR application scenarios.

### 6. Identity and Token Verification

- Provide separate interfaces for DID verification and token verification.
- Integrate verification-related functionality into the application dashboard.

---

## System Architecture and Workflow

MetaMosaic combines the frontend application, blockchain smart contracts, and zero-knowledge proof components to support decentralized identity management.

### Core Components

| Component | Responsibility |
|---|---|
| React Dashboard | Provides the user interface for identity management and administrative operations. |
| Solidity Smart Contracts | Handle DID registration, verification, revocation, and access restrictions. |
| Ethereum / Ganache | Provides the blockchain environment for smart contract interactions and local development. |
| Web3.js | Connects the frontend application with blockchain functionality. |
| ZoKrates | Supports zero-knowledge proof generation and verification workflows. |
| Docker | Provides the containerized environment used to run ZoKrates for ZKP implementation. |
| VR Interfaces | Provide student and teacher interfaces for virtual classroom scenarios. |

### Identity Verification Workflow

1. **DID Creation:** A user initiates identity registration through the application. The smart contract records the identity associated with the user's blockchain address.
   
2. **ZoKrates Environment:** Docker was used to run ZoKrates in a containerized environment for the Zero-Knowledge Proof workflow.

3. **Proof Generation:** The user generates a Zero-Knowledge Proof using the proof-generation workflow. The proof is designed to demonstrate knowledge of the required secret without revealing the secret itself.

4. **Proof Submission:** The generated proof and its associated public inputs are submitted for verification.

5. **Smart Contract Verification:** The verifier contract processes the submitted proof. The DID registry uses the verification result to support identity verification.

6. **Administrative Management:** Authorized administrators can verify or revoke registered identities through the smart contract functionality and application dashboard.

7. **Identity Status:** The application can retrieve identity status, including verified, unverified, and revoked states.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend Development | React.js, React Router |
| UI Components and Styling | Material UI, React Bootstrap, Bootstrap, Tailwind CSS |
| Smart Contract Development | Solidity |
| Blockchain Platform | Ethereum |
| Local Blockchain Environment | Ganache |
| Smart Contract Framework | Truffle |
| Blockchain Integration | Web3.js, Ethers.js |
| Zero-Knowledge Proof Framework | ZoKrates |
| Containerization | Docker |
| Cryptographic Hashing | MiMC |
| Data Visualization | Chart.js, Recharts |
| HTTP Requests | Axios |
| VR Integration | VR Application Interfaces |

---

## Application Screenshots

The following screenshots demonstrate the main application interfaces, identity management functionality, verification workflows, and VR integration.

### 1. Main Dashboard

<p align="center">
  <img src="screenshots/Dashboard.png" width="85%" alt="MetaMosaic Main Dashboard">
</p>

<p align="center">
  <sub>Main dashboard for decentralized identity management.</sub>
</p>

### 2. DID Creation

<p align="center">
  <img src="screenshots/DID-Creation.png" width="85%" alt="DID Creation Interface">
</p>

<p align="center">
  <sub>Interface for creating and registering decentralized identities.</sub>
</p>

### 3. DID Verification

<p align="center">
  <img src="screenshots/DID-Verify.png" width="85%" alt="DID Verification Interface">
</p>

<p align="center">
  <sub>Interface for checking and managing DID verification.</sub>
</p>

### 4. Zero-Knowledge Proof Verification

<p align="center">
  <img src="screenshots/ZKP-Verification.png" width="85%" alt="Zero-Knowledge Proof Verification">
</p>

<p align="center">
  <sub>Zero-Knowledge Proof submission and verification interface.</sub>
</p>

### 5. Token Verification

<p align="center">
  <img src="screenshots/Token-Verification.png" width="85%" alt="Token Verification Interface">
</p>

<p align="center">
  <sub>Token verification interface.</sub>
</p>

### 6. VR Student Interface

<p align="center">
  <img src="screenshots/VR-Student.png" width="85%" alt="VR Student Interface">
</p>

<p align="center">
  <sub>Student interface for the virtual classroom environment.</sub>
</p>

### 7. VR Teacher Interface

<p align="center">
  <img src="screenshots/VR-Teacher.png" width="85%" alt="VR Teacher Interface">
</p>

<p align="center">
  <sub>Teacher interface for the virtual classroom environment.</sub>
</p>

---

## Project Structure

```text
MetaMosaic-DID-System/
│
├── Dashboard/
│   ├── did-dashboard/
│   │   ├── public/
│   │   ├── src/
│   │   │   ├── components/
│   │   │   ├── styles/
│   │   │   ├── App.js
│   │   │   ├── App.css
│   │   │   ├── config.js
│   │   │   ├── web3.js
│   │   │   ├── SecureDIDRegistry.json
│   │   │   └── Verifier.json
│   │   ├── .env
│   │   ├── package.json
│   │   └── README.md
│   ├── package.json
│   └── package-lock.json
│
├── TRUFFLE/
│   └── truffle/
│       ├── contracts/
│       ├── migrations/
│       └── truffle-config.js
│
├── VR classroom/
│
├── screenshots/
│
└── README.md
```

---

## Installation and Setup

Follow the steps below to prepare MetaMosaic for local development.

### Prerequisites

Install the following tools before proceeding:

- [Git](https://git-scm.com/) – for cloning the repository.
- [Node.js and npm](https://nodejs.org/) – for managing project dependencies.
- [Ganache](https://archive.trufflesuite.com/ganache/) – for running a local Ethereum-compatible blockchain.
- [Truffle](https://archive.trufflesuite.com/truffle/) – for compiling and managing smart contracts.
- [MetaMask](https://metamask.io/) – if using browser wallet integration.
- [Docker](https://www.docker.com/) – for running ZoKrates in a containerized environment.

### 1. Clone the Repository

```bash
git clone https://github.com/emantariq-dev/MetaMosaic-DID-System.git
```

### 2. Navigate to the Project Directory

```bash
cd MetaMosaic-DID-System
```

### 3. Set Up the Smart Contract Environment

Navigate to the Truffle project:

```bash
cd TRUFFLE/truffle
```

Install the project dependencies:

```bash
npm install
```

If the Truffle CLI is not already installed, install it:

```bash
npm install -g truffle
```

### 4. Start the Local Blockchain

Launch Ganache and configure the local development network with the following settings:

| Setting | Value |
|---|---|
| Host | `127.0.0.1` |
| Port | `8545` |

The project's Truffle configuration defines the development network at `127.0.0.1:8545`.

Keep Ganache running while compiling and deploying the smart contracts.

### 5. Compile the Smart Contracts

From the `TRUFFLE/truffle` directory, execute:

```bash
truffle compile
```

This compiles the Solidity smart contracts using the compiler version specified in `truffle-config.js`.

### 6. Deploy the Smart Contracts

If the project contains the required Truffle migration scripts, deploy the contracts to the local development network:

```bash
truffle migrate --network development
```

Ensure that Ganache is running and the development network is correctly configured before deployment.

### 7. Install Frontend Dependencies

Open a separate terminal and navigate to the React application directory:

```bash
cd Dashboard/did-dashboard
```

Install the frontend dependencies:

```bash
npm install
```

The React application uses Create React App through `react-scripts`.

---

## Docker Usage

Docker was used to run ZoKrates in a containerized environment as part of the Zero-Knowledge Proof implementation.

The containerized environment supported the ZKP workflow, including proof generation and verification, without requiring ZoKrates to be installed directly on the host system.

### Purpose of Docker in MetaMosaic

- Ran the ZoKrates environment inside a Docker container.
- Used the containerized environment for Zero-Knowledge Proof implementation.
- Supported the proof-generation and verification workflow used by the application.

## Configuration

### 1. Environment Configuration

The React dashboard contains a `.env` file for application configuration.

Before running the application:

- Review the existing environment configuration.
- Set the required values according to the application's configuration and `src/config.js`.
- Ensure that blockchain connection settings point to the intended local development network.
- Do not expose private keys, credentials, or other sensitive values in the repository.

### 2. Blockchain Configuration

The Truffle configuration defines the local development network:

| Setting | Value |
|---|---|
| Network | Development |
| Host | `127.0.0.1` |
| Port | `8545` |
| Solidity Compiler | `0.8.20` |
| Compiler Optimization | Enabled |

Ensure that the Ganache network settings match the Truffle configuration.

### 3. Smart Contract Integration

The frontend includes the following smart contract artifacts:

- `SecureDIDRegistry.json`
- `Verifier.json`

These files provide the contract information used by the frontend for blockchain interactions.

After deploying the contracts, ensure that the frontend configuration references the appropriate deployed contract addresses and network settings.

---

## Running the Application

### 1. Start the Blockchain

Launch Ganache and ensure that the local development network is running at:

```text
127.0.0.1:8545
```

### 2. Compile and Deploy the Smart Contracts

From the `TRUFFLE/truffle` directory:

```bash
truffle compile
truffle migrate --network development
```

The deployment command assumes that the required migration scripts are present and configured.

### 3. Start the React Dashboard

Open another terminal and navigate to:

```bash
cd Dashboard/did-dashboard
```

Start the React development server:

```bash
npm start
```

Create React App will launch the dashboard using the configured development server.

### 4. Create a Production Build

To generate an optimized frontend build, execute:

```bash
npm run build
```

### 5. Run Frontend Tests

To execute the configured React test command:

```bash
npm test
```

---

