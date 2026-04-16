# Solveil

Solveil is a privacy protocol we’re building on Solana to make transfers and swaps actually private.

Under the hood, it uses zero-knowledge proofs and an append-only Merkle tree to separate deposits from withdrawals. There’s also a relayer layer, so transactions aren’t submitted directly from your wallet.

End result: there’s no clear on-chain link between where funds come from and where they go. You still get the speed and UX of Solana, just without exposing your entire transaction history.

## Overview

This project implements a privacy protocol on Solana that allows users to:

1. **Shield SOL**: Deposit SOL into a privacy pool, generating a commitment that is added to a Merkle tree.
2. **Withdraw SOL**: Withdraw SOL from the privacy pool to any recipient address using zero-knowledge proofs.

The implementation uses zero-knowledge proofs to ensure that withdrawals cannot be linked to deposits, providing privacy for Solana transactions.

## Project Structure

- **program/**: Solana on-chain program (smart contract)
  - **src/**: Rust source code for the program
  - **test/**: Tests
  - **Cargo.toml**: Rust dependencies and configuration

## Prerequisites

- Solana CLI 2.1.18 or later
- Rust 1.79.0 or compatible version
- Node.js 16 or later
- npm or yarn
- Circom v2.2.2 https://docs.circom.io/getting-started/installation/#installing-dependencies


## Anchor Program
1. Navigate to the program directory:
   ```bash
   cd anchor
   ```

2. Build the program:
   ```bash
   anchor build
   ```

3. Run unit test:
   ```bash
   cargo test
   ```

4. Run integration test:
   ```bash
   npm run test:sol
   npm run test:spl
   npm run test:mint-checked
   ```

5. Deploy the program to devnet:
   ```bash
   anchor build -- --features devnet
   rm target/deploy/solveil-keypair.json
   cp solveil-keypair.json target/deploy/solveil-keypair.json
   anchor deploy --provider.cluster devnet

   or
   rm target
   anchor build --verifiable
   cp solveil-keypair.json target/deploy/solveil-keypair.json
   anchor deploy --verifiable --provider.cluster devnet

   or
   solana program deploy target/deploy/solveil.so --program-id solveil-keypair.json --upgrade-authority ./deploy-keypair.json
   ```

6. Deploy to mainnet:
   ```bash
   anchor build --verifiable

   rm target/deploy/solveil-keypair.json
   cp solveil-keypair.json target/deploy/solveil-keypair.json 

   anchor deploy --verifiable --provider.cluster mainnet
   ```