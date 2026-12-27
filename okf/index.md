---
okf_version: "0.3"
title: TokenBel PDF Knowledge Bundle
description: Repository-grounded concepts for TokenBel PDF extraction, normalization, contracts, and native/wasm architecture; use when changing pipeline behavior or its public boundaries.
x-okf-knowledge-source-root: "https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/"
---

# TokenBel PDF Knowledge Bundle

This bundle documents the TokenBel PDF pipeline as stable domain concepts rather
than source-file summaries. Its scope is the Rust crate under
`pdf_pipeline/tbel-pdf/`, its workspace validation, and the committed regression
fixtures under `pdf_pipeline/tests/`.

## How to navigate

- Start with [Domain](domain/) for supported report types and normalization semantics.
- Use [Pipeline](pipeline/) when changing orchestration, OCR, extraction, cleaning, or date behavior.
- Use [Contracts](contracts/) for shared data types and actual native CLI behavior.
- Use [Architecture](architecture/) and [Build](build/) for dependency rules and target/feature boundaries.

## Top-level sections

- [Architecture](architecture/) — module dependencies and architectural invariants.
- [Build](build/) — native/wasm compilation and feature boundaries.
- [Contracts](contracts/) — data vocabulary and native CLI behavior.
- [Domain](domain/) — report types and normalization rules.
- [Pipeline](pipeline/) — processing stages and external adapters.

## Update log

See [log.md](log.md) for the newest-first change history and recorded evidence conflicts.
