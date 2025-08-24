# SkillLoop

A decentralized peer-to-peer learning platform where knowledge meets blockchain technology. Learn skills, earn tokens, and build verified credentials.

## Overview

SkillLoop is a full-stack web3 application that connects learners with tutors through blockchain technology. Users can learn new skills, earn crypto tokens, and build a verifiable portfolio of certificates as NFTs.

## Features

- **Web3 Authentication**: Connect with MetaMask, WalletConnect, or Coinbase Wallet
- **Dual Roles**: Act as both a tutor and a learner on the platform
- **Learning Requests**: Create requests for skills you want to learn
- **Tutor Discovery**: Find tutors with the skills you need
- **Secure Payments**: Blockchain-based escrow for learning sessions
- **Verified Certificates**: NFT certificates for completed learning sessions
- **Rating & Reviews**: Build reputation through reviews

## Tech Stack

### Frontend

- React with TypeScript
- TailwindCSS for styling
- ethers.js for Web3 integration

### Backend

- Node.js
- MongoDB with Mongoose
- JWT for authentication

### Blockchain

- Solidity Smart Contracts
- Ethereum Sepolia Testnet
- ERC-20 Token (SKILL)
- ERC-721 NFT Certificate
- Custom Escrow Contract

## Smart Contracts

### SkillLoopToken (ERC-20)

The native token of the platform, used for payments between learners and tutors.

### SkillLoopEscrow

Holds funds for learning sessions in escrow until both parties confirm completion.

### SkillLoopCertificate (ERC-721)

Issues non-fungible token certificates for completed learning sessions.

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB
- MetaMask or another Ethereum wallet

### Installation

1. Clone the repository
   ```
   git clone https://github.com/yourusername/skillloop.git
   cd skillloop
   ```

2. Install dependencies
   ```
   npm install
   ```

3. Set up environment variables
   ```
   cp .env.example .env.local
   ```
   Edit the `.env.local` file with your own values.

4. Start the development server
   ```
   npm run dev
   ```

5. Open [http://localhost:5173](http://localhost:5173) in your browser

### Smart Contract Deployment

1. Navigate to the contracts directory
   ```
   cd skillloop
   ```

2. Install dependencies
   ```
   npm install
   ```

3. Create a `.env` file with your Ethereum private key and Infura API key

4. Deploy contracts to Sepolia testnet
   ```
   npx hardhat run scripts/deploy.js --network sepolia
   ```

5. Update the contract addresses in your frontend environment variables

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
