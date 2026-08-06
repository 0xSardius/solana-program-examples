# Learning Roadmap

Personal fork of [quicknode/solana-program-examples](https://github.com/quicknode/solana-program-examples). Goal: work through every example systematically — for each one, understand the program, run its tests, and where it earns it, build a small app on top.

## How each session works

1. Pick the next unchecked example below.
2. Read its README, then the program source (state → instructions → tests).
3. Build and run the tests for at least the Anchor variant (`anchor test` from the framework dir). Compare against the Pinocchio/native variant when one exists — the differences are where the learning is.
4. Extend it: change an invariant, add an instruction, or write a small client/app against it.
5. Checkpoint: one example ≈ one commit (`learn: escrow (anchor) — notes + extensions`), notes go in `notes/<example>.md`.

## Phase 1 — Basics (accounts, PDAs, CPIs)

- [ ] hello-solana (also compare pinocchio + native + asm variants)
- [ ] account-data
- [ ] processing-instructions
- [ ] create-account
- [ ] checking-accounts
- [ ] rent
- [ ] transfer-sol
- [ ] counter (first PDA)
- [ ] program-derived-addresses
- [ ] favorites (per-user state + ownership checks)
- [ ] pda-rent-payer
- [ ] close-account
- [ ] realloc
- [ ] cross-program-invocation
- [ ] repository-layout (how bigger programs are organized)
- [ ] pyth (oracles — prerequisite for the finance phase)

## Phase 2 — Tokens

- [ ] create-token
- [ ] transfer-tokens
- [ ] token-minter
- [ ] pda-mint-authority (program-controlled issuance)
- [ ] nft-minter
- [ ] nft-operations
- [ ] external-delegate-token-master

## Phase 3 — Finance (the core of the repo; README's recommended order)

Each of these has `kani-proofs/` — read the proof harnesses after the program; they state the money-math invariants explicitly.

- [ ] escrow — **start here**; the atomic-swap idea behind every exchange
- [ ] token-swap (AMM)
- [ ] order-book
- [ ] lending
- [ ] perpetual-futures
- [ ] prop-amm (oracle-priced, no pool curve)
- [ ] vault-strategy
- [ ] betting-market (parimutuel)
- [ ] token-fundraiser

## Phase 4 — Token Extensions

- [ ] token-extensions/basics
- [ ] transfer-fee
- [ ] non-transferable
- [ ] permanent-delegate
- [ ] default-account-state
- [ ] immutable-owner
- [ ] mint-close-authority
- [ ] interest-bearing
- [ ] memo-transfer
- [ ] cpi-guard
- [ ] metadata + nft-meta-data-pointer
- [ ] group
- [ ] multiple-extensions
- [ ] transfer-hook: hello-world → counter → whitelist → allow-block-list → transfer-cost → transfer-switch → account-data-as-seed

## Phase 5 — Compression and tools

- [ ] cnft-burn
- [ ] cnft-vault
- [ ] cutils
- [ ] shank-and-codama (IDL + client generation for native programs)

## Notes

Per-example writeups live in `notes/`. Keep them short: what the program does, the one non-obvious thing, what I changed or built on top.
