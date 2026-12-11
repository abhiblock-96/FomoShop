# FomoShop

**A Decentralized ERC-20 Token Marketplace**

FomoShop is a decentralized token purchasing application that allows users to purchase **FomoBlock (FBCK)** tokens using ETH. The application integrates Chainlink ETH/USD Price Feeds to calculate token purchases dynamically based on the current ETH price.

Built with Solidity, Foundry, OpenZeppelin, Chainlink, React, and ethers.js, FomoShop demonstrates smart contract development, oracle integration, role-based access control, automated testing, and frontend-to-blockchain interaction.

<p align="center">
  <a href="https://fomo-shop-zeta.vercel.app/">
    <strong>Explore FomoShop Live</strong>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Solidity-0.8.4-363636?style=flat-square&logo=solidity" />
  <img src="https://img.shields.io/badge/Foundry-Framework-FDB515?style=flat-square" />
  <img src="https://img.shields.io/badge/Chainlink-Price%20Feeds-375BD2?style=flat-square&logo=chainlink" />
  <img src="https://img.shields.io/badge/OpenZeppelin-Contracts-4E5EE4?style=flat-square&logo=openzeppelin" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" />
</p>

---

## Overview

FomoShop consists of two primary smart contracts:

- **MyToken:** An ERC-20 token contract responsible for FBCK token creation and role-based minting.
- **TokenShop:** A token marketplace that accepts ETH, retrieves ETH/USD pricing from Chainlink, calculates the corresponding FBCK amount, and mints tokens to buyers.

The frontend provides a wallet-based interface through which users can connect their wallets, check balances, calculate token amounts, and purchase tokens.

## Features

- ETH-based ERC-20 token purchases.
- Dynamic ETH/USD conversion using Chainlink Price Feeds.
- Customizable USD-denominated token price.
- Role-based token minting using OpenZeppelin AccessControl.
- Owner-restricted ETH withdrawals.
- Custom Solidity errors.
- Foundry unit, fuzz, and fork testing.
- Network-specific deployment configuration.
- React-based frontend.
- Wallet integration using ethers.js.
- GitHub Actions CI workflow.

## Architecture

```text
                  ┌──────────────────┐
                  │       User       │
                  │                  │
                  │   MetaMask       │
                  └────────┬─────────┘
                           │
                           ▼
                  ┌──────────────────┐
                  │  React Frontend  │
                  │                  │
                  │  ethers.js       │
                  └────────┬─────────┘
                           │
                           ▼
                  ┌──────────────────┐
                  │    TokenShop     │
                  │                  │
                  │  ETH Purchase    │
                  │  Price Conversion│
                  │  Token Minting   │
                  └───────┬──────────┘
                          │
                ┌─────────┴─────────┐
                │                   │
                ▼                   ▼
       ┌────────────────┐  ┌────────────────┐
       │ Chainlink Feed │  │    MyToken     │
       │                │  │                │
       │    ETH/USD     │  │  ERC-20 FBCK   │
       └────────────────┘  └────────────────┘
```

## Smart Contract Workflow

### 1. Token Purchase

1. User connects their wallet.
2. User enters the ETH amount to spend.
3. Frontend calls `amountToBuy()` to calculate the expected FBCK amount.
4. User initiates the purchase through MetaMask.
5. `TokenShop` receives ETH through `buyTokens()`.
6. Contract retrieves the ETH/USD price from Chainlink.
7. Contract calculates the corresponding FBCK amount.
8. `TokenShop` calls `MyToken.mint()` to mint tokens to the buyer.
9. The purchase event is emitted.

### 2. ETH Withdrawal

The accumulated ETH can be withdrawn by the contract owner.

```text
TokenShop
    │
    ▼
Owner calls withdraw()
    │
    ▼
Check available ETH
    │
    ▼
Transfer ETH to owner
    │
    ▼
Emit Withdraw event
```

## Core Smart Contracts

### MyToken.sol

