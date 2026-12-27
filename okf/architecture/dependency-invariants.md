---
type: Architectural Invariant
title: Dependency direction and invariants
description: "Enforced and conventional boundaries between entrypoints, extraction, cleaning, adapters, models, CLI, and wasm targets."
resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/lib.rs
tags: [architecture, boundaries]
generated: { by: "okf-knowledge/mistral-vibe", at: "2026-12-27T23:20:50Z" }
sources:
  - id: lib-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/lib.rs
    title: "Target gates and the public module surface"
  - id: cargo-toml
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/Cargo.toml
    title: "Crate types, features, and binary requirements"
  - id: architecture
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/ARCHITECTURE.md
    title: "Documented architectural invariants and dependency guidance"
  - id: agents-md
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/AGENTS.md
    title: "Repository boundary and offline-test rules"
  - id: models-mod
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/models/mod.rs
    title: "Pure domain-model re-exports"
  - id: report-type-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/models/report_type.rs
    title: "ReportType data and parsing behavior"
  - id: ocr-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/ocr.rs
    title: "OcrProvider trait and production/test implementations"
  - id: processing-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/processing.rs
    title: "Shared extraction orchestration and ProcessingResult"
  - id: report-cleaning-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/report_cleaning.rs
    title: "Downstream cleaning dependency on ProcessingResult"
  - id: commands-pipeline-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/commands/pipeline.rs
    title: "Native cleaning, date normalization, and export path"
  - id: wasm-bridge-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/wasm_bridge.rs
    title: "Wasm raw-table result and XLSX path"
  - id: contract-mod
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/contract/mod.rs
    title: "Native CLI contract types"
  - id: pipeline-tests-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/tests/pipeline.rs
    title: "Offline fixture and mock-based regression tests"
---

# Dependency direction and invariants

The shared dependency boundary ends at validated `ReportTable` extraction.
Native cleaning is a downstream consumer of `ProcessingResult`, while the wasm
bridge serializes raw tables and optionally exports those raw tables to XLSX;
native and wasm therefore share extraction, not the complete cleaning flow.[^processing-rs][^report-cleaning-rs][^commands-pipeline-rs][^wasm-bridge-rs]

## Invariants

- **CLI is native-only.** The binary requires the `cli` feature, and `lib.rs`
  rejects that feature on wasm32 with a compile-time error.[^cargo-toml][^lib-rs]
  See [target and feature boundaries](../build/target-feature-boundaries.md) for
  the complete target matrix.
- **Models stay domain-data-only.** Repository rules prohibit HTTP, filesystem,
  Tokio, scraper, PDF-reader, CLI, and wasm-bridge responsibilities in
  `src/models/`; the current module surface re-exports data types such as
  `ReportType` rather than service adapters.[^agents-md][^architecture][^models-mod][^report-type-rs]
- **External OCR stays behind `OcrProvider`.** `ProcessingFacade::process`
  accepts `&dyn OcrProvider`, allowing production and deterministic test
  implementations to share the extraction path.[^ocr-rs][^processing-rs]
  See [OCR provider boundary](../pipeline/ocr-provider-boundary.md).
- **Shared extraction routes through `ProcessingFacade`.** Both entrypoints use
  its extraction flow, but only the native CLI subsequently invokes business
  cleaning and date normalization.[^processing-rs][^commands-pipeline-rs][^wasm-bridge-rs]
  See [ProcessingFacade](../pipeline/processing-facade.md) and
  [report cleaning](../pipeline/report-cleaning.md).
- **CLI contract types are native-only.** `contract` is target-gated in
  `lib.rs`; the actual runtime behavior is documented separately rather than
  inferred from the enum variants alone.[^lib-rs][^contract-mod]
  See [CLI JSON contract](../contracts/cli-json-contract.md).
- **Normal regression tests stay offline.** Committed fixtures and mock/stub
  providers exercise the pipeline without live OCR credentials.[^agents-md][^ocr-rs][^pipeline-tests-rs]

## Enforcement and documentation alignment

The hard enforcement points are Cargo feature requirements, the wasm32
`compile_error!`, and `cfg`-gated modules. Model purity, provider boundaries,
and offline testing are repository conventions supported by the current module
structure rather than separate crates.[^lib-rs][^cargo-toml][^agents-md]

`ARCHITECTURE.md` now reflects the executable direction: `report_cleaning.rs`
imports `ProcessingResult`, the CLI calls the async cleaner, and
`wasm_bridge.rs` does not call that cleaner.[^architecture][^report-cleaning-rs][^commands-pipeline-rs][^wasm-bridge-rs]

## Relationships

- [System architecture](./system-architecture.md) shows the resulting module
  direction and the distinct native and wasm flows.
- [Report cleaning](../pipeline/report-cleaning.md) consumes the facade result;
  it is not a dependency of the facade itself.

[^lib-rs]: Target gates and the public module surface
[^cargo-toml]: Crate types, features, and binary requirements
[^architecture]: Documented architectural invariants and dependency guidance
[^agents-md]: Repository boundary and offline-test rules
[^models-mod]: Pure domain-model re-exports
[^report-type-rs]: ReportType data and parsing behavior
[^ocr-rs]: OcrProvider trait and production/test implementations
[^processing-rs]: Shared extraction orchestration and ProcessingResult
[^report-cleaning-rs]: Downstream cleaning dependency on ProcessingResult
[^commands-pipeline-rs]: Native cleaning, date normalization, and export path
[^wasm-bridge-rs]: Wasm raw-table result and XLSX path
[^contract-mod]: Native CLI contract types
[^pipeline-tests-rs]: Offline fixture and mock-based regression tests
