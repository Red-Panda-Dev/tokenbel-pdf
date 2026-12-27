---
type: Build Configuration
title: Target and feature boundaries
description: "Native and wasm target boundaries, CLI feature gating, crate types, and validation."
resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/Cargo.toml
tags: [build, native, wasm]
generated: { by: "okf-knowledge/mistral-vibe", at: "2026-12-27T23:04:54Z" }
sources:
  - id: cargo-toml
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/Cargo.toml
    title: "Crate types, features, target dependencies, and binary gate"
  - id: lib-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/lib.rs
    title: "Compile-time wasm guard and target-gated modules"
  - id: commands-mod
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/commands/mod.rs
    title: "CLI-only command declarations"
  - id: ocr-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/ocr.rs
    title: "Target-specific async trait attributes on OCR providers"
  - id: agents-md
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/AGENTS.md
    title: "Repository toolchain and validation guidance"
  - id: rust-toolchain-toml
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/rust-toolchain.toml
    title: "Pinned Rust toolchain and components"
  - id: ci-check-sh
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/ci-check.sh
    title: "Native, wasm, smoke, and optional coverage validation matrix"
  - id: architecture
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/ARCHITECTURE.md
    title: "Documented target and feature invariants"
---

# Target and feature boundaries

`tbel-pdf` remains one crate producing `rlib` and `cdylib` artifacts. The
default feature set is empty; `cli` enables Clap, tracing-subscriber,
rust_xlsxwriter, and Tokio, and the native binary requires that feature.[^cargo-toml]

## Native and wasm

- **Native:** the library and feature-gated CLI are available. `commands` is
  target-gated in `lib.rs`, and its contents are additionally gated on `cli`.[^lib-rs][^commands-mod]
- **wasm32:** the library is available without `cli`; a `compile_error!`
  rejects the combination. `wasm_bridge` is wasm-only, while `contract` and
  `commands` are excluded by target gates.[^lib-rs]
- **XLSX:** native `rust_xlsxwriter` is optional through `cli`; wasm has a
  non-optional target dependency with the `wasm` feature for bridge export.[^cargo-toml]
- **OCR traits:** target-specific `async_trait` attributes use `?Send` on wasm32
  and the default native attribute elsewhere.[^ocr-rs]

The target rules enforce the [dependency invariants](../architecture/dependency-invariants.md)
and isolate the [OCR provider boundary](../pipeline/ocr-provider-boundary.md),
consistent with the documented target invariants.[^architecture]
The native-only contract types are detailed in [CLI JSON contract](../contracts/cli-json-contract.md).

## Toolchain

`rust-toolchain.toml` pins Rust 1.94.0 with rustfmt and Clippy, and the crate
declares `rust-version = "1.94"`.[^rust-toolchain-toml][^cargo-toml][^agents-md]

## Validation

Run from `pdf_pipeline/`:[^ci-check-sh]

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --features cli -- -D warnings
cargo test --workspace --features cli
bash ci-check.sh
```

`ci-check.sh` checks the native library and CLI, wasm library and test
compilation, and runs the worker smoke test when `wasm-bindgen` and Node are
installed. Coverage is optional and requires `cargo-llvm-cov`.[^ci-check-sh]

[^cargo-toml]: Crate types, features, target dependencies, and binary gate
[^lib-rs]: Compile-time wasm guard and target-gated modules
[^commands-mod]: CLI-only command declarations
[^ocr-rs]: Target-specific async trait attributes on OCR providers
[^agents-md]: Repository toolchain and validation guidance
[^rust-toolchain-toml]: Pinned Rust toolchain and components
[^ci-check-sh]: Native, wasm, smoke, and optional coverage validation matrix
[^architecture]: Documented target and feature invariants