Implements the FomoBlock ERC-20 token using OpenZeppelin.

| Property | Value |
|---|---|
| Token Name | FomoBlock |
| Symbol | FBCK |
| Standard | ERC-20 |
| Decimals | 18 |
| Access Control | OpenZeppelin AccessControl |
| Minting | MINTER_ROLE |
| Burning | Supported |

**Access Control**

- `DEFAULT_ADMIN_ROLE`: Manages token permissions.
- `MINTER_ROLE`: Authorizes accounts to mint FBCK tokens.

The deployer receives `DEFAULT_ADMIN_ROLE` and can grant or revoke minting permissions.

### TokenShop.sol

Responsible for the token purchasing mechanism.

| Function | Description |
|---|---|
| `buyTokens()` | Purchases FBCK tokens using ETH. |
| `amountToBuy()` | Calculates the FBCK amount for a given ETH amount. |
| `getChainlinkETHPrice()` | Retrieves the latest ETH/USD price. |
| `withdraw()` | Allows the owner to withdraw accumulated ETH. |

The contract uses OpenZeppelin's `Ownable` for administrative access control.

## Token Pricing Mechanism

FBCK has a USD-denominated price, while users pay using ETH.

The contract uses Chainlink's ETH/USD price feed to determine how much ETH is worth in USD.

The calculation follows this process:

```text
ETH Amount (wei)
       │
       ▼
Chainlink ETH/USD Price
       │
       ▼
Convert ETH into USD
       │
       ▼
Divide by FBCK Token Price
       │
       ▼
Calculate FBCK Amount
       │
       ▼
Mint FBCK to Buyer
```

The implementation normalizes the Chainlink price from 8 decimals to 18 decimals before performing the token calculation.

The deployment script currently configures the FBCK token price to **$3 per token**.

## Chainlink Integration

FomoShop uses Chainlink's `AggregatorV3Interface` to retrieve ETH/USD price information.

The `HelperConfig` contract selects the price feed according to the active network:

| Network | Price Feed Configuration |
|---|---|
| Ethereum Sepolia | Chainlink ETH/USD |
| Ethereum Mainnet | Chainlink ETH/USD |
| Local Anvil | MockV3Aggregator |

For local development, a mock price feed is deployed with an initial ETH/USD price of $2,445 and 8 decimals.

## Technology Stack

| Technology | Purpose |
|---|---|
| Solidity | Smart contract development |
| Foundry | Compilation, testing and deployment |
| OpenZeppelin | ERC-20, AccessControl and Ownable |
| Chainlink | ETH/USD price oracle |
| React | Frontend development |
| Vite | Frontend tooling |
| Tailwind CSS | UI styling |
| ethers.js v6 | Blockchain interaction |
| MetaMask | Wallet connectivity |
| GitHub Actions | Continuous integration |
| Vercel | Frontend hosting |

## Project Structure

```text
FomoShop/
│
├── .github/
│   └── workflows/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── lib/
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
├── lib/
│   ├── chainlink-evm/
│   ├── forge-std/
│   └── openzeppelin-contracts/
│
├── script/
│   ├── DeployTokenShop.s.sol
│   └── HelperConfig.s.sol
│
├── src/
│   ├── MyToken.sol
│   └── TokenShop.sol
│
├── test/
│   ├── fork/
│   ├── fuzz/
│   ├── helper/
│   ├── mocks/
│   └── unit/
│
├── Makefile
├── foundry.toml
├── foundry.lock
└── README.md
```

## Installation and Setup

### Prerequisites

- Git
- Foundry
- Node.js and npm
- MetaMask browser extension

### 1. Clone Repository

```bash
git clone https://github.com/abhiblock-96/FomoShop.git

cd FomoShop
```

### 2. Install Smart Contract Dependencies

```bash
forge install
```

### 3. Compile Contracts

```bash
forge build
```

### 4. Run Smart Contract Tests

Run all tests:

