---
type: Interface
title: OCR provider boundary
description: "The trait and provider implementations that isolate external OCR access and offline tests."
resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/ocr.rs
tags: [ocr, integration, offline-tests]
generated: { by: "okf-knowledge/mistral-vibe", at: "2026-12-27T23:04:54Z" }
sources:
  - id: ocr-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/ocr.rs
    title: "OcrProvider, Mistral provider, test doubles, and ProviderError"
  - id: processing-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/processing.rs
    title: "Facade dependency on the OCR trait"
  - id: commands-pipeline-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/commands/pipeline.rs
    title: "Native CLI provider construction and local input mapping"
  - id: bin-tbel-pdf-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/bin/tbel-pdf.rs
    title: "Actual runtime provider-error exit behavior"
  - id: contract-mod
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/contract/mod.rs
    title: "Declared ProviderError exit variant"
  - id: architecture
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/ARCHITECTURE.md
    title: "Documented external OCR boundary"
---

# OCR provider boundary

`OcrProvider` isolates external OCR behind an async trait so `ProcessingFacade`
and offline tests can share extraction without sharing a network
implementation.[^ocr-rs][^processing-rs][^architecture]

```rust
#[cfg_attr(target_arch = "wasm32", async_trait(?Send))]
#[cfg_attr(not(target_arch = "wasm32"), async_trait)]
pub trait OcrProvider: Send + Sync {
    async fn acquire_ocr(&self, input: PdfInput) -> Result<OcrOutput, ProviderError>;
}
```

The `?Send` attribute matches the single-threaded wasm runtime.[^ocr-rs]

## Implementations

- `MistralOcrProvider::with_config` is the portable explicit constructor;
  `with_model` supplies an explicit key and model. Native `new()` reads
  `MISTRAL_API_KEY`, `MISTRAL_OCR_MODEL`, and `TBEL_OCR_DOCUMENT_URL`, and
  panics if the API key is missing.[^ocr-rs]
- The CLI reads `MISTRAL_API_KEY` itself and constructs the provider with
  `with_model(..., "mistral-ocr-latest")`; that path does not read
  `MISTRAL_OCR_MODEL`.[^commands-pipeline-rs][^ocr-rs]
- `MockOcrProvider` returns configured responses by document ID and returns
  `InvalidInput` for an unconfigured ID. `StubOcrProvider` returns empty
  markdown with page count zero.[^ocr-rs]

## Input and response behavior

URL inputs are sent directly as document URLs. Path and byte inputs are read as
local bytes and uploaded as base64 data URLs unless an override is configured;
filesystem paths are rejected on wasm32. Response parsing keeps only `table`
blocks, joins them with blank lines, and returns `ProviderError::Parse` when no
table markdown is present.[^ocr-rs][^commands-pipeline-rs]

`ProviderError` defines `Network`, `Api`, `InvalidInput`, and `Parse`.[^ocr-rs]
Although `ExitCode::ProviderError` declares value 3, the current binary maps
runtime errors—including provider failures—to stderr and exit code 1; see
[CLI JSON contract](../contracts/cli-json-contract.md).[^contract-mod][^bin-tbel-pdf-rs]

## Relationships

- [ProcessingFacade](./processing-facade.md) depends on this trait for full OCR
  processing.
- [Dependency invariants](../architecture/dependency-invariants.md) requires
  external OCR to remain behind this boundary.

[^ocr-rs]: OcrProvider, Mistral provider, test doubles, and ProviderError
[^processing-rs]: Facade dependency on the OCR trait
[^commands-pipeline-rs]: Native CLI provider construction and local input mapping
[^bin-tbel-pdf-rs]: Actual runtime provider-error exit behavior
[^contract-mod]: Declared ProviderError exit variant
[^architecture]: Documented external OCR boundary
