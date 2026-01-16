# BaseChess ♟️ (Chess on Base)

A fast, modern chess experience with **web3-native ownership and settlement** on **Base (EVM L2)**.

BaseChess is not “chess but slower onchain.” Gameplay stays **real-time and responsive** (moves offchain), while **value, rewards, and ownership** are handled **onchain** on Base.

---

## Table of Contents

- [Vision](#vision)
- [Core Concepts](#core-concepts)
- [Architecture](#architecture)
- [Game Logic](#game-logic)
- [Onchain (Crypto) Logic](#onchain-crypto-logic)
- [Monetary Model](#monetary-model)
- [Integrations](#integrations)
- [Smart Contracts](#smart-contracts)
- [Backend Services](#backend-services)
- [Frontend](#frontend)
- [Environment Variables](#environment-variables)
- [Local Development](#local-development)
- [Deployment](#deployment)
- [Security Notes](#security-notes)
- [Roadmap](#roadmap)

---

## Vision

BaseChess aims to deliver:

- **A great chess app first**: fast matchmaking, clean UX, clocks, analysis, history.
- **Web3 benefits where they matter**:
  - transparent and automated prize settlement (wagers / tournaments)
  - open, composable identity (wallet-based)
  - optional ownership (cosmetics / collectibles) without harming gameplay

The goal is to make a high-quality chess experience that feels native to Base and to the broader onchain ecosystem.

---

## Core Concepts

### Why moves are offchain
Chess is interactive and time-sensitive. Putting every move onchain makes the game slower and expensive.

So BaseChess uses a hybrid approach:

- **Offchain**: move-by-move gameplay, clocks, validations, UX
- **Onchain**: escrow, settlement, payouts, optional NFT cosmetics / achievements

### What is onchain “truth”
Onchain “truth” is the **financial outcome** (who gets paid) and optionally the **final result proof** (signed by both players or resolved via a dispute mechanism).

---

## Architecture

**Frontend (Next.js)**  
- Wallet connection  
- Matchmaking UI  
- Board UI (real-time moves via WebSockets)  
- Settlement UI (sign result, claim payout)

**Backend (Node.js)**  
- Matchmaking + rooms  
- WebSocket server for moves  
- Clock enforcement  
- Produces end-of-game payload for signing  
- Stores match records (PGN, timestamps, metadata)

**Smart Contracts (Solidity on Base)**  
- Match escrow creation  
- Result settlement (signature-based)  
- Timeout / abandonment handling  
- Fee routing (platform / treasury)

---

## Game Logic

### Move validation
Moves are validated offchain using a chess rules engine:

- legal move generation
- check / checkmate / stalemate detection
- threefold repetition / 50-move rule support (optional)
- PGN generation

The backend acts as the authoritative referee during a match session.

### Time controls
The backend enforces:
- initial time (e.g. 3+0, 10+0, 5+3)
- per-move increment (optional)
- timeout detection

At timeout, the backend finalizes the result (win/loss) and prompts settlement.

---

## Onchain (Crypto) Logic

### Settlement model
Each match with monetary stakes follows:

1. **Create Match (escrow)**
   - Players deposit stake into an escrow contract on Base.
   - Contract locks funds until match ends.

2. **Play Match (offchain)**
   - Moves are exchanged via WebSockets.
   - Backend records PGN + result.

3. **Finalize Result**
   - Players sign a deterministic “match result message”
   - Contract verifies both signatures and pays out.

4. **Timeout / Abandon**
   - If a player disappears, the opponent can claim after a deadline.
   - The backend provides evidence to assist UX, but the contract enforces deadlines.

### Signed result message (core primitive)
At the end of a match, the backend produces a payload like:

- matchId
- playerA, playerB addresses
- stake amount + token
- winner address (or draw)
- final state hash (e.g. hash(PGN) or hash(lastPosition))
- timestamps / nonce

Players sign this via EIP-712 typed data.  
The contract checks signatures and releases escrow.

---

## Monetary Model

BaseChess supports multiple “money modes” (you can enable/disable per deployment):

### 1) Free play (default)
- No escrow.
- All games are social/competitive only.
- Optional onchain achievements/cosmetics.

### 2) Wager matches (escrow)
- Both players deposit the same stake.
- Winner receives: `2 * stake - fees`
- Draw payout options:
  - refund both (minus fees if configured)
  - or split pot equally

**Fees**
Fees are configurable at contract deploy time:
- platform fee (basis points)
- optional referrer fee
- optional tournament treasury fee

> Example: with 1% total fee, winner gets 99% of the pot.

### 3) Tournaments (optional)
- Players buy in (entry fee).
- Prize pool is escrowed onchain.
- Backend runs brackets; contract settles prize distribution based on signed final standings.

### Anti-spam / griefing measures
- Minimum stake for wager mode (optional)
- Match creation includes an expiry (prevents locked funds)
- Timeout claims after a fixed window

---

## Integrations

### Base network
- Deployed to Base Sepolia for testing and Base mainnet for production.
- Uses standard EVM JSON-RPC and wallet providers.

### Wallets
- MetaMask
- Coinbase Wallet
- WalletConnect (optional)

### Indexing & event reads (optional but recommended)
- The Graph / Goldsky / custom indexer
- Used to show match history, winnings, user profiles efficiently

### Storage
- DB for match metadata (PGN, timestamps, ratings, etc.)
- Optional: store PGN on IPFS/Arweave and commit hash onchain

---

## Smart Contracts

Located in `contracts/`.

### Main contract responsibilities
- Escrow custody for ETH or ERC-20 stakes
- Create match, join match (if open), cancel pre-start
- Settle with both signatures (EIP-712)
- Handle timeout claims
- Fee distribution

### Key functions (conceptual)
- `createMatch(token, stake, opponent, rulesHash, expiry)`
- `joinMatch(matchId)`
- `settle(matchId, result, sigA, sigB)`
- `claimTimeout(matchId)`
- `cancel(matchId)` (only if opponent never joined and expiry passed)

---

## Backend Services

Located in `server/`.

### Responsibilities
- matchmaking queues
- room orchestration
- websocket events
- move validation + clocks
- generate EIP-712 typed data payload for signatures
- persist match data (PGN, result, players, timestamps)
- optionally compute ratings (Elo / Glicko)

### Trust model
The backend is trusted for:
- enforcing fair clocks
- validating move legality

But the backend is *not* trusted for:
- moving funds (contract controls escrow)
- declaring winner without player signatures (unless timeout path exists)

---

## Frontend

Located in `apps/web/`.

### Responsibilities
- connect wallet & show Base network status
- create/join matches
- render board UI
- show clocks, history, chat (optional)
- end-of-game settlement flow:
  - show result
  - request user signature
  - submit settlement tx

---

## Environment Variables

### Frontend (`apps/web/.env.local`)
- `NEXT_PUBLIC_CHAIN_ID`  
  Chain ID for Base network (e.g., Base Sepolia or Base mainnet)

- `NEXT_PUBLIC_RPC_URL`  
  Public RPC endpoint (or use wallet provider only)

- `NEXT_PUBLIC_CONTRACT_ADDRESS`  
  Deployed escrow/settlement contract address

- `NEXT_PUBLIC_WS_URL`  
  WebSocket endpoint for the game server (e.g., `wss://...`)

- `NEXT_PUBLIC_APP_URL`  
  Public URL of the web app (used for redirects / metadata)

- `NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID` (optional)  
  If using WalletConnect

### Backend (`server/.env`)
- `PORT`  
  HTTP port for backend

- `WS_PORT` (optional)  
  WebSocket port (if separated)

- `DATABASE_URL`  
  Postgres connection string

- `REDIS_URL` (optional)  
  Used for matchmaking queues / sessions

- `JWT_SECRET` (optional)  
  If using auth tokens beyond wallet signature

- `ALLOWED_ORIGINS`  
  Comma-separated list of allowed web origins

- `CHAIN_ID`  
  Must match frontend chain

- `RPC_URL`  
  Used for server-side reads (contract events, confirmations)

- `CONTRACT_ADDRESS`  
  Same as frontend, server uses it to construct typed data

- `EIP712_DOMAIN_NAME`  
  Domain name for typed data (e.g., `BaseChess`)

- `EIP712_DOMAIN_VERSION`  
  Typed data version (e.g., `1`)

- `LOG_LEVEL`  
  e.g. `debug`, `info`, `warn`, `error`

### Contracts (`contracts/.env`)
- `PRIVATE_KEY`  
  Deployer private key (use a burner for testnets)

- `RPC_URL`  
  Base RPC for deployments

- `ETHERSCAN_API_KEY` (optional)  
  For verification (Base explorers often use Etherscan-like APIs)

- `FEE_BPS`  
  Fee basis points (e.g., `100` for 1.00%)

- `FEE_RECIPIENT`  
  Treasury address for fees

---

## Local Development

### 1) Install dependencies
```bash
pnpm install