```bash
forge test
```

Run with detailed output:

```bash
forge test -vvv
```

## Testing

FomoShop uses Foundry for smart contract testing.

The test suite is organized into:

| Test Type | Purpose |
|---|---|
| Unit Tests | Verify individual contract functionality. |
| Fuzz Tests | Test contract behavior with randomized inputs. |
| Fork Tests | Test against deployed network contracts using a fork. |

For coverage:

```bash
forge coverage
```

For gas snapshots:

```bash
forge snapshot
```

### Fork Testing

Configure your Sepolia RPC endpoint:

```env
SEPOLIA_RPC_URL=your_sepolia_rpc_url
```

Run:

```bash
forge test --fork-url $SEPOLIA_RPC_URL -vvv
```

## Deployment

The project includes Foundry deployment scripts.

The `DeployTokenShop.s.sol` script deploys:

1. MyToken
2. TokenShop

The `HelperConfig.s.sol` script selects the appropriate Chainlink price feed based on the active network.

### Environment Configuration

Create a `.env` file in the repository root:

```env
SEPOLIA_RPC_URL=your_sepolia_rpc_url
ETHERSCAN_API_KEY=your_etherscan_api_key
```

The Makefile uses the Foundry account alias `testaccount` for deployment.

Import or configure that account securely using Foundry's account management.

### Deploy to Sepolia

```bash
make deploy
```

**Important post-deployment step:**

The deployment script does not automatically grant `MINTER_ROLE` to TokenShop.

After deployment, the token administrator must grant the role to the deployed TokenShop address. Otherwise, purchases will revert when TokenShop attempts to mint FBCK.

Never expose private keys, seed phrases, or sensitive credentials in frontend environment variables or GitHub commits.

## Frontend

The frontend is built using React, Vite, Tailwind CSS, and ethers.js v6.

### Frontend Features

- Connect and disconnect MetaMask.
- Display ETH balance.
- Display FBCK token balance.
- Display token and ETH pricing information.
- Calculate expected FBCK tokens.
- Purchase tokens using ETH.
- Handle transaction confirmation and balance refresh.
- Responsive marketplace interface.

### Run Frontend Locally

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside `frontend/`:

```env
VITE_SHOP_CONTRACT_ADDRESS=your_token_shop_address
VITE_TOKEN_CONTRACT_ADDRESS=your_token_address
```

Start the development server:

```bash
npm run dev
```

### Production Build

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

### Frontend Architecture

```text
React Application
       │
       ▼
Wallet Connection
       │
       ▼
ethers.js Provider
       │
       ▼
Ethereum Network
       │
       ├── TokenShop
       │      ├── amountToBuy()
       │      └── buyTokens()
       │
       └── MyToken
              └── balanceOf()
```

The frontend uses the wallet provider for blockchain reads and the connected signer for user-authorized transactions.

## Security Considerations

Security is an important aspect of smart contract development.

The project demonstrates:

- Role-based minting permissions.
- Owner-restricted ETH withdrawals.
- Custom error handling.
- Chainlink oracle integration.
- Separation of token and marketplace responsibilities.
- Rejection of direct ETH transfers.
- Foundry unit and fuzz testing.

### Security Limitations

This project is intended for educational and portfolio purposes and has not undergone an independent security audit.

**Do not treat this implementation as production-ready financial infrastructure.**

## Future Improvements

- [ ] Add robust Chainlink oracle validation.
- [ ] Add maximum purchase limits.
- [ ] Add token supply restrictions.
- [ ] Implement emergency pause functionality.
- [ ] Improve token purchase and withdrawal events.
- [ ] Add invariant testing.
- [ ] Improve frontend network detection.
- [ ] Add transaction history.
- [ ] Improve transaction error handling.
- [ ] Add deployment addresses and verified explorer links.
- [ ] Expand supported networks.
- [ ] Complete an independent security audit.

## License

This project is licensed under the MIT License.
