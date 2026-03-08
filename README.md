# helix28-contracts

Smart contract layer for Helix28Chain Strand Beta.

## Overview

Contracts on Helix28Chain run inside the RISC Zero zkVM.
Every execution generates a cryptographic proof of correct
computation without revealing inputs or intermediate state.
Privacy is the default — not an add-on.

## Contract Types

- **Access Proof Contracts** — gate applications by ZK identity proofs
- **Genomic Query Contracts** — pharmaceutical research data requests
- **Guardian Contracts** — Child DID management and session permissions
- **Enzyme Query Contracts** — cross-strand ZKP relay requests
- **Nullification Contracts** — GDPR/COPPA erasure execution

## How Access Proofs Work

A child-safe gaming contract defines its requirements:

AccessProof({
  childDID: true,
  guardianLinked: true,
  ageRange: 'under-14'
})

Any wallet without a valid ZKP is rejected at the execution
layer — not by a moderator, by mathematics.

A genomic research contract defines its requirements:

AccessProof({
  researcherDID: true,
  institutionAccredited: true,
  irbProtocolActive: true,
  dataCategory: 'genomic'
})

## Language

Rust — compiled to RISC-V for zkVM execution.
No Solidity. No EVM. Built for applications that
did not exist before this infrastructure.

## Status

Pre-development. Architecture specified in white paper.
github.com/helix28chain/whitepaper
