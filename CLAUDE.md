# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

Solana program examples in five frameworks: Anchor, Quasar, Pinocchio, native Rust, and sBPF assembly (ASM). Each example lives at `category/example-name/<framework>/`, e.g. `basics/counter/anchor/`, with categories `basics/`, `finance/`, `tokens/` (including `tokens/token-extensions/`), `compression/`, and `tools/`. Most examples ship several framework variants of the same program.

## Workspace layout

- The root `Cargo.toml` workspace contains the **native, Pinocchio, and ASM** program crates (plus `finance/vault-strategy`'s Anchor programs).
- Each **Anchor and Quasar** example directory is its own Cargo workspace with its own `Cargo.toml`, `Anchor.toml`, and `programs/<name>/` tree.
- Anchor programs use the multi-file layout (Anchor 1.1): one file per instruction handler under `src/instructions/`, account types under `src/state/`, plus `error.rs` and `lib.rs`.
- Test locations: Anchor/Quasar keep Rust tests in `programs/<name>/tests/`; native/Pinocchio in `program/tests/`; ASM keeps tests inline in `src/lib.rs`.

## Build and test commands

All tests are Rust + LiteSVM (in-process SVM, no `solana-test-validator`). Run from the framework directory of an example (e.g. `finance/escrow/anchor/`):

- **Anchor:** `anchor build`, `anchor test` (`anchor test` just runs `cargo test`, per the `[scripts]` table in `Anchor.toml`)
- **Quasar:** `quasar build`, `quasar test`
- **Native / Pinocchio:** build `cargo build-sbf --manifest-path=./program/Cargo.toml`, then test `cargo test --manifest-path=./program/Cargo.toml`
- **ASM:** `sbpf build`, then `cargo test`

Run a single test by name as usual with cargo: `cargo test test_deposit` (Anchor examples run this from the framework dir; native/Pinocchio add the `--manifest-path` flag). A canonical test to copy the pattern from: `basics/counter/anchor/programs/counter_anchor/tests/test_counter.rs`.

A few legacy paths still have TypeScript client tests (`node:test` + Codama clients): `npx tsx --test --test-reporter=spec tests/*.ts`. Do not use this for new Anchor examples.

## Lint and format

- Package manager is **pnpm** (never yarn or npm); it drives repo-wide tooling only, not example tests. Husky + lint-staged run Biome on commit.
- `pnpm fix` (biome check --write) from the repo root before submitting a PR. Also: `pnpm lint`, `pnpm check`, `pnpm format:fix`.

## Formal verification (finance examples)

Every `finance/<example>/` has a `kani-proofs/` crate that models the program's money math and proves invariants with the Kani model checker. Fast model unit tests run on every push (`cargo test` inside `kani-proofs/`); the slow `cargo kani` verification runs weekly in CI, not per-PR. If you change a finance program's math, update the corresponding proof crate.

## CI

Per-framework GitHub workflows (`anchor.yml`, `quasar.yml`, `pinocchio.yml`, `native.yml`, `solana-asm.yml`, plus `rust.yml`, `typescript.yml`, `kani.yml`) build and test every example. To exclude a broken example from CI, add its path to `.github/.ghaignore` with a one-line comment explaining why; remove the entry when fixed.

## Conventions

- `Anchor.toml` in each Anchor example sets `package_manager = "pnpm"` and `[scripts] test = "cargo test"`; toolchain pins `solana_version` (currently 3.1.8).
- Every framework directory gets a `README.md` based on `docs/example-readme-template.md`, titled `# Solana <Example> (<Framework>)`.
- Prose style: American English, no em-dashes (use a colon, comma, or new sentence), one H1 per markdown file, language tags on fenced code blocks, link canonical Solana terms to https://solana.com/docs/references/terminology on first mention.
- Update `CHANGELOG.md` for user-visible changes.
